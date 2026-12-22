# Device telemetry implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task by task. Steps use checkbox (`- [ ]`) syntax for tracking. Each task is one GitHub issue. Before you start a task, read its issue, this page and RFC-0004.

**Goal:** Enrolled devices send OTel metrics and journal logs to the Zorva server over mutual TLS. The console shows device health and lets an administrator search device logs, with OpenObserve as the private back end.

**Architecture:** The agent collects data with `sysinfo` and `journalctl`, writes gzip OTLP batches to an on-disk spool, and sends them to new `/api/v1/telemetry/*` endpoints. The server sets the device identity, applies policy and limits, and forwards to an OpenObserve container. New Zorva API endpoints query OpenObserve with SQL and give the results to the Nuxt console.

**Tech Stack:** Rust 2024 (`axum`, `reqwest`, `tokio`, `sysinfo`, `opentelemetry-proto`, `prost`, `flate2`), Nuxt 4 and Vue 3, OpenObserve (pinned container image), Compose, Quadlet and Helm.

**Spec:** [RFC-0004](RFC-0004-Device-Telemetry-Metrics-and-Log-Search), [ADR-0005](ADR-0005-Send-Device-Telemetry-over-the-Management-Connection), [ADR-0006](ADR-0006-Use-OpenObserve-as-the-Telemetry-Store), [Research](Research-Device-Telemetry-and-OpenObserve)

## Global constraints

- Client crates stay MIT OR Apache-2.0. Each new crate must pass `cargo deny check licenses` in `client/` and `server/`.
- `client/` crates never depend on `server/` crates.
- `unsafe_code = "forbid"`. Clippy `pedantic` stays clean: `cargo clippy --all-targets -- -D warnings` in both workspaces.
- Telemetry is off when `DeviceSpec.telemetry` is `None`.
- Metric interval: minimum 15 s, maximum 3600 s, default 60 s.
- Log body limit: 8 KiB. `exclude_units`: maximum 64 items.
- Spool limit default: 64 MiB (`ZORVA_TELEMETRY_SPOOL_MAX_BYTES`).
- Ingest limits: 4 MiB compressed, 16 MiB decompressed, 120 requests in each minute for each device.
- Log search: `text` maximum 200 characters, `limit` 1 to 500 (default 100), range maximum 7 days.
- Retention default: 14 days, minimum 3.
- O2 has no published port in any deployment file.
- Each task that changes what an administrator or a user sees updates `web/` in the same commit (AGENTS.md).
- Work on `main`. One commit (or more) for each task. Put `Wiki changes` in each commit message.

## Review focus

These conditions are not in the main path of any task, but they are the most likely to cause problems for users. Each one has a test in the owner task.

1. **Clock skew on the device.** A device clock that is hours wrong puts records outside the search range. Expected: the server keeps the device time, and the summary uses the server receive time for `last_data_at`. Test in task 5: `ingest_sets_last_data_at_from_server_clock`.
2. **Policy turned off while batches wait in the spool.** Expected: the agent deletes the spool, and the server rejects stale batches with 403 and does not store them. Tests in task 7: `policy_off_deletes_spool`, and in task 5: `ingest_rejects_when_signal_disabled`.
3. **A journal message with invalid UTF-8 or binary data.** `journalctl` gives such fields as a byte array. Expected: the agent uses lossy UTF-8 and does not stop the collector. Test in task 12: `journal_binary_message_is_lossy_text`.
4. **Search text with quotes, `%` or backslashes.** Expected: the search finds the literal text, and the SQL stays valid. Test in task 13: `log_search_escapes_quote_and_backslash`.
5. **A device that is re-enrolled with a new ID.** Expected: the old data stays under the old ID. The new device page shows only new data. Test in task 9: `summary_filters_by_device_id_only`.

---

## File structure

| File | Responsibility | Task |
|------|----------------|------|
| `client/crates/zorva-core/src/telemetry.rs` (new) | `TelemetryPolicy`, `MetricsPolicy`, `LogsPolicy`, `JournalPriority`, `TelemetryStatus`, `validate()`, `METRIC_NAMES` | 2 |
| `client/crates/zorva-core/src/lib.rs` | `DeviceSpec.telemetry`, `DeviceStatus.telemetry`, `pub mod telemetry` | 2 |
| `client/crates/zorva-agent/src/telemetry/mod.rs` (new) | `TelemetryRuntime`: start and stop collectors from policy, status | 6, 7 |
| `client/crates/zorva-agent/src/telemetry/metrics.rs` (new) | `sysinfo` sample to OTLP `ResourceMetrics` | 6 |
| `client/crates/zorva-agent/src/telemetry/journal.rs` (new) | `journalctl` reader, filters, mapping to OTLP `LogRecord`, cursor | 12 |
| `client/crates/zorva-agent/src/telemetry/spool.rs` (new) | On-disk batch files, size limit | 7 |
| `client/crates/zorva-agent/src/telemetry/exporter.rs` (new) | mTLS upload, retry rules | 7 |
| `client/crates/zorva-cli/src/lib.rs` | `zorva telemetry`, `zorva telemetry metrics`, status line | 8 |
| `client/crates/zorva-ipc` | IPC calls `telemetry_status`, `telemetry_metrics` | 8 |
| `client/crates/eep-gui` | Telemetry block in the status page | 16 |
| `server/crates/zorva-server/src/telemetry/mod.rs` (new) | Routes, shared errors | 4 |
| `server/crates/zorva-server/src/telemetry/o2.rs` (new) | `O2Client`: config, ingest, `_search` | 4 |
| `server/crates/zorva-server/src/telemetry/ingest.rs` (new) | Ingest handlers, identity stamp, limits | 5 |
| `server/crates/zorva-server/src/telemetry/query.rs` (new) | SQL builders, summary, series, log search | 9, 13 |
| `server/crates/zorva-server/src/telemetry/policy.rs` (new) | `PUT /devices/{id}/telemetry-policy` | 10 |
| `server/crates/zorva-server/tests/fixtures/o2/` (new) | Recorded O2 responses from the spike | 1 |
| `server/console/components/Sparkline.vue`, `DeviceHealth.vue`, `DeviceLogs.vue`, `TelemetrySettings.vue` (new) | Console UI | 10, 11, 14 |
| `server/deploy/compose/compose.yaml`, `quadlet/zorva-openobserve.*`, `helm/zorva/templates/openobserve-*.yaml` | O2 deployment | 3, 15 |
| `web/src/content/docs/admin/telemetry.md`, `web/src/content/docs/user/telemetry.md` (new) | Documentation | 3, 8, 10, 14, 17 |

---

## Milestone: Telemetry 1: Pipeline and metrics

### Task 1: Spike the OpenObserve ingest and query contract

**Issue:** [#27](https://github.com/OpenHATOS/zorva/issues/27)

The spike results are in [commit eaede59](https://github.com/OpenHATOS/zorva/commit/eaede59)
and the [research page](Research-Device-Telemetry-and-OpenObserve#openobserve-v120-spike).

Throwaway code. The result is facts and fixtures, not product code.

**Files:**
- Create: `server/crates/zorva-server/tests/fixtures/o2/search_metrics.json`, `search_logs.json`, `ingest_ok.json`
- Modify (wiki): `Research-Device-Telemetry-and-OpenObserve.md`, section 4 "Results for Zorva"

- [ ] **Step 1:** Start O2 with the pinned candidate image: `podman run --rm -p 127.0.0.1:5080:5080 -e ZO_ROOT_USER_EMAIL=spike@localhost -e ZO_ROOT_USER_PASSWORD=spike -e ZO_TELEMETRY=false public.ecr.aws/zinclabs/openobserve:<latest stable>`. Record the version.
- [ ] **Step 2:** Send one OTLP Protobuf metrics request to `POST /api/default/v1/metrics` with `otel-cli` or a small `reqwest` script in the scratch folder. Expected: HTTP 200. If not 200, try the JSON metric ingest path and record which path works.
- [ ] **Step 3:** Send one OTLP Protobuf logs request with `stream-name: device_logs` and the resource attribute `zorva.device.id`.
- [ ] **Step 4:** Run `_search` for `system_cpu_utilization` and `device_logs`. Record the stream names, the column name of `zorva.device.id` (expected `zorva_device_id`), the value column name of metrics, and the label column names.
- [ ] **Step 5:** Confirm `histogram(_timestamp, '5 minutes')` and `match_all('x')` in `_search`. Confirm that `ZO_COMPACT_DATA_RETENTION_DAYS=14` is accepted.
- [ ] **Step 6:** Save the three responses as fixtures. Update the research page and RFC-0004 section 13 with the results. Select the stable image tag to pin.
- [ ] **Step 7:** Commit the fixtures: `git commit -m "Add OpenObserve response fixtures from the telemetry spike"`.

### Task 2: Shared telemetry policy and status types

**Issue:** [#28](https://github.com/OpenHATOS/zorva/issues/28)

The shared telemetry types are in [commit aa04e6e](https://github.com/OpenHATOS/zorva/commit/aa04e6e).

**Files:**
- Create: `client/crates/zorva-core/src/telemetry.rs`
- Modify: `client/crates/zorva-core/src/lib.rs` (`DeviceSpec`, `DeviceStatus`, module list), `server/console/types/mdm.ts`

**Interfaces:**
- Produces:
  - `pub struct TelemetryPolicy { pub metrics: Option<MetricsPolicy>, pub logs: Option<LogsPolicy> }`
  - `pub struct MetricsPolicy { pub interval_secs: u32 }` with `Default` = 60
  - `pub struct LogsPolicy { pub min_priority: JournalPriority, pub include_user_sessions: bool, pub exclude_units: Vec<String> }` with `Default` = `Info`, `false`, empty
  - `pub enum JournalPriority { Emerg, Alert, Crit, Err, Warning, Notice, Info, Debug }` (serde kebab-case, `fn as_u8(self) -> u8`, 0 to 7)
  - `impl TelemetryPolicy { pub fn validate(&self) -> Result<(), TelemetryPolicyError> }`
  - `pub struct TelemetryStatus { pub metrics_on: bool, pub logs_on: bool, pub last_upload_at: Option<DateTime<Utc>>, pub spool_bytes: u64, pub dropped_records: u64, pub last_error: Option<String> }`
  - `pub const METRIC_NAMES: &[&str]` with the 11 names of the research page, section 3
  - `DeviceSpec.telemetry: Option<TelemetryPolicy>` and `DeviceStatus.telemetry: Option<TelemetryStatus>`, both `#[serde(default, skip_serializing_if = "Option::is_none")]`

- [ ] **Step 1: Write the failing tests** in `telemetry.rs`:
  - `validate_accepts_defaults`: `TelemetryPolicy { metrics: Some(Default::default()), logs: Some(Default::default()) }.validate().is_ok()`
  - `validate_rejects_interval_below_15` and `validate_rejects_interval_above_3600`
  - `validate_rejects_65_excluded_units` and `validate_rejects_unit_with_space`
  - `spec_without_telemetry_deserializes_to_none`: an existing `DeviceSpec` JSON fixture parses with `telemetry == None`
  - `priority_serde_is_kebab_case`: `serde_json::to_string(&JournalPriority::Warning) == "\"warning\""`
- [ ] **Step 2:** Run `cargo test -p zorva-core telemetry`. Expected: FAIL (types not defined).
- [ ] **Step 3:** Implement the types. Unit names must match `^[A-Za-z0-9@._:\-]+$`, and each one has a maximum of 256 characters.
- [ ] **Step 4:** Run `cargo test -p zorva-core` and `cargo test` in `server/`. Expected: PASS. The signed bundle tests must still pass.
- [ ] **Step 5:** Add the TypeScript types to `server/console/types/mdm.ts`.
- [ ] **Step 6:** Commit: `Add telemetry policy and status types to zorva-core`.

### Task 3: Ship OpenObserve in Compose and Quadlet

**Issue:** [#29](https://github.com/OpenHATOS/zorva/issues/29)

The deployment is in [commit 9023d9f](https://github.com/OpenHATOS/zorva/commit/9023d9f).
The derived image adds a health probe and a BusyBox shell to the pinned O2 image.
Podman Compose 1.6 uses the shell to start the probe.

**Files:**
- Modify: `server/deploy/compose/compose.yaml`
- Create: `server/deploy/quadlet/zorva-openobserve.container`, `server/deploy/quadlet/zorva-openobserve.volume`
- Modify: `server/deploy/quadlet/zorva-server.container` (`After=`, `Wants=`)
- Create: `web/src/content/docs/admin/telemetry.md` (section "Set up the telemetry store")
- Create: CI check in the existing server workflow

- [ ] **Step 1: Write the failing CI check:** a step that runs `yq '.services.openobserve.ports' server/deploy/compose/compose.yaml` and fails if the output is not `null`. It also fails if `services.openobserve` is missing.
- [ ] **Step 2:** Add the `openobserve` service: the pinned image from task 1, volume `openobserve-data:/data`, environment `ZO_ROOT_USER_EMAIL=zorva-server@example.com`, `ZO_ROOT_USER_PASSWORD=${ZORVA_O2_PASSWORD:?set ZORVA_O2_PASSWORD}`, `ZO_DATA_DIR=/data`, `ZO_COMPACT_DATA_RETENTION_DAYS=${ZORVA_TELEMETRY_RETENTION_DAYS:-14}`, `ZO_TELEMETRY=false`, and a health check on `/healthz`. No `ports`.
- [ ] **Step 3:** Add `ZORVA_O2_URL=http://openobserve:5080`, `ZORVA_O2_USER` and `ZORVA_O2_PASSWORD` to the `server` service. Do not make `server` depend on `openobserve` being healthy (RFC-0004-R19).
- [ ] **Step 4:** Write the Quadlet files with the same values and `Network=zorva.network`.
- [ ] **Step 5:** Verify: `podman compose -f server/deploy/compose/compose.yaml config` succeeds. Then `podman compose up -d` and `podman compose exec server curl -s http://openobserve:5080/healthz` gives `{"status":"ok"}`. `ss -ltn` on the host does not show 5080.
- [ ] **Step 6:** Write the administrator guide section (STE).
- [ ] **Step 7:** Commit: `Ship OpenObserve as a private telemetry store`.

### Task 4: Server OpenObserve client and telemetry status

**Issue:** [#30](https://github.com/OpenHATOS/zorva/issues/30)

The server client and status endpoint are in [commit fa43008](https://github.com/OpenHATOS/zorva/commit/fa43008).

**Files:**
- Create: `server/crates/zorva-server/src/telemetry/mod.rs`, `telemetry/o2.rs`
- Modify: `server/crates/zorva-server/src/lib.rs` (`AppState.telemetry: Option<Arc<O2Client>>`, routes), `server/crates/zorva-server/src/main.rs` (environment)

**Interfaces:**
- Produces:
  - `pub struct O2Config { pub base_url: Url, pub org: String, pub user: String, pub password: String, pub retention_days: u32 }` and `O2Config::from_env() -> Result<Option<Self>, ConfigError>`. Return `None` when `ZORVA_O2_URL` is not set.
  - `impl O2Client { pub fn new(cfg: O2Config, http: reqwest::Client) -> Self; pub async fn ingest_logs(&self, body: Vec<u8>) -> Result<(), O2Error>; pub async fn ingest_metrics(&self, body: Vec<u8>) -> Result<(), O2Error>; pub async fn search(&self, req: &SearchRequest) -> Result<SearchResponse, O2Error>; pub async fn healthy(&self) -> bool }`
  - `pub struct SearchRequest { pub sql: String, pub start_us: i64, pub end_us: i64, pub from: u32, pub size: u32 }`, `pub struct SearchResponse { pub hits: Vec<serde_json::Map<String, Value>>, pub total: u64 }`
  - `GET /api/v1/telemetry/status` returns `{ configured, reachable, retention_days }` to any admin session.

- [ ] **Step 1: Write the failing tests** with a fake O2 (`axum` on `127.0.0.1:0`) that returns the task 1 fixtures:
  - `search_sends_basic_auth_and_microseconds`: the fake records the `Authorization` header and the body. Assert `start_time` equals `start_us`.
  - `ingest_logs_sets_stream_name_header`: header `stream-name: device_logs`.
  - `o2_error_status_maps_to_o2_error_upstream`
  - `status_reports_not_configured_without_env`: `configured == false`, HTTP 200.
  - `readyz_ok_when_o2_down` (RFC-0004-R19)
- [ ] **Step 2:** Run `cargo test -p zorva-server telemetry`. Expected: FAIL.
- [ ] **Step 3:** Implement. Use a different `reqwest::Client` with a 10 s timeout. Do not log the password.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit: `Add the OpenObserve client and telemetry status endpoint`.

### Task 5: Server telemetry ingest endpoints

**Issue:** [#31](https://github.com/OpenHATOS/zorva/issues/31)

**Implementation:** [809cee8](https://github.com/OpenHATOS/zorva/commit/809cee8). Server tests, PostgreSQL tests, and the dependency check passed.

**Files:**
- Create: `server/crates/zorva-server/src/telemetry/ingest.rs`
- Modify: `server/Cargo.toml` (`opentelemetry-proto` with features `gen-tonic-messages`, `metrics`, `logs` and no gRPC server, `prost`, `flate2`), `server/deny.toml` only if necessary, `server/crates/zorva-server/src/lib.rs` (routes in the device mTLS router next to `/api/v1/sync`)

**Interfaces:**
- Consumes: `O2Client` (task 4), `TelemetryPolicy` (task 2), `require_device_tls_identity`
- Produces: `POST /api/v1/telemetry/metrics`, `POST /api/v1/telemetry/logs`. `pub(crate) fn stamp_resource(attrs: &mut Vec<KeyValue>, device: &DeviceRecord)`. Per-device last receive time in memory: `TelemetryState.last_data_at: DashMap<DeviceId, DateTime<Utc>>` (or an `RwLock<HashMap>`).

- [ ] **Step 1: Write the failing tests:**
  - `ingest_rejects_without_client_cert` (403)
  - `ingest_rejects_revoked_device` (403)
  - `ingest_rejects_when_signal_disabled`: metrics on, logs off, send logs, 403 with `telemetry-disabled`
  - `ingest_replaces_forged_device_id`: the body says device B, the certificate is device A. The fake O2 receives `zorva.device.id = A` and no other `zorva.*` value.
  - `ingest_rejects_oversize_compressed` (413) and `ingest_rejects_gzip_bomb` (16 MiB limit after decompression, 413)
  - `ingest_rate_limit_returns_429_with_retry_after`
  - `ingest_returns_503_when_o2_not_configured`
  - `ingest_logs_forwards_to_device_logs_stream` and `ingest_logs_stamps_hostname`
  - `ingest_sets_last_data_at_from_server_clock`: send a batch with timestamps 1 day in the past. `last_data_at` is near `Utc::now()`.
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement the steps of RFC-0004 section 6.6. Decompress with a size limit (`flate2::read::GzDecoder` with `take(16 MiB + 1)`).
- [ ] **Step 4:** Run `cargo test -p zorva-server` and `cargo deny check` in `server/`. Expected: PASS.
- [ ] **Step 5:** Commit: `Accept device telemetry over mutual TLS and forward it to OpenObserve`.

### Task 6: Agent metric collector

**Issue:** [#32](https://github.com/OpenHATOS/zorva/issues/32)

The host metrics collector is in [commit e760939](https://github.com/OpenHATOS/zorva/commit/e760939).

**Files:**
- Create: `client/crates/zorva-agent/src/telemetry/mod.rs`, `telemetry/metrics.rs`
- Modify: `client/Cargo.toml` (`sysinfo`, `opentelemetry-proto`, `prost`), `client/crates/zorva-agent/Cargo.toml`

**Interfaces:**
- Consumes: `MetricsPolicy`, `METRIC_NAMES` (task 2)
- Produces:
  - `pub trait HostSource { fn sample(&mut self) -> HostSample; }` with `SysinfoSource` (real) and a test fake
  - `pub struct HostSample { cpu_utilization: f64, mem: MemSample, swap: SwapSample, filesystems: Vec<FsSample>, load: [f64; 3], net: Vec<NetSample>, uptime_secs: u64, at: SystemTime }`
  - `pub fn to_resource_metrics(sample: &HostSample, resource: &Resource) -> ResourceMetrics`
  - `pub fn agent_resource(facts: &DeviceFacts) -> Resource` (`host.name`, `os.type`, `os.version`, `service.name`, `service.version`)

- [ ] **Step 1: Write the failing tests:**
  - `metric_names_match_core_list`: each metric name in the output is in `METRIC_NAMES`, and all 11 names are present
  - `filesystem_filter_drops_tmpfs_overlay_and_run`
  - `network_filter_drops_lo_veth_podman_and_zorva`
  - `memory_utilization_is_used_over_total`
  - `units_follow_semconv`: `system.memory.usage` has unit `By`, `system.cpu.utilization` has unit `1`
- [ ] **Step 2:** Run `cargo test -p zorva-agent telemetry::metrics`. Expected: FAIL.
- [ ] **Step 3:** Implement. Do not add a `zorva.*` resource attribute on the agent.
- [ ] **Step 4:** Run the tests and `cargo deny check` in `client/`. Expected: PASS.
- [ ] **Step 5:** Commit: `Collect host metrics in the OTel format in the agent`.

### Task 7: Agent spool, exporter and telemetry runtime

**Issue:** [#33](https://github.com/OpenHATOS/zorva/issues/33)

**Implementation:** [e298436](https://github.com/OpenHATOS/zorva/commit/e298436). Linux metrics use a durable queue and an mTLS exporter. Agent tests and the Linux dependency check passed.

**Files:**
- Create: `client/crates/zorva-agent/src/telemetry/spool.rs`, `telemetry/exporter.rs`
- Modify: `client/crates/zorva-agent/src/telemetry/mod.rs`, `client/crates/zorva-agent/src/lib.rs` (start `TelemetryRuntime` after policy apply, add `DeviceStatus.telemetry` in `build_sync_payload`, delete the spool on unenroll)

**Interfaces:**
- Consumes: `to_resource_metrics` (task 6), the device mTLS client builder in `lib.rs` (the code at `Identity::from_pem`)
- Produces:
  - `pub struct Spool { pub fn open(dir: &Path, max_bytes: u64) -> io::Result<Self>; pub fn push(&self, signal: Signal, records: u64, gz_body: &[u8]) -> io::Result<()>; pub fn oldest(&self) -> io::Result<Option<SpoolEntry>>; pub fn remove(&self, e: &SpoolEntry) -> io::Result<()>; pub fn bytes(&self) -> u64; pub fn dropped_records(&self) -> u64; pub fn clear(&self) -> io::Result<()> }`
  - `pub enum Signal { Metrics, Logs }`
  - `pub enum UploadOutcome { Sent, RetryAfter(Duration), Drop(String), Stop }`
  - `pub async fn upload(client: &reqwest::Client, api_url: &Url, entry: &SpoolEntry) -> UploadOutcome`
  - `pub struct TelemetryRuntime { pub fn apply_policy(&self, policy: Option<&TelemetryPolicy>); pub fn status(&self) -> TelemetryStatus }`

- [ ] **Step 1: Write the failing tests:**
  - `spool_returns_oldest_first`
  - `spool_over_limit_deletes_oldest_and_counts_records`
  - `spool_survives_reopen`: push, drop, open again, `oldest()` returns the entry
  - `upload_maps_status_codes`: 200 gives `Sent`, 429 with `Retry-After: 7` gives `RetryAfter(7 s)`, 503 gives `RetryAfter`, 400 and 413 give `Drop`, 403 gives `Stop`
  - `upload_uses_client_certificate`: a test TLS server that requires a client certificate gets the device certificate
  - `policy_none_starts_no_collector` (RFC-0004-R1)
  - `policy_off_deletes_spool`
  - `unenroll_deletes_spool`
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement. Write each file with a temporary name and rename it, so that a crash does not leave a partial batch. Use `ZORVA_TELEMETRY_SPOOL_MAX_BYTES` (default 64 MiB).
- [ ] **Step 4:** Run `cargo test -p zorva-agent`. Expected: PASS.
- [ ] **Step 5:** Commit: `Spool and upload agent telemetry over the management connection`.

### Task 8: Device user transparency in the CLI

**Issue:** [#34](https://github.com/OpenHATOS/zorva/issues/34)

**Implementation:** [e298436](https://github.com/OpenHATOS/zorva/commit/e298436) and [17a75b9](https://github.com/OpenHATOS/zorva/commit/17a75b9) add CLI status, local metrics and the user page. The standalone command was tested without a management server.

**Files:**
- Modify: `client/crates/zorva-ipc` (requests `TelemetryStatus`, `TelemetryMetrics`), `client/crates/zorva-agent/src/lib.rs` (IPC handlers), `client/crates/zorva-cli/src/lib.rs`
- Create: `web/src/content/docs/user/telemetry.md`

**Interfaces:**
- Consumes: `TelemetryRuntime::status` (task 7), `HostSource` (task 6)
- Produces: `zorva telemetry [--json]`, `zorva telemetry metrics [--json]`, and the `Telemetry:` line in `zorva status`

- [ ] **Step 1: Write the failing tests** in `zorva-cli` with the existing fake IPC client:
  - `telemetry_off_says_off`: output contains `Telemetry: off`
  - `telemetry_on_lists_collected_data`: output contains `CPU, memory, swap, disk use, load, network bytes, uptime` and `User session logs: not sent`
  - `telemetry_metrics_works_without_enrollment` (RFC-0004-R21)
  - `status_has_telemetry_line`
- [ ] **Step 2:** Run `cargo test -p zorva-cli`. Expected: FAIL.
- [ ] **Step 3:** Implement with the text in RFC-0004 section 5.4.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Write the user page "What Zorva sends to your organization" (STE).
- [ ] **Step 6:** Commit: `Show telemetry settings and local metrics to the device user`.

### Task 9: Server metric query API

**Issue:** [#35](https://github.com/OpenHATOS/zorva/issues/35)

**Implementation:** [c47da24](https://github.com/OpenHATOS/zorva/commit/c47da24). Server tests, a PostgreSQL receipt-time test and a two-device O2 query probe passed.

**Files:**
- Create: `server/crates/zorva-server/src/telemetry/query.rs`
- Modify: `server/crates/zorva-server/src/lib.rs` (routes)

**Interfaces:**
- Consumes: `O2Client::search` (task 4), `METRIC_NAMES` (task 2), `last_data_at` (task 5)
- Produces:
  - `pub(crate) fn metric_series_sql(metric: &str, device: DeviceId, step: Step) -> Result<String, QueryError>`
  - `pub(crate) enum Range { H1, H24, D7 }` with `fn step_secs(self) -> u32` (60, 300, 3600)
  - `GET /api/v1/devices/{id}/telemetry/summary` → `{ last_data_at, values: { "<metric>": { value, labels } } }`
  - `GET /api/v1/devices/{id}/telemetry/metrics?metric=&range=` → `{ metric, unit, step_secs, series: [{ labels, points: [[ts_ms, value]] }] }`

- [ ] **Step 1: Write the failing tests:**
  - `series_sql_rejects_unknown_metric`
  - `series_sql_quotes_stream_and_filters_device`: SQL contains `"system_cpu_utilization"` and `zorva_device_id = '<uuid>'`
  - `summary_filters_by_device_id_only`
  - `viewer_can_read_metrics` (RFC-0004-R18)
  - `series_parses_fixture`: the task 1 fixture gives the expected points
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [ ] **Step 3:** Implement. Use column names from task 1.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit: `Add device metric summary and series endpoints`.

### Task 10: Telemetry policy endpoint and console settings

**Issue:** [#36](https://github.com/OpenHATOS/zorva/issues/36)

**Status:** Implemented in [d4d50e5](https://github.com/OpenHATOS/zorva/commit/d4d50e5). The fleet controls are on the Managed Fleet page. The console identifies log collection as not yet available.

**Files:**
- Create: `server/crates/zorva-server/src/telemetry/policy.rs`, `server/console/components/TelemetrySettings.vue`
- Modify: `server/crates/zorva-server/src/lib.rs`, `server/console/pages/devices/[id].vue`, `server/console/pages/fleet.vue` (bulk action), `server/console/composables/useMdmApi.ts`, `web/src/content/docs/admin/telemetry.md`

**Interfaces:**
- Consumes: `TelemetryPolicy::validate` (task 2), `record_admin_audit`
- Produces: `PUT /api/v1/devices/{id}/telemetry-policy`, body `TelemetryPolicy | null`, returns `DeviceSpec`

- [x] **Step 1: Test the policy behavior:**
  - `telemetry_policy_put_keeps_other_spec_fields`: checks, packages and protection stay the same
  - `telemetry_policy_put_rejects_invalid` (400)
  - `telemetry_policy_put_requires_admin`: `Viewer` gets 403
  - `telemetry_policy_put_writes_audit_event` (`telemetry.policy.update`)
  - `telemetry_policy_reaches_agent_in_signed_bundle`: after the PUT, the next sync bundle has `spec.telemetry`
- [x] **Step 2:** Test atomic audit rollback and concurrent specification updates with PostgreSQL.
- [x] **Step 3:** Implement the endpoint and console controls. The controls show the privacy note and a message when the telemetry store is not configured.
- [x] **Step 4:** Run the server tests, Clippy, console generation, and documentation build. Check the console in a browser.
- [x] **Step 5:** Commit: `Let administrators turn on device telemetry`.

### Task 11: Console Health view

**Issue:** [#37](https://github.com/OpenHATOS/zorva/issues/37)

**Status:** Implemented in [ddea0dd](https://github.com/OpenHATOS/zorva/commit/ddea0dd).

This is a different issue, because a reviewer can reject the charts and still accept the settings.

**Files:**
- Create: `server/console/components/Sparkline.vue`, `server/console/components/DeviceHealth.vue`
- Modify: `server/console/pages/devices/[id].vue`, `server/console/composables/useMdmApi.ts`, `web/src/content/docs/admin/telemetry.md`

- [x] **Step 1:** Add `getTelemetrySummary(id)` and `getTelemetrySeries(id, metric, range)` to `useMdmApi.ts`.
- [x] **Step 2:** Build `Sparkline.vue` with SVG and an accessible title.
- [x] **Step 3:** Build `DeviceHealth.vue` with the tiles, charts, range buttons and warning marks. Show "No data yet" when `last_data_at` is null.
- [x] **Step 4:** Build the console and documentation. Check the device page through a test server with a fake device and telemetry store.
- [x] **Step 5:** Commit: `Show device health in the console`.

## Milestone: Telemetry 2: Log search

### Task 12: Agent journal collector

**Issue:** [#38](https://github.com/OpenHATOS/zorva/issues/38)

**Files:**
- Create: `client/crates/zorva-agent/src/telemetry/journal.rs`, `client/crates/zorva-agent/src/telemetry/journal_stream.rs`
- Modify: `client/crates/zorva-agent/src/telemetry/mod.rs` and the telemetry runtime.

**Interfaces:**
- Consumes: `LogsPolicy` (task 2), `Spool` (task 7)
- Produces:
  - `pub fn journalctl_args(policy: &LogsPolicy, cursor: Option<&str>) -> Vec<String>`
  - `pub fn map_record(raw: &serde_json::Value, policy: &LogsPolicy) -> Option<LogRecord>` (`None` when filtered)
  - Cursor file: `<state dir>/telemetry/journal.cursor`, written after the spool push

- [ ] **Step 1: Write the failing tests:**
  - `args_without_cursor_start_now`: contains `--since=now` and `--priority=0..6` for `Info`
  - `args_with_cursor_use_after_cursor`
  - `drops_user_session_records`: `_UID = "1000"` gives `None` while `include_user_sessions == false`
  - `keeps_system_uid_records`: `_UID = "0"`
  - `drops_excluded_unit` and `drops_own_agent_unit`
  - `truncates_body_at_8_kib_with_suffix`
  - `journal_binary_message_is_lossy_text`: `MESSAGE` as a byte array
  - `maps_priority_to_otel_severity`: `PRIORITY 3` gives `SEVERITY_NUMBER_ERROR` and text `err`
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [x] **Step 3:** Implement the reader with `tokio::process::Command` and a line reader. Restart with a delay from 1 s to 5 min.
- [x] **Step 4:** Run the tests. On a Fedora VM, turn on logs and confirm records in the spool with `zorva telemetry`.
  The agent tests and lint are complete. On a Fedora 45 VM with SELinux enforcing, the agent collected a new system record and uploaded it. It dropped a user session record and a record before collection started. A binary record with invalid UTF-8 did not stop the collector. The agent saved the cursor after the spool write. After a restart, it used `--after-cursor`. `zorva telemetry` showed the configured policy, the running collector, the upload time, and an empty queue.
- [x] **Step 5:** Coordinate with issue #20 (SELinux): add the permissions for `journalctl` to read `/var/log/journal`.
- [x] **Step 6:** Commit: `Collect system journal records for device telemetry`. The agent commit is `1150445`.

### Task 13: Server log search API with audit

**Issue:** [#39](https://github.com/OpenHATOS/zorva/issues/39)

**Files:**
- Create: `server/crates/zorva-server/src/telemetry/log_search.rs`
- Modify: `server/crates/zorva-server/src/telemetry/o2.rs`, `server/crates/zorva-server/src/lib.rs`

**Interfaces:**
- Consumes: `O2Client::search`, `require_admin_audit`
- Produces:
  - `pub(crate) struct LogSearch { text: Option<String>, from: Option<DateTime<Utc>>, to: Option<DateTime<Utc>>, min_priority: Option<JournalPriority>, unit: Option<String>, limit: Option<u32>, cursor: Option<String> }`
  - `log_search_sql(device, search, sort_mask)`
  - `POST /api/v1/devices/{id}/logs/search` → `{ records: [{ time, priority, unit, identifier, pid, message }], next_cursor }`

- [ ] **Step 1: Write the failing tests:**
  - `log_search_requires_admin`: `Viewer` gets 403 (RFC-0004-R16)
  - `log_search_writes_audit_event` with the text and the device (RFC-0004-R17)
  - `log_search_rejects_text_over_200_chars` and `log_search_rejects_control_chars`
  - `log_search_rejects_bad_unit`
  - `log_search_rejects_range_over_7_days`
  - `log_search_escapes_quote_and_backslash`: text `it's \ 100%` gives valid SQL with the literal text
  - `log_search_always_filters_device`
  - `log_search_cursor_gives_next_page`
- [ ] **Step 2:** Run the tests. Expected: FAIL.
- [x] **Step 3:** Implement. The cursor contains the time range, offset, sort fields and search filter binding.
- [x] **Step 4:** Run the tests. Expected: PASS.
  The server unit tests and lint are complete. All 12 targeted search tests passed. In a live test with the Fedora agent, the server, PostgreSQL, and OpenObserve, an Owner search returned the collected records. Paging with a cursor returned the next record. The server returned 403 to a Viewer and 400 for invalid input. It returned 403 when the CSRF token was missing. The server recorded `telemetry.logs.search` with the actor, device, text, unit, and time range. A search for `%` did not match every record. Searches for a quote and a backslash matched the literal text.
- [x] **Step 5:** Commit: `Add audited device log search`. The API commit is `278df4a`.

### Task 14: Console Logs view and log settings

**Issue:** [#40](https://github.com/OpenHATOS/zorva/issues/40)

**Files:**
- Create: `server/console/components/DeviceLogs.vue`
- Modify: `server/console/pages/devices/[id].vue`, `server/console/components/TelemetrySettings.vue` (log controls), `server/console/composables/useMdmApi.ts`, `web/src/content/docs/admin/telemetry.md`

- [ ] **Step 1:** Add `searchDeviceLogs(id, query)` to `useMdmApi.ts`.
- [ ] **Step 2:** Build `DeviceLogs.vue` as in RFC-0004 section 5.3. Hide it when the session role is `Viewer`. Show a note that each search is recorded in the audit log.
- [ ] **Step 3:** Add the log controls to `TelemetrySettings.vue`: priority, "Include user session logs" with the privacy note, and excluded units.
- [ ] **Step 4:** Verify: `npm run build`, then a manual search in the browser against the VM from task 12.
- [ ] **Step 5:** Commit: `Search device logs in the console`.

## Milestone: Telemetry 3: Hardening and release

### Task 15: Helm chart support

**Issue:** [#41](https://github.com/OpenHATOS/zorva/issues/41)

**Files:**
- Create: `server/deploy/helm/zorva/templates/openobserve-statefulset.yaml`, `openobserve-service.yaml`, `openobserve-networkpolicy.yaml`
- Modify: `server/deploy/helm/zorva/values.yaml` (`telemetry.enabled: true`, `telemetry.image`, `telemetry.retentionDays: 14`, `telemetry.storage.size: 10Gi`, `telemetry.existingSecret`)

- [x] **Step 1:** Write a CI check: `helm template` output has a `Service` of type `ClusterIP` for O2 and no `Ingress` for O2.
- [x] **Step 2:** Add the templates. The `NetworkPolicy` permits ingress to O2 only from the `zorva-server` pods.
- [x] **Step 3:** Verify: `helm lint` and `helm template` pass. Install on a `kind` cluster and confirm that `GET /api/v1/telemetry/status` gives `reachable: true`.
  The Helm checks are complete. An isolated `kind` installation bound the 10 GiB data claim and kept the OpenObserve Service as ClusterIP with no Ingress. A test pod without the server labels timed out on port 5080. A server request to the store returned HTTP 200. No test ran without the NetworkPolicy. `GET /api/v1/telemetry/status` returned `configured: true`, `reachable: true`, and `retention_days: 14`.
- [x] **Step 4:** Commit: `Add OpenObserve to the Helm chart`. The chart commit is `743ce12`.

### Task 16: Telemetry status in the desktop GUI and fleet warnings

**Issue:** [#42](https://github.com/OpenHATOS/zorva/issues/42)

**Files:**
- Modify: `client/crates/eep-gui` (status page), `server/console/pages/fleet.vue`

- [ ] **Step 1:** Add a telemetry block to the GUI status page with the same data as `zorva telemetry`.
- [ ] **Step 2:** In the fleet list, show a warning mark when the summary has disk or memory use at 85 % or more. Show "Telemetry waiting: N MiB" when `DeviceStatus.telemetry.spool_bytes` is more than 16 MiB.
- [ ] **Step 3:** Verify by hand on the VM and in the console.
- [ ] **Step 4:** Commit: `Show telemetry state in the GUI and fleet list`.

### Task 17: End-to-end VM test, documentation and release

**Issue:** [#43](https://github.com/OpenHATOS/zorva/issues/43)

**Status:** Implemented in [PR #160](https://github.com/OpenHATOS/zorva/pull/160).

**Files:**
- Modify: the existing VM acceptance scripts (see issue #23), `web/src/content/docs/admin/telemetry.md`, `web/src/content/docs/user/telemetry.md`, `web/src/content/docs/admin/overview.md`

- [x] **Step 1:** Add a VM scenario: enroll a Fedora VM, turn on metrics and logs, wait 2 intervals, call `systemd-run --quiet --collect --wait --unit=zorva-e2e-marker logger -p user.err zorva-e2e-marker` in a system unit, and assert that the summary has data and that a log search for `zorva-e2e-marker` gives one record. Do not call `logger` directly from the login session because the agent drops user-session records.
- [x] **Step 2:** Add the backup note (O2 data is not in the server backup) and the RPM note (start O2 as a container) to the administrator guide.
- [x] **Step 3:** Run `nobotrs` and `ste100.py check` on the new web pages. Fix the results.
- [x] **Step 4:** Commit: `Add the telemetry end-to-end test and complete the documentation`.
- [x] **Step 5:** After the push, change RFC-0004 to `implemented`, and ADR-0005 and ADR-0006 to `accepted`, in the wiki and the index pages.

---

## Issue map

Epic: [#44 Epic: Device telemetry, health metrics and log search](https://github.com/OpenHATOS/zorva/issues/44).
The issues show their blocked-by relations in GitHub. The log ingest tests are in task 5.

| Task | Issue | Milestone |
|------|-------|-----------|
| 1 | [#27](https://github.com/OpenHATOS/zorva/issues/27) | Telemetry 1 |
| 2 | [#28](https://github.com/OpenHATOS/zorva/issues/28) | Telemetry 1 |
| 3 | [#29](https://github.com/OpenHATOS/zorva/issues/29) | Telemetry 1 |
| 4 | [#30](https://github.com/OpenHATOS/zorva/issues/30) | Telemetry 1 |
| 5 | [#31](https://github.com/OpenHATOS/zorva/issues/31) | Telemetry 1 |
| 6 | [#32](https://github.com/OpenHATOS/zorva/issues/32) | Telemetry 1 |
| 7 | [#33](https://github.com/OpenHATOS/zorva/issues/33) | Telemetry 1 |
| 8 | [#34](https://github.com/OpenHATOS/zorva/issues/34) | Telemetry 1 |
| 9 | [#35](https://github.com/OpenHATOS/zorva/issues/35) | Telemetry 1 |
| 10 | [#36](https://github.com/OpenHATOS/zorva/issues/36) | Telemetry 1 |
| 11 | [#37](https://github.com/OpenHATOS/zorva/issues/37) | Telemetry 1 |
| 12 | [#38](https://github.com/OpenHATOS/zorva/issues/38) | Telemetry 2 |
| 13 | [#39](https://github.com/OpenHATOS/zorva/issues/39) | Telemetry 2 |
| 14 | [#40](https://github.com/OpenHATOS/zorva/issues/40) | Telemetry 2 |
| 15 | [#41](https://github.com/OpenHATOS/zorva/issues/41) | Telemetry 3 |
| 16 | [#42](https://github.com/OpenHATOS/zorva/issues/42) | Telemetry 3 |
| 17 | [#43](https://github.com/OpenHATOS/zorva/issues/43) | Telemetry 3 |

Milestones: [Telemetry 1](https://github.com/OpenHATOS/zorva/milestone/6), [Telemetry 2](https://github.com/OpenHATOS/zorva/milestone/7), [Telemetry 3](https://github.com/OpenHATOS/zorva/milestone/8).
