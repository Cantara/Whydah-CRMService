---
name: whydah-crmservice-customer-data-storage
description: Explains how the `customers` table in Whydah-CRMService stores the whole Customer record as one Jackson-serialized JSON string in a VARCHAR column, written as a plain String (never a PGobject) and read back via org.postgresql.util.PGobject, with a V1_1 CHAR(25000) legacy behind it. Use this when touching CustomerRepository.java, adding a field to the Customer model, debugging truncation/encoding issues on customer data, or writing a query/report directly against the customers table.
---

# Whydah-CRMService customer data storage

`customers` (defined in `src/main/resources/db/migration/postgresql/V1_1__data_tables.sql`,
altered in `V1_2__data_tables.sql`) has exactly two columns:

```sql
customer_id  VARCHAR(256) PRIMARY KEY NOT NULL   -- was CHAR(256) in V1_1
data         VARCHAR NOT NULL                     -- was CHAR(25000) in V1_1
```

There is no `json`/`jsonb` column type anywhere in this schema — `data` is plain text that
happens to hold a JSON document. Nothing in Postgres validates or indexes into it; the whole
`net.whydah.sso.extensions.crmcustomer.types.Customer` object (firstname/lastname, delivery
addresses, email/phone maps, etc. — defined in the whydah-sdk dependency, not this repo) is
opaque to the database. A malformed or partial write is only caught by Jackson on the next read,
not by Postgres.

## The actual read/write code (`CustomerRepository.java`)

Write path — `createCustomer` / `updateCustomer` — serializes with Jackson and binds the
**String**, not a `PGobject`:

```java
statement.setObject(2, jsonMapper.writeValueAsString(customer));
```

Read path — `getCustomer` — pulls the column back out as a **`PGobject`**, then unwraps it:

```java
PGobject object = resultSet.getObject(1, PGobject.class);
return jsonMapper.readValue(object.getValue(), Customer.class);
```

This asymmetry (write as `String`, read as `PGobject`) works today because the column is text
and the JDBC driver round-trips a `String` into a `varchar` fine via `setObject`. But it means:

- There is no explicit `PGobject` with `setType("json")`/`"jsonb"` anywhere in this file — if
  someone "fixes" this by migrating the column to a real `json`/`jsonb` type without also
  changing the insert code to build a `PGobject` and call `.setType(...)`, the write path should
  be re-verified: it currently relies on `data` being plain `varchar`, where binding a bare
  `String` via `setObject` just works.
- `getCustomer`'s cast `resultSet.getObject(1, PGobject.class)` currently succeeds against the
  `varchar` column as defined in `V1_2`. If the column type is ever changed, re-check this cast
  rather than assuming it still holds — don't infer pgjdbc's type-mapping behavior for a
  different column type without testing it against this driver version.
- `jsonMapper` is a plain `new ObjectMapper()` per-repository-instance (not shared/configured),
  so there's no custom serialization config (no date format, no `@JsonIgnoreProperties`) backing
  this — whatever Jackson's defaults do to `Customer` is exactly what's persisted.

## Why `data` is unbounded `VARCHAR`, not a fixed size

V1_1 originally capped it at `CHAR(25000)` — a fixed-size, space-padded column. `V1_2` widened
it to bare `VARCHAR` (no length limit) in the same migration that also widened `customer_id`
from `CHAR(256)` to `VARCHAR(256)`. The old `CHAR` padding is why `FlywayTest` (now `@Ignore`d)
still calls `.trim()` on the fetched value before comparing — that `.trim()` is a leftover from
the CHAR-padding era and is unnecessary once `V1_2` has run, but it's harmless since `VARCHAR`
never pads. If you're ever debugging "my JSON has trailing spaces," check whether `V1_2` has
actually been applied to that environment — a database still on `V1_1` alone would still exhibit
space-padding on every row.

## Practical implications

- **No schema enforcement on customer fields.** Renaming/removing a field on the `Customer`
  SDK type changes what round-trips through this column with zero Postgres-side migration of
  existing rows — old rows keep the old JSON shape until they're next updated via
  `updateCustomer`. There's no backfill mechanism in this repo.
- **No size limit to defend against today**, but `data` was deliberately uncapped in `V1_2`
  precisely because `CHAR(25000)` had become a real ceiling — don't reintroduce a hard cap
  without checking real customer payload sizes first (delivery-address/email/phone maps are all
  open-ended `Map<String, X>`s on the SDK type).
- **Querying by a field inside `data` from SQL isn't possible** without casting the text to
  `jsonb` ad hoc (e.g. `data::jsonb -> 'firstname'`) — there's no generated column or index for
  it, so any such query will be a full table scan.
- This is distinct from `profileimages` (`ProfileImageRepository.java`), which stores the actual
  binary photo in a `BYTEA image` column plus a separate `contenttype CHAR(256)` — a completely
  different storage shape (binary blob + metadata column) from customers' single JSON-in-text
  blob, and not affected by anything above.
