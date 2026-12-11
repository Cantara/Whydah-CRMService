---
name: whydah-crmservice-dependency-pinning
description: Explains why pom.xml imports a netty-bom to pin every transitive Netty module for a named 2026-09 CVE floor, why the same 11-entry jackson/netty exclusion block is repeated across four separate Ratpack-family dependencies instead of centralized once, and how renovate.json's one-line "extends" drives nearly this entire repo's commit history. Use when touching pom.xml dependency versions or exclusions, reviewing a renovate/dependency-bump PR in this repo, or debugging a transitive Jackson/Netty classpath conflict here.
---

# Whydah-CRMService dependency pinning

This repo's git history is almost entirely renovate-authored "fix(deps): update ..." /
"Update dependency ..." commits paired with `[maven-release-plugin] prepare release` /
`prepare for next development iteration` commits (renovate merges trigger a release).
Out of ~2,400 commits on `origin/master`, well over a thousand match that pattern. The
actual hand-written logic in `pom.xml` is small; what matters is *why* it's shaped the
way it is, because that shape is what every renovate PR has to not break.

## The netty-bom pin (lines ~74-86 of pom.xml)

```xml
<dependencyManagement>
    <dependencies>
        <!-- Align every Netty module (including ones pulled in by ratpack and other
             libraries) on one patched release; see the Netty advisories of 2026-09. -->
        <dependency>
            <groupId>io.netty</groupId>
            <artifactId>netty-bom</artifactId>
            <version>4.2.22.Final</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

This was introduced in PR #827 (commit `86dddb5`, "fix(deps): align all Netty modules on
4.2.18.Final (security)"), whose commit message spells out the actual reasoning:

> Import io.netty:netty-bom 4.2.18.Final so every shipped Netty module, including the
> ones ratpack pulls in transitively, lands past the fixed floor of the 2026 Netty
> advisories (4.2.17.Final). Bump netty-all to match, and take ratpack-guice-config 0.36,
> which carries the same fix.

Key point: the project's own explicit Netty dependency is just `io.netty:netty-all`
(line ~153) with **no version tag** — it's deliberately left to the BOM to manage. The
BOM import exists specifically because Ratpack (`ratpack-core`, `ratpack-guice`,
`ratpack-dropwizard-metrics`) and `ratpack-guice-config` all pull in *their own*
transitive Netty modules (netty-handler, netty-codec-http, etc. — see exclusions below),
and bumping `netty-all` alone would not have touched those. Since #827 landed, the only
thing that has had to move for Netty security bumps is the single
`netty-bom` version (went 4.2.18 → 4.2.20 → 4.2.22 across #841/#858, both one-line
renovate PRs). If you ever need to force a Netty version here, this is the one line to
touch — do not add a version to the `netty-all` dependency itself.

## The four repeated jackson/netty exclusion blocks

Four dependencies — `no.cantara:ratpack-guice-config`, `io.ratpack:ratpack-core`,
`io.ratpack:ratpack-guice`, and `io.ratpack:ratpack-dropwizard-metrics` — each carry the
*same* 11-exclusion block, copy-pasted:

```
org.yaml:snakeyaml
com.fasterxml.jackson.core:jackson-databind
com.fasterxml.jackson.dataformat:jackson-dataformat-xml
com.fasterxml.jackson.dataformat:jackson-core
com.fasterxml.jackson.dataformat:jackson-dataformat-yaml
com.fasterxml.jackson.datatype:jackson-datatype-guava
com.fasterxml.jackson.datatype:jackson-datatype-jsr310
com.fasterxml.jackson.datatype:jackson-datatype-jdk8
com.fasterxml.jackson.datatype:jackson-datatype-jdk7
io.netty:netty-handler
io.netty:netty-codec-http
```

Note the `jackson-core` entry's groupId is wrong: it's listed as
`com.fasterxml.jackson.dataformat` but the real `jackson-core` artifact lives under
`com.fasterxml.jackson.core`. Maven exclusions silently no-op on a groupId:artifactId
that doesn't match anything on the classpath, so this exclusion has shipped as dead
weight in all four blocks for years without anyone noticing. **If you add a fifth
Ratpack-family dependency, copy this block verbatim rather than "fixing" the groupIds**,
unless you're deliberately auditing all four at once — changing one copy and not the
other three reintroduces the exact transitive-Jackson conflict the blocks exist to
prevent.

Why four separate copies instead of one managed exclusion: `ratpack-guice-config` is a
Cantara-maintained artifact (`no.cantara`, currently 0.36) versioned independently of the
`ratpack.version` property (1.9.0, used by the other three). Renovate bumps them on
separate schedules — `ratpack.version` hasn't moved in this repo's visible history, while
`ratpack-guice-config` has had point releases (0.35→0.36 in the same #827 PR that pinned
netty-bom) specifically to carry a Netty fix upstream didn't. Centralizing the exclusions
in `dependencyManagement` would be more correct but isn't how this pom is written today —
match the existing per-dependency-block style when editing.

## jackson-datatype-* are real deps, jackson-databind is not

`jackson-datatype-jdk8`, `jackson-datatype-guava`, and `jackson-datatype-jsr310` are
declared as ordinary direct dependencies (currently 2.23.0 each, lines ~157-170) and get
bumped together as one renovate group — e.g. PR #853 "Update jackson monorepo to v2.23.0"
touched exactly those three version strings and nothing else. But `jackson-databind`,
`jackson-core`, and `jackson-dataformat-xml`/`-yaml` are **never declared directly
anywhere in this pom** — they only appear inside the exclusion blocks above and inside
`google-api-client`'s exclusion list. That strongly suggests those modules are meant to
come from the parent POM (`no.cantara.emi:parent`, currently v8) or from
`Whydah-Java-SDK`, and every library that would otherwise drag in its own copy has it
excluded to avoid overriding that managed version. (Not verified against the parent POM
itself — it isn't checked out in this repo — but it's the only explanation consistent
with what's actually declared here.)

## google-api-client has its own, different exclusion list

`com.google.api-client:google-api-client` (currently 2.9.3, bumped standalone in PR #863)
repeats most of the same Jackson exclusions but is **not** part of the four-way copy-paste
set: it additionally excludes `guava-jdk5`, `google-http-client-jackson2`, and
`google-oauth-client`, and it does **not** exclude `netty-handler`/`netty-codec-http`
(google-api-client has no Netty transitive dependency to worry about). Don't assume the
Ratpack-family block and the google-api-client block should ever be kept in sync with
each other — they're solving different transitive-dependency problems that happen to
overlap on Jackson.

## constretto-spring's exclusions are a different category entirely

`org.constretto:constretto-spring` (2.2.3) excludes `jsr250-api`, `spring-core`,
`spring-beans`, `spring-aop`, `junit`, and `gson` — none of which overlap with the
Jackson/Netty theme above. This is legacy Spring/JSR-250 isolation (the project doesn't
want constretto dragging in its own Spring or JUnit versions), unrelated to the CVE
pinning story. Don't lump it in when reasoning about "the exclusion pattern" in this repo
— there are two unrelated exclusion patterns, not one.

## renovate.json is intentionally almost empty

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>cantara/Cantara-Renovate-Config"]
}
```

All grouping rules (e.g. what counts as the "jackson monorepo" or "netty monorepo" for
PR batching) live in the separate `cantara/Cantara-Renovate-Config` repo, not here. If a
renovate PR here batches dependencies in a way that looks wrong, the fix is almost never
in this repo's `renovate.json` — go look at the shared config repo first.
