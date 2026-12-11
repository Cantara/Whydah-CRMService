---
name: whydah-crmservice-build-packaging
description: Explains the three coexisting `package`-phase artifact mechanisms in Whydah-CRMService's pom.xml (maven-shade-plugin fat jar, appassembler-maven-plugin JSW daemon scripts, maven-assembly-plugin zip) and a real, verified mismatch between them. Use this when the build produces an unexpectedly huge jar/zip, when `target/jsw/.../bin/Whydah-CRMService` fails to start, when deciding which generated artifact to actually ship, or when touching any of the three plugin blocks in pom.xml.
---

# Whydah-CRMService build packaging

Everything lives in one `pom.xml` at the repo root (`packaging` is plain `jar`). Three plugins
are all bound to the `package` phase and run in the order they appear in the file — that order
matters because later ones consume what earlier ones produced.

## 1. `maven-jar-plugin` sets the Main-Class first

```xml
<manifestEntries>
    <Main-Class>net.whydah.crmservice.Main</Main-Class>
</manifestEntries>
```

This runs via the plugin's own default `default-jar` execution (also phase `package`, runs
before the explicitly-declared plugins below) and produces the plain, unshaded jar with this
manifest baked in.

## 2. `maven-shade-plugin` → the fat jar

- No `ManifestResourceTransformer` is configured, so the shaded jar simply **inherits the
  manifest from step 1** — `Main-Class: net.whydah.crmservice.Main` is still correct in the
  final fat jar (verified: `unzip -p target/*.jar META-INF/MANIFEST.MF`).
- Excludes `junit:junit` from the shaded artifact set, strips `*.SF`/`*.DSA`/`*.RSA` signature
  files, and merges `META-INF/services/*` (`ServicesResourceTransformer`) and Spring's
  `spring.handlers`/`spring.schemas` (`ComponentsXmlResourceTransformer`) — needed because
  Constretto/Spring and several SPI-based libs (Flyway, Jackson modules) are all on the
  classpath together.
- Shade's usual rename-the-original behavior applies: the pre-shade jar is kept as
  `target/original-Whydah-CRMService-<version>.jar` (~120KB — just this module's own classes),
  and `target/Whydah-CRMService-<version>.jar` becomes the ~79MB fat jar.
- Shade also writes `dependency-reduced-pom.xml` to the **project root** (not `target/`). It's
  gitignored here (`.gitignore` line 2) — don't `git add` it if you ever see it untracked.

## 3. `appassembler-maven-plugin` (v2.1.0, pinned locally) → JSW daemon scripts

Generates Windows/Unix Java Service Wrapper (JSW) scripts into `target/jsw/Whydah-CRMService/`
(`bin/Whydah-CRMService`, `bin/Whydah-CRMService.bat`, `etc/wrapper.conf`, `lib/*.jar`),
`repositoryLayout: flat`, `generator: jsw`, platform include `windows-x86-64` only.

**Verified bug** — the daemon's `mainClass` is:

```xml
<mainClass>net.whydah.token.ServiceStarter</mainClass>
```

`net.whydah.token.ServiceStarter` **does not exist anywhere in the full runtime dependency
closure** — checked every one of the 160 jars appassembler puts in `target/jsw/.../lib/`,
including `Whydah-Java-SDK-3.1.14.jar`, with none containing that class. `git blame` dates this
line to commit `8389b09` (2016-03-05) — it looks like a copy-paste leftover from
Whydah-TokenService's pom that was never updated for CRMService. The real entry point
everywhere else in this build is `net.whydah.crmservice.Main` (same class as the jar-plugin
manifest and the `Main-Class` used above). **Running the generated `bin/Whydah-CRMService`
script as-is will fail at startup** (`ClassNotFoundException`/`NoClassDefFoundError` on
`net/whydah/token/ServiceStarter`) — if you need a working daemon script, fix this class name
first; don't assume the JSW output is runnable just because the build succeeds.

**Verified duplication** — appassembler resolves the full dependency graph independently of
what shade already merged. Because it runs *after* shade in the `package` phase, the artifact
it picks up for "this project's own jar" is already the ~79MB shaded fat jar — but it then also
copies every one of the ~159 individual transitive-dependency jars into `lib/` on top of that,
and `wrapper.conf`'s classpath lists them all individually (`wrapper.java.classpath.N=...`).
The resulting `lib/` directory therefore contains the same classes twice (once merged inside
the fat jar, once again as standalone jars) — it doesn't break anything (JVM just uses
whichever classpath entry it hits first), but it roughly doubles the distributed size for no
benefit. If you're trying to slim the distribution, this is where the bloat comes from, not
the shade config.

## 4. `maven-assembly-plugin` → the final zip

Driven by `src/main/assembly/assembly.xml`, descriptor-only (no local version override —
inherited from the parent pom `no.cantara.emi:parent:8`, which pins `maven-assembly-plugin` and
`maven-jar-plugin` both to `3.1.0` in its `pluginManagement`). A second, commented-out
`maven-assembly-plugin` block further down the pom (pinning `2.6` with explicit
`plexus-archiver`/`plexus-io` dependencies) is dead leftover config — it's commented out and has
no effect.

`assembly.xml` fileSets:

```xml
<fileSet><directory>${project.build.directory}/jsw/${project.name}</directory><outputDirectory/></fileSet>
<fileSet><directory>src/main/assembly/config_override</directory><outputDirectory>config_override</outputDirectory></fileSet>
<fileSet><directory>dist/config</directory><outputDirectory>config_examples</outputDirectory></fileSet>
<fileSet><directory>src/main/resources</directory><outputDirectory>config_examples</outputDirectory><includes><include>*.properties</include></includes></fileSet>
<fileSet><directory>src/main/assembly/config_override</directory><outputDirectory>config_examples</outputDirectory><includes><include>logback.xml</include></includes></fileSet>
```

**Verified**: neither `src/main/assembly/config_override/` nor `dist/config/` exist anywhere in
this checkout. A live `mvn -Dmaven.test.skip=true package` run still **succeeds** and produces
`target/Whydah-CRMService-<version>.zip` — the assembly plugin silently contributes zero files
for a missing fileSet source directory rather than failing the build. So don't expect a
`config_override/` or `config_examples/` folder inside the zip from a plain checkout; those
fileSets are effectively dead unless someone creates those directories locally before packaging
(or they used to exist and were removed without updating `assembly.xml`). The zip you actually
get from this repo as-is is just `bin/`, `etc/`, `lib/` (i.e. exactly the appassembler JSW
output, including the `net.whydah.token.ServiceStarter` bug above), plus whatever
`*.properties` files live directly in `src/main/resources`.

## Quick reference: what to touch for what

| You want to... | Edit |
|---|---|
| Change the fat jar's entry point | `maven-jar-plugin`'s `manifestEntries` (shade has no manifest transformer — it just inherits this) |
| Fix/change what the daemon scripts actually run | `appassembler-maven-plugin`'s `<mainClass>` (currently wrong — see above) |
| Change what ships inside the distribution zip | `src/main/assembly/assembly.xml`, and make sure any `<directory>` it references actually exists |
| Reduce distribution size | Start with the appassembler `lib/` duplication, not the shade config |
