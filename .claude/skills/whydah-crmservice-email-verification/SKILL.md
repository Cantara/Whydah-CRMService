---
name: whydah-crmservice-email-verification
description: Explains CRMService's email-verification flow — UUID token issuance, the two divergent send paths (a dead local-SMTP method vs. the live UAS-scheduled-mail path), and how the verified flag propagates into nested delivery-address JSON. Use when touching GET customer/:customerRef/verify/email, EmailVerificationHandler, MailClient, or anything that reads/writes EmailAddress.verified / DeliveryAddress JSON "emailConfirmed".
---

# CRMService email verification

Endpoint: `GET customer/:customerRef/verify/email`, wired in `Main.java` (~line 183) to
`EmailVerificationHandler` (`src/main/java/net/whydah/crmservice/verification/EmailVerificationHandler.java`).
Same handler services two very different calls, branched on whether a token query param is present.

## Request 1: issue a token (no `token` param)

Query params: `email`, `linkurl`, `userticket`. Note the actual param name for the *verify* call is
`emailverificationtoken`, not `token` — only the generated query string on the outgoing link uses `token=`.
Don't assume symmetry between the param CRMService reads and the param name it writes into the link.

Flow (`EmailVerificationHandler.handle`, token==null branch):
1. Loads the customer, finds the matching `EmailAddress` by case-insensitive string equals, and tags it
   `pending=true` + `registrationTime=<epoch ms>` via `TagsParser.addTag`.
2. Generates `UUID.randomUUID().toString()` as the token — a full UUID, not a short PIN. Contrast with
   `PhoneVerificationHandler.generatePin()`, which makes a 4-digit numeric pin via `java.util.Random`. The two
   verification flows do not share a token shape or a cache key scheme beyond both living in
   `ActiveVerificationCache` (one Hazelcast map per type: `emailTokenMap` keyed by lowercased email,
   `userpinmap` keyed by raw phone number).
3. Builds `verificationLink = linkurl + "?token=" + generatedToken + "&email=" + email + "&userticket=" + userticket`
   — plain string concatenation, no URL-encoding of the email or userticket.
4. Stores the token with `ActiveVerificationCache.addToken(email, generatedToken)` (lowercases the key).
5. Sends mail via `mailClient.sendVerificationEmailViaWhydah(...)` — see below. The call to the *other* send
   method, `sendVerificationEmailLocally`, does not exist anywhere in this handler.
6. Persists the customer (to save the pending/registrationTime tags) and returns 200.

## The two MailClient paths — one is dead code

`MailClient` (`src/main/java/net/whydah/crmservice/util/MailClient.java`) has two public send methods:

- **`sendVerificationEmailLocally(recipients, verificationLink)`** — opens its own `javax.mail` SMTP session
  against `smtp.host`/`smtp.port`/`smtp.username`/`smtp.password` (from `crmservice.properties`), builds the
  body itself via `bodyTemplate.formatted(verificationLink)`, and calls `Transport.send`.
  **Nothing in `src/main` calls this method** (`grep -rn sendVerificationEmailLocally` only shows the
  definition). It is orphaned. It is also broken if it ever were called: the `MailClient` constructor takes
  `fromAddress` as its last parameter but never assigns it to `this.fromAddress` — the field stays `null`, so
  `new InternetAddress(fromAddress)` would NPE. This is a live trap: resurrecting this path (e.g. "let's go back
  to direct SMTP") requires fixing that constructor bug, not just re-wiring a call site.

- **`sendVerificationEmailViaWhydah(tokenServiceClient, recipients, name, verificationLink)`** — the one actually
  called, from `EmailVerificationHandler`. It does NOT send mail itself. It builds a `name`/`url` model map,
  JSON-serializes it with Jackson, and queues a `net.whydah.sso.commands.adminapi.../CommandSendScheduledMail`
  (`net.whydah.sso.commands.extras.CommandSendScheduledMail`) against `uasUrl` (the `useradminserviceurl`
  property), passing `templateName = "EmailVerification.ftl"` and `timestamp = now + 8s`. The actual SMTP send
  and template rendering happen server-side on UAS (User Admin Service), not in CRMService.
  Confirms this is the live path: `src/main/resources/templates/email/` only contains
  `EmailVerification_moved_to_UAS.ftl` — a renamed leftover marking that the template used to live here and was
  relocated to UAS. `EmailBodyGenerator.generateVerificationLink(...)` (same package) is likewise unused —
  its one call site in `MailClient` is commented out (`//String body = EmailBodyGenerator...`). If you need to
  change the verification email's wording or layout, the `.ftl` to edit lives in the **UAS** repo, not here.

Net effect: `MailModule` still wires up full SMTP credentials (`smtp.host`, `smtp.port`, `smtp.username`,
`smtp.password`, `email.verification.subject/body/fromaddress` in `crmservice.properties`) for a code path that
is never exercised in production. Don't assume those properties are load-bearing just because they're read by
`MailClient`'s constructor — check which `sendVerificationEmail*` method is actually invoked before changing
SMTP config and expecting it to affect delivery.

## Request 2: verify the token (`token` param present)

1. `ActiveVerificationCache.useToken(email)` — this **removes** the token from the Hazelcast map as part of
   reading it (one-shot use; a retry with the same token after a successful verify will always fail with 406,
   not idempotently succeed).
2. Compares to the supplied `token`. Mismatch or already-consumed → `ctx.clientError(406)`.
3. On match, re-loads the customer, finds the matching `EmailAddress` (same case-insensitive compare as above),
   sets `emailAddress.setVerified(true)`, tags `pending=false` + `verificationTime=<epoch ms>`, and builds
   `emailList` — a `Map<String lowercasedEmailAddress, EmailAddress>` of *all* the customer's email addresses
   (used by step 4), not just the one being verified.
4. **Propagation into delivery addresses**: for every `DeliveryAddress` on the customer, both `addressLine1` and
   `addressLine2` are rewritten with
   `EmailVerificationHandler.updateEmailVerificationStatus(addressLine, emailList)` (static method, same class).
   This method:
   - parses the line as JSON (`new JSONObject(addressLine)`), expects a `deliveryaddress` object, and inside it
     an optional `contact.email`; if that email is a key in `emailList`, it sets
     `contact.emailConfirmed = <that EmailAddress>.isVerified()`.
   - recurses into `address.addressLine1` / `address.addressLine2` if present (delivery addresses can nest
     another delivery-address-shaped JSON blob inside their own address lines).
   - on any `JSONException` (not valid/expected JSON), it **silently returns the original string unchanged** —
     this is a deliberate "best effort" catch, not a bug, but it means a malformed delivery-address blob quietly
     stops verification-flag propagation into it with no error logged.
   - `isVerified()` is read off the `EmailAddress` found via the top-level `getEmailaddresses()` map, not
     re-derived from the JSON — so `emailConfirmed` in nested JSON always mirrors the canonical `EmailAddress`
     record, which is the source of truth.
5. Only if a matching email address was found on the customer (`foundMatch`) does it call
   `customerRepository.updateCustomer(...)`; otherwise nothing is persisted even though the token matched.

## Gotchas specific to this flow (vs. the phone-verification twin)

- Email tokens are single-use **and never expire on a timer** — there's no TTL check in `ActiveVerificationCache`
  for `emailTokenMap` (same as `userpinmap`); a token lives until `useToken` consumes it or the Hazelcast map is
  otherwise cleared.
- `ActiveVerificationCacheTest` (`src/test/java/net/whydah/crmservice/ActiveVerificationCacheTest.java`) covers
  the cache's case-insensitivity and one-shot-use behavior directly — read it before changing
  `addToken`/`useToken`/`tokenExists` semantics.
- The `//private final ActiveVerificationCache verificationMap;` commented-out field in
  `EmailVerificationHandler` (and the analogous one in `PhoneVerificationHandler`) is leftover from when the
  cache was going to be instance-injected; it's now accessed purely through static methods. Don't try to inject
  it — there's no bean for it in Guice.
- If you're asked to "fix email sending" or "change the SMTP sender", check which of the two `MailClient`
  methods is actually called (`sendVerificationEmailViaWhydah`) before editing `smtp.*` properties or the local
  SMTP code path — editing the dead path has no effect on production.
