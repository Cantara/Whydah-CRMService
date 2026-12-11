---
name: whydah-crmservice-config-system
description: Explains how CRMService's configuration actually loads and reaches code — classpath-default `crmservice.properties` layered under an optional `file:./crmservice.properties` override via Constretto/`no.cantara:ratpack-guice-config`'s `RatpackConfigs`, then re-exposed to Guice as `@Named` bindings (String/int/long/boolean, all four at once) by `RatpackGuiceConfigModule`. Use this when adding a new config key, writing a constructor that needs `@Named("some.key")`, debugging why a property isn't taking effect or a value won't inject, or when a `@Named`/`@Configuration` binding throws at startup or on first use.
---

# CRMService configuration wiring

Two layers, easy to conflate:

1. **`RatpackConfigs.configuration(...)`** (library: `no.cantara:ratpack-guice-config:0.36`)
   builds the merged `ServerConfig` from properties files + env + sysprops.
2. **`RatpackGuiceConfigModule`** (same library) walks that merged config tree and
   generates Guice `@Named` bindings from it, which is what application code actually
   injects.

Both are wired in `src/main/java/net/whydah/crmservice/Main.java`.

## Layer 1 — where values come from, and in what order

```java
// Main.java
public static final String DEFAULT_CONFIGURATION_RESOURCE_PATH = "appconfig/crmservice.properties";
public static final String OVERRIDE_CONFIGURATION_FILE_PATH = "crmservice.properties";

Action<ServerConfigBuilder> configurationBuilder = RatpackConfigs
        .configuration(APPLICATION_NAME, HTTP_PORT, DEFAULT_CONFIGURATION_RESOURCE_PATH, OVERRIDE_CONFIGURATION_FILE_PATH);
serverConfig = ServerConfig.of(configurationBuilder);
```

`RatpackConfigs.configuration(appName, port, defaultClasspathPath, overrideFilePath)` returns an
`Action<ServerConfigBuilder>` that layers, in this order (later layers win on key collisions):

1. `app.name` = `appName`, and the port argument (`HTTP_PORT` = 12121) as a baseline.
2. The **classpath** resource at `defaultClasspathPath` — in this repo,
   `src/main/resources/appconfig/crmservice.properties` (ships inside the jar, always present).
3. **If** a file literally named `crmservice.properties` exists and is readable in the
   process's **current working directory** (`file:./crmservice.properties`, resolved via
   `Paths.get("crmservice.properties")`, i.e. CWD-relative, not relative to the jar or any
   `$HOME`) — its properties are layered on top, overriding same-named keys from the
   classpath file. If the override file also sets `ratpack.port`, that value is
   re-parsed and wins over the earlier port.
4. `.env()` — environment variables.
5. `.sysProps()` — `-D` system properties.

So **precedence low→high is: baseline → classpath defaults → override file → env vars →
JVM system properties.** A `-Dpostgres.password=...` or `POSTGRES_PASSWORD` env var (Ratpack's
env/sysProps binding uses its own prefix/casing rules) silently beats both properties files —
if a value "isn't taking," check the environment/JVM args before assuming the override file is
being ignored.

Everything is logged at `info` by `RatpackConfigs` itself (`"loading default configuration from
resource on classpath: ..."`, `"loading override configuration from file: ..."` with the
canonical path, or `"no override configuration file found at path: ..."` if it's absent) — grep
the startup log for `RatpackConfigs` before debugging further.

**Decoy**: `pom.xml`'s JSW (Java Service Wrapper) daemon generator config sets
`-DIAM_CONFIG=crmservice.properties` / `-DIAM_MODE=PROD` as extra JVM arguments. Nothing in
`src/main/java` reads `IAM_CONFIG` or `IAM_MODE` — they're unrelated legacy sysprops (probably
copied from a shared Whydah service template). The real override path is just whatever file is
named `crmservice.properties` in CWD at launch, full stop.

A separate, one-off read of the same two layers happens in `Main.migrateDb()`, built directly
with `ConstrettoBuilder` rather than going through `RatpackConfigs`/`ServerConfig` at all:

```java
new ConstrettoBuilder()
    .createPropertiesStore()
    .addResource(Resource.create("classpath:" + DEFAULT_CONFIGURATION_RESOURCE_PATH))
    .addResource(Resource.create("file:./" + OVERRIDE_CONFIGURATION_FILE_PATH))
    .done()
    .getConfiguration();
```
This exists only to pull the 7 `postgres.*`/`flyway.*` keys needed to run Flyway migrations
*before* the Guice injector (and thus `DataSource`, see below) exists. It duplicates the same
classpath+override resolution rule above by hand — if you change the override file's resolution
path in one place, change it in both.

## Layer 2 — how properties become `@Named` injectables

```java
// Main.java registry()
.module(new RatpackGuiceConfigModule(bindings.getServerConfig()))
```

`RatpackGuiceConfigModule` walks `ServerConfig.getRootNode()` (the merged config as a Jackson
JSON tree — flat `postgres.port=5432`-style keys get folded into nested objects, then flattened
back out to dotted paths as it recurses) and for every scalar leaf, binds it under
`@Named("<dotted.path>")` to **every type that will parse**, simultaneously:

- always `String` (the raw text)
- `long` and `int`, if the text parses as a number (both get bound only if both parses succeed;
  a value that parses as `long` but overflows `int` binds `long` only)
- always `boolean`, via `Boolean.valueOf(text)` — note this means *every* string-valued property
  also gets a `@Named(...) boolean` binding that is simply `false` unless the text is literally
  `"true"` (case-insensitive); don't be surprised to see a boolean binding exist for something
  that was never meant to be a flag.

This is why the same key shows up typed differently in different constructors with no extra
ceremony — both exist because the module bound both:

```java
// PostgresModule.java
DataSource dataSource(@Named("postgres.server") String serverName,
                       @Named("postgres.port") int portNumber,          // bound as int
                       ...)
// MailModule.java
MailClient mailClient(..., @Named("smtp.port") String smtpPort, ...)    // same shape of key, bound as String
```

Nested keys flatten the same way a flat properties file already is one: `healthcheck.customer.id`
in `crmservice.properties` injects straight into
`CustomerHealthCheck(@Named("healthcheck.customer.id") String nameOfThisHealthcheck)`
(`src/main/java/net/whydah/crmservice/customer/CustomerHealthCheck.java`) with no module code at
all — `@Inject`-annotated constructors get these bindings for free from the module above; you
only write a `@Provides` method (like `PostgresModule`/`SmsModule`/`MailModule`/
`SecurityTokenServiceModule`/`ReporterModule`, all in `src/main/java/net/whydah/crmservice/util/`
or `postgresql/`) when you need to *build something* out of the raw values, not just forward them.

## Two footguns specific to this mechanism

**1. `@Named` keys must match the config tree exactly — nothing validates this at compile time,
and a missing key only fails when Guice actually needs the binding (JIT, on first injection),
not at injector-creation time for most paths.**
`PhoneVerificationHandler`'s constructor
(`src/main/java/net/whydah/crmservice/verification/PhoneVerificationHandler.java`) declares
`@Named("hazelcast.config") String hazelcastConfig` and `@Named("gridprefix") String gridPrefix`
— but `crmservice.properties` only has `hazelcast.filename` and `hazelcast.gridprefix`. Neither
`hazelcast.config` nor a *top-level* `gridprefix` exists anywhere in the merged config, so these
two parameters have no binding. (The real Hazelcast values are threaded through a completely
different path — a hand-deserialized `HazelcastConfig` POJO, see
`whydah-crmservice-verification-cache-hazelcast`/`-phone-verification` skills — not `@Named`
strings at all.) Don't copy this constructor's parameter list as an example of working `@Named`
usage; copy `PostgresModule`/`CustomerHealthCheck` instead.

**2. `@Named` (Guice) and `@Configuration` (Constretto) are not interchangeable, and only one of
them is actually wired up by anything in this repo.**
`GetHealthHandler` (`src/main/java/net/whydah/crmservice/health/GetHealthHandler.java`) declares:
```java
@Inject
@Configure
public GetHealthHandler(SecurityTokenServiceClient tokenServiceClient,
                         @Configuration("applicationname") String applicationname) {
```
`@Configuration`/`@Configure` are `org.constretto.annotation.*` — Constretto's own
field/parameter-injection annotations, meant to be processed by Constretto's own
`@Configure`-aware injector. `org.constretto.annotation.Configuration` is not itself a Guice
`@BindingAnnotation`/`javax.inject.Qualifier`, and this repo's only Constretto dependency is
`constretto-spring` (used for nothing but the one-off `ConstrettoBuilder` call in `migrateDb()`
above) — there's no `constretto-guice` module and nothing in `Main.registry()` binds anything for
`@Configuration("applicationname")`. Everywhere else in the codebase that wants
`applicationname` from config uses plain Guice `@Named("applicationname")`
(e.g. `SecurityTokenServiceModule`, `ReporterModule`). Treat `GetHealthHandler`'s
`@Configuration` parameter as a mechanism that never got hooked up, not as a second supported
pattern — if you need a config value in a new constructor, use `@com.google.inject.name.Named`,
not `org.constretto.annotation.Configuration`.

## Adding a new config key — the checklist

1. Add `your.key=value` to `src/main/resources/appconfig/crmservice.properties` (the shipped
   default).
2. Inject it with `@Named("your.key")` (`com.google.inject.name.Named`) typed as `String`, `int`,
   `long`, or `boolean` per the parsing rules above — in a `@Provides` method on a `Module` if you
   need to build something from it, or directly on an `@Inject` constructor if you just need the
   raw value (see `CustomerHealthCheck` for the minimal shape).
3. If it's meant to be overridable per-deployment, document it as such — any key in the default
   file is already overridable for free via a sibling `crmservice.properties` placed in the
   process's CWD, or via env var / `-D` system property with the same name.
4. Don't reach for `org.constretto.annotation.Configuration` — it isn't connected to anything.
