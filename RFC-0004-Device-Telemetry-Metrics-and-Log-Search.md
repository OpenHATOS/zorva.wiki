# RFC-0004: Device telemetry, metrics and log search

- **Status:** implemented
- **Date:** 2026-12-11
- **Authors:** Kerry Hatcher, Claude
- **Reviewers:** None at this time
- **PRD:** None
- **Target milestones:** [Telemetry 1: Pipeline and metrics](https://github.com/OpenHATOS/zorva/milestone/6), [Telemetry 2: Log search](https://github.com/OpenHATOS/zorva/milestone/7), [Telemetry 3: Hardening and release](https://github.com/OpenHATOS/zorva/milestone/8)
- **Tracking issues:** [#44 Epic: Device telemetry, health metrics and log search](https://github.com/OpenHATOS/zorva/issues/44)
- **Background research:** [Research: device telemetry and OpenObserve](Research-Device-Telemetry-and-OpenObserve), [ADR-0005](ADR-0005-Send-Device-Telemetry-over-the-Management-Connection), [ADR-0006](ADR-0006-Use-OpenObserve-as-the-Telemetry-Store)

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

The Zorva agent collects host metrics and system logs in the
OpenTelemetry (OTel) format. The agent sends them to the Zorva server
over the existing mutual TLS connection. The server sets the device
identity on each record and forwards the data to an OpenObserve (O2)
container on a private network. The console shows the CPU, memory, swap,
disk, load and uptime of each device. The console also lets an
administrator search the logs of one device. The console calls only the
Zorva API. The Zorva API calls O2. Telemetry is off until an
administrator turns it on in policy.

## 2. Motivation

An administrator of a small fleet must find device problems quickly.
Examples:

- A laptop disk is almost full, and updates stop.
- A device is slow because memory is always at its limit.
- A service stopped yesterday, and the administrator must find why.

Today the administrator must connect to the device to get this data.
Small administrators do not have a different monitoring system. Zorva
has a trusted, encrypted connection to each device at this time. Thus, Zorva
can give this data with no new network setup.

## 3. Goals and non-goals

### Goals

- Show current and previous CPU, memory, swap, disk, load and uptime values
  for each enrolled device in the console.
- Let an administrator search the system logs of one device by text,
  time range, priority and systemd unit.
- Use the device certificate as the only source of device identity.
- Keep O2 private. Only the Zorva server can connect to it.
- Keep telemetry on disk when the device is offline, with a size limit.
- Show the device user what the agent sends.
- Ship O2 in the Compose, Quadlet and Helm deployments.

### Non-goals

- **Traces and application monitoring.** Devices are not servers with
  instrumented applications. A subsequent RFC can add them.
- **Alerts on metrics or log patterns.** This RFC stores and shows data.
  Alert rules are future work (section 14).
- **Search across many devices at one time.** The first version searches
  one device. Fleet-wide search has a higher privacy risk.
- **Access to the O2 user interface.** The O2 open source edition
  has no roles. Thus, Zorva does not give access to it.
- **Telemetry over the `WireGuard` mesh.** See ADR-0005.
- **macOS and Windows collection.** The first version supports Linux
  (Fedora). The design uses `sysinfo`, which supports other platforms.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0004-R1 | The agent SHALL NOT collect or send telemetry unless the active signed policy turns it on. | Mission: transparency |
| RFC-0004-R2 | While metrics are on in policy, the agent SHALL collect the metrics in section 6.3 at the policy interval. | Goal 1 |
| RFC-0004-R3 | While logs are on in policy, the agent SHALL collect journal records at or above the policy priority. | Goal 2 |
| RFC-0004-R4 | While `logs.include_user_sessions` is false, the agent SHALL NOT collect a journal record that has a user-session attribute, has a `_UID` of 1000 or more, or has no `_UID` unless its transport is `kernel`. | Privacy |
| RFC-0004-R5 | When the agent cannot deliver a batch, the agent SHALL keep the batch in the on-disk spool. | Mission: offline |
| RFC-0004-R6 | If the spool is larger than its size limit, then the agent SHALL delete the oldest batches first and SHALL count the deleted records. | Goal 5 |
| RFC-0004-R7 | When the agent sends telemetry, the agent SHALL use the enrolled device certificate on the management connection. | ADR-0005 |
| RFC-0004-R8 | When the server receives a telemetry batch, the server SHALL verify the device certificate and SHALL reject a revoked or unknown device. | ADR-0005 |
| RFC-0004-R9 | When the server receives a telemetry batch, the server SHALL replace all `zorva.*` resource attributes with values from the verified device record. | Goal 3 |
| RFC-0004-R10 | If the policy of the device does not turn on the signal in a batch, then the server SHALL reject the batch. | RFC-0004-R1 |
| RFC-0004-R11 | If a batch is larger than the size limit or the device sends more than the rate limit, then the server SHALL reject the batch with HTTP 413 or 429. | Availability of sync |
| RFC-0004-R12 | The server SHALL be the only component with an O2 credential. | ADR-0006 |
| RFC-0004-R13 | The deployment files SHALL NOT publish an O2 port outside the private container network. | ADR-0006 |
| RFC-0004-R14 | When an administrator requests metrics for a device, the server SHALL return only the records of that device. | Goal 1 |
| RFC-0004-R15 | When an administrator searches logs, the server SHALL make the O2 query from structured parameters and SHALL NOT accept SQL from the client. | Security |
| RFC-0004-R16 | The server SHALL permit log search only for the `Owner` and `Admin` roles. | Privacy |
| RFC-0004-R17 | When an administrator searches logs, the server SHALL write an audit event with the actor, the device and the search text. | Privacy |
| RFC-0004-R18 | The server SHALL permit metric queries for the `Owner`, `Admin` and `Viewer` roles. | Goal 1 |
| RFC-0004-R19 | While O2 is not configured or not reachable, the server SHALL continue all other functions and SHALL report telemetry as unavailable. | Self-hosting |
| RFC-0004-R20 | The agent SHALL show the active telemetry settings, the last upload time and the spool size through `zorva telemetry` and `zorva status`. | Mission: transparency |
| RFC-0004-R21 | Where the device is not enrolled, `zorva telemetry metrics` SHALL show the current local metric values without a server. | Mission: client alone |
| RFC-0004-R22 | The agent SHOULD limit each log record body to 8 KiB. | Cost |
| RFC-0004-R23 | The deployment files SHOULD set O2 data retention to 14 days by default. | Disk use |

## 5. Guide-level explanation

### 5.1 Administrator: turn on telemetry

1. Open the device page in the console.
2. Open the **Telemetry settings** section.
3. Select **Send health metrics**. The default interval is 60 seconds.
4. Select **Send system logs** if necessary. The default minimum priority
   is `info`.
5. Select **Save**.

To change many devices at one time, select the devices on the fleet page,
then select **Telemetry settings**. The console applies the same settings
to each selected device.

The console applies bulk changes to one device at a time. It reports failed
devices and keeps them selected. A device can use group settings or an
explicit device override. An override with both signals off disables telemetry
for that device. The console shows that log collection is not yet available.

The console shows this note below the log setting:

> System logs can contain user names and file names. Zorva does not send
> logs from user sessions unless you turn on "Include user session logs".
> The device user can see these settings.

If O2 is not configured, the console shows:

> Telemetry is not available. The server has no telemetry store. See
> "Set up device health and logs" in the administrator guide.

### 5.2 Administrator: device health

The device page has a **Health** section.

```
Health                                     Range: [1 h] [24 h] [7 d]
┌──────────┬──────────┬──────────┬──────────┬──────────┬──────────┐
│ CPU      │ Memory   │ Swap     │ Disk  /  │ Load 1m  │ Uptime   │
│ 23 %     │ 61 %     │ 2 %      │ 88 % ⚠   │ 0.84     │ 3 d 4 h  │
└──────────┴──────────┴──────────┴──────────┴──────────┴──────────┘
CPU %      ▁▂▂▃▅▇▅▃▂▂▁▁▂▃▂▁
Memory %   ▅▅▅▅▆▆▆▆▆▆▆▆▆▆▆▆
Disk %     /: ▇▇▇▇▇▇▇▇  /home: ▄▄▄▄▄▄▄▄
Last data: 40 seconds ago
```

A value of 85 % or more for disk or memory shows a warning mark.

The health view shows the last server receipt time. The swap tile shows a
percentage when the latest chart interval has matching used and free samples.
Otherwise, it shows the latest used swap in GiB. The console shows a separate
message when it cannot read the telemetry store.

### 5.3 Administrator: log search

The device page has a **Logs** section.

```
Logs   Search: [ failed              ]  Priority: [warning ▾]
       Unit: [ any ▾ ]  From: [2026-12-10 08:00]  To: [now]  [Search]

TIME                 PRIORITY  UNIT                 MESSAGE
2026-12-11 09:12:04  err       dnf-makecache.service  Failed to download metadata ...
2026-12-11 08:55:41  warning   NetworkManager.service ... failed to renew lease
                                                      [Load more]
```

Only `Owner` and `Admin` users see this section. Each search goes into
the audit log.

### 5.4 Device user

The Linux CLI shows the policy, collector state, queue size, queue limit and
local metrics. It also shows the last upload time. Log collection and the
desktop GUI are not yet complete.

```
$ zorva telemetry
Telemetry: on (set by your organization's policy)
  Health metrics: on, every 60 s
    CPU, memory, swap, disk use, load, network bytes, uptime
  System logs:    on, priority info and higher
    User session logs: not sent
  Last upload:    2026-12-11 09:14:02 (12 s ago)
  Waiting to send: 0.2 MiB (limit 64 MiB)

$ zorva telemetry metrics
CPU        23 %
Memory     61 %  (9.8 GiB of 16 GiB)
Swap       2 %
Disk /     88 %  (418 GiB of 476 GiB)
Load       0.84 0.71 0.66
Uptime     3 d 4 h
```

`zorva status` adds one line: `Telemetry: metrics on, logs on`. The
desktop GUI shows the same data in its status page.

`zorva telemetry metrics` also operates on a device that is not
enrolled.

### 5.5 Self-hosting administrator: set up the store

The Compose file starts an `openobserve` service. Set one more secret in
the environment file:

```
ZORVA_O2_PASSWORD=<a long random value>
```

The server finds O2 at `http://openobserve:5080`. To keep data for a
different number of days, set `ZORVA_TELEMETRY_RETENTION_DAYS` (minimum
3, default 14).

## 6. Reference-level explanation

### 6.1 Components

```
 Device                                   Server host (private network)
┌─────────────────────────────┐          ┌───────────────────────────────┐
│ zorva-agent                 │  mTLS    │ zorva-server                  │
│  telemetry::metrics ──┐     │  HTTPS   │  telemetry::ingest ──┐        │
│  telemetry::journal ──┼─►spool ──────►│  (identity, policy,   │  HTTP  │
│                       │     │ OTLP/    │   limits)            ├──────► openobserve
│  zorva telemetry (CLI)│     │ protobuf │  telemetry::query ◄──┘  Basic │  :5080 (no
└─────────────────────────────┘ gzip     │  ▲ /api/v1/devices/{id}/...   │  published
                                          │  │                            │  port)
                                          │ console (Health, Logs)       │
                                          └───────────────────────────────┘
```

| Component | Crate or folder | License zone |
|-----------|-----------------|--------------|
| Policy and status types | `client/crates/zorva-core/src/telemetry.rs` (new) | MIT OR Apache-2.0 |
| Collectors, spool, exporter | `client/crates/zorva-agent/src/telemetry/` (new) | MIT OR Apache-2.0 |
| CLI command | `client/crates/zorva-cli` | MIT OR Apache-2.0 |
| GUI status | `client/crates/eep-gui` | MIT OR Apache-2.0 |
| Ingest proxy, O2 client, query API | `server/crates/zorva-server/src/telemetry/` (new) | AGPL-3.0-only |
| Console views | `server/console/` | AGPL-3.0-only |
| O2 container | `server/deploy/` | AGPL-3.0 (upstream image) |

### 6.2 Policy schema

`DeviceSpec` gets one new field. An absent field means telemetry is off.

```rust
pub struct DeviceSpec {
    // existing fields
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub telemetry: Option<TelemetryPolicy>,
}

pub struct TelemetryPolicy {
    pub metrics: Option<MetricsPolicy>,
    pub logs: Option<LogsPolicy>,
}

pub struct MetricsPolicy {
    /// Seconds between samples. Minimum 15, maximum 3600, default 60.
    pub interval_secs: u32,
}

pub struct LogsPolicy {
    /// Lowest journal priority to send. Default `Info`.
    pub min_priority: JournalPriority, // Emerg..=Debug, serde kebab-case
    /// Default false.
    pub include_user_sessions: bool,
    /// systemd units to exclude. Maximum 64 items.
    pub exclude_units: Vec<String>,
}
```

`TelemetryPolicy::validate()` rejects values outside the limits. The
server calls it when an administrator saves a policy. The agent calls it
when it applies a signed bundle. The agent ignores an invalid telemetry
section and keeps telemetry off.

`DeviceStatus` gets `telemetry: Option<TelemetryStatus>`:

```rust
pub struct TelemetryStatus {
    pub metrics_on: bool,
    pub logs_on: bool,
    pub last_upload_at: Option<DateTime<Utc>>,
    pub spool_bytes: u64,
    pub dropped_records: u64,
    pub last_error: Option<String>,
}
```

The agent sends this in each sync. The console uses it to show "Last
data" and spool warnings.

### 6.3 Metric collection

The `telemetry::metrics` module uses the `sysinfo` crate. At each
interval it makes one OTLP `ResourceMetrics` with the metrics in the
research page, section 3. Rules:

- CPU use is the mean of all CPUs since the last sample.
- Filesystems: only real block-device mounts. The agent ignores `tmpfs`,
  `overlay`, `squashfs` and mounts below `/proc`, `/sys`, `/run` and
  `/var/lib/containers`.
- Network: physical and Wi-Fi interfaces only. The agent ignores `lo`,
  `zorva*`, `veth*`, `podman*` and `docker*` interfaces.
- Resource attributes from the agent: `host.name`, `os.type`,
  `os.version`, `service.name=zorva-agent`, `service.version`. The server
  adds `zorva.device.id` (section 6.6).

### 6.4 Log collection

The `telemetry::journal` module starts this command and reads one JSON
object on each line:

```
journalctl --output=json --all --follow --no-tail --priority=0..<N>
           [--after-cursor=<saved cursor>]
```

- If no cursor is saved, the agent starts from the current time
  (`--since=now`). It does not send past logs.
- When `include_user_sessions` is false, the agent drops a record that has
  `_SYSTEMD_USER_UNIT` or `_SYSTEMD_OWNER_UID`, has a `_UID` of 1000 or more,
  or has no `_UID` unless its transport is `kernel`. This rule also drops
  records from root processes in a login session. It keeps unattributed
  kernel records.
- The agent drops each record whose `_SYSTEMD_UNIT` is in
  `exclude_units`.
- The agent always drops records from its own service units to prevent a loop.
- The agent drops a journal JSON entry that is larger than 1 MiB and adds
  one to the dropped record count.
- Mapping: `MESSAGE` to the body (maximum 8 KiB, with the suffix
  `…[truncated]`), `PRIORITY` to `severity_number` and `severity_text`,
  `__REALTIME_TIMESTAMP` to `time_unix_nano`. Attributes:
  `systemd.unit`, `syslog.identifier`, `process.pid`, `journal.transport`.
- The agent saves `__CURSOR` of the last record in each batch only after
  it writes the batch to the spool.
- If `journalctl` stops, the agent starts it again with an exponential
  delay from 1 second to 5 minutes.
- A log policy change can discard queued logs from the previous policy.

The agent `systemd` unit needs read access to the journal. The agent
runs as root, so no group change is necessary. The SELinux module for the
agent (issue #20) must permit `journalctl` to read the journal files.

### 6.5 Spool and exporter

The Linux metrics and journal runtimes are available on supported devices.
Each metrics sample is a batch. The queue uses a durable manifest
and atomic file writes. It retains the queue when the certificate is not
available. It records partial acceptance counts from the server.

- Folder: `<state dir>/telemetry/spool/` (`/var/lib/zorva/telemetry/spool/`
  on Fedora).
- Format: one file per batch, `<seq>-<signal>.pb.gz`. Each file is a
  gzip OTLP `ExportMetricsServiceRequest` or `ExportLogsServiceRequest`.
- A batch closes after 30 seconds, or at 1 MiB of uncompressed data,
  or at 5000 log records.
- Size limit: 64 MiB in total by default (`ZORVA_TELEMETRY_SPOOL_MAX_BYTES`).
  The agent deletes the oldest files first and adds their record count to
  `dropped_records`.
- The exporter sends files in sequence order. It deletes a file only
  after an HTTP 200 response.
- HTTP 429 or 503: the agent waits for `Retry-After`, or uses an
  exponential delay from 5 seconds to 10 minutes.
- HTTP 400 or 413: the agent deletes the file, adds its records to
  `dropped_records` and writes the reason to `last_error`.
- HTTP 403: the agent stops the exporter until the next successful sync.
- When the policy turns telemetry off, the agent stops the collectors and
  deletes the spool.
- When the device unenrolls, the agent deletes the spool and the cursor.

### 6.6 Server ingest API

| Method and path | Body | Auth |
|-----------------|------|------|
| `POST /api/v1/telemetry/metrics` | OTLP `ExportMetricsServiceRequest`, `application/x-protobuf`, `Content-Encoding: gzip` | Device certificate |
| `POST /api/v1/telemetry/logs` | OTLP `ExportLogsServiceRequest`, same encoding | Device certificate |

Steps for each request:

1. Get the device from the TLS peer certificate (`require_device_tls_identity`).
2. Reject a revoked or unknown device with 403.
3. Read the active policy of the device. If the signal is off, reject
   with 403 and the problem type `telemetry-disabled`.
4. Apply limits: 4 MiB compressed body, 16 MiB after decompression, 120
   requests in each minute for each device. Reject with 413 or 429.
5. Decode the Protobuf body. Reject a body that does not decode with 400.
6. In each `Resource`, remove all `zorva.*` attributes. Add
   `zorva.device.id` and `zorva.device.hostname` from the device record.
7. Forward to O2 (section 6.7). If O2 is not configured, return 503 with
   the problem type `telemetry-unavailable`.
8. Return OTLP `Export*ServiceResponse` with HTTP 200.

O2 normalizes attribute keys. The server removes reserved `zorva` keys
from resource, scope, point, exemplar and log attributes. It then adds
the trusted resource attributes. PostgreSQL stores the request window
for all server instances. The in-memory store uses a bounded local window.

### 6.7 O2 client

Configuration from the environment:

| Variable | Default | Use |
|----------|---------|-----|
| `ZORVA_O2_URL` | none (telemetry off) | Base URL, for example `http://openobserve:5080` |
| `ZORVA_O2_ORG` | `zorva` | O2 organization |
| `ZORVA_O2_USER` | `zorva-server@localhost` | O2 root user email |
| `ZORVA_O2_PASSWORD` | none | O2 root user password |
| `ZORVA_TELEMETRY_RETENTION_DAYS` | `14` | Given to O2 as `ZO_COMPACT_DATA_RETENTION_DAYS` in the deployment files. The server shows it in the console. |

Streams:

| Signal | O2 path | Stream |
|--------|---------|--------|
| Logs | `POST /api/{org}/v1/logs`, header `stream-name: device_logs` | `device_logs` |
| Metrics | `POST /api/{org}/v1/metrics` (spike must confirm) | one stream for each metric name, made by O2 |

O2 changes dots in attribute names to underscores. Thus, queries use
`zorva_device_id`. The spike in task 1 of the plan confirms the exact
field names.

The `/readyz` endpoint of `zorva-server` does not depend on O2. A new
endpoint `GET /api/v1/telemetry/status` returns
`{ "configured": bool, "reachable": bool, "retention_days": u32 }`.

### 6.8 Server query API

| Method and path | Roles | Result |
|-----------------|-------|--------|
| `GET /api/v1/devices/{id}/telemetry/summary` | Owner, Admin, Viewer | Latest value of each metric, and `last_data_at` |
| `GET /api/v1/devices/{id}/telemetry/metrics?metric=<name>&range=1h\|24h\|7d` | Owner, Admin, Viewer | Time series: `{ metric, unit, step_secs, series: [{ labels, points: [[ts, value]] }] }` |
| `POST /api/v1/devices/{id}/logs/search` | Owner, Admin | Log page (below) |
| `PUT /api/v1/devices/{id}/telemetry-policy` | Owner, Admin | Sets only `spec.telemetry` (or removes it when the body is `null`). The server validates it, writes an audit event `telemetry.policy.update`, and returns the new `DeviceSpec`. The existing `PUT /spec` replaces the full spec, so it is not safe for this use. |

The policy update and audit event use one transaction. A `null` body removes
the device override. The device can then inherit telemetry from its group.

Metric queries:

- `metric` must be in the fixed list of section 6.3. The server rejects
  other names with 400.
- Step: 60 seconds for `1h`, 5 minutes for `24h`, 1 hour for `7d`.
- SQL (example): `SELECT histogram(_timestamp, '5 minutes') AS ts,
  <label columns>, avg(value) AS value FROM "system_cpu_utilization" WHERE
  zorva_device_id = '<uuid>' GROUP BY ts, <label columns> ORDER BY ts`.
- The device ID is a parsed UUID. The server writes only the canonical
  UUID text into SQL.
- The summary selects used memory and swap values and the root filesystem.
- The server returns 503 for partial results or results above 10,000 rows.
- O2 returns histogram timestamps as UTC strings without a zone. The server
  converts them to Unix milliseconds.
- A missing metric stream gives an empty result. Other store errors give 503.

Log search request:

```json
{
  "text": "failed",
  "from": "2026-12-10T08:00:00Z",
  "to": "2026-12-11T09:20:00Z",
  "min_priority": "warning",
  "unit": "dnf-makecache.service",
  "limit": 100,
  "cursor": null
}
```

Rules:

- `text`: maximum 200 characters. No control characters. The server uses
  character codes and `strpos` to search for literal text.
- `unit`: maximum 256 characters. It must match `^[A-Za-z0-9@._:\\-]+$`.
- Time range: maximum 7 days. `from` defaults to `to` minus 24 hours.
- `limit`: 1 to 500. Default 100.
- `cursor`: an opaque value from the previous page. The cursor contains the
  time range and a binding to the device and search filters.
- The search is not a snapshot. New or late records can change subsequent pages.
- Each query has `zorva_device_id = '<uuid>'` in its `WHERE` clause.
- Response: `{ records: [{ time, priority, unit, identifier, pid,
  message }], next_cursor }`.
- The server writes the audit event `telemetry.logs.search` with the
  device ID, the text, the unit and the time range.

### 6.9 Console

- `pages/devices/[id].vue`: new **Health** and **Logs** sections. Put the
  new UI in `components/DeviceHealth.vue`, `components/DeviceLogs.vue`
  and `components/Sparkline.vue`, so that the page does not become
  larger. The charts are plain SVG. No new npm dependency.
- `composables/useMdmApi.ts`: new calls for the endpoints in sections 6.7
  and 6.8.
- Device page: new **Telemetry settings** section that calls
  `PUT /api/v1/devices/{id}/telemetry-policy` (section 5.1).
- Fleet page: a bulk **Telemetry settings** action for the selected
  devices. It calls the same endpoint for each device.
- Fleet page: the device list shows a warning mark when disk or memory is
  at 85 % or more. It uses `DeviceStatus.telemetry` and the summary
  endpoint.

### 6.10 Deployment

- **Compose:** new service `openobserve`, image
  `public.ecr.aws/zinclabs/openobserve:<pinned version>`, volume
  `openobserve-data`, no `ports`, environment `ZO_ROOT_USER_EMAIL`,
  `ZO_ROOT_USER_PASSWORD`, `ZO_DATA_DIR=/data`,
  `ZO_COMPACT_DATA_RETENTION_DAYS`, `ZO_TELEMETRY=false`.
  The `server` service gets `ZORVA_O2_URL`, `ZORVA_O2_USER` and
  `ZORVA_O2_PASSWORD`.
- **Quadlet:** new `zorva-openobserve.container` and
  `zorva-openobserve.volume` on `zorva.network`.
- **Helm:** `telemetry.enabled` (default `true`) adds an O2
  `StatefulSet`, a `ClusterIP` service and a `PersistentVolumeClaim`.
  `telemetry.existingSecret` gives the password.
- **RPM:** the server RPM does not include O2. The administrator guide
  explains how to start O2 as a container next to the RPM server.
- **Backup:** the server backup (`backup.rs`) does not include O2 data.
  The administrator guide says this. Telemetry data is not necessary for
  recovery.

## 7. Mission alignment

- **Client without a server:** The agent does not collect telemetry
  unless a signed policy turns it on. `zorva telemetry metrics` shows
  local values on a device that is not enrolled. An enrolled device that
  is offline keeps batches in the spool and sends them when the connection operates again.
- **Self-hosting:** Compose and Quadlet start O2 with one more secret.
  The server operates without O2. Only the health and log features are
  not available. No feature needs the hosted service.
- **Transparency to the device user:** `zorva telemetry`, `zorva status`
  and the GUI show what is sent, how often, and the last upload. The
  telemetry policy is part of the signed policy that the device user can
  read.
- **License zone:** `zorva-core` and `zorva-agent` add `sysinfo` (MIT),
  `opentelemetry-proto` (Apache-2.0) and `prost` (Apache-2.0).
  `zorva-server` adds the same `opentelemetry-proto` and `prost`. O2
  (AGPL-3.0) is a different container. Client code does not depend on
  server code.

## 8. Security and privacy

| Threat | Control |
|--------|---------|
| A device sends data with the identity of a different device. | The server replaces `zorva.*` attributes from the TLS identity (R9). |
| A device floods the server and blocks sync. | Size and rate limits (R11). Telemetry requests use a different limit from sync. |
| An attacker reads all telemetry through O2. | O2 has no published port (R13). Only the server has the credential (R12). |
| An administrator with the `Viewer` role reads private logs. | Log search needs `Owner` or `Admin` (R16). |
| An administrator reads logs with no record. | Audit event for each search (R17). |
| SQL injection through the search box. | Structured parameters, allow lists, escaping and a fixed device filter (R15). |
| Logs contain personal data of the device user. | Off by default (R1). No user session logs by default (R4). The device user can see the settings (R20). |
| Disk full on the device. | Spool limit (R6). |
| Disk full on the server. | Retention of 14 days (R23). The console shows the retention. |

Data that the design collects, and why:

| Data | Why |
|------|-----|
| CPU, memory, swap, disk, load, network bytes, uptime | Find resource problems. |
| System journal records at or above the policy priority | Find the cause of service failures. |
| Host name, OS version, agent version | Show the data with the correct device. |

The agent does not collect process lists, command lines, file contents,
browser history or keyboard input.

The connection between `zorva-server` and O2 is plain HTTP on the private
container network. The Helm chart adds a `NetworkPolicy` that permits
only `zorva-server` to connect to O2.

## 9. Testing

| Test | Type | Requirements |
|------|------|--------------|
| `TelemetryPolicy::validate` accepts limits and rejects out-of-range values | Unit (`zorva-core`) | R1, R2 |
| Agent does not start collectors when `spec.telemetry` is `None` | Unit (`zorva-agent`) | R1 |
| Metric collector output has the metric names and units of section 6.3, from a fake `sysinfo` source | Unit | R2 |
| Journal mapper: priority filter, `_UID` filter, unit exclusion, 8 KiB body limit | Unit, with recorded `journalctl` JSON | R3, R4, R22 |
| Spool: write, read in order, delete after 200, size limit deletes oldest and counts records | Unit with a temporary folder | R5, R6 |
| Exporter: response codes 200, 400, 403, 413, 429, 503 | Unit with a fake HTTP server and TLS | R5, R7 |
| Ingest: no client certificate is rejected. A revoked device is rejected. Telemetry off is rejected. | Server integration | R8, R10 |
| Ingest: a forged `zorva.device.id` is replaced | Server integration with a fake O2 | R9 |
| Ingest: 413 and 429 limits | Server integration | R11 |
| Query: metric name allow list, device filter in SQL, log search parameter checks, quote escaping | Server unit | R14, R15 |
| Roles: `Viewer` gets 403 on log search, 200 on metrics | Server integration | R16, R18 |
| Audit event after log search | Server integration | R17 |
| Server operates without `ZORVA_O2_URL` | Server integration | R19 |
| `zorva telemetry` and `zorva telemetry metrics` output | CLI unit | R20, R21 |
| Compose file has no `ports` for `openobserve` | CI check (`yq`) | R13 |
| End-to-end: Fedora VM agent, real server and real O2. Turn on telemetry, wait 2 intervals, read the summary and one log search through the API | VM test | All |

## 10. Drawbacks

- The deployment has one more container and one more secret.
- Telemetry uses server CPU for each batch, because the server decodes
  and encodes it.
- Logs on the server increase the privacy risk of a compromised server.
- The project depends on O2 release quality. The latest O2 release is a
  release candidate. The deployment must pin a stable version.

## 11. Rationale and alternatives

- **Transport:** see ADR-0005. The mesh path needs a server peer that
  does not exist.
- **Store:** see ADR-0006. PostgreSQL is too slow for logs. Loki and
  Prometheus are two services. OpenSearch is too large.
- **OTel Collector on each device:** rejected. It adds a second daemon,
  a second update path and a second SELinux policy. The agent
  has identity, policy and a privileged service.
- **Send telemetry in the sync body:** rejected. Sync runs every few
  minutes and is JSON. Telemetry needs its own batch size, retry rules
  and limits.
- **Without this feature:** administrators must connect to each device,
  or install a different monitoring system. Many small administrators do
  neither.

## 12. Prior art

See the research page, section 6. Intune and Azure Monitor show that
health in the management console is useful. Wazuh and Fleet show that a
different log system is hard for small teams. Netdata shows good host
charts. The OTel Collector `hostmetrics` receiver gives the metric names
that Zorva uses.

## 13. Unresolved questions

The [O2 v1.2.0 spike](Research-Device-Telemetry-and-OpenObserve#openobserve-v120-spike)
confirmed OTLP Protobuf at `/api/{org}/v1/metrics`. The deployment selects
the stable v1.2.0 image for its pin.

- Must the console show logs to the `Viewer` role when the `Owner` turns
  on a setting? This RFC says no.
- Must the agent send a small set of logs (priority `err` and higher)
  when metrics are on but logs are off? This RFC says no.

## 14. Future possibilities

- Alert rules on metrics, for example disk more than 90 % for 1 hour,
  through the existing alert delivery code.
- Fleet-wide log search with stronger audit and a different role.
- Export of telemetry to an external OTLP endpoint that the administrator
  selects.
- Traces from Zorva itself (agent and server).
- macOS and Windows collectors.
- Telemetry over the mesh if the server becomes a mesh peer.

## 15. Implementation plan

The detailed plan is on the [Device telemetry implementation plan](Plan-Device-Telemetry)
page. The work has three milestones:

1. **Telemetry 1: Pipeline and metrics.** O2 spike, shared types, O2 in
   deployment, server O2 client and ingest, agent metrics, spool and
   exporter, transparency CLI, metric API and Health view.
2. **Telemetry 2: Log search.** Journal collector, log ingest, log search
   API with audit, Logs view and policy editor.
3. **Telemetry 3: Hardening and release.** Helm, GUI, fleet warnings,
   VM end-to-end test, documentation and RFC status.

The epic is [#44](https://github.com/OpenHATOS/zorva/issues/44). The plan page gives the issue for each task.
