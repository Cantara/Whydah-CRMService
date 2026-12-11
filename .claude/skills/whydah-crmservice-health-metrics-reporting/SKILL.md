---
name: whydah-crmservice-health-metrics-reporting
description: Documents CRMService's two unrelated health probes (GetHealthHandler's STS-connectivity check at /crmservice/health vs. the ratpack-native CustomerHealthCheck stub behind /crmservice/admin/health/:name?), the admin/metrics websocket's dead metrics registry, and the ValueReporter MonitorReporter.reportActivity calls that push crmUserCreated/Updated/Deleted events to Whydah-StatisticsService. Use this when wiring monitoring/alerting/uptime checks against this service, adding a new health check, or tracing why a customer create/update/delete isn't showing up in StatisticsService.
---

# CRMService health, metrics and StatisticsService reporting

CRMService exposes three separate "is it working" surfaces that look related but check
completely different things. Picking the wrong one for a monitor gives false confidence.

## 1. Two unrelated health endpoints

**`GET /crmservice/health`** → `GetHealthHandler`
(`src/main/java/net/whydah/crmservice/health/GetHealthHandler.java`, bound via `HealthModule`).
This is NOT under `/admin` — it's a top-level sibling of `:apptokenId/:userTokenId/`. It checks
**STS connectivity**, not CRMService's own health: it calls
`tokenServiceClient.getWAS().getActiveApplicationTokenId()`,
`.checkActiveSession()`, `.hasApplicationMetaData()` and `.getDefcon()`, and returns a hand-built
JSON string with those plus `Version` (read from
`/META-INF/maven/net.whydah.service/Whydah-CRMService/pom.properties` on the classpath, falling
back to `"(DEV VERSION)"`) and uptime via `WhydahUtil.getRunningSince()`.
Gotcha: the whole STS lookup is wrapped in a `try { ... } catch (Exception e) {}` with an
**empty catch body** — any STS failure silently falls through to a minimal
`{"Status":"OK","Version":...,"DEFCON":""}` response. This endpoint returns HTTP 200 and
`"Status": "OK"` even when STS is unreachable; don't treat a 200 here as proof STS is up —
read the `hasApplicationToken`/`hasApplicationsMetadata`/`DEFCON` fields instead.

**`GET /crmservice/admin/health/:name?`** → Ratpack's own `ratpack.health.HealthCheckHandler`,
wired in `Main.applicationChain()`'s `.prefix("admin", ...)` block. This runs every Guice-bound
`ratpack.health.HealthCheck`. Right now there is exactly **one**:
`CustomerHealthCheck` (`src/main/java/net/whydah/crmservice/customer/CustomerHealthCheck.java`),
bound via plain `bind(CustomerHealthCheck.class)` in `CustomerModule` — no multibinder needed,
Ratpack's registry discovers it by type. Its `check()` method is:
```java
return Promise.value(HealthCheck.Result.healthy());
```
It is **unconditionally healthy** — it never touches the DB, Hazelcast, or anything else. It
exists to prove the Ratpack health-check wiring itself works, not to detect a real outage. Its
reported name comes from the `healthcheck.customer.id` property
(`crmservice.properties`: `"Whydah-CRMService healthcheck"`), so hitting
`/crmservice/admin/health/Whydah-CRMService%20healthcheck` returns just that one check; the
bare `/crmservice/admin/health` form lists all of them (currently the same one).

**Takeaway**: if you need a probe that actually detects "customer DB is unreachable," neither
endpoint does that today — `/health` only reflects STS, `/admin/health` is a no-op stub. Adding
a real dependency check means writing a second `HealthCheck` implementation and binding it
alongside `CustomerHealthCheck` in `CustomerModule`.

## 2. `/crmservice/admin/metrics` is wired to a disabled metrics module

`Main.applicationChain()` also mounts `chain.get("metrics", new MetricsWebsocketBroadcastHandler())`
(`ratpack.dropwizard.metrics.MetricsWebsocketBroadcastHandler`) under `/admin`. This broadcasts
whatever is in Ratpack's Dropwizard `MetricRegistry` over a websocket — but in this codebase the
module that would populate that registry is commented out in `Main.java`:
```java
//.moduleConfig(DropwizardMetricsModule.class, new DropwizardMetricsConfig()
//                .jmx(jmxConfig -> jmxConfig.enable(true))
//                .jvmMetrics(true)
//                .webSocket(websocketConfig -> { })
//)
```
and the one handler that would have incremented a custom counter is also a no-op:
```java
private static Handler requestCountMetricsHandler() {
    return ctx -> {
        //MetricRegistry metricRegistry = ctx.get(MetricRegistry.class);
        //metricRegistry.counter("request-count").inc();
        ctx.next();
    };
}
```
Both call sites of `requestCountMetricsHandler()` (the root chain and `applicationChain()`) just
call `ctx.next()`. Net effect: the `/admin/metrics` route exists and will accept a websocket
connection, but there's no `DropwizardMetricsModule` bound to feed it JVM/request metrics — don't
assume this endpoint is a working metrics source without first re-enabling that module config.

## 3. StatisticsService reporting via ValueReporter

Customer mutations are reported to **Whydah-StatisticsService** (named in the
`valuereporter.host`/`port` comment in `crmservice.properties`: `# Valuereporter - Whydah
statisticsService`) using the `org.valuereporter:valuereporter-agent:1.10.23` library
(external dependency — its classes aren't in this repo, only `pom.xml`).

Three call sites, one pattern each, all in `src/main/java/net/whydah/crmservice/customer/`:

| Handler | Event name | Fires on |
|---|---|---|
| `CreateCustomerHandler` | `crmUserCreated` | after `customerRepository.createCustomer(...)` succeeds in the `.then()` block |
| `UpdateCustomerHandler` | `crmUserUpdated` | only when `affectedRows == 1` |
| `DeleteCustomerHandler` | `crmUserDeleted` | only when `affectedRows == 1` |

Each builds a `CRMSessionObservedActivity` (`src/main/java/net/whydah/crmservice/util/
CRMSessionObservedActivity.java`, extends `org.valuereporter.activity.ObservedActivity`) with
`(customerRef, "<event>", Authentication.getAuthenticatedUser().getUid())`, which populates three
map keys: `crmid` (the customerRef), `crmsessionfunction` (the event name), and
`applicationtokenid` (actually holds the **uid**, not an app token — the constructor parameter
name is misleading, don't trust it literally). Despite the name
`CRMSessionObservedActivity.USER_SESSION_ACTIVITY = "crmSession"`, the base activity type string
passed to `super(...)` is always `"crmSession"` regardless of which of the three events fired —
only the `crmsessionfunction` field distinguishes create/update/delete.

The actual send is a static call: `MonitorReporter.reportActivity(observedActivity)` — fire and
forget, no return value checked, no error handling at the call site in any of the three handlers.

### Where the background sender comes from

`ReporterModule` (`src/main/java/net/whydah/crmservice/util/ReporterModule.java`) is bound in
`Main.java` alongside the other modules. Its only `@Provides` method starts two daemon-ish
threads and returns an unqualified `String`:
```java
new Thread(ObservedActivityDistributer.getInstance(reporterHost, reporterPort, prefix, cacheSize, forwardInterval)).start();
new Thread(new HttpObservationDistributer(reporterHost, reporterPort, prefix)).start();
return "reporterClient started";
```
reading `valuereporter.host` / `valuereporter.port` / `applicationname` (used as the `prefix`) /
`valuereporter.activity.batchsize` / `valuereporter.activity.postintervalms` from
`crmservice.properties` (defaults: `localhost`, `4901`, batch size `500`, flush interval
`10000`ms). **Gotcha to verify if you touch this**: the `@Provides String` binding has no
`@Named`/qualifier and nothing in this repo visibly `@Inject`s a bare `String` — so whether this
method (and therefore the two forwarder threads) actually runs depends on Guice/Ratpack's
binding eagerness (e.g. `Stage.PRODUCTION` eager singleton instantiation) rather than on any
explicit call site in this codebase. This wasn't traced further here; if events silently never
reach StatisticsService, confirm first whether `reporterClient(...)` is actually being invoked
at startup before suspecting the three handler call sites.
