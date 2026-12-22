# Deep Scan Phase 5 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task by task. Each task is one commit. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 5 [#112](https://github.com/OpenHATOS/zorva/issues/112). Phase 4 is in [pull request #174](https://github.com/OpenHATOS/zorva/pull/174). The work starts on a branch that contains phase 4.

**Goal:** `zorva-cli run-script <url>` downloads an install script one time, checks it, and starts the same bytes that it checked.

**Architecture:** The CLI downloads and starts the script with the account of the user. It asks `zorvad` over the local socket for the list decision, the submission and the verdict, because only `zorvad` has the device certificate. The static script rules and the selection of the interpreter move from the guest agent to a small permissive crate, which the CLI and the guest agent use.

**Tech Stack:** Rust 2024, clap, reqwest, axum (local socket), `age`.

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) sections 5.3, 5.5 and 6.13, requirements R1, R2, R31, R32, R33 and R42.

## Decisions that change the RFC

| RFC-0010 text | Decision | Reason |
|---|---|---|
| An enrolled device submits an unknown script. | A new policy field `upload_scripts` (default `false`) permits it. | R1 needs a permission for each source. The other two fields are for other files. |
| The submission has the source URL. | The URL has no user name, password, query or fragment. | These parts can contain secrets. |
| `--yes` works only when policy permits. | `--yes` skips the question for a script on an allow list, with the verdict `clean`, or with `unknown_script = "allow"`. In all other cases a person must answer. | One rule that a user can remember. |
| The RFC does not say what a `suspicious` verdict does. | It is the same as an unknown script, but `allow` becomes `ask_user`. | A warning must not start without a person. |
| The RFC does not limit the download address. | HTTPS only, also after a redirect. HTTP only to this computer. | Another person on the network can change a script on HTTP. |
| The question uses standard input. | The question uses `/dev/tty`. Without a terminal, the answer is no. | The script gets the standard input of the user. |

## Global constraints

- The new crate `client/crates/zorva-script` is `MIT OR Apache-2.0` and has no dependencies. `server/` uses it with a path dependency.
- The CLI never downloads the URL a second time (R31), and never starts a script with a `deny` entry or the verdict `malicious` (R32). There is no option to override this.
- The command works without a server and without `zorvad`. Without `zorvad`, the lists cannot be read. The CLI says so, and applies `ask_user`.
- The agent records the upload in the event log before the first byte leaves the device (R2). It sends no more than 20 scripts in each hour.
- Exit codes: the exit code of the script, 126 when the script did not start, 1 for an error before the decision.
- Limits: 5 MiB for a script, 30 seconds without data for the download.
- Text from a script, a URL or a report has no control characters when the CLI shows it.
- Linux only. Windows does not have the command.

## Review focus

1. **A script that changes between the check and the start.** The web server gives different bytes for a second request. The CLI makes one request. Test in Task 4.
2. **No terminal, for example in CI or `ssh host command`.** The CLI does not start an unknown script and does not wait. Test in Task 4.
3. **The user presses Ctrl-C while the script runs or while the CLI waits.** The private copy is deleted. Test in Task 4.
4. **A script that reads standard input.** It gets the input of the user, not the answer to the question. Test in Task 4.
5. **The server is slow or offline.** The CLI stops to wait after `script_verdict_wait_secs`, and shows the local findings. Test in Tasks 3 and 4.

---

### Task 1: Shared crate for script rules and interpreters

**Files:** Create `client/crates/zorva-script/{Cargo.toml,src/lib.rs,src/rules.rs,src/interpreter.rs}`. Modify `client/Cargo.toml`, `server/Cargo.toml`, `server/crates/zorva-analyzer-guest/{Cargo.toml,src/tools/scripts.rs,src/dynamic/launch.rs}` and the image build recipe.

**Interfaces (produces):**
- `rules::{Rule, Finding { rule, line: u32, hosts: Vec<String> }, find(text: &str) -> Vec<Finding>, MAX_FINDINGS}`. `Rule { DownloadExecute, DecodeExecute, ServiceCreate, CredentialRead }`.
- `interpreter::{Interpreter = Vec<String>, select(option: Option<&str>, script: &[u8]) -> Result<Vec<String>, String>}`. Order: option, first line, `sh`.

- [ ] **Step 1:** Move the rule tests and the interpreter tests of the guest to the new crate. Run them. Expected: FAIL to compile.
- [ ] **Step 2:** Move the code. The guest maps `Finding` to its `ScriptFinding`.
- [ ] **Step 3:** Run the tests of `zorva-script` and `zorva-analyzer-guest`, and build the guest images. Expected: PASS.
- [ ] **Step 4: Commit:** `refactor: share the script rules between the client and the analyzer`.

### Task 2: Policy field and downloads in the verdict

**Files:** Modify `client/crates/zorva-core/src/deep_scan/mod.rs`, `client/crates/zorva-ipc/src/deep_scan.rs`, `server/crates/zorva-server/src/{api_schema.rs,deep_scan/submissions.rs,deep_scan/store/}`, `server/console/{components/DeepScanPolicy.vue,utils/deepScan.ts}`.

**Interfaces (produces):**
- `DeepScanPolicy.upload_scripts: bool`, default `false`. The status line names it: `scripts of run-script`.
- `VerdictResponse.downloads: Vec<ScriptDownload { url: String, sha256: String }>`, `#[serde(default)]`, at most 20. The device route fills it from the proxied run.

- [ ] **Step 1: Write the failing tests:** `a_policy_from_before_run_script_permits_no_script_upload`, `the_verdict_of_a_script_names_its_downloads`, `another_tenant_gets_no_downloads`, `status_names_scripts`, and the console test for the policy text.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. The console form gets fields for `upload_scripts`, `unknown_script` and `script_verdict_wait_secs`.
- [ ] **Step 4:** Run all server and console checks. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(deep-scan): add the policy for scripts`.

### Task 3: Local routes of the agent

**Files:** Create `client/crates/zorva-agent/src/deep_scan/scripts.rs`, `client/crates/zorva-ipc/src/scripts.rs`. Modify `client/crates/zorva-agent/src/{lib.rs,deep_scan/mod.rs,deep_scan/upload.rs}`, `client/crates/zorva-protect/src/hash_lists.rs`.

**Interfaces (produces):**
- `POST /v1/scripts/check` with `ScriptQuery { sha256 }` gives `ScriptCheck { list: ScriptList { Deny | Allow | None }, note: Option<String>, unknown_script, wait_secs, can_submit: bool }`.
- `POST /v1/scripts/submit` with `ScriptSubmission { sha256, content_b64, source_url: Option<String>, interpreter: Option<String> }` gives `ScriptAnswer { Verdict { verdict, downloads }, Waiting, NotSent { reason } }`. Body limit: 8 MiB.
- `POST /v1/scripts/verdict` with `ScriptQuery` gives `ScriptAnswer`.
- `LocalServiceClient::{check_script, submit_script, script_verdict}`.

- [ ] **Step 1: Write the failing tests:** `a_local_deny_entry_applies_without_enrolment`, `a_script_is_not_sent_without_permission`, `a_script_is_sent_with_its_interpreter_and_a_url_without_secrets`, `the_event_is_stored_before_the_upload`, `content_that_does_not_agree_with_the_hash_is_refused`, `script_21_in_one_hour_is_not_sent`, `an_offline_server_gives_not_sent`, `a_large_body_is_refused`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement with the encryption, recipients and upload of phase 4.
- [ ] **Step 4:** Run all client checks. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(agent): check and submit scripts for the command line`.

### Task 4: The command

**Files:** Create `client/crates/zorva-cli/src/run_script/{mod.rs,download.rs,decide.rs}`, `client/crates/zorva-cli/tests/run_script.rs`. Modify `client/crates/zorva-cli/src/{lib.rs,main.rs}`.

**Interfaces (produces):**
- `zorva-cli run-script [--shell NAME] [--yes] URL [-- ARGS...]`
- `decide(facts: &Facts, yes: bool) -> Decision { Start, Ask, Refuse(String) }`, a pure function.

- [ ] **Step 1: Write the failing tests:** a table test for `decide` with each list result, verdict, action and `--yes`. With the program and a local web server: `the_script_is_downloaded_one_time`, `a_denied_script_does_not_start`, `without_a_terminal_an_unknown_script_does_not_start`, `the_script_gets_stdin_arguments_and_gives_its_exit_code`, `the_copy_is_private_and_deleted`, `plain_http_and_a_redirect_to_http_are_refused`, `a_script_larger_than_5_mib_is_refused`, `control_characters_are_not_shown`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run all client checks. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(cli): add run-script`.

### Task 5: Documentation and end-to-end test

- [ ] **Step 1:** Add a user page for `run-script` and the policy fields to `web/`.
- [ ] **Step 2:** Add three checks to `tests/e2e/deep-scan/run.sh`: a script with the verdict `malicious` does not start, an allowed script starts with `--yes`, and a device without enrolment obeys a local list file.
- [ ] **Step 3:** Run `just vm-deep-scan` and `just docs`. Expected: PASS.
- [ ] **Step 4: Commit:** `test(deep-scan): add run-script to the end-to-end test`.
