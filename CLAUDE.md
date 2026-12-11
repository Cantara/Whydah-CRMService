# Whydah-CRMService

CRM API for Whydah customer entities, kept separate from user identities ("user != customer").
CRUD on customers, plus profile-image storage and phone/email verification. Feel free to fork
and adjust the implementation to suit your own CRM application — this is deliberately a simple,
standalone reference implementation, not a one-size-fits-all CRM.

## Tech stack

- Java 21, Ratpack 1.9, Maven, Guice
- Flyway migrations + Postgres
- Hazelcast (in-memory verification cache)
- Whydah-Java-SDK — the domain model (`Customer`, `EmailAddress`, `PhoneNumber`,
  `DeliveryAddress`) is defined in that SDK (`net.whydah.sso.extensions.crmcustomer.types.*`),
  not in this repo.

## Entry point & running it

- `net.whydah.crmservice.Main`, context root `/crmservice`, port `12121`
- Build: `mvn clean install`
- Test: `mvn test`
- Run: `java -jar target/Whydah-CRMService-*.jar`

## Two things that will burn you if you don't know them

1. **Tests are currently `@Ignore`d.** A green `mvn test` is not a correctness signal for HTTP
   routes, request/response wiring, or Flyway migrations — see the testing-debt skill below.
2. **Most of this repo's git history is automated**: Renovate dependency bumps paired with
   maven-release-plugin release commits, not feature work. Don't read commit-count/frequency as
   a signal of active feature development.

## Skills

See `.claude/skills/` for 18 topic-specific deep-dive skills covering this repo. Read the
relevant one before touching the area it covers rather than re-deriving it from scratch.

**API / security**
- `whydah-crmservice-api-routing` — the real Ratpack route tree in `Main.java`
- `whydah-crmservice-security-model` — auth model and the missing-`return`-after-401 footgun
- `whydah-crmservice-customer-id-resolution` — `CreateCustomerHandler.getCorrectID()` precedence
- `whydah-crmservice-external-domain-model` — why `Customer`/etc. live in the SDK, not here

**Storage**
- `whydah-crmservice-customer-data-storage` — `customers` table as a JSON blob
- `whydah-crmservice-profile-image-storage` — separate `profileimages` table, no FK
- `whydah-crmservice-db-migrations` — Flyway mechanics and failure-swallowing

**Verification**
- `whydah-crmservice-email-verification`
- `whydah-crmservice-phone-verification`
- `whydah-crmservice-verification-cache-hazelcast` — shared in-memory cache behind both

**Build / release**
- `whydah-crmservice-build-packaging` — three coexisting package-phase artifact mechanisms
- `whydah-crmservice-dependency-pinning` — netty-bom pin, Renovate-driven history
- `whydah-crmservice-release-process` — maven-release-plugin commit-pair convention
- `whydah-crmservice-testing-debt` — what `mvn test` actually covers (see above)

**Ops / config**
- `whydah-crmservice-config-system` — Constretto/Guice config wiring, `@Named` injection
- `whydah-crmservice-health-metrics-reporting` — the two unrelated health endpoints
- `whydah-crmservice-vm-deployment-scripts` — plain-VM deploy, no Docker/K8s here
- `whydah-crmservice-knowledge-yaml-drift` — see note below

## knowledge.yaml

`knowledge.yaml` (the KCP manifest at the repo root) is known to drift from the real source
tree and `pom.xml` — wrong unit path, a stale version, and unit names with no matching code.
Don't trust it blindly for routing; read the actual `pom.xml`/source instead, or see the
`whydah-crmservice-knowledge-yaml-drift` skill for the specifics and how to fix it properly.
