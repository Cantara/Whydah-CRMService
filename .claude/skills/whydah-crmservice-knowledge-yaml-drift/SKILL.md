---
name: whydah-crmservice-knowledge-yaml-drift
description: Documents three concrete mismatches between Whydah-CRMService's knowledge.yaml (KCP manifest) and the real source tree/pom.xml — a unit path that was never an actual Java package, a manifest version a full minor behind pom.xml, and two unit names ("user-sync", "contact-management") with no matching code — plus the fact that the whydah-support-services skill mirrors this exact staleness verbatim. Use when updating or auditing this repo's knowledge.yaml, running a KCP manifest-accuracy pass across the Whydah fleet, or refreshing the whydah-support-services skill's CRMService section.
---

# Whydah-CRMService knowledge.yaml drift

`knowledge.yaml` at the repo root (KCP v0.26 manifest, ed25519-signed) has drifted from
both the actual source tree and `pom.xml`. Three separate things are wrong, each verified
directly against this checkout — not inferred from the manifest's own claims.

## 1. `crm-api` unit path points at a package that was never real

`knowledge.yaml`:
```yaml
  - id: crm-api
    name: CRM API
    type: api
    path: src/main/java/net/whydah/service
```

Actual source root is `src/main/java/net/whydah/crmservice/` — confirmed by the package
declarations themselves (`package net.whydah.crmservice;` in `Main.java`,
`package net.whydah.crmservice.customer;` in `CustomerRepository.java`). There is no
`net/whydah/service` directory anywhere under `src/` (`find src -type d -iname service`
returns nothing).

The string `net.whydah.service` *does* exist in this repo, but only as the Maven
`<groupId>` in `pom.xml`, and as a classpath resource path the health handler uses to
read the build version out of the jar:

```java
// src/main/java/net/whydah/crmservice/health/GetHealthHandler.java
String resourcePath = "/META-INF/maven/net.whydah.service/Whydah-CRMService/pom.properties";
```

That's almost certainly where the wrong path in `knowledge.yaml` came from — something
pattern-matched the Maven coordinate instead of reading the real Java package.

## 2. Manifest version is a full minor behind pom.xml

`knowledge.yaml`: `version: 2.30.11-SNAPSHOT` (`updated: "2026-06-20"`)
`pom.xml` (current worktree): `<version>2.31.51-SNAPSHOT</version>`, reached right after
release `Whydah-CRMService-2.31.50` (the commit pair `f440403` "prepare release" /
`e59d57e` "prepare for next development iteration"). See the
`whydah-crmservice-release-process` skill for how/why this repo's releases move — that
skill is the reference for the release mechanics; this one is only flagging that
`knowledge.yaml` isn't tracking any of it. It's not just a few patch releases stale, it's
parked on a different minor line (`2.30.x`) than the one the repo has been on
(`2.31.x`) since at least `2.31.47`.

## 3. `user-sync` and `contact-management` units describe code that doesn't exist

```yaml
  - id: user-sync
    name: User Sync
    description: Synchronisation of user identity data between Whydah and CRM records.
  - id: contact-management
    name: Contact Management
    description: Contact record lifecycle management including create, update, and lookup.
```

- **`user-sync`**: `grep -rin sync src` returns zero hits anywhere in this module. There
  is no sync job, scheduler, listener, or sync-named class.
- **`contact-management`**: there is no `Contact` class, repository, or handler anywhere
  under `src/main/java`. The actual domain entity is **Customer** —
  `CreateCustomerHandler`, `GetCustomerHandler`, `UpdateCustomerHandler`,
  `DeleteCustomerHandler`, `CustomerRepository`, `CustomerModule`, `CustomerHealthCheck`,
  all under `src/main/java/net/whydah/crmservice/customer/`. The one place the literal
  word "contact" appears in `src/main/java` is unrelated to a CRM contact entity: a
  nested JSON field named `"contact"` inside `EmailVerificationHandler.java`'s
  address-lookup parsing (around line 152-157), not a domain object.

Two real packages have *no* unit in `knowledge.yaml` at all under any name:
`verification/` (`EmailVerificationHandler`, `PhoneVerificationHandler`,
`ActiveVerificationCache`) and `profilepicture/` (`CreateProfileImageHandler`,
`GetProfileImageHandler`, `UpdateProfileImageHandler`, `DeleteProfileImageHandler`,
`ProfileImageRepository`).

## The drift didn't stay local — it's mirrored into the fleet skill

`~/.claude/skills/whydah-support-services.yaml` (the global skill covering all five
Whydah support services) copies this exact staleness verbatim, lines 102-117:

```
**Version:** 2.30.11-SNAPSHOT
### Key Units
- **CRM API** (`src/main/java/net/whydah/service`): REST API for customer/contact records
- **User Sync**: Synchronizes Whydah user identity data with CRM records
- **Contact Management**: Contact record lifecycle (create, update, lookup)
```

Same wrong path, same wrong version, same two non-existent unit names. This is a copy of
`knowledge.yaml`, not independent research — which is exactly why fixing the manifest
and then re-running whatever process feeds `whydah-support-services.yaml` is the real
fix. Hand-editing new unit names into that skill file without touching `knowledge.yaml`
just creates a second place for the same drift to reappear.

## Why you can't just hand-edit knowledge.yaml and move on

The manifest is signed (`signing.scheme: ed25519`, detached signature at
`knowledge.yaml.sig`, fetched via the URL in `signing.signature`).
`.github/workflows/sign-kcp.yml` re-signs it automatically, but only `on: push` to
`main`/`master` with `knowledge.yaml` among the changed paths:

```yaml
on:
  push:
    branches: [main, master]
    paths: [knowledge.yaml]
```

So a correction has to actually land on `main`/`master` — not just sit open in a PR —
before `knowledge.yaml.sig` matches the new content. A corrected `knowledge.yaml` on a
feature branch is, until merge, signed text whose signature still validates the *old*,
drifted manifest.

## If you're fixing this for real

1. Change `crm-api`'s `path:` to `src/main/java/net/whydah/crmservice`.
2. Bump `version:` to match `pom.xml`'s current `<version>` — check
   `git tag -l 'Whydah-CRMService-*' | sort -V | tail -1` (after `git fetch --tags`) for
   the actual last release, not the SNAPSHOT or `pom.xml`'s `<scm><tag>` (see
   `whydah-crmservice-release-process` for why `<scm><tag>` lies).
3. Either rename `user-sync`/`contact-management` to match what's actually implemented
   (e.g. `customer-management` for `customer/`), or add real units for `verification/`
   and `profilepicture/` if those should be covered too — don't leave unit names that
   describe sync/contact behavior that was never built.
4. Merge to `main`/`master` so `sign-kcp.yml` re-signs; never hand-edit
   `knowledge.yaml.sig` directly.
5. Separately, regenerate (or file against whatever generates) the
   `whydah-support-services` skill's CRMService section rather than hand-patching it —
   it's a mirror of this manifest, and patching the copy without fixing the source just
   means the next refresh re-introduces the same stale text.
