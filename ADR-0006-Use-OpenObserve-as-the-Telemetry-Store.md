# Use OpenObserve as the telemetry store

- **Status:** proposed
- **Date:** 2026-12-11
- **Decision-makers:** Kerry Hatcher
- **Consulted:** None
- **Informed:** Zorva contributors

## Context and Problem Statement

The Zorva server must keep device metrics and logs for some days, and it
must search them quickly (see
[RFC-0004](RFC-0004-Device-Telemetry-Metrics-and-Log-Search)). The
server keeps all other data in PostgreSQL. Which store must keep the
telemetry data?

## Decision Drivers

* A small administrator can self-host the store with the
  Compose or Quadlet files, on one small machine.
* The store must accept OpenTelemetry data.
* The store must give full-text log search and time-series queries.
* The license must be compatible with the AGPL-3.0-only server.
* Disk use must stay low for a fleet of 5 to 200 devices.

## Considered Options

* OpenObserve
* PostgreSQL (the existing server database)
* Grafana Loki and Prometheus
* OpenSearch

## Decision Outcome

Chosen option: "OpenObserve", because it is one process that accepts
OTLP, stores logs and metrics in compressed files, and gives SQL and
full-text search, with a license that the server zone permits.

### Consequences

* Good, because one container gives storage for logs and metrics.
* Good, because the Zorva API can make all queries with one SQL search
  endpoint.
* Good, because the console does not change if the project replaces the
  store in the future. The console calls only the Zorva API.
* Bad, because the open source edition has no roles. Each credential can
  read and delete all data. Thus, the store must stay private to the
  Zorva server.
* Bad, because the deployment has one more container, one more volume and
  one more secret.
* Bad, because the project depends on the release plan of a single
  vendor. The OTLP data format lowers this risk.

### Confirmation

* The Compose and Quadlet files start OpenObserve with a pinned image
  version, a named volume and no published port.
* A CI integration test starts OpenObserve, sends one metric batch and
  one log batch through `zorva-server`, and reads them back through the
  Zorva API.

## Pros and Cons of the Options

### OpenObserve

* Good, because it accepts OTLP logs over HTTP.
* Good, because it keeps data in compressed Parquet files.
* Good, because it has `match_all` full-text search in SQL.
* Neutral, because the documentation does not show the OTLP metrics path.
  A spike must confirm it.
* Bad, because RBAC is only in the enterprise edition.

### PostgreSQL (the existing server database)

* Good, because the server uses it at this time. There is no new container.
* Bad, because log volume makes the primary database large and slow.
* Bad, because full-text log search and time-series roll-up need manual
  tables, indexes and retention jobs.
* Bad, because a large log load can make device sync slow.

### Grafana Loki and Prometheus

* Good, because many administrators know the two products, and the two accept OTLP.
* Bad, because they are two or more services to deploy and to keep
  current.
* Bad, because Loki is AGPL-3.0 and Prometheus is Apache-2.0. This is
  permitted, but it adds two upstream projects.
* Bad, because Loki search uses LogQL. The server must use two query
  languages.

### OpenSearch

* Good, because it has strong full-text search.
* Bad, because it needs a JVM and a large quantity of memory.
* Bad, because it is too large for a small office server.

## More Information

* [Research: device telemetry and OpenObserve](Research-Device-Telemetry-and-OpenObserve)
* [ADR-0005: Send device telemetry over the management connection](ADR-0005-Send-Device-Telemetry-over-the-Management-Connection)
* [RFC-0004: Device telemetry, metrics and log search](RFC-0004-Device-Telemetry-Metrics-and-Log-Search)
* OpenObserve repository: <https://github.com/openobserve/openobserve>
* Examine this decision again if the OpenObserve license changes, or if
  the OTLP metrics spike fails.
