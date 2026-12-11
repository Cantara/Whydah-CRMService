---
name: whydah-crmservice-phone-verification
description: Explains the SMS PIN phone-verification flow in Whydah-CRMService — PhoneVerificationHandler's PIN generation, CommandSendSMSToUser/SmsGatewayClient wiring, and the ActiveVerificationCache Hazelcast lookup. Use when touching `verify/phone`, `PhoneVerificationHandler`, `SmsGatewayClient`/`SmsModule`, or `ActiveVerificationCache`'s `userpinmap`, or when debugging why a phone-verification PIN doesn't match or an SMS isn't sent.
---

# Whydah-CRMService phone (SMS PIN) verification

One handler does both halves of the flow, branching on whether a `pin` query
param is present:

`src/main/java/net/whydah/crmservice/verification/PhoneVerificationHandler.java`

Route (wired in `Main.java`):
`GET /:apptokenId/:userTokenId/customer/:customerRef/verify/phone?phoneNo=...[&pin=...]`

- No `pin` param → **send** a new PIN by SMS.
- `pin` param present → **verify** it.

Auth check (same pattern as `EmailVerificationHandler`): the authenticated
user's `personRef` must equal `customerRef`, unless the uid is `useradmin`.

## Send path

```java
String generatedPin = generatePin();
String response = new CommandSendSMSToUser(
        smsClient.getServiceUrl(), smsClient.getServiceAccount(),
        smsClient.getUsername(), smsClient.getPassword(), smsClient.getQueryParam(),
        cellNo, generatedPin).execute();
ActiveVerificationCache.addPin(phoneNo, generatedPin);
ctx.redirect(200, customerRef);
```

`CommandSendSMSToUser` is from the `net.whydah.sso` library (not this repo) —
it's constructed fresh per call with the gateway's URL/creds/queryParam plus
the destination number and the PIN text itself; `.execute()` fires the SMS
synchronously on the request thread (no `Blocking.get`, unlike the customer
DB calls elsewhere in this handler).

### PIN generation — the predictability smell

```java
private static java.util.Random generator = new java.util.Random();

private String generatePin() {
    generator.setSeed(System.currentTimeMillis());
    int i = generator.nextInt(10000) % 10000;
    return new java.text.DecimalFormat("0000").format(i);
}
```

- `generator` is a single `static` field shared across every request handled
  by this singleton.
- Every call **reseeds** it with `System.currentTimeMillis()` before drawing.
  Reseeding to the current time, rather than constructing a fresh `Random`
  (or using `SecureRandom`), means two PINs requested within the same
  millisecond (plausible under load, or in a test loop) get the *same* seed
  and therefore the *same* PIN. It also means the PIN space is effectively
  bounded by the clock resolution, not by 10000 possible 4-digit values — an
  attacker who can narrow the request timestamp narrows the PIN guess space
  a lot.
- The `% 10000` after `nextInt(10000)` is a no-op (`nextInt(10000)` already
  returns `[0,10000)`) — harmless but dead.
- If you're asked to harden this, the fix is to stop reseeding per call
  (drop `setSeed`) or switch to `java.security.SecureRandom`, not to just
  widen the digit count.

## Storage: `ActiveVerificationCache`

`src/main/java/net/whydah/crmservice/verification/ActiveVerificationCache.java`

Both phone PINs and email tokens live in the same class, backed by two
separate Hazelcast distributed maps (`CRM_userpinmap`, `CRM_emailtokenmap`,
both prefixed by `hazelcast.gridprefix` from `crmservice.properties`):

```java
public static String addPin(String phoneNo, String generatedPin) { return userpinmap.put(phoneNo, generatedPin); }
public static boolean pinExists(String phoneNo) { return userpinmap.containsKey(phoneNo); }
public static String usePin(String phoneNo) { return userpinmap.remove(phoneNo); }
```

**Key normalization asymmetry**: the email side lowercases its key
(`emailTokenMap.put(email.toLowerCase(), token)`), but the phone side does
**not** normalize `phoneNo` at all — no trimming, no stripping of spaces/`+`/
country-code formatting. If the number used to request the PIN differs by
even whitespace or formatting from the number sent back on verify, `usePin`
simply misses and verification fails with no diagnostic beyond "pin didn't
match" (see verify path below). Any caller-side phone formatting change is a
real risk here.

`usePin` is a `remove`, so a PIN is single-use: verifying consumes it, and a
replay with the same PIN afterward always fails (`usePin` returns `null` the
second time).

The maps aren't initialized by this handler — Hazelcast is wired up via the
`Service` lifecycle: `ActiveVerificationCache.onStart()` reads a
`HazelcastConfig` (`src/main/java/net/whydah/crmservice/configuration/HazelcastConfig.java`,
fields `filename`/`gridprefix`) bound in `Main.java` via
`.bindInstance(HazelcastConfig.class, serverConfig.get("/hazelcast", HazelcastConfig.class))`,
sourced from `hazelcast.filename` / `hazelcast.gridprefix` in
`src/main/resources/appconfig/crmservice.properties`.

**Dead constructor params**: `PhoneVerificationHandler`'s constructor takes
`@Named("hazelcast.config") String hazelcastConfig` and
`@Named("gridprefix") String gridPrefix`, but neither is used — the field
they'd have fed (`ActiveVerificationCache userpinmap`) is commented out. Those
`@Named` string keys also don't correspond to how Hazelcast config is
actually wired elsewhere (which goes through the `HazelcastConfig` object
above, not flat Guice-named strings), so don't treat this constructor as
documentation for how to inject Hazelcast config — it's leftover from an
earlier design and should be removed, not "fixed" by adding matching
bindings.

## Verify path

```java
String expectedPin = ActiveVerificationCache.usePin(phoneNo);
final boolean verified = (expectedPin != null && expectedPin.equals(pin));
```

On success it loads the customer (`Blocking.get(() -> customerRepository.getCustomer(customerRef))`),
walks `customer.getPhonenumbers()` (`Map<String, PhoneNumber>`), and does an
exact string match on `phoneNumber.getPhonenumber().equals(phoneNo)` to find
which entry to flag `setVerified(true)` before `customerRepository.updateCustomer(...)`.
No match among the customer's stored numbers → `ctx.clientError(412)`.
Wrong/expired/already-used PIN → `ctx.clientError(406)`.

## Wiring: `SmsGatewayClient` / `SmsModule`

`src/main/java/net/whydah/crmservice/util/SmsGatewayClient.java` is a plain
immutable holder (serviceUrl, serviceAccount, username, password, queryParam).
`SmsModule` (same package) is the Guice module that builds it from `@Named`
properties:

```
smsgw.serviceurl, smsgw.serviceaccount, smsgw.username, smsgw.password, smsgw.queryparams
```

These come from `src/main/resources/appconfig/crmservice.properties`, where
they're checked in as obvious placeholders (`smsgw.serviceurl=https://smsgw.somewhere/../sendMessages/`,
`smsgw.password=smsservicepassword`, etc.) — real values are expected to be
supplied per-environment, not from this file.

## Contrast with email verification (why this is a separate skill)

`EmailVerificationHandler` (same package) shares `ActiveVerificationCache`
but is otherwise a different shape: it generates a `UUID` token (not a
4-digit PIN), delivers it as a link via `MailClient`/`SecurityTokenServiceClient`
(not an SMS gateway), lowercases its cache key, and on success also patches
verification flags embedded in JSON `DeliveryAddress` lines
(`updateEmailVerificationStatus`) — none of which applies to the phone path.
Treat the two handlers as structurally parallel but not sharing fixable
logic; a bug fix in one (e.g. the key-normalization gap) does not imply the
same fix belongs in the other.

## Tests

`src/test/java/net/whydah/crmservice/ActiveVerificationCacheTest.java` covers
`addPin`/`pinExists`/`usePin` directly against a real `Hazelcast.newHazelcastInstance`
(via `ActiveVerificationCache.init("hazelcast.xml", "LA8PV")` in `@BeforeClass`)
— there is no test exercising `PhoneVerificationHandler` itself (PIN
generation, the SMS send call, or the verify-path customer matching).
