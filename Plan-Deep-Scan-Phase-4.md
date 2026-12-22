# Deep Scan Phase 4 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task by task. Each task is one commit. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 4 [#111](https://github.com/OpenHATOS/zorva/issues/111). Phase 3 is in [pull request #170](https://github.com/OpenHATOS/zorva/pull/170). The work of phase 4 starts on a branch that contains phase 3.

**Goal:** An administrator examines files in the console, agents send quarantined and unknown files when policy permits it, and a `malicious` verdict blocks the file on all devices of the tenant.

**Architecture:** The server keeps hash lists and verdict changes for each tenant, and sends the lists to agents as a signed document in the sync response. The agent keeps the last valid document and gives it to the on-access scanner. A new module in the agent has a persistent queue. It asks the server first, encrypts the file from the quarantine vault, and uploads it. The console encrypts files in the browser with `age-encryption` and uploads them directly to the bucket.

**Tech Stack:** Rust 2024, axum, sqlx, rusqlite, `age` (new in `client/`), Nuxt 4, `age-encryption` (npm, new in the console).

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) sections 5.1 to 5.4, 6.3 to 6.7 and 6.12.

## Decisions that change the RFC

| RFC-0010 text | Decision | Reason |
|---|---|---|
| A submission has the hash and the size of the encrypted object. | These two fields are optional. A submission without them asks for a verdict or for approval, and never gets an upload URL. | With `ask_admin`, the agent must not encrypt a file that no administrator wants. |
| The server adds a list entry for each verdict (R26). | `malicious` adds a `deny` entry. `clean` adds an `allow` entry that expires after 7 days. `suspicious` and `unknown` add no entry. | A list has only `allow` and `deny`. An uncertain verdict must not block or permit a file. |
| Only an `allow` entry for a script expires after 7 days. | Each `allow` entry from analysis expires after 7 days. | Better signatures can change a `clean` verdict for a program also. |
| A `deny` entry blocks the hash. | A `deny` entry from analysis does not block a file that an installed RPM package owns with the same digest. The agent records an event. A `deny` entry from an administrator always blocks. | A false verdict for a system file could stop all devices of a tenant. |
| The RFC does not say what `allow` does to a local detection. | Only an `allow` entry from an administrator overrides a local detection. | A sample that hides its behavior in the VM must not turn off the local engines. |

## Global constraints

- `client/` crates are `MIT OR Apache-2.0` and never depend on `server/`. `unsafe_code = "forbid"`, clippy pedantic with `-D warnings`.
- Deep scan is off on the agent when the signed policy has no `deep_scan` section. The agent does not upload a file unless the active signed policy permits that source (R1). A `RequestSample` command does not override the policy.
- The agent records an upload in the local event log before the first byte leaves the device. If it cannot record the upload, it does not upload (R2).
- A client feature works without the server. Local files in `/etc/zorva/hash-lists.d/*.toml` operate on a device that is not enrolled.
- An older agent must continue to sync. The server sends `request_sample` only to a device that declares the capability `deep_scan.submit`.
- Each table with tenant data has a `tenant_id`. Submission rows stay private to their tenant (R28).
- Migration number: `0043`, or the next free number. Rebase on the tenancy work (#147) and the roles and audit work (#148) before Task 2.
- Limits: 50 000 list entries for each tenant, 20 automatic submissions in each hour for each device, `max_upload_mib` 200 by default.
- Checks for each task: `just rust server`, `just rust client`, `just license-boundary`, `just docs`, and `npm test` and `npm run build` in `server/console`. Also `just rust-security` when a dependency changes.

## Review focus

1. **A policy that changes between the request and the upload.** The administrator turns uploads off while a file is in the queue. The agent does not upload it. Test in Task 6.
2. **A quarantined file that the user restores or deletes before the administrator requests it.** The command ends as `failed` with a clear reason, and the agent does not read the original path. Test in Task 6.
3. **An old or changed list document.** The agent keeps the list that it has and records a tamper event. Test in Task 5.
4. **A wrong `malicious` verdict for a file of the operating system.** The device continues to operate. Test in Task 5.
5. **A device that is offline for a long time.** `deny` entries stay in effect. An expired `allow` entry stops at its expiry time, also with no connection. Test in Task 5.

---

### Task 1: Shared types, policy section and signed list document

**Files:**
- Create: `client/crates/zorva-core/src/deep_scan/hash_list.rs` (move `deep_scan.rs` to `deep_scan/mod.rs`)
- Modify: `client/crates/zorva-core/src/{lib.rs,commands.rs,agent_capabilities.rs}`, and each user of `encrypted_sha256` in `server/crates/zorva-server/src/deep_scan/`

**Interfaces (produces):**
- `SubmissionRequest.encrypted: Option<EncryptedObject>`, `#[serde(flatten)]`. `EncryptedObject { encrypted_sha256: Sha256Hex, encrypted_size: u64 }`. The JSON of a complete request does not change. One field without the other is an error.
- `DeepScanPolicy { upload_quarantined: UploadMode, upload_unknown_executables: bool, max_upload_mib: u32, unknown_script: UnknownScriptAction, script_verdict_wait_secs: u32 }` in `DeviceSpec.deep_scan: Option<DeepScanPolicy>`. `UploadMode { Off, AskAdmin, Auto }`. `UnknownScriptAction { Allow, AskUser, Block }`. Defaults: `Off`, `false`, 200, `AskUser`, 300.
- `HashListEntry { sha256, kind: ListKind { Allow, Deny }, source: ListSource { Admin, Analysis, Lookup, Local }, expires_at: Option<DateTime<Utc>>, note: Option<String> }`
- `HashListPayload { schema_version: 1, tenant_id: String, version: u64, issued_at, entries }`, `SignedHashList { key_id, payload_b64, signature_b64 }`
- `sign_hash_list(&PolicySigningKey, &HashListPayload) -> Result<SignedHashList, PolicyBundleError>` and `verify_hash_list(&PolicyKeyRing, &SignedHashList, last_version: u64) -> Result<HashListPayload, PolicyBundleError>`. The signed bytes are `zorva-hash-list-v1\n` and then the payload.
- `SyncRequest.hash_list_version: Option<u64>`, `SyncResponse.hash_list: Option<SignedHashList>`
- `RemoteCommandKind::RequestSample`, `RemoteCommandPayload.sample_sha256: Option<Sha256Hex>` with `skip_serializing_if`, `CAPABILITY_DEEP_SCAN_SUBMIT = "deep_scan.submit"` (a report capability)

- [ ] **Step 1: Write the failing tests:**
  - `a_complete_submission_keeps_its_json_format` (the JSON text of phase 1 still parses, and gives the same JSON)
  - `a_submission_with_only_one_encrypted_field_is_refused`
  - `a_policy_without_deep_scan_section_permits_no_upload`
  - `hash_list_signature_is_not_valid_as_policy_bundle_or_command`, and the reverse
  - `an_older_hash_list_version_is_refused` and `the_same_version_is_accepted`
  - `other_commands_keep_their_signed_bytes` (a `Lock` payload serializes to the same bytes as before)
- [ ] **Step 2: Run them.** `cargo nextest run --manifest-path client/Cargo.toml -p zorva-core`. Expected: FAIL.
- [ ] **Step 3: Implement** the types and correct the server code that uses the two fields.
- [ ] **Step 4: Run the tests of `zorva-core` and `zorva-server`.** Expected: PASS.
- [ ] **Step 5: Commit:** `feat(core): add deep scan policy, sample requests and signed hash lists`.

### Task 2: Hash lists, verdict changes and sample requests in the server store

**Files:**
- Create: `server/crates/zorva-server/migrations/0043_deep_scan_lists.sql`, `src/deep_scan/store/lists.rs`
- Modify: `src/deep_scan/store/{mod.rs,memory.rs,postgres.rs}`

**Interfaces (produces):**
- Tables: `hash_list_entries (tenant_id, sha256, kind, source, expires_at, note, created_by, created_at, PRIMARY KEY (tenant_id, sha256, source))`, `hash_list_versions (tenant_id PRIMARY KEY, version BIGINT)`, `verdict_overrides (tenant_id, sha256, verdict, reason, changed_by, changed_at, PRIMARY KEY (tenant_id, sha256))`. `analysis_submissions` gets `approval TEXT` (`pending`, `requested`, `uploaded`, or null) and `requested_by TEXT`.
- `BeginOutcome::PendingAdmin { submission_id }`
- `put_entry`, `delete_entry`, `list_entries`, `list_document(store, tenant, now) -> HashListPayload`, `override_verdict`, `request_sample(store, tenant, submission_id, admin) -> DeviceId`
- `latest_verdict` gets a `tenant` parameter. A verdict change of the tenant comes before the verdict of the report.

Rules: an administrator entry comes before an analysis entry for the same hash. Each change of entries adds 1 to the version in the same transaction. `complete_job` adds entries for each tenant that submitted the hash (R26).

- [ ] **Step 1: Write the failing tests**, for the memory store and for Postgres:
  - `malicious_adds_a_deny_entry_and_clean_adds_an_allow_entry_for_seven_days`
  - `suspicious_and_unknown_add_no_entry`
  - `an_administrator_entry_comes_before_an_analysis_entry`
  - `each_change_increases_the_version_one_time`, also with two changes at the same time
  - `an_expired_entry_is_not_in_the_document`
  - `a_verdict_change_of_one_tenant_does_not_change_another_tenant`
  - `a_submission_without_encrypted_object_is_pending_admin`, or `known` when a verdict exists
  - `entry_50001_is_refused`
- [ ] **Step 2: Run them.** Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run the tests.** Expected: PASS.
- [ ] **Step 5: Commit:** `feat(server): store hash lists, verdict changes and sample requests`.

### Task 3: Server routes and list document in the sync

**Files:**
- Create: `src/deep_scan/lists.rs`, `src/deep_scan/requests.rs`
- Modify: `src/lib.rs` (routes, `sync_device`), `src/admin_auth.rs` (route zones), `src/commands.rs`, `src/deep_scan/submissions.rs`, `server/crates/zorva-server/openapi.json`

**Interfaces (produces):**
- `POST /api/v1/admin/deep-scan/requests` (Admin): `{submission_id}`. Queues one signed `RequestSample` command that expires after 7 days.
- `PUT /api/v1/admin/deep-scan/verdicts/{sha256}` (Admin): `{verdict, reason}`
- `GET /api/v1/admin/deep-scan/lists` (Viewer), `PUT` and `DELETE /api/v1/admin/deep-scan/lists/{sha256}` (Admin): `{kind, expires_at, note}`
- `GET /api/v1/admin/deep-scan/submissions?approval=pending` (Viewer)
- The sync response has `hash_list` when `hash_list_version` of the request is not the current version.

- [ ] **Step 1: Write the failing tests:**
  - `request_sample_needs_the_capability_of_the_device` (409 with a clear message)
  - `request_sample_queues_one_command_for_two_requests`
  - `viewer_cannot_change_lists_or_verdicts` (403)
  - `verdict_and_list_changes_are_in_the_audit_log` (R27), with the old and the new value
  - `sync_sends_the_list_only_when_the_version_is_different`
  - `sync_of_an_older_agent_has_no_hash_list_and_no_request_sample`
  - `another_tenant_cannot_request_the_sample` (404)
- [ ] **Step 2: Run them.** Expected: FAIL.
- [ ] **Step 3: Implement,** and write the OpenAPI file again.
- [ ] **Step 4: Run the tests and the OpenAPI check.** Expected: PASS.
- [ ] **Step 5: Commit:** `feat(server): add routes for hash lists, verdict changes and sample requests`.

### Task 4: Deep scan settings on the server

**Files:**
- Create: `src/deep_scan/settings.rs`
- Modify: `src/deep_scan/config.rs`, `src/lib.rs` (`AppState.deep_scan`), migration of Task 2

**Interfaces (produces):**
- `GET` and `PUT /api/v1/admin/deep-scan/settings` (Owner): endpoint, region, bucket, addressing, access key identifier, secret, `max_upload_mib`, `sample_retention_days` (30), `artifact_retention_days` (90). The secret is write-only. The server encrypts it in the same way as the secrets of alert channels.
- `GET /api/v1/admin/deep-scan/settings/bucket-rules` (Owner): the lifecycle rule and the CORS rule as JSON to copy. The server does not change the bucket (R34).
- `AppState::deep_scan_config(&self) -> Option<Arc<DeepScanConfig>>`. Environment variables come before the stored settings, and the response then has `managed_by_environment: true`.

- [ ] **Step 1: Write the failing tests:** `settings_never_return_the_secret`, `an_empty_secret_keeps_the_stored_secret`, `stored_settings_turn_deep_scan_on_without_restart`, `environment_settings_come_first_and_are_read_only` (409), `an_http_endpoint_is_refused_unless_it_is_loopback`, `settings_changes_are_audited_without_the_secret`.
- [ ] **Step 2: Run them.** Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run the tests.** Expected: PASS.
- [ ] **Step 5: Commit:** `feat(server): add deep scan settings`.

### Task 5: Hash lists on the agent and the fleet block

**Files:**
- Create: `client/crates/zorva-protect/src/hash_lists.rs`
- Modify: `zorva-protect/src/{lib.rs,store.rs}`, `zorva-protect/src/scanner/{engine.rs,fanotify.rs,watcher.rs}`, `zorva-agent/src/lib.rs` (sync)

**Interfaces (produces):**
- `HashLists::load(store, dir: &Path) -> Self` and `HashLists::decide(&self, sha256: &str, now: DateTime<Utc>) -> ListDecision { Deny(ListSource), Allow(ListSource), None }`. Order: local `deny`, administrator `deny`, local `allow`, administrator `allow`, analysis `deny`, analysis `allow`.
- `HashLists::replace_signed(&self, store, SignedHashList) -> Result<(), HashListError>`. It writes to SQLite before it changes the list in memory.
- Rule name of a block: `DeepScan.HashList`. A block also puts the file in quarantine.
- Local file format: `[[entry]]` with `sha256`, `kind` and optional `expires_at` and `note`. A file with an error does not stop the agent. The agent records the file name and ignores that file.

The scanner calculates the SHA-256 of each file now. The lists use this hash, so a block needs no second read. A list change increases `policy_gen`, so the verdict cache does not keep an old result.

- [ ] **Step 1: Write the failing tests:**
  - `a_deny_entry_blocks_and_quarantines_the_file`
  - `a_list_change_makes_the_cached_verdict_invalid`
  - `an_analysis_deny_entry_does_not_block_a_file_of_an_installed_package`, and `an_administrator_deny_entry_blocks_it`
  - `only_an_administrator_allow_entry_overrides_a_local_detection`
  - `a_local_deny_entry_comes_before_a_server_allow_entry`
  - `the_last_signed_list_stays_after_a_restart_without_server` (R30)
  - `an_expired_allow_entry_has_no_effect_offline`
  - `a_bad_signature_or_lower_version_keeps_the_list_and_records_a_tamper_event`
  - `a_file_with_an_error_does_not_stop_the_other_files`
- [ ] **Step 2: Run them.** Expected: FAIL.
- [ ] **Step 3: Implement.**
- [ ] **Step 4: Run the tests.** Expected: PASS.
- [ ] **Step 5: Commit:** `feat(protect): block files on signed and local hash lists`.

### Task 6: Agent escalation

**Files:**
- Create: `client/crates/zorva-agent/src/deep_scan/{mod.rs,queue.rs,upload.rs}`
- Modify: `zorva-agent/src/{lib.rs,commands.rs,isolation_commands.rs}`, `zorva-protect/src/{lib.rs,store.rs}`, `client/Cargo.toml` (`age`, only encryption), `client/supply-chain/`

**Interfaces:**
- Consumes: Task 1 types, `QuarantineEntry`, `GET /api/v1/deep-scan/recipients`.
- Produces: `Queue` in SQLite with the states `new`, `waiting_for_admin`, `requested`, `uploading`, `done` and `failed`. `encrypt_from_vault(entry: &QuarantineEntry, recipients: &[Recipient], out: &Path) -> Result<EncryptedObject, UploadError>`. `ProtectionEventKind::SampleUploaded`.

Rules:
- The agent reads only the vault file. It compares the SHA-256 with the quarantine record before it encrypts.
- For an unknown executable, the source is the open file descriptor of the fanotify event. The agent copies the file to a private folder with mode `0700`.
- The agent checks the active policy again immediately before the upload.
- The HTTP client for the bucket has no client certificate and follows no redirects. The URL must be HTTPS, or HTTP to a loopback address.
- A failed upload tries again after 1, 5 and 30 minutes, and then becomes `failed`. The encrypted copy is deleted in each final state.

- [ ] **Step 1: Write the failing tests** with a local HTTP server as the bucket:
  - `policy_off_sends_nothing`, also no hash
  - `ask_admin_sends_the_hash_and_uploads_only_after_request_sample`
  - `auto_uploads_without_request`
  - `request_sample_with_policy_off_fails_the_command` (R1)
  - `a_policy_change_before_the_upload_stops_it`
  - `a_restored_file_fails_the_command_with_a_reason`
  - `the_event_is_recorded_before_the_upload_starts`, and `no_event_means_no_upload` (R2)
  - `the_queue_continues_after_a_restart` and `offline_submissions_wait`
  - `automatic_submissions_stop_at_20_in_an_hour`
  - `the_uploaded_object_decrypts_to_the_quarantined_file`
- [ ] **Step 2: Run them.** Expected: FAIL.
- [ ] **Step 3: Implement.** Linux declares the capability `deep_scan.submit`. Windows does not (#158).
- [ ] **Step 4: Run the tests, `just rust-security client` and `just license-boundary`.** Expected: PASS.
- [ ] **Step 5: Commit:** `feat(agent): send quarantined and unknown files to deep scan`.

### Task 7: Show uploads to the device user

**Files:**
- Modify: `zorva-ipc/src/lib.rs` (`LocalServiceStatus.deep_scan`), `zorva-cli/src/lib.rs`, `client/crates/{zorva,eep-gui}/src/` (status page and notification), `web/src/content/docs/user/`

**Interfaces (produces):** `DeepScanLocalStatus { quarantined: UploadMode, unknown_executables: bool, last_upload: Option<UploadRecord { at, path, sha256 }>, waiting: u32 }`

- [ ] **Step 1: Write the failing tests:** `status_shows_policy_and_last_upload` (the exact text of RFC-0010 section 5.4), `status_says_off_without_policy`, `an_upload_event_makes_a_notification` with the text "Zorva sent a file for analysis: tool.bin. Your administrator gets the result."
- [ ] **Step 2: Run them.** Expected: FAIL.
- [ ] **Step 3: Implement,** and add the user documentation.
- [ ] **Step 4: Run the tests and `just docs`.** Expected: PASS.
- [ ] **Step 5: Commit:** `feat(client): show deep scan uploads to the device user`.

### Task 8: Console pages

**Files:**
- Create: `server/console/pages/deep-scan/{index,lists,[id]}.vue`, `server/console/components/DeepScanSettings.vue`, `server/console/utils/deepScan.ts`, `server/console/tests/deepScan.test.mjs`
- Modify: `server/console/{app.vue,composables/useMdmApi.ts,types/mdm.ts,package.json}`, `pages/settings.vue`, `web/src/content/docs/admin/`

**Interfaces (produces):** in `utils/deepScan.ts`: `sha256Hex(blob: Blob): Promise<string>`, `encryptFor(recipients: string[], blob: Blob): Promise<Blob>`, `submitFile(api, file, onState): Promise<SubmitResult>`.

Pages: jobs and submissions that wait for approval with **Request sample**, a report page with the three actions of RFC-0010 section 5.2, hash lists, and settings with the analysis services, enrolment codes and the bucket rules. The policy editor gets the `deep_scan` section. The page shows a file as text only, and never links to an object in the bucket.

- [ ] **Step 1: Write the failing tests:** `the encrypted file decrypts to the source file`, `a known hash is not uploaded`, `the browser sends only the signed headers`, `a file larger than the limit is refused before encryption`, `a bucket without CORS rule gives a clear message`.
- [ ] **Step 2: Run them.** `npm --prefix server/console test`. Expected: FAIL.
- [ ] **Step 3: Implement.** Use the components and the styles of the current pages.
- [ ] **Step 4: Run the tests and the build. Open each page in a browser** with a server that has test data. Try a file of 200 MiB, because RFC-0010 section 13 has this open question.
- [ ] **Step 5: Commit:** `feat(console): add deep scan pages`.

### Task 9: End-to-end test and documentation

**Files:**
- Create: the Fedora 45 scenario in `tests/vm/`
- Modify: `.github/workflows/ci.yml`, `web/src/content/docs/admin/`

The scenario has a server with Garage, one analysis service and two enrolled devices.

- [ ] **Step 1: Write the scenario** with these checks:
  1. Device A quarantines the EICAR file. The server has the hash, and the bucket has no object (R1).
  2. An administrator requests the sample. `zorva-cli status` on device A shows the upload (R2).
  3. The verdict is `malicious`, and the list has a `deny` entry (R26).
  4. Device B gets the list and blocks a file with this hash. Use a harmless program with an administrator `deny` entry for the start test, because the local engines already detect EICAR.
  5. Stop the server. Device B blocks the file again after a restart (R30).
- [ ] **Step 2: Run it on the branch in CI.** Expected: PASS.
- [ ] **Step 3: Write the administrator pages:** store setup, bucket rules, policy settings, sample requests, lists and verdict changes.
- [ ] **Step 4: Run all checks.** Expected: PASS.
- [ ] **Step 5: Commit:** `test(deep-scan): add the fleet block end-to-end test`.

## Requirements and tasks

| Requirement | Task |
|---|---|
| R1, R2 | 6, 7, 9 |
| R3, R4 | 1, 2, 8 |
| R7 | 6, 8 |
| R26 to R28 | 2, 3 |
| R29, R30 | 3, 5, 9 |
| R34 | 4 |

R31 to R33 (`run-script`) are in phase 5. R37 and the `verify` job are in [#157](https://github.com/OpenHATOS/zorva/issues/157).
