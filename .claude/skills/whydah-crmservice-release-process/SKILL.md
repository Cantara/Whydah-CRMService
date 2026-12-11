---
name: whydah-crmservice-release-process
description: Explains the maven-release-plugin commit pair ("prepare release" / "prepare for next development iteration"), the Whydah-CRMService-X.Y.Z tag convention, and a recurring pom.xml <scm><tag> revert quirk in Whydah-CRMService's git history. Use when reading or explaining this repo's release/version history, deciding what the next version will be, investigating why pom.xml's <scm><tag> looks wrong on a commit, or triggering/reviewing a release.
---

# Whydah-CRMService release process

## The commit pair

Every release in this repo's history is two Jenkins-authored commits, back to back:

1. `[maven-release-plugin] prepare release Whydah-CRMService-X.Y.Z`
   `pom.xml`: `<version>X.Y.Z-SNAPSHOT</version>` → `<version>X.Y.Z</version>`, and
   `<scm><tag>` is set to `Whydah-CRMService-X.Y.Z`.
2. `[maven-release-plugin] prepare for next development iteration`
   `pom.xml`: `<version>X.Y.Z</version>` → `<version>X.(Y+1).0-SNAPSHOT`... actually the
   third number increments, not the minor — see "Versioning scheme" below.

Both commits touch only `pom.xml` (2 lines changed each: `<version>` and `<scm><tag>`).
Author is always `Jenkins <jenkins@ip-172-31-26-66.eu-central-1.compute.internal>` — this
runs from a Cantara Jenkins job, not from a developer's machine or GitHub Actions (the
only workflow in `.github/workflows/` is `sign-kcp.yml`, which signs `knowledge.yaml` on
push to main/master and has nothing to do with releases).

A real example from this repo's history (commits `f440403` then `e59d57e`):

```
f440403  [maven-release-plugin] prepare release Whydah-CRMService-2.31.50
  -    <version>2.31.50-SNAPSHOT</version>
  +    <version>2.31.50</version>
  -    <tag>Whydah-CRMService-2.25.28</tag>
  +    <tag>Whydah-CRMService-2.31.50</tag>

e59d57e  [maven-release-plugin] prepare for next development iteration
  -    <version>2.31.50</version>
  +    <version>2.31.51-SNAPSHOT</version>
  -    <tag>Whydah-CRMService-2.31.50</tag>
  +    <tag>Whydah-CRMService-2.25.28</tag>
```

## Versioning scheme

Current scheme is `2.31.N` — only the third component increments per release
(`2.31.47` → `2.31.48` → `2.31.49` → `2.31.50` → ...). There is no automatic minor/major
bump; that would require a manual `pom.xml` edit before running the release.

## Tag convention

Git tag name is `Whydah-CRMService-X.Y.Z` (matches `<artifactId>-<version>`), created by
the "prepare release" step and pointing at that commit. Verify a release actually
happened by checking the tag exists (`git tag -l 'Whydah-CRMService-*'` after
`git fetch --tags` — tags don't always arrive with a shallow or stale local clone), not
just by the commit message text.

## The `<scm><tag>` revert gotcha

On **every** "prepare for next development iteration" commit across this repo's entire
history (300+ release pairs, going back to `2.25.28` in March 2025), the
`<scm><tag>` element in `pom.xml` is reset to the hardcoded stale value
`Whydah-CRMService-2.25.28` — not cleared, not left at the version just released. So on
`main`/`master` between releases, `pom.xml` always shows:

```xml
<tag>Whydah-CRMService-2.25.28</tag>
```

even though the actual latest release might be `2.31.50`. This is cosmetic noise
inherited from however the parent release config / `release.properties` template is
seeded — it does **not** affect the git tag that actually gets created (that tag is
correct and matches the version released), and it does not affect the build. But if
you're reading `pom.xml` on a checkout between releases and trying to infer "what was
the last release tag" from the `<scm><tag>` field, it will lie to you. Always check
`git tag` / GitHub releases instead, never `pom.xml`'s `<scm><tag>`.

## Where the plugin config actually lives

`maven-release-plugin` is **not** declared in this repo's `pom.xml` at all — it's
inherited from the parent POM (`no.cantara.emi:parent`, version `8` as pinned here).
Don't go looking for `tagNameFormat` or release-plugin `<configuration>` in this repo;
it's not here to find.

## What triggers most releases (and what doesn't)

Most "prepare release" commits are immediately preceded by a Renovate dependency-bump
merge (e.g. `f53de7c Update netty monorepo (#858)` right before the `2.31.50` release
pair, `6c10c1d Update dependency com.google.api-client...` before `2.31.49`). That
dependency-bump merge-and-release workflow itself is out of scope here — this skill is
only about the version/tag lifecycle mechanics once a release is triggered, not about
how/why Renovate PRs get merged.

## Practical checks

- "What's the latest released version?" → `git tag -l 'Whydah-CRMService-*' | sort -V | tail -1` (after `git fetch --tags`), not the SNAPSHOT in `pom.xml` and not `pom.xml`'s `<scm><tag>`.
- "Is the working tree mid-release or just between releases?" → a SNAPSHOT version with `<scm><tag>` showing `2.25.28` is the normal resting state, not a sign of a broken/aborted release.
- "Did this release actually tag?" → check `git tag`, don't trust the commit message alone.
