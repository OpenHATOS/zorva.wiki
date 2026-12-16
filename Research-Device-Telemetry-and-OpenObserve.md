# Research: device telemetry and OpenObserve

- **Date:** 2026-12-11
- **Related:** [RFC-0004](RFC-0004-Device-Telemetry-Metrics-and-Log-Search),
  [ADR-0005](ADR-0005-Send-Device-Telemetry-over-the-Management-Connection),
  [ADR-0006](ADR-0006-Use-OpenObserve-as-the-Telemetry-Store),
  [Device telemetry implementation plan](Plan-Device-Telemetry)

This page records the research for device telemetry in Zorva. The feature
sends metrics and logs from enrolled devices to the Zorva server. An
administrator then reads the data in the Zorva console.

## 1. Problem

The administrator of a small fleet must know when a device has a problem.
Typical questions are:

- Is the disk of this laptop almost full?
- Is the CPU or the memory of this device always at its limit?
- Why did a service on this device stop yesterday?

Today the console shows inventory, check results and protection events.
It does not show resource use. It does not show system logs. The
administrator must connect to the device to get this data.

## 2. Current state of the Zorva code

These facts come from the code on `main` at commit `46e7dbc`.

| Area | Current state | File |
|------|---------------|------|
| Device connection | The agent sends `POST /api/v1/sync` to the server over mutual TLS. The device certificate identifies the device. | `client/crates/zorva-agent/src/lib.rs` (`perform_sync`) |
| Offline queue | The agent keeps protection events on disk. It removes them when the server sends `protection_events_ack`. | `client/crates/zorva-agent/src/lib.rs` (`pending_protection_events`) |
| Policy | The server sends a signed `DeviceSpec` in `SyncResponse`. `ProtectionPolicy.report_events` lets an administrator stop event upload. | `client/crates/zorva-core/src/lib.rs`, `policy.rs` |
| Mesh | The server coordinates the `WireGuard` mesh. The server is not a mesh peer. | `server/crates/zorva-server/src/mesh.rs` |
| Admin roles | `Owner`, `Admin` and `Viewer`. Only `Owner` and `Admin` can change state. | `client/crates/zorva-core/src/auth.rs` |
| Audit | `record_admin_audit` writes administrator actions to the audit log. | `server/crates/zorva-server/src/admin_auth.rs` |
| Console | Nuxt 4 and Vue 3. The device page is `pages/devices/[id].vue`. It has no chart library. | `server/console/` |
| Deployment | Compose, Quadlet, Helm and RPM. Compose and Quadlet start PostgreSQL and `zorva-server` on one private network. | `server/deploy/` |

## 3. OpenTelemetry

OpenTelemetry (OTel) is a vendor-neutral standard for metrics, logs and
traces. The wire protocol is OTLP. OTLP/HTTP sends Protobuf or JSON
bodies to `/v1/metrics`, `/v1/logs` and `/v1/traces`.

The OTel semantic conventions give standard names for host metrics. The
OpenTelemetry Collector `hostmetrics` receiver uses these names. Zorva
uses the same names, so that other OTel tools can read the data.

| Metric | Type | Unit | Attributes |
|--------|------|------|------------|
| `system.cpu.utilization` | gauge | 1 | none (all CPUs) |
| `system.memory.usage` | gauge | By | `system.memory.state` |
| `system.memory.utilization` | gauge | 1 | `system.memory.state` |
| `system.paging.usage` | gauge | By | `system.paging.state` |
| `system.filesystem.usage` | gauge | By | `system.device`, `system.filesystem.mountpoint`, `system.filesystem.state` |
| `system.filesystem.utilization` | gauge | 1 | `system.device`, `system.filesystem.mountpoint` |
| `system.cpu.load_average.1m`, `.5m`, `.15m` | gauge | 1 | none |
| `system.network.io` | counter | By | `network.interface.name`, `network.io.direction` |
| `system.uptime` | gauge | s | none |

### Rust crates for the client

The client is MIT OR Apache-2.0. Each new client crate must have a license
that `client/deny.toml` permits.

| Crate | Use | License | Result |
|-------|-----|---------|--------|
| `opentelemetry-proto` | OTLP Protobuf types | Apache-2.0 | Permitted |
| `prost` | Protobuf encoder | Apache-2.0 | Permitted |
| `sysinfo` | CPU, memory, disk, network and load values | MIT | Permitted |
| `flate2` | gzip compression | MIT OR Apache-2.0 | Permitted. The client workspace uses it at this time. |

The `systemd` crate (journal API) is LGPL-2.1-or-later. `client/deny.toml`
does not permit LGPL. Thus, the agent reads the journal with the
`journalctl --output=json` command. The `journalctl` cursor lets the
agent continue after a restart without lost or duplicate records.

## 4. OpenObserve

OpenObserve (O2) is a store and search engine for logs, metrics and
traces. It is one Rust binary. It keeps data in Parquet files on local
disk or in object storage.

The facts below come from the OpenObserve documentation and repository
on 2026-12-11.

| Item | Fact | Source |
|------|------|--------|
| License | Open source edition: AGPL-3.0. Enterprise edition: commercial license. | [Repository](https://github.com/openobserve/openobserve), [license blog](https://openobserve.ai/blog/what-are-apache-gpl-and-agpl-licenses-and-why-openobserve-moved-from-apache-to-agpl.md) |
| Latest release | `v1.3.0-rc1` (release candidate) | [Releases](https://github.com/openobserve/openobserve/releases/latest) |
| Single node | `ZO_LOCAL_MODE=true` (default) | [Environment variables](https://openobserve.ai/docs/environment-variables/) |
| Ports | `ZO_HTTP_PORT` 5080, `ZO_GRPC_PORT` 5081 | Same |
| Data folder | `ZO_DATA_DIR`, default `./data/openobserve/` | Same |
| Retention | `ZO_COMPACT_DATA_RETENTION_DAYS`, default 3650, minimum 3 | Same |
| First user | `ZO_ROOT_USER_EMAIL`, `ZO_ROOT_USER_PASSWORD` | Same |
| Log ingest | `POST /api/{org}/v1/logs`, Protobuf or JSON, header `stream-name` | [OTLP logs](https://openobserve.ai/docs/reference/api/ingestion/logs/otlp/) |
| Metric ingest | The documentation does not show the OTLP metrics path. It shows Prometheus remote write at `POST /api/{org}/prometheus/api/v1/write` and a JSON ingest path. | [Metrics ingestion](https://openobserve.ai/docs/reference/api/ingestion/metrics/) |
| Authentication | HTTP Basic for each API call | [API reference](https://openobserve.ai/docs/reference/api/) |
| Search | `POST /api/{org}/_search` with `query.sql`, `query.start_time` and `query.end_time` (microseconds), `query.from`, `query.size` | [Search API](https://openobserve.ai/docs/reference/api/search/) |
| Full-text search | `match_all('text')` and `str_match(field, 'text')` | Same |
| PromQL query | The README says that PromQL is available. The documentation does not show the HTTP path. | [Repository](https://github.com/openobserve/openobserve) |
| Access control | RBAC is only in the enterprise edition. In the open source edition, all users and service accounts have full access. | [RBAC](https://openobserve.ai/docs/user-guide/identity-and-access-management/role-based-access-control/) |

### Results for Zorva

1. **O2 must be a private back end.** The open source edition has no
   roles. Each credential can read and delete all data. Thus, only the
   Zorva server can have an O2 credential. Devices and administrators
   must not connect to O2.
2. **The license is compatible with the server zone.** The server is
   AGPL-3.0-only. Zorva starts O2 as a different process and calls its
   HTTP API. No client crate uses O2 code.
3. **O2 is not a library.** "Embed" means that Zorva ships and starts an
   O2 container next to `zorva-server`, on the same private network.
4. **SQL search is the documented query path.** The Zorva server makes
   all metric and log queries with `/_search`. PromQL is not necessary.
5. **The metric ingest path accepts OTLP.** The v1.2.0 spike confirmed
   `POST /api/default/v1/metrics` with OTLP Protobuf. It returned HTTP 200
   with an empty Protobuf body.

### OpenObserve v1.2.0 spike

On 2026-12-16, a local O2 v1.2.0 container received synthetic metrics and
logs. The image was `public.ecr.aws/zinclabs/openobserve:v1.2.0`, with
manifest digest `sha256:896361d533cac56ef346d940b1ddd6664e04d5f9606bd80b4a2e28069a33020e`.
The [v1.2.0 release](https://github.com/openobserve/openobserve/releases/tag/v1.2.0)
is the stable version selected for the deployment.

The OTLP metrics endpoint returned HTTP 200. O2 made the stream
`system_cpu_utilization`. The record had the columns `zorva_device_id`,
`value`, `cpu`, `host_name` and `_timestamp`.

The OTLP logs endpoint returned HTTP 200 with the `stream-name: device_logs`
header. The log record had the columns `zorva_device_id`, `body`, `host_name`
and `_timestamp`. The `_search` endpoint returned the test records.
`histogram(_timestamp, '5 minutes')` and `match_all('searchable')` returned
the expected test results.

The container started with `ZO_COMPACT_DATA_RETENTION_DAYS=14`. The
[v1.2.0 configuration source](https://github.com/openobserve/openobserve/blob/v1.2.0/src/config/src/config.rs)
defines that variable. This test did not wait 14 days to check deletion.
The root email needs a domain with a dot. The root password needs lowercase,
uppercase, numeric and special characters.

The [fixtures](https://github.com/OpenHATOS/zorva/tree/main/server/crates/zorva-server/tests/fixtures/o2)
contain synthetic data. The ingest fixture is an HTTP response envelope,
not a JSON response body from O2.

## 5. Transport: WireGuard or the management connection

The first request was to send telemetry "over WireGuard". The server is
not a mesh peer today. Two transports are possible:

| Transport | Advantages | Disadvantages |
|-----------|------------|---------------|
| Existing mutual TLS connection | Encryption and device identity are in place at this time. It operates on devices with the mesh turned off. No new network permissions. | Telemetry and sync use the same server port. |
| `WireGuard` mesh, server as a peer | All device traffic can use one tunnel. | The server must have a `WireGuard` interface and `NET_ADMIN`. Devices without the mesh cannot send telemetry. The server must map overlay IP addresses to devices. |

The maintainer selected the mutual TLS connection on 2026-12-11. See
[ADR-0005](ADR-0005-Send-Device-Telemetry-over-the-Management-Connection).

## 6. Prior art

| Product | Model | Good | Bad |
|---------|-------|------|-----|
| Microsoft Intune with Azure Monitor | The agent sends data to a cloud workspace. | One console for policy and health. | Cloud only. Extra cost for each GB. |
| Fleet with osquery | The agent sends query results to the Fleet server. Logs go to an external system. | Open source. Strong inventory. | Log search needs a separate product. |
| Wazuh | The agent sends logs to a manager. An OpenSearch cluster stores them. | Open source. Security rules on logs. | OpenSearch is large for a small office. |
| Netdata | An agent on each host. An optional parent node collects data. | Very good host charts. | Separate from device management. |
| OpenTelemetry Collector with `hostmetrics` and `journald` receivers | A general collector. | Standard. Many exporters. | A second daemon on each device. The `journald` receiver needs CGO and `journalctl`. |

Zorva takes these lessons:

- Keep health data and device management in one console.
- Do not add a second daemon to each device. The agent is a privileged service at this
  time.
- Use standard OTel names, so that an administrator can export the data
  to other tools in the future.

## 7. Privacy

System logs can contain personal data, for example user names, file
names, Wi-Fi network names and messages from desktop applications. The
mission requires that a managed device show what it sends. The design in
RFC-0004 does these things:

- Telemetry is off until an administrator turns it on in policy.
- The agent does not send user session logs by default.
- The device user can read the telemetry settings with `zorva telemetry`.
- Only `Owner` and `Admin` roles can search logs. The server records each
  log search in the audit log.
