---
name: whydah-crmservice-profile-image-storage
description: Explains how Whydah-CRMService stores profile photos in the separate `profileimages` table (BYTEA image + contenttype, keyed 1:1 by customer_id with no FK to `customers`) and its own CRUD stack (ProfileImageRepository + Get/Create/Update/DeleteProfileImageHandler), independent of the customer JSON blob — including the PK-enforced single-image-per-customer insert semantics, the silent error-swallowing in CreateProfileImageHandler's onError, the orphaned-row risk on customer delete, and the raw-binary (non-JSON) response shape. Use this when touching any class under `net.whydah.crmservice.profilepicture`, the `profileimages` table/migrations, or debugging a profile-image create/fetch/delete bug.
---

# Whydah-CRMService profile image storage

Profile photos live in their own table and their own handler package
(`src/main/java/net/whydah/crmservice/profilepicture/`), completely separate from the
`customers` table's JSON blob (`CustomerRepository` / `customers.data`). The two share nothing
but the `customer_id` value — there's no join, no shared model, no shared repository.

```sql
-- src/main/resources/db/migration/postgresql/V1_1__data_tables.sql
CREATE TABLE IF NOT EXISTS profileimages (
   customer_id    CHAR(256) PRIMARY KEY      NOT NULL,
   image BYTEA,
   contenttype    CHAR(256)
);
-- V1_2 only widens customer_id -> VARCHAR(256) and contenttype -> VARCHAR(256);
-- `image` (BYTEA) is untouched by any migration, it was already unbounded.
```

`ProfileImage` (`profilepicture/model/ProfileImage.java`) is just `byte[] data` +
`String contentType` — it carries no `customerRef` field. Every repository method takes the
ref as a separate parameter instead; the ref never travels inside the model the way it does
inside the customer JSON blob.

## Create is a strict INSERT, not an upsert — unlike customer create

`customer_id` is the **primary key** on `profileimages`, so there can be at most one image row
per customer. `CreateProfileImageHandler.handle()` always calls a plain
`repository.createProfileImage(...)`:

```java
// CreateProfileImageHandler.java
Blocking.op(() -> {
    repository.createProfileImage(customerRef, new ProfileImage(data.getBytes(), contentType.getType()));
})
```

There is **no delete-then-insert for admins** here. Compare
`CreateCustomerHandler`, which does `customerRepository.deleteCustomer(...)` immediately before
`createCustomer(...)` so a second POST (even by a non-admin owner, since both calls run
unconditionally) silently replaces the row. `CreateProfileImageHandler` has nothing like that:
a second POST for a customer that already has an image — admin or not — hits the PK and
`ProfileImageRepository.createProfileImage` throws `SQLIntegrityConstraintViolationException`
(mapped from SQL state `23505`). To replace an existing photo you must `PUT .../image`
(`UpdateProfileImageHandler` → `SQL_UPDATE_PROFILEIMAGE`), not re-POST; re-POST is for the
first upload only.

## `CreateProfileImageHandler`'s `onError` silently swallows non-PK errors

```java
// CreateProfileImageHandler.java
}).onError(throwable -> {
    if (throwable instanceof SQLIntegrityConstraintViolationException) {
        ctx.clientError(400); //Bad request
    }
}).then(() -> {
    ctx.redirect(201,  "image"); //Created
});
```

There is no `else` branch. Contrast with the structurally identical block in
`customer/CreateCustomerHandler.java`:

```java
}).onError(throwable -> {
    if (throwable instanceof SQLIntegrityConstraintViolationException) {
        ctx.clientError(400); //Bad request
    } else {
        throw new RuntimeException(throwable);
    }
}).then(...)
```

`ProfileImageRepository.createProfileImage` wraps every other `SQLException` (connection
failure, etc.) in a plain `RuntimeException`. In `CreateProfileImageHandler` that `RuntimeException`
hits the `if` with no matching branch and nothing happens — no `ctx.clientError(...)`, no
rethrow, no log line in this class. If you're chasing a profile-image upload that just hangs or
times out client-side with no error logged from this handler, this is the first place to look;
the customer-create path would have rethrown and surfaced the error instead.

## Deleting a customer does not delete their image row

There's no `FOREIGN KEY`/`ON DELETE CASCADE` from `profileimages.customer_id` to
`customers.customer_id` in either migration, and `CustomerRepository.deleteCustomer` only runs
`DELETE FROM customers WHERE customer_id = ?` — it never touches `profileimages`. Nothing else
in this repo does either (no cleanup job, no cascading call from `DeleteCustomerHandler`). So
after a customer is deleted, a `profileimages` row keyed to that now-nonexistent `customer_id`
can be left behind indefinitely, and `GET .../image` for that ref will keep returning the old
photo (subject to the normal `customerRef`-ownership check) even though the customer itself is
gone. If a caller needs the photo gone too, they must explicitly `DELETE .../image` before or
after deleting the customer — there's no server-side guarantee of it.

## The response body is raw bytes, not JSON

`GetProfileImageHandler` is the one place in this codebase that writes a non-JSON response body:

```java
ctx.getResponse().getHeaders().add("Content-Disposition", "inline");
ctx.getResponse().getHeaders().add("Content-Type", profilePicture.getContentType());
ctx.getResponse().send(profilePicture.getData());
```

`Content-Type` is whatever string was stored at upload time (from the request's
`Content-Type` header via `request.getContentType().getType()` in
`Create`/`UpdateProfileImageHandler`) — it is never validated against an image-type allowlist
anywhere in this package, so the repository will happily persist and later echo back any
content type the uploader sent.

## No test coverage

`src/test/java/net/whydah/crmservice/` has `JsonSerializationTest`, `IntegrationTest`,
`FlywayTest`, and `ActiveVerificationCacheTest` — none reference `ProfileImage`, `profilepicture`,
or `profileimages`. There is currently no automated test (unit or integration) for any of the
four handlers or `ProfileImageRepository`. Changes here are only verified by manual testing or
by whatever the change author adds.
