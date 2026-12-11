---
name: whydah-crmservice-vm-deployment-scripts
description: Explains the scripts/ directory's bare-VM (EC2-style) deployment pattern for Whydah-CRMService — create-service.sh provisioning a dedicated OS user, a start-service.sh that nohup-runs the jar directly, and an update-service.sh/template pulled live from the Cantara/devops repo — with no Docker/Kubernetes path anywhere in this repo. Use this when asked to deploy, provision, or write ops/runbook material for CRMService, when editing anything under scripts/, or when an agent is about to assume a container/K8s deployment exists here.
---

# Whydah-CRMService VM deployment scripts

CRMService has **no Dockerfile, no K8s manifests, no docker-compose anywhere in this repo**.
Deployment is four flat shell scripts in `scripts/`, written for a plain EC2/VM host where the
service runs as `nohup java -jar ...` under its own Linux user. Don't propose a container path
for this repo's deploy story without saying explicitly that you're introducing something new.

## The four files

| File | Role |
|---|---|
| `scripts/create-service.sh` | One-time: create the OS user + install per-user `start-service.sh`/`update-service.sh` on the target VM |
| `scripts/start-service.sh` | Dev-quickstart launcher (not the one `create-service.sh` installs — see below) |
| `scripts/update-service.sh` | Pulls the latest SNAPSHOT jar from Cantara's Maven repo, symlinks it |
| `scripts/db_init.txt` | Raw SQL + yum/psql notes for bootstrapping the Postgres role/db by hand |

None of these are invoked from `pom.xml`, CI, or each other — they're meant to be copied onto a
host and run manually/by an ops person, in the order `create-service.sh` prints at the end.

## `create-service.sh <ServiceName> <com.group.id>`

Run **on the target VM**, not in CI. For each `$1`:

1. `sudo useradd -m $username` — creates a dedicated OS user per service (`$username` is just
   `$1`, the service name — e.g. a VM running both CRMService and another Whydah service gets
   one OS user per service, not one shared deploy user).
2. Writes `su_to_<username>.sh` — a tiny wrapper that just does `sudo su - <username>`.
3. Writes `/home/<username>/start-service.sh` — **this is a different, much simpler file** than
   `scripts/start-service.sh` in this repo; it's generated inline as:
   ```bash
   nohup /usr/bin/java  -jar /home/<username>/<servicename>.jar
   ```
   (literally echoed via `sudo tee`, no SNAPSHOT/env-var logic at all).
4. Writes `/home/<username>/update-service.sh` by **downloading a template over the network**
   at provision time:
   ```bash
   curl -o tmp-update-service.sh https://raw.githubusercontent.com/Cantara/devops/master/scripted_deploy/update-service-template.sh
   ```
   then `sed`-replaces `{artifact-id}` → `$servicename` and `{group-id}` → the group id with
   dots turned into escaped slashes (`sed 's,\.,\\\/,g'` — this is building a sed replacement
   pattern for a Maven-repo path, e.g. `net.whydah.service` → `net\/whydah\/service`). This means
   the per-host `update-service.sh` CRMService ends up with is **not** `scripts/update-service.sh`
   from this repo — it's a generic template from the separate `Cantara/devops` repo, customized
   per-service. If that template repo changes, every already-provisioned host is unaffected until
   re-provisioned; only new hosts pick up the new template.
5. `chown`s both generated files to the new service user.

**Known issue in this exact file (as committed today):** `create-service.sh` contains a stray
embedded terminal transcript — line 24 is a literal `[ec2-user@ip-10-30-1-158 ~]$ more create-service.sh`
prompt, followed by the entire script repeated a second time (lines 25-93 duplicate lines 1-23
almost verbatim, with a trailing blank-line + footer only on the second copy). This looks like
someone ran `more create-service.sh` on a provisioned host, copy-pasted the terminal output back
into the repo, and committed it. Functionally harmless (bash just re-executes the same
`useradd`/skip logic twice; the second copy's footer is the one that actually prints), but don't
treat lines 1-23 as a "different version" worth reconciling with lines 25-93 — they're the same
script, duplicated by a paste accident. Fix by deleting lines 1-24 (everything up to and including
the `more create-service.sh` prompt line) if you're ever cleaning this file up.

Also note: when `$2` (group id) is omitted, `groupid` is set to the **literal string**
`TODO-set-groupid` and the script proceeds anyway — it does not fail or warn further, so a
template downloaded and sed'd with that placeholder will silently contain `TODO-set-groupid` in
the Maven path unless someone notices before running `update-service.sh`.

## `scripts/start-service.sh` (repo copy — dev-quickstart only)

Comment at the top says exactly what it's for: `# Used by https://github.com/Cantara/Whydah/tree/master/dev-quickstart`.
This is the **monorepo dev-quickstart's** launcher, not what `create-service.sh` installs on a
real VM. It expects two env vars set by the caller (the Whydah dev-quickstart orchestration),
not by this script:
- `$Version` — either the literal string `FROM_SOURCE` or a real version string
- `$env_vars` — extra JVM args, spliced unquoted into the `java` command

When `$Version = FROM_SOURCE`, it resolves the actual jar by searching the Maven build output:
```bash
Version=$(find target/* -name '*.jar' | grep SNAPSHOT | grep -v javadoc | grep -v original | grep -v lib)
```
i.e. it reuses the `Version` variable to hold a **file path**, not a version number, once
resolved — a `grep`-chain filter to exclude the `-javadoc.jar`, the shaded/`-original.jar`
pre-shade jar, and anything with `lib` in the name. If a build ever produces more than one
jar matching all four `grep`s, this silently picks whichever line `find` lists last (no `wc -l`
guard), so a stale second SNAPSHOT jar left in `target/` from a previous build is a real failure
mode here — `mvn clean` before relying on this.

Otherwise it just runs the shipped `Whydah-CRMService.jar` (a hardcoded filename, not
versioned).

## `scripts/update-service.sh` (repo copy)

A standalone, runnable-as-is script (`A=Whydah-CRMService`, `V=SNAPSHOT` hardcoded at the top)
that:
1. Resolves the latest SNAPSHOT build number from Cantara's Nexus (`mvnrepo.cantara.no`) by
   `curl`-ing `maven-metadata.xml` twice — once under the artifact dir for the `<version>`, once
   under the resolved version dir for the `<value>` (the timestamped SNAPSHOT build qualifier) —
   both scraped with `grep`/`sed`, not an XML parser.
2. `wget`s the resolved jar as `$JARFILE`, then `ln -s` to a stable `Whydah-CRMService.jar`
   symlink name, unlinking first if it already exists.
3. Prunes old jars, keeping only the newest 4 plus the symlink target:
   ```bash
   ls $jar -A1t | tail -n +6 | xargs rm
   ```
   (`-A1t`: all-but-`.`/`..`, one-per-line, time-sorted newest-first; `tail -n +6` skips the
   first 5 lines — i.e. keeps 4 real jars **plus** whatever line `ls` gives the symlink, not
   literally "4 jars"). If you're ever touching retention count, that `+6` is the number to
   change, and remember the symlink itself occupies one of those "kept" slots in the `ls` output.

This file assumes the `V=SNAPSHOT` / Nexus-SNAPSHOT-metadata path is the only one actually
exercised in practice — the `else` branch (pinned release version `$V`) builds a URL still
pointed at the `snapshots` repository path (`.../content/repositories/snapshots/...`), which is
almost certainly a copy-paste bug if a pinned release build is ever attempted through this
script, since a real release wouldn't live under the snapshots repo. Don't assume the non-SNAPSHOT
branch has been exercised/validated — treat it as unverified if asked to script a pinned deploy.

## `scripts/db_init.txt`

Not a script (no shebang, not executable) — a copy-pasteable runbook: `DROP ROLE`/`CREATE ROLE
crmadmin ... NOINHERIT, CREATEDB`, then `DROP DATABASE`/`CREATE DATABASE crmservice OWNER
crmadmin`, followed by commented-out `yum install postgresql*` + `service postgresql initdb`
lines for Amazon Linux. This is the manual counterpart to the Flyway migrations under
`src/main/resources/db/migration/postgresql/` — those migrations assume the `crmservice`
database and `crmadmin` role already exist; `db_init.txt` is how that precondition gets met on a
fresh VM, by hand, before Flyway ever runs.

## Why this is a separate skill

The three other local skills here (`whydah-crmservice-api-routing`,
`whydah-crmservice-customer-data-storage`, `whydah-crmservice-security-model`) and the global
`whydah-support-services`/`cantara-whydah`/`whydah-sts-development`/`whydah-sdk-development`
skills cover build mechanics, API/data/security internals, and cross-service patterns. None of
them walk through what actually happens when these four files run — the OS-user provisioning
model, the live download of a template from a *different* repo at provision time, the Nexus
SNAPSHOT-metadata scraping, or the committed duplicate-paste bug in `create-service.sh`. This
skill is the ops/deployment layer specifically, and it's worth knowing before writing any
container/K8s deployment artifact for this repo that it would be a net-new thing, not an
alternative to something already documented.
