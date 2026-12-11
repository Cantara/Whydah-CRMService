---
name: whydah-crmservice-verification-cache-hazelcast
description: Explains ActiveVerificationCache, the in-memory Hazelcast-backed map that both EmailVerificationHandler and PhoneVerificationHandler use to hold pending email tokens and SMS PINs, and why it loses all state on restart and does not share state across instances unless hazelcast.xml is given a real discovery config. Use this when debugging "verification token/PIN not found" errors, changing anything under src/main/java/net/whydah/crmservice/verification/, touching hazelcast.xml or the hazelcast.* properties, or running CRMService behind more than one instance/pod.
---

# ActiveVerificationCache (Hazelcast)

`ActiveVerificationCache`
(`src/main/java/net/whydah/crmservice/verification/ActiveVerificationCache.java`) is the shared
storage substrate behind both verification flows: `EmailVerificationHandler` and
`PhoneVerificationHandler` call its static methods directly. It is not injected — there is no
instance reference anywhere, only static map access — which is why this is one skill instead of
being folded into either handler's own docs.

## Wiring: a Ratpack `Service`, not a Guice-provided object

`ActiveVerificationCache implements ratpack.service.Service`. It is bound in
`Main.java`'s `registry()`:

```java
.bind(ActiveVerificationCache.class)
.bindInstance(HazelcastConfig.class, serverConfig.get("/hazelcast", HazelcastConfig.class))
```

`HazelcastConfig` (`src/main/java/net/whydah/crmservice/configuration/HazelcastConfig.java`) is
populated from the `hazelcast.*` keys in
`src/main/resources/appconfig/crmservice.properties`:

```properties
hazelcast.filename=hazelcast.xml
hazelcast.gridprefix=CRMgridprefix
```

Ratpack calls `onStart(StartEvent)` once at boot, which calls the static
`ActiveVerificationCache.init(filename, gridPrefix)`. That's the only place the maps get created.

**Dead code trap:** `ActiveVerificationCacheModule.java` is a fully commented-out Guice module
(`@Provides ActiveVerificationCache activeVerificationCache(...)`) and is not referenced anywhere
live — `Main.java` even has `// .module(ActiveVerificationCacheModule.class)` commented out right
next to the real `.bind(...)` call. Don't "clean up" by wiring it back in; the real path is the
`Service` lifecycle above. Likewise, `PhoneVerificationHandler`'s constructor takes
`@Named("hazelcast.config") String hazelcastConfig, @Named("gridprefix") String gridPrefix` but
assigns them to nothing — the field they'd go into (`userpinmap`) is commented out. Those two
constructor params are vestigial; removing them is safe as far as this class's own logic goes.

## Two maps, two key schemes, same grid prefix

```java
userpinmap   = hazelcastInstance.getMap(gridPrefix + "CRM_userpinmap");
emailTokenMap = hazelcastInstance.getMap(gridPrefix + "CRM_emailtokenmap");
```

With the shipped default `gridPrefix = "CRMgridprefix"` the actual Hazelcast map names are
`CRMgridprefixCRM_userpinmap` and `CRMgridprefixCRM_emailtokenmap`. If you ever need to inspect
these from a Hazelcast management tool, use the full concatenated name, not `userpinmap`.

Key normalization differs between the two flows:

- **Email** (`addToken`/`tokenExists`/`useToken`): all keys go through `.toLowerCase()`, so
  lookups are case-insensitive by design.
- **Phone** (`addPin`/`pinExists`/`usePin`): the phone number string is used as-is, no
  normalization. A caller that sends `+4799887766` for `addPin` and `4799887766` (no `+`) when
  verifying the PIN will get a miss, not a case-style bug — it's a different number as far as the
  map is concerned.

Both flows are "verify-once": `useToken`/`usePin` call `map.remove(key)`, returning the previous
value or `null`. A second verification attempt with the same key always fails because the first
successful (or even unsuccessful but matching-key) call already deleted the entry.

## No clustering by default — and no persistence, ever

`src/main/resources/hazelcast.xml` ships with every discovery mechanism explicitly disabled:

```xml
<multicast enabled="false">...</multicast>
<tcp-ip enabled="false">...</tcp-ip>
<aws enabled="false">...</aws>
```

With this file as-is, every CRMService process that starts creates its own standalone,
single-node Hazelcast instance — it is not an error, just a lone-node "cluster of one." Run two
instances (two pods, blue/green, a rolling deploy) behind the same load balancer and a PIN or
email token written by instance A is invisible to instance B: `tokenExists`/`pinExists` on the
wrong instance returns `false` even though the token/PIN is real and unexpired elsewhere. If
verification requests are landing on a different instance than the one that issued the token/PIN,
this file — not application logic — is where to look first, and fixing it means turning on and
correctly configuring one of `tcp-ip`/`multicast`/`aws` (or Hazelcast Kubernetes discovery) for
the target environment, not patching the handlers.

Separately, and regardless of clustering: these are plain in-memory Hazelcast `IMap`s with no
`MapStore`/persistence configured anywhere in this repo. A full restart of all cluster members
(a redeploy, a rolling restart, a crash) clears both maps completely. There is no WAL, no
database table, nothing to recover from — any user mid-verification at redeploy time has to
restart that verification flow from the beginning (request a new PIN / resend the email).

**Config-loading fragility worth knowing:** `init()` only attempts to load the XML file at all
when `hazelcastConfigFilename != null && hazelcastConfigFilename.length() > 10`:

```java
if (hazelcastConfigFilename != null && hazelcastConfigFilename.length() > 10) {
    hazelcastConfig = new XmlConfigBuilder(hazelcastConfigFilename).build();
}
```

`"hazelcast.xml"` is 13 characters, so it clears this bar today — but the guard is a length check,
not a null/blank check, and there's no comment explaining the `10`. A shorter filename (e.g.
`"hc.xml"`) would silently skip loading the real file and fall back to Hazelcast's built-in
default `Config()` instead, with no discovery settings at all, and only a generic
`log.error(...)` if the file genuinely can't be found (`FileNotFoundException`) — not if it's
simply never attempted because the name was short.

## `getMapInfo()` has a copy-paste bug, and it logs secrets

`EmailVerificationHandler.handle()` unconditionally logs the full cache contents on **every**
call, before any auth or validation:

```java
log.info("Map found " + System.lineSeparator() + ActiveVerificationCache.getMapInfo());
```

`getMapInfo()` itself has a copy-paste bug — the phone/PIN loop reads from the wrong map:

```java
for (String key : userpinmap.keySet()) {
    sb.append("phone: " + key + ", pin:" + emailTokenMap.get(key) + System.lineSeparator());
    //                            ^^^^^^^^^^^^ should be userpinmap.get(key)
}
```

Practical effects if you touch this method:
- It logs every pending email token and attempts to log every pending phone PIN, in cleartext,
  at `INFO` level, on every single email-verification request (not just failures). Anywhere this
  log stream is shipped to a less-trusted sink, that's a live secret-token leak, independent of
  the bug below.
- The phone-PIN line is always wrong: it looks up `emailTokenMap.get(key)` using an email-token
  map key against a phone-number key, so it will almost always print `pin:null` (or, if a key
  happens to collide, someone else's email token mislabeled as a PIN). Don't trust this method's
  output for diagnosing a phone-PIN mismatch — read the map contents yourself (e.g. via a
  Hazelcast management console on the map names above) instead of relying on
  `getMapInfo()`'s phone half.

## Testing the cache directly

`src/test/java/net/whydah/crmservice/ActiveVerificationCacheTest.java` exercises the class without
going through Ratpack at all — it calls the static initializer directly:

```java
ActiveVerificationCache.init("hazelcast.xml", "LA8PV");
```

This is the pattern to follow for any new test that needs the cache populated: call `init(...)`
with a throwaway grid prefix once in `@BeforeClass`, rather than trying to boot the full Ratpack
app. Note it's still backed by a real `Hazelcast.newHazelcastInstance(...)` — not a mock — so
tests that run in the same JVM/process share whatever instance was last initialized (the fields
are `static`), and running this test class alongside anything else that calls `init()` with a
different prefix will not clash on map names, but will leave multiple live Hazelcast instances
running in the test JVM if nothing ever shuts them down.
