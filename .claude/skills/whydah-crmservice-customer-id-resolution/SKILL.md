---
name: whydah-crmservice-customer-id-resolution
description: Explains the exact precedence CreateCustomerHandler.getCorrectID() uses to pick a customer's stored id — a caller-supplied id under 5 raw characters wins outright, otherwise the route's customerRef is used and a fresh UUID is the last resort — plus the raw-vs-trimmed length edge case, the mutate-in-place memoization across the method's three per-request calls, and the missing `return` after the 401 check that lets an unauthorized POST still delete-and-recreate the customer. Use when a stored customer_id doesn't match what the caller sent or expected, when changing CreateCustomerHandler or getCorrectID, or when investigating why a 401 response from customer creation still seems to have mutated data.
---

# CreateCustomerHandler customer-id resolution

All of this is `getCorrectID(Context ctx, String customerRef, Customer customer)`, a private
method in `src/main/java/net/whydah/crmservice/customer/CreateCustomerHandler.java` (lines 94-108).
It decides the one string that ends up as `customer_id` in Postgres (via
`CustomerRepository.deleteCustomer`/`createCustomer`), and it's called **three times per
successful request** — don't change it assuming it runs once.

```java
private String getCorrectID(Context ctx, String customerRef, Customer customer) {
    if (customer.getId() != null && !customer.getId().trim().equals("") && customer.getId().length() < 5) {
        return customer.getId();
    } else {
        if (customer.getId() == null || customer.getId().length() < 5) {
            customer.setId(customerRef);
        }
        if (customer.getId() == null || customer.getId().length() < 5) {
            customer.setId(UuidBasedRequestIdGenerator.INSTANCE.generate(ctx.getRequest()).toString());
        }
        return customer.getId();
    }
}
```

## The precedence, in practice

1. **Caller-supplied `id` under 5 raw characters wins outright.** `customer.getId()` (the body's
   `"id"` field) short-circuits in the first branch and is returned completely unchanged — this is
   a deliberate "short vanity id" escape hatch, e.g. a body of `{"id": "42"}` is stored as `"42"`.
2. **A caller-supplied `id` of 5+ characters also survives unchanged** — but it takes the `else`
   branch to get there. Both of the branch's inner `if`s re-check `== null || length() < 5`, which
   is false for it, so it falls through both and the final `return customer.getId()` hands back
   the original value. Net effect: ids ≥5 chars (including normal UUIDs sent by a client) pass
   through this method as a no-op, just via a slower path.
3. **`null`/short `id` falls back to `customerRef`** — the path's `:customerRef` token when the
   caller POSTed to `.../customer/:customerRef`, or the UUID `CreateCustomerHandler.handle()`
   already generated at the top of the method when they POSTed to the bare `.../customer` (see
   `customerRefIsGenerated` in `handle()`, lines 38-47).
4. **If *that* substitute is also null or <5 chars, a brand-new UUID is generated and wins.**

### Gotcha: a short path `customerRef` gets silently discarded, not honored

If a caller POSTs to the path-based route (`.../customer/:customerRef`) with a *short*
`customerRef` (e.g. `"42"`) and the body has no `id`, you might expect `"42"` to become the
stored id (it came from the URL, after all). It doesn't: step 3 sets `customer.setId("42")`, then
step 4's check (`length() < 5`) is still true, so it's immediately overwritten again with a fresh
random UUID. The path's `customerRef` is only kept when it's ≥5 characters — same <5 rule applies
to it as to the body id, just one step later.

### Gotcha: the length check is on raw length, never on `.trim()`ed length

Only the *first* branch's blank-check trims (`!customer.getId().trim().equals("")`); the two
`length() < 5` checks inside `else` do not. A whitespace-only id of 5+ raw characters
(`"     "`) is neither non-blank (fails branch 1's trim check) nor short (fails both `length() < 5`
checks in branch 2) — it falls through untouched and gets stored verbatim as the customer's id.
A whitespace-only id of fewer than 5 characters, by contrast, does get replaced by `customerRef`/a
UUID as usual. The boundary is exactly 5 raw characters, trim or no trim.

### Edge case: the literal string `"null"`

`Customer.setId`/`getId` wrap the value in `CustomerId` (`net.whydah.sso.ddd.model.customer.CustomerId`
in Whydah-TypeLib), whose `AbstractName` base whitelists the literal input `"null"` and skips
validation for it. That whitelisting is irrelevant to `getCorrectID` itself, but note the
interaction: a body of `{"id": "null"}` is 4 characters, so branch 1 of `getCorrectID` returns it
unchanged like any other short id — the customer is stored under the literal id `"null"`, not
treated as an absent id.

## Mutation side effects: the method is called 3x per request, not independently

`handle()` calls `getCorrectID(ctx, customerRef, customer)` up to three times against the *same*
`customer` object:
- once for `customerRepository.deleteCustomer(...)`
- once for `customerRepository.createCustomer(..., customer)`
- once more in the final `.then()` for `ctx.redirect(201, getCorrectID(ctx, customerRef, customer))`
  (the `Location` of the created resource)

Because `getCorrectID` mutates `customer` via `customer.setId(...)` whenever it resolves a
replacement, only the *first* call actually does the null/short-id resolution. By the second and
third calls, `customer.getId()` is already the resolved customerRef/UUID (≥5 chars, non-blank), so
they just fall through to the unchanged-return path. This works today only because it's always the
same `Customer` instance across all three calls in one request — if a future change passes a copy
of `customer` to any one of these three call sites (defensive copying, a parallel branch, a retry),
that call would re-run the resolution from scratch and could generate a *different* UUID than the
other two, so delete/create/redirect would disagree on which id they mean.

## Gotcha: a failed authorization check does not stop the delete+create

In the non-admin branch of `handle()` (lines 59-76), both the `customerRefIsGenerated` check
(against `getUid()`) and the `else` check (against `getPersonRef()`) only call
`ctx.clientError(401)` on failure — there is no `return`, and no `else` around what follows. Both
`customerRepository.deleteCustomer(getCorrectID(...))` and
`customerRepository.createCustomer(getCorrectID(...), customer)` run unconditionally afterward,
using whatever id `getCorrectID` resolved. In other words: as written, an unauthorized create
request still gets a 401 response *and* still deletes-then-recreates the row at the resolved id.
This is a real bug in the current code (verified by reading `handle()` directly, not inferred),
and it's easy to re-introduce if this method is ever refactored — the fix is adding `return;`
after each `ctx.clientError(401);`.

## Why delete-then-create at all (for both admin and non-admin)

Both branches of `handle()` unconditionally call `deleteCustomer(id)` immediately before
`createCustomer(id, customer)` — there is no existence check first. `CustomerRepository.deleteCustomer`
is a plain `DELETE FROM customers WHERE customer_id = ?` that no-ops if nothing matches
(`CustomerRepository.java` lines 95-106), so this pair is how "create" doubles as "overwrite" for
every caller, not just admins: POSTing twice to the same resolved id just replaces the row, it
never 404s or no-ops on "already exists". The `SQLIntegrityConstraintViolationException` → 400
handling in `handle()`'s `.onError(...)` can therefore only realistically fire from a race between
two concurrent creates at the identical id (the delete already ran by the time any single request's
insert happens), not from a normal "customer already exists" case.
