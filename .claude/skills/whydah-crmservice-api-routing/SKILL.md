---
name: whydah-crmservice-api-routing
description: Documents the exact Ratpack route tree built in Main.java for Whydah-CRMService — the /crmservice context root on port 12121, the :apptokenId/:userTokenId auth prefix, and the customer/profileimage/verify sub-paths, including the two different POST-to-create-customer routes that share one handler. Use this when adding, changing, or debugging an HTTP endpoint in this service, when a request is 401/404ing unexpectedly, or when writing a client against it and you need the real path shapes rather than guessing them.
---

# Whydah-CRMService route tree

All routes are built in `src/main/java/net/whydah/crmservice/Main.java`, in `rootChain()` and
`applicationChain()`. There is no `@Controller`/annotation routing here — it's a hand-built
Ratpack `Chain`, so the route shape only exists in this one file (plus the handler classes it
wires in by hand).

## Server basics

- `Main.HTTP_PORT = 12121`
- `Main.CONTEXT_ROOT = "/crmservice"`
- `rootChain()` strips the leading `/` off the context root, mounts everything under it via
  `.prefix(noSlashContextRoot, applicationChain())`, then adds a top-level
  `.get(chain -> chain.redirect(301, "/" + noSlashContextRoot))` (bare `/` → `/crmservice`) and a
  catch-all `.all(chain -> chain.notFound())`. Anything not matched below 404s.

## Full path tree (all paths below are relative to `/crmservice`)

```
/crmservice
├── admin/
│   ├── metrics                         GET  → MetricsWebsocketBroadcastHandler
│   └── health/:name?                   GET  → ratpack.health.HealthCheckHandler
├── :apptokenId/:userTokenId/           ← SecurityHandler runs for everything under here
│   ├── customer/:customerRef           GET/POST/PUT/DELETE
│   │     GET    → GetCustomerHandler
│   │     POST   → CreateCustomerHandler
│   │     PUT    → UpdateCustomerHandler
│   │     DELETE → DeleteCustomerHandler
│   ├── customer/:customerRef/image     GET/POST/PUT/DELETE
│   │     GET    → GetProfileImageHandler
│   │     POST   → CreateProfileImageHandler
│   │     PUT    → UpdateProfileImageHandler
│   │     DELETE → DeleteProfileImageHandler
│   ├── customer/:customerRef/verify/phone   GET → PhoneVerificationHandler
│   ├── customer/:customerRef/verify/email   GET → EmailVerificationHandler
│   └── customer                        POST → CreateCustomerHandler   (no :customerRef!)
├── health                              GET  → GetHealthHandler   (NOT behind the token prefix)
├── favicon.ico                         GET  → sendFileHandler("assets/ico/3dlb-3d-Lock.ico")
└── index                               GET  → redirect 301 to "/"
```

`favicon.ico` is also registered a second time at the root chain level (outside `/crmservice`),
so both `/favicon.ico` and `/crmservice/favicon.ico` resolve.

## The `:apptokenId/:userTokenId` auth prefix

Every route under `customer/...` is nested inside
`.prefix(":apptokenId/:userTokenId", chain -> chain.all(appChain.getRegistry().get(SecurityHandler.class))...)`.

`SecurityHandler` (`security/SecurityHandler.java`):
- Reads `apptokenId` from path tokens, calls `tokenServiceClient.isApplicationTokenIdValid(...)`.
  Invalid → `ctx.clientError(401)` and the chain stops (no `ctx.next()`).
- Reads `userTokenId`, fetches the user-token XML from the STS client. Empty/null → `401`.
- Disables SSL cert validation before calling the STS client (`SSLTool.disableCertificateValidation()`
  with a `log.warn` next to it) — a deliberate, logged shortcut, not an oversight; don't "fix" it
  without checking why it's there.
- Parses the XML into a `UserToken`, checks for role `WhydahUserAdmin` (role id `"2219"`) OR
  userid `systest`/`useradmin` (case-insensitive) to decide `adminUser`, then calls
  `Authentication.setAuthenticatedUser(userToken, adminUser)` before `ctx.next()`.
- Downstream handlers read authorization state via the static `Authentication.isAdminUser()` /
  `Authentication.getAuthenticatedUser()` — not from the Ratpack `Context` registry.

This means **every** `customer/...` route requires a valid app token + user token in the path —
there's no route under that prefix that skips `SecurityHandler`. `health` and `admin/*` are
siblings of `:apptokenId/:userTokenId` in the chain, not children, so they are reachable without
any token.

## Two POST routes, one handler: the auto-generated customerRef trap

`applicationChain()` registers `CreateCustomerHandler` twice:

1. Inside `.path("customer/:customerRef", ...)` — `byMethod` POST — the ref comes from the path.
2. Inside `.prefix("customer", postChain -> postChain.post(...))` — no path var at all, so this
   matches `POST .../customer` with nothing after it.

`CreateCustomerHandler.handle()` branches on `ctx.getPathTokens().get("customerRef") == null`:
- If present (route #1): uses the path's `customerRef`, and requires it to equal
  `Authentication.getAuthenticatedUser().getPersonRef()` for non-admins.
- If absent (route #2): generates a UUID ref via `UuidBasedRequestIdGenerator`, and instead
  requires the *body's* `customer.getId()` to equal the caller's `uid` for non-admins.

So which authorization check runs (`personRef` vs `uid`) depends on **which of the two POST URLs
was called**, not on anything in the request body alone. When debugging a 401 on customer
creation, check which POST path the client actually hit before assuming the handler is broken.

Admin users (`Authentication.isAdminUser()`) skip both checks and always
`deleteCustomer(...)` + `createCustomer(...)` (an upsert-via-delete, not a true create — a second
POST to the same ref as admin silently replaces the existing customer rather than erroring).

## Per-resource authorization is in the handlers, not the route

The route tree itself doesn't branch by caller identity beyond app/user token validity — `customer/:customerRef/image` GET (`GetProfileImageHandler`) re-checks
`customerRef == null || !customerRef.equals(Authentication.getAuthenticatedUser().getPersonRef())`
unless `isAdminUser()`, mirroring the same pattern as `CreateCustomerHandler`. Any new handler
added under the `:apptokenId/:userTokenId` prefix needs to repeat this ref/personRef (or
admin-bypass) check itself — `SecurityHandler` only proves the tokens are valid, it does not
scope the caller to their own `customerRef`.
