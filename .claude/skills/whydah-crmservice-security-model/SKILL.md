---
name: whydah-crmservice-security-model
description: Explains CRMService's per-request auth model (SecurityHandler's apptokenId/userTokenId validation via STS, the hardcoded admin-role check, the systest/useradmin backdoor usernames, the globally-disabled SSL validation) and the recurring footgun where several Create/Update/Delete/Get handlers call ctx.clientError(401) without returning, letting the request fall through to execute anyway. Use this when adding or reviewing a CRMService HTTP handler, investigating an authorization bug in this repo, or deciding whether a 401 check actually blocks a request.
---

# Whydah-CRMService Security Model

CRMService has no servlet filter or Spring Security config. Every request's authorization
is enforced by one Ratpack `Handler` plus copy-pasted-per-handler ownership checks — and the
copy-paste didn't always include a `return`.

## 1. Request shape and where the gate sits

Routes are wired in `src/main/java/net/whydah/crmservice/Main.java` under:

```java
.prefix(":apptokenId/:userTokenId", chain -> {
    chain.all(appChain.getRegistry().get(SecurityHandler.class))
         .path("customer/:customerRef", ...)
         .path("customer/:customerRef/image", ...)
         ...
})
```

So every URL is `/crmservice/{apptokenId}/{userTokenId}/customer/...`, and `SecurityHandler`
(`src/main/java/net/whydah/crmservice/security/SecurityHandler.java`) runs as a `chain.all(...)`
handler in front of **all** of them — it's the only global gate. If you add a new path under
this prefix, it gets this check for free; add one *outside* the prefix and it gets nothing.

## 2. What SecurityHandler actually checks

`SecurityHandler.handle()` does, in order:

1. `tokenServiceClient.isApplicationTokenIdValid(applicationTokenId)` — 401 if invalid.
2. `SSLTool.disableCertificateValidation()` — called unconditionally, every request, with
   `log.warn("SSL disabled for development - should be removed.")` right next to it. This is
   **global JVM state**, not scoped to this one STS call — any other HTTPS client code running
   in the same process inherits "accept any cert" for as long as the process lives. It isn't
   dev-profile-gated; it runs in whatever environment this JAR runs in.
3. `tokenServiceClient.getUserTokenXml(userTokenId)` — 401 if null/empty.
4. Admin check:
   ```java
   boolean adminUser = UserXpathHelper.hasRoleFromUserToken(userTokenXml, "2219", "WhydahUserAdmin");
   if (!adminUser) {
       adminUser = "systest".equalsIgnoreCase(UserXpathHelper.getUserIdFromUserTokenXml(userTokenXml)) ||
               "useradmin".equalsIgnoreCase(UserXpathHelper.getUserIdFromUserTokenXml(userTokenXml));
   }
   Authentication.setAuthenticatedUser(userToken, adminUser);
   ```
   Role id `"2219"` / role name `"WhydahUserAdmin"` is hardcoded here, not read from config.
   **Independently of that role**, any user token whose `uid` is literally `systest` or
   `useradmin` (case-insensitive) is granted `isAdminUser() == true` — a username-based backdoor
   baked into the service itself, not just test fixtures. If an STS environment ever issues a
   real account with one of those two usernames, it is an admin in CRMService by construction.

`Authentication` (`src/main/java/net/whydah/crmservice/security/Authentication.java`) stores the
`UserToken` and the `isAdminUser` boolean in Ratpack's per-request `Execution` registry (a
threadlocal-equivalent), read back later via `Authentication.isAdminUser()` /
`Authentication.getAuthenticatedUser()`. There's no `removeIfPresent` — `clearAuthentication()`
exists but nothing in this repo calls it; it relies entirely on Ratpack creating a fresh
`Execution` per request.

## 3. The ownership-check pattern — and where it breaks

Every handler below `SecurityHandler` re-derives authorization itself: admins pass, everyone
else must own the `customerRef` (or `customer.id`, for create). The idiom is:

```java
if (Authentication.isAdminUser()) {
} else if (customerRef == null || !customerRef.equals(Authentication.getAuthenticatedUser().getPersonRef())) {
    ctx.clientError(401);
    return;        // <-- present in some handlers, missing in others
}
```

`ctx.clientError(401)` **writes a response but does not throw or stop the handler** — Ratpack
keeps executing the rest of the method unless you explicitly `return`. Whether that `return` is
there is inconsistent across this repo's handlers:

| Handler | File | `return` after `clientError(401)`? |
|---|---|---|
| `GetCustomerHandler` | `customer/GetCustomerHandler.java` | yes |
| `UpdateCustomerHandler` | `customer/UpdateCustomerHandler.java` | yes |
| `DeleteCustomerHandler` | `customer/DeleteCustomerHandler.java` | yes |
| **`CreateCustomerHandler`** | `customer/CreateCustomerHandler.java` | **no** |
| **`GetProfileImageHandler`** | `profilepicture/GetProfileImageHandler.java` | **no** |
| **`CreateProfileImageHandler`** | `profilepicture/CreateProfileImageHandler.java` | **no** |
| **`UpdateProfileImageHandler`** | `profilepicture/UpdateProfileImageHandler.java` | **no** |
| **`DeleteProfileImageHandler`** | `profilepicture/DeleteProfileImageHandler.java` | **no** |

So: for `customer/:customerRef` (GET/PUT/DELETE) the check works. For `customer/:customerRef`
(POST, i.e. create) and for **all four** methods on `customer/:customerRef/image`, a
non-admin, non-owner caller still gets the full operation executed — `ctx.clientError(401)` sends
a 401 status, and then the code falls straight into
`customerRepository.deleteCustomer(...)/createCustomer(...)` (or the image repository
create/update/delete/fetch), and the *second* response write (`ctx.redirect(...)` /
`ctx.render(...)` on success, or a later `ctx.clientError(404)`) wins or throws depending on
Ratpack's response-already-sent handling. Concretely, in `CreateCustomerHandler.handle()`:

```java
if (customerRefIsGenerated) {
    if (customer.getId() == null || !customer.getId().equals(Authentication.getAuthenticatedUser().getUid())) {
        ctx.clientError(401);   // no return — falls through
    }
} else {
    if (customerRef == null || !customerRef.equals(Authentication.getAuthenticatedUser().getPersonRef())) {
        ctx.clientError(401);   // no return — falls through
    }
}
customerRepository.deleteCustomer(getCorrectID(ctx, customerRef, customer));
customerRepository.createCustomer(getCorrectID(ctx, customerRef, customer), customer);
```

Those two repository calls are *outside* the `if/else` for the non-admin branch — they run
whether or not the 401 fired.

**If you touch any handler in `customer/` or `profilepicture/`:** search for
`ctx.clientError(401)` and verify a bare `return;` (or being the last statement in a lambda
that short-circuits) immediately follows it. Don't assume the existing code in a sibling handler
is a safe pattern to copy — three of the four customer handlers are fine, all four image handlers
are not.

## 4. Practical implications

- `isApplicationTokenIdValid` / `getUserTokenXml` network calls happen over an HTTP(S) client
  whose cert validation this handler just disabled process-wide — don't assume STS calls from
  CRMService are protected by TLS verification in any environment this binary runs in.
- Admin-or-owner is the only authorization model; there's no per-operation permission, no
  rate limiting, and no audit-log entry written on a rejected (401) attempt — only
  `log.debug(...)`.
- `MonitorReporter.reportActivity(...)` (seen in `CreateCustomerHandler`, `UpdateCustomerHandler`,
  `DeleteCustomerHandler`) only fires on the success path, so a request that exploits the
  missing-`return` bug to mutate data anyway still gets logged as if it succeeded normally —
  there's no distinct signal that the 401 branch was taken.
