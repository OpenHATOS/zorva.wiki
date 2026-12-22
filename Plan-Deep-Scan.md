# Deep Scan Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 1 [#108](https://github.com/OpenHATOS/zorva/issues/108).

**Goal:** Phase 1 of deep scan: the shared types, the server queue, the presigned URLs and the enrolment of the analysis service. After phase 1, a test client can submit a hash, upload to a bucket, and an enrolled analysis service can lease the job, get a download URL and send a report.

**Architecture:** A new module `deep_scan` in `zorva-server` holds the presigner, the store (Postgres and memory, as `DeviceStore` does), and the routes for devices, administrators and analysis services. The shared wire types go in `zorva-core::deep_scan` (MIT OR Apache-2.0). The server never reads sample bytes. It only signs URLs.

**Tech Stack:** Rust 2024, axum 0.8, sqlx 0.9 (Postgres), ring 0.17 (HMAC-SHA256 and SHA-256 for SigV4), utoipa 5, chrono, uuid, serde.

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs), [ADR-0007](ADR-0007-Use-Firecracker-with-a-QEMU-Fallback-for-Analysis-VMs), [Research: deep scan spikes](Research-Deep-Scan-Spikes).

## Roadmap

Each phase gets its own detailed plan when the previous phase merges. The phases come from RFC-0010 section 15.

| Phase | Scope | Detailed plan |
|-------|-------|---------------|
| 1 ([#108](https://github.com/OpenHATOS/zorva/issues/108)) | Types, server queue, presigned URLs, analysis service enrolment | This page. Implemented. See [RFC-0010 section 15.1](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs#151-status). |
| 2 ([#109](https://github.com/OpenHATOS/zorva/issues/109)) | `zorva-analyzer`: Firecracker backend, static image, decryption, verdict rules | [Phase 2 plan](Plan-Deep-Scan-Phase-2) |
| 3 ([#110](https://github.com/OpenHATOS/zorva/issues/110)) | Dynamic image, guest agent (eBPF, file scan), `simulated` and `proxied` profiles, CPU set gate | [Phase 3 plan](Plan-Deep-Scan-Phase-3) |
| 4 ([#111](https://github.com/OpenHATOS/zorva/issues/111)) | Console pages, browser upload, agent escalation, `RequestSample`, hash lists, fleet block | Later |
| 5 ([#112](https://github.com/OpenHATOS/zorva/issues/112)) | `zorva-cli run-script` | Later |
| 6 ([#113](https://github.com/OpenHATOS/zorva/issues/113)) | AI step (Jev and DeepSeek Flash through OpenRouter) | Later |
| 7 ([#114](https://github.com/OpenHATOS/zorva/issues/114)) | QEMU backend and parity tests | Later |
| 8 ([#115](https://github.com/OpenHATOS/zorva/issues/115)) | Public hash lookups | Later |

## Global Constraints

- License: types in `client/crates/zorva-core` are MIT OR Apache-2.0. Server code is AGPL-3.0-only. `client/` crates do not depend on `server/` crates (`just license-boundary`).
- No new third-party crate in phase 1. SigV4 uses `ring`, which both workspaces already have.
- The server SHALL NOT receive, proxy or keep sample bytes (RFC-0010-R6). No route in this phase accepts a request body larger than 64 KiB.
- Presigned URL lifetime: 900 seconds or less (RFC-0010-R5, R8).
- Job lease: 600 seconds. Long poll: 30 seconds, then `204`.
- Attempts: a job fails at most 3 times (1 try and 2 retries), then its verdict is `unknown`.
- Default maximum upload: 200 MiB (`max_upload_mib = 200` in RFC section 5.3).
- Version 1 has one tenant. Each new table has `tenant_id TEXT NOT NULL DEFAULT 'default'`.
- Object keys: `samples/<sha256>.age` and `artifacts/<job-id>/<name>`.
- The upload URL signs `content-type: application/octet-stream`, `content-length` and `x-amz-checksum-sha256` of the encrypted object (RFC-0010-R41).
- Roles: Viewer reads jobs. Admin submits and changes verdicts. Owner manages analysis services and settings.
- Store configuration in phase 1 comes from environment variables. Console settings for the store come in phase 4.
- Checks: `just rust server` and `just rust client` pass (`cargo fmt`, `clippy -D warnings`, `cargo doc`, `nextest`). Lints: `unsafe_code = "forbid"`, clippy pedantic.
- Commit on `main` (temporary git workflow). Each commit message lists `Wiki changes` or says "None".

## Review Focus

1. **The same hash submitted twice at the same time.** Expected: one upload URL. The second caller gets `pending` (RFC-0010-R38). Test in Task 5.
2. **An upload URL for a hash whose previous upload URL expired without an upload.** Expected: a new URL. The hash does not stay `pending` forever. Test in Task 5.
3. **A lease that expires while the analysis service is down.** Expected: the job goes back into the queue, and the attempt count increases. Test in Task 7.
4. **A report for a job whose lease belongs to another service, or has expired.** Expected: `409`, and the server keeps the job state. Test in Task 7.
5. **An uppercase or short SHA-256 in a path or a body.** Expected: `400` with a clear message, never a panic or a database error. Test in Task 1 and Task 5.

---

### Task 1: Shared deep scan types ([#116](https://github.com/OpenHATOS/zorva/issues/116))

**Files:**
- Create: `client/crates/zorva-core/src/deep_scan.rs`
- Modify: `client/crates/zorva-core/src/lib.rs` (add `pub mod deep_scan;`)

**Interfaces:**
- Produces (all `pub`, all `Serialize`, `Deserialize`, `Debug`, `Clone`, `PartialEq`):
  - `Sha256Hex` (newtype on `String`, exactly 64 lowercase hex characters). `impl FromStr`, `Display`. Serde as a string. Deserialize rejects other values.
  - `enum Verdict { Clean, Suspicious, Malicious, Unknown }`, serde `snake_case`.
  - `enum SubmissionSource { Quarantine, UnknownExecutable, Script, Manual }`, serde `snake_case`.
  - `enum NetworkProfile { None, Simulated, Proxied }`, serde `snake_case`.
  - `struct SubmissionRequest { sha256: Sha256Hex, size: u64, encrypted_sha256: Sha256Hex, encrypted_size: u64, file_type: Option<String>, source: SubmissionSource, source_url: Option<String>, path: Option<String>, interpreter: Option<String> }`
  - `fn SubmissionRequest::validate(&self, max_upload_bytes: u64) -> Result<(), DeepScanError>`
  - `struct PresignedRequest { method: String, url: String, headers: BTreeMap<String, String>, expires_at: DateTime<Utc> }`
  - `enum SubmissionResponse`, serde `tag = "status"`, `snake_case`: `Known { submission_id: Uuid, verdict: Verdict, report_id: Uuid }`, `Upload { submission_id: Uuid, upload: PresignedRequest }`, `Pending { submission_id: Uuid }`, `PendingAdmin { submission_id: Uuid }`, `Rejected { reason: String }`
  - `struct AnalysisJob { job_id: Uuid, sample_sha256: Sha256Hex, sample_size: u64, encrypted_sha256: Sha256Hex, encrypted_size: u64, file_type: Option<String>, source: SubmissionSource, network_profile: NetworkProfile, interpreter: Option<String>, source_url: Option<String>, attempt: u32, lease_expires_at: DateTime<Utc> }`
  - `struct AnalysisReport { verdict: Verdict, rule_verdict: Verdict, ai_verdict: Option<Verdict>, summary: String, details: serde_json::Value }`
  - `struct JobFailure { reason: String }`
  - `struct AnalysisServiceStatus { backend: String, backend_version: String, cpu_set: Option<String>, cpu_set_isolated: bool, smt_exposure: Vec<String>, dynamic_runs_enabled: bool, capacity: u32, running: u32 }`
  - `struct AnalyzerEnrollRequest { code: String, name: String, public_key_b64: String, age_recipient: String }`
  - `struct AnalyzerEnrollResponse { service_id: Uuid, client_cert_pem: String, ca_pem: String }`
  - `enum DeepScanError` (`thiserror`): `InvalidSha256`, `EmptySample`, `TooLarge { size: u64, max: u64 }`, `EncryptedSmallerThanPlain`, `SourceUrlNotAllowed`, `SourceUrlNotHttps`, `FieldTooLong(&'static str)`
  - Constants: `PRESIGN_TTL_SECS: u64 = 900`, `LEASE_SECS: u64 = 600`, `LONG_POLL_SECS: u64 = 30`, `MAX_ATTEMPTS: u32 = 3`, `DEFAULT_MAX_UPLOAD_BYTES: u64 = 200 * 1024 * 1024`.

- [ ] **Step 1: Write the failing tests** in `deep_scan.rs` `mod tests`:

```rust
#[test]
fn sha256_accepts_only_64_lowercase_hex() {
    assert!(Sha256Hex::from_str(&"a".repeat(64)).is_ok());
    assert!(Sha256Hex::from_str(&"A".repeat(64)).is_err());
    assert!(Sha256Hex::from_str(&"a".repeat(63)).is_err());
    assert!(Sha256Hex::from_str(&"g".repeat(64)).is_err());
    assert!(serde_json::from_str::<Sha256Hex>("\"ABC\"").is_err());
}

#[test]
fn submission_response_uses_status_tag() {
    let r = SubmissionResponse::Pending { submission_id: Uuid::nil() };
    assert_eq!(serde_json::to_value(&r).unwrap(),
        serde_json::json!({"status": "pending", "submission_id": Uuid::nil()}));
}

#[test]
fn validate_rejects_bad_requests() {
    let ok = sample_request();               // size 1000, encrypted_size 1200, source Manual
    assert!(ok.validate(DEFAULT_MAX_UPLOAD_BYTES).is_ok());
    assert_eq!(SubmissionRequest { size: 0, ..ok.clone() }.validate(10_000), Err(DeepScanError::EmptySample));
    assert_eq!(SubmissionRequest { encrypted_size: 20_000, ..ok.clone() }.validate(10_000),
        Err(DeepScanError::TooLarge { size: 20_000, max: 10_000 }));
    assert_eq!(SubmissionRequest { encrypted_size: 999, ..ok.clone() }.validate(10_000),
        Err(DeepScanError::EncryptedSmallerThanPlain));
    assert_eq!(SubmissionRequest { source_url: Some("https://x".into()), ..ok.clone() }.validate(10_000),
        Err(DeepScanError::SourceUrlNotAllowed));
    let script = SubmissionRequest { source: SubmissionSource::Script, ..ok.clone() };
    assert_eq!(SubmissionRequest { source_url: Some("http://x/i.sh".into()), ..script.clone() }.validate(10_000),
        Err(DeepScanError::SourceUrlNotHttps));
    assert_eq!(SubmissionRequest { path: Some("p".repeat(4097)), ..ok }.validate(10_000),
        Err(DeepScanError::FieldTooLong("path")));
}
```

- [ ] **Step 2: Run to make sure they fail**

Run: `cargo nextest run --manifest-path client/Cargo.toml -p zorva-core deep_scan`
Expected: FAIL (module does not exist).

- [ ] **Step 3: Implement the types in `client/crates/zorva-core/src/deep_scan.rs`.** Limits in `validate`: `source_url` only with `Script` and must start with `https://`, length 2048 or less. `path` 4096 or less. `file_type` and `interpreter` 128 or less. The size limit applies to `encrypted_size`. Add `//!` module documentation and `///` on each public item (the crate denies missing docs through `cargo doc -D warnings`).

- [ ] **Step 4: Run the tests**

Run: `cargo nextest run --manifest-path client/Cargo.toml -p zorva-core deep_scan`
Expected: PASS. Then `just rust client` passes.

- [ ] **Step 5: Commit**

```bash
git add client/crates/zorva-core/src/deep_scan.rs client/crates/zorva-core/src/lib.rs
git commit -m "feat(core): add deep scan wire types"
```

### Task 2: SigV4 presigner ([#117](https://github.com/OpenHATOS/zorva/issues/117))

**Files:**
- Create: `server/crates/zorva-server/src/deep_scan/mod.rs` (module root, `pub(crate) mod presign;`)
- Create: `server/crates/zorva-server/src/deep_scan/presign.rs`
- Modify: `server/crates/zorva-server/src/lib.rs` (add `mod deep_scan;`)

**Interfaces:**
- Consumes: `zorva_core::deep_scan::{PresignedRequest, Sha256Hex}`.
- Produces:
  - `pub(crate) enum Addressing { Path, VirtualHost }`
  - `pub(crate) struct S3Target { endpoint: String /* https://host[:port] */, region: String, bucket: String, addressing: Addressing, access_key_id: String, secret_access_key: String }` (`Debug` redacts the secret)
  - `pub(crate) fn presign_put(t: &S3Target, key: &str, content_length: u64, checksum_sha256_b64: &str, now: DateTime<Utc>, ttl_secs: u64) -> PresignedRequest`
  - `pub(crate) fn presign_get(t: &S3Target, key: &str, now: DateTime<Utc>, ttl_secs: u64) -> PresignedRequest`
  - `pub(crate) fn presign_delete(t: &S3Target, key: &str, now: DateTime<Utc>, ttl_secs: u64) -> PresignedRequest`
  - `pub(crate) fn sha256_hex_to_b64(h: &Sha256Hex) -> String`

The PUT signs the headers `content-length`, `content-type` (`application/octet-stream`), `host` and `x-amz-checksum-sha256`, with `X-Amz-Content-Sha256=UNSIGNED-PAYLOAD`. The returned `headers` map holds the three headers that the client must send. This is the signing that the spike confirmed on R2 and Garage.

- [ ] **Step 1: Write the failing tests**

```rust
#[test]
fn matches_the_aws_documented_query_presign_example() {
    // AWS S3 docs, "Authenticating Requests: Using Query Parameters (AWS Signature Version 4)".
    let t = S3Target { endpoint: "https://s3.amazonaws.com".into(), region: "us-east-1".into(),
        bucket: "examplebucket".into(), addressing: Addressing::VirtualHost,
        access_key_id: "AKIAIOSFODNN7EXAMPLE".into(),
        secret_access_key: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY".into() };
    let now = Utc.with_ymd_and_hms(2013, 5, 24, 0, 0, 0).unwrap();
    let r = presign_get(&t, "test.txt", now, 86_400);
    assert!(r.url.starts_with("https://examplebucket.s3.amazonaws.com/test.txt?"));
    assert!(r.url.ends_with("X-Amz-Signature=aeeed9bbccd4d02ee5c0109b86d86835f995330da4c265957d157751f604d404"));
}

#[test]
fn put_signs_length_type_and_checksum() {
    let r = presign_put(&path_target(), "samples/ab.age", 1200, "q83vEjRWeJA=", fixed_now(), 900);
    assert_eq!(r.method, "PUT");
    assert!(r.url.contains("X-Amz-SignedHeaders=content-length%3Bcontent-type%3Bhost%3Bx-amz-checksum-sha256"));
    assert_eq!(r.headers["content-length"], "1200");
    assert_eq!(r.headers["content-type"], "application/octet-stream");
    assert_eq!(r.headers["x-amz-checksum-sha256"], "q83vEjRWeJA=");
    assert_eq!(r.expires_at, fixed_now() + Duration::seconds(900));
}

#[test]
fn path_style_puts_bucket_in_path_and_keeps_port() {
    let r = presign_get(&path_target(), "samples/a b.age", fixed_now(), 60); // endpoint http://127.0.0.1:39000
    assert!(r.url.starts_with("http://127.0.0.1:39000/spike/samples/a%20b.age?"));
}

#[test]
fn debug_output_hides_the_secret() {
    assert!(!format!("{:?}", path_target()).contains("SECRET"));
}
```

- [ ] **Step 2: Run to make sure they fail**

Run: `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan::presign`
Expected: FAIL (module does not exist).

- [ ] **Step 3: Implement `presign.rs`.** Use `ring::hmac` (`HMAC_SHA256`) and `ring::digest::SHA256`. Percent-encode each path segment and each query value with the SigV4 unreserved set (`A-Z a-z 0-9 - _ . ~`). Sort the query parameters. Clamp `ttl_secs` to `PRESIGN_TTL_SECS` in `presign_put` and `presign_delete`. The AWS test uses 86400, so `presign_get` takes the TTL as given, and its callers pass `PRESIGN_TTL_SECS`.

- [ ] **Step 4: Run the tests**

Run: `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan::presign`
Expected: PASS.

- [ ] **Step 5: Commit**

```bash
git add server/crates/zorva-server/src/deep_scan server/crates/zorva-server/src/lib.rs
git commit -m "feat(server): add SigV4 presigner for deep scan objects"
```

### Task 3: Configuration and state ([#118](https://github.com/OpenHATOS/zorva/issues/118))

**Files:**
- Create: `server/crates/zorva-server/src/deep_scan/config.rs`
- Modify: `server/crates/zorva-server/src/lib.rs` (`ApiConfig` field `deep_scan: Option<DeepScanConfig>`, `AppState` field `deep_scan: Option<Arc<DeepScanConfig>>`, `AppState::default()` sets `None`)
- Modify: `server/crates/zorva-server/src/main.rs` (read the variables)

**Interfaces:**
- Consumes: `S3Target`, `Addressing` (Task 2).
- Produces:
  - `pub struct DeepScanConfig { pub target: S3Target, pub max_upload_bytes: u64 }`
  - `pub(crate) fn DeepScanConfig::from_env(get: impl Fn(&str) -> Option<String>) -> Result<Option<Self>, String>`
  - `pub(crate) fn AppState::with_deep_scan(self, cfg: DeepScanConfig) -> Self` (for tests)

Variables: `ZORVA_DEEP_SCAN_S3_ENDPOINT`, `ZORVA_DEEP_SCAN_S3_REGION` (default `auto`), `ZORVA_DEEP_SCAN_S3_BUCKET`, `ZORVA_DEEP_SCAN_S3_ACCESS_KEY_ID`, `ZORVA_DEEP_SCAN_S3_SECRET_ACCESS_KEY_FILE` (path to a file, not the secret itself), `ZORVA_DEEP_SCAN_S3_ADDRESSING` (`path` default, or `virtual-host`), `ZORVA_DEEP_SCAN_MAX_UPLOAD_MIB` (default 200). If `ENDPOINT` is not set, deep scan is off (`Ok(None)`). If it is set and another required value is missing, return `Err` with the name of the missing variable.

- [ ] **Step 1: Write the failing tests** for `from_env`: (a) no endpoint gives `Ok(None)`; (b) all values give the expected `S3Target` with the secret read from a temp file; (c) endpoint without bucket gives `Err` that contains `ZORVA_DEEP_SCAN_S3_BUCKET`; (d) `MAX_UPLOAD_MIB=0` gives `Err`.
- [ ] **Step 2: Run to make sure they fail.** `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan::config`. Expected: FAIL.
- [ ] **Step 3: Implement** `from_env` and the `ApiConfig`/`AppState` wiring. `main.rs` calls `from_env(|k| std::env::var(k).ok())` and stops with the error text if it is `Err`.
- [ ] **Step 4: Run the tests.** Expected: PASS, and `just rust server` passes.
- [ ] **Step 5: Commit** with message `feat(server): configure deep scan object store from the environment`.

### Task 4: Database schema and deep scan store ([#119](https://github.com/OpenHATOS/zorva/issues/119))

**Files:**
- Create: `server/crates/zorva-server/migrations/0037_deep_scan.sql`
- Create: `server/crates/zorva-server/src/deep_scan/store.rs`

**Interfaces:**
- Consumes: `DeviceStore` (Postgres or memory), types from Task 1.
- Produces (all `async`, all take `&DeviceStore`, all return `Result<_, ApiError>`):
  - `begin_submission(store, tenant: &str, submitter: Submitter, req: &SubmissionRequest, now) -> BeginOutcome`
    - `enum Submitter { Device(DeviceId), Admin(String /* email */) }`
    - `enum BeginOutcome { Known { submission_id, verdict, report_id }, NeedsUpload { submission_id }, Pending { submission_id } }`
  - `mark_uploaded(store, submission_id: Uuid, submitter: &Submitter, network_profile: NetworkProfile, now) -> Uuid /* job_id */`
  - `lease_job(store, service_id: Uuid, now) -> Option<AnalysisJob>`
  - `extend_lease(store, job_id: Uuid, service_id: Uuid, now) -> DateTime<Utc>`
  - `complete_job(store, job_id: Uuid, service_id: Uuid, report: &AnalysisReport, now) -> Uuid /* report_id */`
  - `fail_job(store, job_id: Uuid, service_id: Uuid, failure: &JobFailure, now) -> JobState`
  - `job_sample(store, job_id: Uuid, service_id: Uuid, now) -> Sha256Hex` (lease check, for URLs)
  - `list_jobs(store, tenant: &str, limit: u32) -> Vec<JobSummary>` and `get_job(store, tenant, job_id) -> Option<JobDetail>`
  - `enum JobState { Queued, Leased, Done, Failed }`

Tables (all with `tenant_id TEXT NOT NULL DEFAULT 'default'` where they hold tenant data):

```sql
CREATE TABLE analysis_services (service_id UUID PRIMARY KEY, name TEXT NOT NULL, fingerprint_sha256 TEXT NOT NULL UNIQUE,
  age_recipient TEXT NOT NULL, status JSONB, last_seen TIMESTAMPTZ, revoked_at TIMESTAMPTZ, created_at TIMESTAMPTZ NOT NULL);
CREATE TABLE analysis_samples (sha256 TEXT PRIMARY KEY, size BIGINT NOT NULL, encrypted_sha256 TEXT NOT NULL,
  encrypted_size BIGINT NOT NULL, file_type TEXT, upload_state TEXT NOT NULL, upload_expires_at TIMESTAMPTZ,
  first_seen TIMESTAMPTZ NOT NULL);
CREATE TABLE analysis_submissions (submission_id UUID PRIMARY KEY, tenant_id TEXT NOT NULL DEFAULT 'default',
  sha256 TEXT NOT NULL REFERENCES analysis_samples, device_id UUID, admin_email TEXT, source TEXT NOT NULL,
  source_url TEXT, path TEXT, interpreter TEXT, created_at TIMESTAMPTZ NOT NULL);
CREATE TABLE analysis_jobs (job_id UUID PRIMARY KEY, tenant_id TEXT NOT NULL DEFAULT 'default',
  sha256 TEXT NOT NULL REFERENCES analysis_samples, submission_id UUID NOT NULL REFERENCES analysis_submissions,
  state TEXT NOT NULL, network_profile TEXT NOT NULL, attempts INT NOT NULL DEFAULT 0,
  leased_by UUID REFERENCES analysis_services, lease_expires_at TIMESTAMPTZ, last_error TEXT,
  created_at TIMESTAMPTZ NOT NULL, updated_at TIMESTAMPTZ NOT NULL);
CREATE INDEX analysis_jobs_queue ON analysis_jobs (state, created_at);
CREATE TABLE analysis_reports (report_id UUID PRIMARY KEY, job_id UUID NOT NULL UNIQUE REFERENCES analysis_jobs,
  sha256 TEXT NOT NULL REFERENCES analysis_samples, verdict TEXT NOT NULL, rule_verdict TEXT NOT NULL,
  ai_verdict TEXT, report JSONB NOT NULL, created_at TIMESTAMPTZ NOT NULL);
CREATE TABLE analysis_enrollment_codes (code_hash TEXT PRIMARY KEY, created_by TEXT NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL, used_at TIMESTAMPTZ);
```

Rules that the store owns:
- `upload_state` is `awaiting_upload` (with `upload_expires_at`), `uploaded` or `deleted`. `begin_submission` returns `Pending` while another upload is not expired (RFC-0010-R38). It returns `NeedsUpload` and sets a new expiry when the previous upload URL expired (Review Focus 2).
- `Known` only when a report exists for the hash (RFC-0010-R4). In version 1 there is one tenant, so a report from any submission counts. Leave a `// RFC-0010-R37` comment where the tenant check goes after RFC-0008.
- `lease_job` takes the oldest `queued` job, or a `leased` job whose lease expired. Postgres: `SELECT … FOR UPDATE SKIP LOCKED`. It increments `attempts` and sets the lease to `now + LEASE_SECS`.
- `fail_job` sets `queued` while `attempts < MAX_ATTEMPTS`. Otherwise it sets `failed` and stores a report with verdict `unknown`.
- A call with the wrong `service_id` or an expired lease returns `ApiError::Conflict` (add that variant if `ApiError` has none, mapped to HTTP 409).

- [ ] **Step 1: Write the failing tests** (memory store, `#[tokio::test]`):
  - `second_submission_of_same_hash_while_upload_open_is_pending`
  - `submission_after_upload_url_expired_gets_new_upload`
  - `submission_of_hash_with_report_is_known`
  - `lease_returns_oldest_queued_job_and_sets_lease`
  - `expired_lease_is_leased_again_with_higher_attempt`
  - `report_from_other_service_is_conflict`
  - `third_failure_sets_unknown_verdict`
  - one `#[ignore = "requires a disposable ZORVA_TEST_DATABASE_URL PostgreSQL database"]` test that runs the same lease and failure sequence on Postgres, in the style of `alerts.rs`.
- [ ] **Step 2: Run to make sure they fail.** `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan::store`. Expected: FAIL.
- [ ] **Step 3: Implement** the migration and the two store branches. The memory branch adds a `deep_scan: DeepScanMemory` field to `MemoryStore`.
- [ ] **Step 4: Run the tests.** Expected: PASS. Run the ignored test with `ZORVA_TEST_DATABASE_URL` set to a disposable database. Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(server): add deep scan schema and job queue store`.

### Task 5: Submission routes ([#120](https://github.com/OpenHATOS/zorva/issues/120))

**Files:**
- Create: `server/crates/zorva-server/src/deep_scan/submissions.rs`
- Modify: `server/crates/zorva-server/src/lib.rs` (`build_router`: device routes and admin routes)
- Modify: `server/crates/zorva-server/src/api_schema.rs` (schemas and paths)

**Interfaces:**
- Consumes: `begin_submission`, `mark_uploaded` (Task 4), `presign_put` (Task 2), `AppState.deep_scan` (Task 3), `require_device_tls_identity`, `AdminSessionInfo`.
- Produces routes:
  - Device (mutual TLS): `POST /api/v1/deep-scan/submissions` (body has `device_id` and the `SubmissionRequest`), `POST /api/v1/deep-scan/submissions/{id}/uploaded`, `GET /api/v1/deep-scan/verdicts/{sha256}` (returns `{verdict, report_id}` or `404`).
  - Admin session: `POST /api/v1/admin/deep-scan/submissions` (Admin or Owner), `POST /api/v1/admin/deep-scan/submissions/{id}/uploaded` (Admin or Owner).
- Network profile at `uploaded`: `Script` gives `proxied`. `Quarantine` and `UnknownExecutable` give `simulated` (RFC-0010-R17). `Manual` gives `simulated` in phase 1. Console selection comes in phase 4.
- If `AppState.deep_scan` is `None`, the submission routes return `Rejected { reason: "deep scan is not configured on this server" }` with HTTP 200, so the agent can show the reason.

- [ ] **Step 1: Write the failing tests** (router plus memory store, in the style of `device_reports.rs` tests):
  - `device_submission_returns_presigned_put_with_signed_length_and_checksum`: the response is `status: upload`. `upload.headers["content-length"]` equals the `encrypted_size`. `upload.headers["x-amz-checksum-sha256"]` is the Base64 form of `encrypted_sha256` (RFC-0010-R41).
  - `submission_without_client_certificate_is_401`
  - `viewer_cannot_submit` (403)
  - `invalid_sha256_in_body_is_400_not_500` and `invalid_sha256_in_verdict_path_is_400`
  - `uploaded_creates_one_queued_job_with_simulated_profile`
  - `script_submission_job_gets_proxied_profile`
  - `submission_when_deep_scan_off_is_rejected_with_reason`
  - `request_body_over_64_kib_is_413`
- [ ] **Step 2: Run to make sure they fail.** `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan::submissions`. Expected: FAIL.
- [ ] **Step 3: Implement** the handlers. Use `axum::extract::DefaultBodyLimit::max(64 * 1024)` on the deep scan routes. The object key is `samples/<sha256>.age`. Add an `AdminAuditEvent` with action `deep_scan.submission.create` for admin submissions.
- [ ] **Step 4: Run the tests.** Expected: PASS. The OpenAPI test (`api_schema`) still passes.
- [ ] **Step 5: Commit** with message `feat(server): accept deep scan submissions and issue upload URLs`.

### Task 6: Analysis service enrolment and identity ([#121](https://github.com/OpenHATOS/zorva/issues/121))

**Files:**
- Create: `server/crates/zorva-server/src/deep_scan/services.rs`
- Modify: `server/crates/zorva-server/src/lib.rs` (routes)

**Interfaces:**
- Consumes: `DeviceCa::issue_service_cert(service_id, &public_key, validity_secs)`. This is a new method, because `issue_client_cert` limits the validity to 30 days and a service certificate needs up to 366 days., `tls::TlsPeer`, `AnalyzerEnrollRequest/Response` (Task 1).
- Produces:
  - `POST /api/v1/admin/deep-scan/services/codes` (Owner): returns `{code, expires_at}`. Code: 128 random bits, Base32. The server stores only the SHA-256 hash of the code. The code expires in 1 hour.
  - `POST /api/v1/analysis/enroll` (no client certificate): takes `AnalyzerEnrollRequest`, uses the code one time, issues a client certificate valid for 365 days, and stores the fingerprint and the `age_recipient` in `analysis_services`.
  - `GET /api/v1/admin/deep-scan/services` (Viewer): list with `name`, `last_seen`, `status`, `revoked_at`.
  - `POST /api/v1/admin/deep-scan/services/{id}/revoke` (Owner).
  - `pub(crate) async fn require_analyzer(store: &DeviceStore, peer: Option<Extension<ConnectInfo<tls::TlsPeer>>>) -> Result<Uuid /* service_id */, ApiError>`: finds the service by certificate fingerprint and rejects a revoked service (RFC-0010-R36).
  - `GET /api/v1/deep-scan/recipients?device_id=` (device mutual TLS) and `GET /api/v1/admin/deep-scan/recipients` (administrator session): the `age_recipient` of each active service, for encryption (RFC-0010 section 6.4). The two routes have different paths, because one path cannot have two `GET` handlers in the router.
- Audit events: `deep_scan.service.code_create`, `deep_scan.service.enroll`, `deep_scan.service.revoke`.

- [ ] **Step 1: Write the failing tests:**
  - `owner_creates_code_and_service_enrolls_once`: the second enrolment with the same code gives 401.
  - `admin_role_cannot_create_service_code` (403)
  - `expired_code_is_rejected`
  - `device_certificate_is_not_an_analyzer_identity`: `require_analyzer` with an enrolled device fingerprint gives 403.
  - `revoked_service_is_rejected`
  - `recipients_list_only_active_services`
- [ ] **Step 2: Run to make sure they fail.** `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan::services`. Expected: FAIL.
- [ ] **Step 3: Implement** the handlers and `require_analyzer`.
- [ ] **Step 4: Run the tests.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(server): enrol analysis services with their own certificates`.

### Task 7: Job lease API for the analysis service ([#122](https://github.com/OpenHATOS/zorva/issues/122))

**Files:**
- Create: `server/crates/zorva-server/src/deep_scan/jobs.rs`
- Modify: `server/crates/zorva-server/src/lib.rs` (routes)

**Interfaces:**
- Consumes: `require_analyzer` (Task 6), store functions (Task 4), `presign_get`, `presign_put` (Task 2).
- Produces routes (all require `require_analyzer`):
  - `POST /api/v1/analysis/jobs/lease`: `200` with `AnalysisJob`, or `204` after `LONG_POLL_SECS - 5` (25 seconds) with no job. The wait is shorter than the request timeout of 30 seconds. The handler checks the store each second. Tests use a `poll_interval` and a `long_poll` duration from a `#[cfg(test)]` setting, so they do not wait 30 seconds.
  - `POST /api/v1/analysis/jobs/{id}/extend` gives `{lease_expires_at}`.
  - `POST /api/v1/analysis/jobs/{id}/sample-url` gives `PresignedRequest` (GET, `PRESIGN_TTL_SECS`).
  - `POST /api/v1/analysis/jobs/{id}/artifact-urls` with body `{names: Vec<String>}` (at most 20 names, each `[A-Za-z0-9._-]{1,64}`) gives a map of name to `PresignedRequest` (PUT). Artifact PUTs do not sign a checksum (the service makes them), but they sign `content-type`.
  - `POST /api/v1/analysis/jobs/{id}/report` with `AnalysisReport` gives `{report_id}`.
  - `POST /api/v1/analysis/jobs/{id}/fail` with `JobFailure` gives `{state}`.
  - `POST /api/v1/analysis/status` with `AnalysisServiceStatus` updates `analysis_services.status` and `last_seen`.

- [ ] **Step 1: Write the failing tests:**
  - `lease_returns_204_when_queue_is_empty`
  - `lease_returns_job_and_sample_url_is_a_get_for_the_sample_key`
  - `report_completes_job_and_verdict_route_returns_it`: after the report, `GET /api/v1/deep-scan/verdicts/{sha256}` returns the verdict, and a new submission of the hash is `known`.
  - `report_after_lease_expired_is_409_and_job_is_requeued`
  - `report_from_other_service_is_409`
  - `artifact_name_with_slash_is_400`
  - `status_updates_last_seen`
- [ ] **Step 2: Run to make sure they fail.** `cargo nextest run --manifest-path server/Cargo.toml -p zorva-server deep_scan::jobs`. Expected: FAIL.
- [ ] **Step 3: Implement** the handlers.
- [ ] **Step 4: Run the tests.** Expected: PASS.
- [ ] **Step 5: Commit** with message `feat(server): add job lease API for analysis services`.

### Task 8: Administrator job view, end-to-end test and documentation ([#123](https://github.com/OpenHATOS/zorva/issues/123))

**Files:**
- Create: `server/crates/zorva-server/src/deep_scan/admin.rs`
- Create: `server/crates/zorva-server/src/deep_scan/e2e_tests.rs` (`#[cfg(test)]` module with an ignored end-to-end test; it is in the crate so that it can use `AppState::with_deep_scan` and the test enrolment helpers)
- Create: `web/src/content/docs/admin/deep-scan.md`
- Modify: `server/crates/zorva-server/src/lib.rs` (routes), `server/crates/zorva-server/src/api_schema.rs`

**Interfaces:**
- Consumes: `list_jobs`, `get_job` (Task 4).
- Produces: `GET /api/v1/admin/deep-scan/jobs?limit=` (Viewer, default 50, maximum 200) and `GET /api/v1/admin/deep-scan/jobs/{id}` (Viewer). The detail includes the submissions (device, path, source URL), the job state, the attempts and the report. It never includes a presigned URL.

- [ ] **Step 1: Write the failing tests:** `viewer_lists_jobs_newest_first`, `job_detail_has_report_and_no_urls`, `limit_over_200_is_clamped`.
- [ ] **Step 2: Run to make sure they fail.** Expected: FAIL.
- [ ] **Step 3: Implement** the two handlers.
- [ ] **Step 4: Write the end-to-end test** `deep_scan_round_trip_against_s3_store` in `deep_scan/e2e_tests.rs`, `#[ignore = "requires ZORVA_TEST_S3_ENDPOINT (Garage or MinIO)"]`. It starts the router with `DeepScanConfig` from `ZORVA_TEST_S3_*` variables, submits, PUTs the bytes with `reqwest` to the URL, sends a body with one changed byte to a second URL and expects a 4xx, marks it uploaded, enrols a test service, leases the job, GETs the sample with the sample URL and compares the bytes.
- [ ] **Step 5: Run it against Garage.** Start Garage as in [Research: deep scan spikes](Research-Deep-Scan-Spikes) section 3. Run `ZORVA_TEST_S3_ENDPOINT=http://127.0.0.1:39000 … cargo nextest run --manifest-path server/Cargo.toml -p zorva-server --run-ignored only deep_scan_round_trip_against_s3_store`. Expected: PASS.
- [ ] **Step 6: Write `web/src/content/docs/admin/deep-scan.md`.** Cover: what deep scan does in phase 1 (server side only, no analysis yet), the environment variables of Task 3, how to make the bucket (Garage, MinIO, R2), the lifecycle rule (`samples/` 30 days, `artifacts/` 90 days), the CORS rule for the console origin, and that the presign credential needs object access to one bucket only. On R2, set lifecycle and CORS in the dashboard or the Cloudflare API. Write in ASD-STE100.
- [ ] **Step 7: Run all checks.** `just rust server`, `just rust client`, `just license-boundary`, `just docs`. Expected: all pass.
- [ ] **Step 8: Commit**

```bash
git add server/crates/zorva-server web/src/content/docs/admin/deep-scan.md
git commit -m "feat(server): show deep scan jobs to administrators and document setup

Wiki changes:
- RFC-0010: set status to discussion, link the phase 1 commits in Implementation plan.
- RFC-Index: update the RFC-0010 status."
```

After the push, apply the listed wiki changes.
