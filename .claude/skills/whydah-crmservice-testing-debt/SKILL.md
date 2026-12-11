---
name: whydah-crmservice-testing-debt
description: Explains that `mvn test` in Whydah-CRMService currently exercises almost nothing — `IntegrationTest` and `FlywayTest` are both `@Ignore`d, leaving only `ActiveVerificationCacheTest` and `JsonSerializationTest` actually running — and that `FlywayTest` additionally depends on the unmaintained `ru.yandex.qatools.embed:postgresql-embedded` library pinned to Postgres 11.1 on a fixed port. Use this before trusting a green `mvn test`/CI run as proof that HTTP routes, request/response wiring, or Flyway migrations still work, and before touching or re-enabling either ignored test class.
---

# Whydah-CRMService testing debt

## What `mvn test` actually covers today

There is no custom Surefire include/exclude configuration in `pom.xml` — the default
`*Test.java` naming convention picks up all four classes under
`src/test/java/net/whydah/crmservice/`:

| Test class | Status | What it exercises |
|---|---|---|
| `ActiveVerificationCacheTest` | runs | `ActiveVerificationCache` (email token / phone PIN) directly, against a real `Hazelcast.newHazelcastInstance` |
| `JsonSerializationTest` | runs | `Customer`/`DeliveryAddress`/`EmailAddress`/`PhoneNumber` Jackson (de)serialization |
| `IntegrationTest` | **`@Ignore`d** | the only `@Test` method, `testCRUDCustomer`, drives the full HTTP CRUD cycle (`POST`/`PUT`/`GET`/`DELETE` on `Main.CONTEXT_ROOT + "/customer/" + id`) via `ratpack.test.MainClassApplicationUnderTest` |
| `FlywayTest` | **`@Ignore`d** | both `@Test` methods (`testFlyway`, `testFlywayWithoutDefaultUsername`) run `Main.migrateDb(...)` against a real Postgres and verify a row round-trips |

So **the entire HTTP-API surface (routing, request parsing, status codes, the create/update/
delete lifecycle) and the entire Flyway migration path run zero times in `mvn test`.** A green
build only proves the Hazelcast verification cache and Jackson POJO mapping still work. Don't
infer from CI green that a routing change, a new migration, or a change to `Main.migrateDb`'s
signature actually works end to end — nothing re-runs that path automatically.

This is a distinct, repo-wide fact from the per-feature notes in
`whydah-crmservice-db-migrations` (which covers Flyway *mechanics*) — this skill is the
"is the suite even trustworthy" check before you rely on `mvn test` for anything.

## Why `IntegrationTest` is ignored

`IntegrationTest` (`src/test/java/net/whydah/crmservice/IntegrationTest.java`) boots the real
app with `new MainClassApplicationUnderTest(Main.class)` in `@BeforeClass` and talks to it over
HTTP with Ratpack's `TestHttpClient`. The single test method carries `@Ignore` directly on the
method:

```java
@Ignore
@Test
public void testCRUDCustomer() throws Exception {
```

There's no comment explaining why, and no separate "integration" Maven profile/phase gating
it — it's just switched off at the method level. If you re-enable it, expect it to need
whatever `Main` needs at startup (DB connectivity, config files) since it boots the real
`Main` class, not a mock.

## Why `FlywayTest` is ignored — and the embedded-Postgres dependency

Both methods in `FlywayTest` carry `@Ignore` the same way. The class depends on:

```xml
<dependency>
    <groupId>ru.yandex.qatools.embed</groupId>
    <artifactId>postgresql-embedded</artifactId>
    <version>2.10</version>
    <scope>test</scope>
</dependency>
```

Gotchas if you try to revive this:

- **Version is hardcoded to `Version.V11_1`** in `@Before`/`setup()`:
  `postgres = new EmbeddedPostgres(Version.V11_1);` — it will download/run Postgres 11.1
  specifically, not whatever Postgres version production actually runs.
- **Fixed port 5433**, hardcoded in both test methods (`postgres.start("localhost", 5433, ...)`)
  — two JVMs running this test concurrently (e.g. parallel CI, or a dev running it twice) will
  collide on the port.
- `ru.yandex.qatools.embed:postgresql-embedded` is an unmaintained library (last meaningful
  releases years back); it downloads a real Postgres binary distribution over the network at
  test time, which is also a source of CI flakiness/offline failures distinct from the port
  collision.
- One method (`testFlywayWithoutDefaultUsername`) exists specifically to prove the Flyway
  `${username}` placeholder isn't hardcoded to one role (it uses `crmadmin2` instead of
  `crmadmin`) — see `whydah-crmservice-db-migrations` for that mechanism. Un-ignoring just one
  of the two methods without the other still leaves that non-default-user path covered, but the
  "happy path" one does double duty as the baseline, so treat them as a pair.

## If you need real coverage before shipping

Given both ignored classes need real infrastructure (a live-ish Postgres, the booted app over
HTTP), the pragmatic options are:

1. Un-ignore `IntegrationTest`/`FlywayTest` locally, run them against a real/disposable Postgres
   you control, and revert the un-ignore before committing — don't let a permanently-enabled
   version land if it's flaky in CI without that infra available.
2. Treat a `mvn test` pass as covering only Hazelcast verification-cache logic and JSON mapping;
   for anything touching routing in `Main`/`rootChain`, request/response handling, or
   `DatabaseMigrationHelper`/`Main.migrateDb`, verify manually (e.g. run the app and curl the
   endpoint, or run the migration against a scratch Postgres) rather than relying on CI.
3. If you do get these running reliably (e.g. replacing `postgresql-embedded` with a
   Testcontainers-based Postgres), remove the fixed-port assumption too — it's the kind of thing
   that passes solo and fails the moment it's not the only thing on the box.
