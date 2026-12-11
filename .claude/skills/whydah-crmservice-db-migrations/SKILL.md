---
name: whydah-crmservice-db-migrations
description: Explains Flyway migration mechanics in Whydah-CRMService — the fixed `db/migration/postgresql` location, the `${username}` placeholder resolved from the configured `postgres.user`, baseline-on-migrate wiring in `DatabaseMigrationHelper`, and that `migrateDb()` swallows `FlywayException` and logs rather than failing startup. Use this when adding a new `V{n}__*.sql` migration, debugging why a migration silently didn't apply, touching `DatabaseMigrationHelper` or `Main.migrateDb`, or changing `flyway.baseline-on-migrate`/`flyway.baseline-version` in `crmservice.properties`.
---

# Whydah-CRMService DB migrations

## Where migrations live and how they're run

Migration files are at `src/main/resources/db/migration/postgresql/`:

- `V1_1__data_tables.sql` — creates `customers` and `profileimages`
- `V1_2__data_tables.sql` — widens `customer_id`/`data`/`contenttype` from `CHAR` to `VARCHAR`

The location string is hardcoded in `Main.migrateDb(...)`
(`src/main/java/net/whydah/crmservice/Main.java`, line ~111):

```java
DatabaseMigrationHelper migrationHelper = new DatabaseMigrationHelper(
        dataSource, "db/migration/postgresql", placeholders, baselineOnMigrate, baselineVersion);
```

Note the path is `postgresql`, not `postgres` — a new engine/dialect would need its own
sibling directory and its own `location` argument; there's no dialect-detection here, it's a
plain Flyway classpath location string.

## The `${username}` placeholder

`Main.migrateDb(String server, int port, String db, String user, String pwd, ...)` builds the
placeholder map itself, from the same `user` used for the JDBC connection — there's a separate
`flyway.*` config key for it:

```java
Map<String, String> placeholders = new HashMap<>();
placeholders.put("username", user);
```

`V1_1__data_tables.sql` consumes it for grants:

```sql
GRANT ALL ON customers TO ${username};
GRANT ALL ON profileimages TO ${username};
```

So whatever Postgres role `postgres.user` resolves to (from `crmservice.properties`, e.g.
`postgres.user=crmadmin`) is the role that gets `GRANT ALL`. If you add a migration that grants
to a *different* role than the app's own connection user, you cannot reuse `${username}` as-is —
you'd need a new placeholder entry, since only `username` is ever populated.

`FlywayTest.testFlywayWithoutDefaultUsername` (in
`src/test/java/net/whydah/crmservice/FlywayTest.java`) exists specifically to exercise this with
a non-default user (`crmadmin2`), confirming the grant isn't hardcoded — but **both Flyway tests
in that class are `@Ignore`d**, so this path isn't covered by CI; a change to the placeholder
wiring won't be caught by `mvn test` without first un-ignoring them (they need an embedded
Postgres via `ru.yandex.qatools.embed.postgresql.EmbeddedPostgres`).

## Baseline-on-migrate config

`DatabaseMigrationHelper` (`src/main/java/net/whydah/crmservice/util/DatabaseMigrationHelper.java`)
only sets `baselineVersion` on the Flyway config when `baselineOnMigrate` is true:

```java
FluentConfiguration fluentConfiguration = Flyway.configure()
        .baselineOnMigrate(baselineOnMigrate);
if (baselineOnMigrate) {
    fluentConfiguration.baselineVersion(baselineVersion);
}
```

Both values come from `crmservice.properties`
(`src/main/resources/appconfig/crmservice.properties`):

```properties
flyway.baseline-on-migrate=false
flyway.baseline-version=
```

Default is `false` with an empty baseline version. If you flip `baseline-on-migrate` to `true`
without also setting `flyway.baseline-version`, Flyway gets an empty-string baseline version —
set both together, never one alone.

## `migrateDb()` does not fail startup on migration failure

This is the sharpest gotcha in the repo. `DatabaseMigrationHelper.upgradeDatabase()`:

```java
public void upgradeDatabase() {
    log.info("Upgrading database using migration files from {}", flyway.getConfiguration().getLocations());
    try {
        flyway.migrate();
    } catch (FlywayException e) {
        log.error("Database migration failed", e);
        // throw new RuntimeException("Database upgrade failed using " + dbUrl, e);
    }
}
```

The `RuntimeException` rethrow is commented out. `Main.start()` calls `migrateDb()` before
starting the Ratpack server, with no retry and no check of the outcome — a failed migration
(bad SQL, schema drift, a locked migration table, wrong credentials for DDL) logs an ERROR and
then the server **starts anyway**, serving traffic against a database that may be missing the
table/column the new code expects. There's no separate migration-failure alert — the only
signal is the `"Database migration failed"` log line from `DatabaseMigrationHelper`. If you're
debugging a production issue that looks like a missing-column SQL error at runtime, check the
startup logs for this line before assuming the migration never ran — it may have run and failed
silently.

If you want migrations to actually block startup, you have to re-enable the throw in
`upgradeDatabase()` yourself; that's not how it ships today.

## Adding a new migration

- Drop `V{n}__description.sql` into `src/main/resources/db/migration/postgresql/` — next after
  `V1_2` is `V1_3` (or move to Flyway's `V1.3` dotted form if you want in-between versions; check
  existing numbering stays consistent before mixing styles).
- Use `${username}` if the migration needs to grant to the app's own DB role; don't invent other
  placeholder names — `Main.migrateDb` only populates `username`.
- There's no test that actually runs new migrations against a real Postgres by default
  (`FlywayTest` is `@Ignore`d) — manually un-ignore and run it, or exercise migration locally
  against a real Postgres, before trusting `mvn test` green as proof the migration is valid.
