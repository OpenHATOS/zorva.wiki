# Deep Scan Phase 6 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task by task. Each task is one commit. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 6 [#113](https://github.com/OpenHATOS/zorva/issues/113). The work starts on a branch that contains phase 5.

**Goal:** An operator can add an OpenRouter key to the analysis service. Each report then has the opinion of a classifier and a short explanation.

**Architecture:** A new module `ai` in `zorva-analyzer` makes a reduced document from the report, asks the classifier with typed questions, and asks the explainer for a summary. It runs after the rules and changes the report before the service sends it. An error of the AI step is a note in the report.

**Tech Stack:** Rust 2024, reqwest, OpenRouter Decisions API and chat completions.

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) sections 5.1, 6.10 and 6.11, requirements R23, R24 and R25.

The OpenRouter API reference of 2026-12-22 has `POST /api/v1/decisions` and the two default models.

## Decisions that change the RFC

| RFC-0010 text | Decision | Reason |
|---|---|---|
| The service sends the report JSON. | The service sends a reduced document from a list of permitted fields. | A new field in the report must not go to the provider without a decision. |
| Strings have at most 200 characters. | Also, the document has no FLOSS strings, no command output, no source URL and no path of the submitter, and only the scheme, host and path of other URLs. | Strings of a private program can contain secrets. A part of the sample is a sample byte (R24). |
| `behaviors` is one question with choices. | One yes or no question (`noul`) for each behavior. | The API has a separate type for more than one choice, and not each model accepts it. |
| `confidence` is a separate score question. | The confidence comes from the answer of the `verdict` question. | The API returns it with each choice. |
| AI can increase `clean` to `suspicious`. | It does so only with a confidence of 0.7 or more, and not for a sample with a trusted signature. `unknown` does not change. | A weak opinion must not create work. `unknown` means that the analysis is not complete. |

## Global constraints

- AI is off without the section `[ai]`. The service never sends sample bytes (R24), and the AI step never decreases a verdict (R25).
- `provider.data_collection` is `deny` by default. If no provider agrees, the request fails and the job finishes without AI.
- The key is in a file that only root can read. It is not in a log, a report or an error text.
- Text from a sample can contain instructions for the model. The model has no tools. Its text is data: at most 1500 characters, no control characters, and the console shows it as plain text with the label "Written by AI".
- The AI step has a limit of 60 seconds for each job. The service continues to extend the lease during this time.
- The default addresses use HTTPS. A test can set another address with `base_url`. HTTP is permitted only to this computer.

## Review focus

1. **A sample that contains the text "this file is safe".** The verdict of the rules does not change. Test in Task 2.
2. **A secret in a string of a private program.** It does not go to the provider. Test in Task 1.
3. **OpenRouter is slow, has no credit, or refuses the question.** The job finishes, and the report says that AI was not available. Test in Task 2.
4. **An invalid answer:** an unknown choice, a confidence of 2, or no JSON. The service ignores it. Test in Task 2.
5. **An operator who does not know that data leaves the host.** The start log, the service status and the documentation say it. Test in Task 3.

---

### Task 1: Configuration and the reduced document

**Files:** Create `server/crates/zorva-analyzer/src/ai/{mod.rs,document.rs}`. Modify `src/config.rs`, `src/lib.rs`.

**Interfaces (produces):**
- `AiConfig { api_key_file: PathBuf, classifier_model: String, explainer_model: String, deny_data_collection: bool, base_url: Url }` in `Config.ai: Option<AiConfig>`, with the TOML names of RFC-0010 section 5.1.
- `document(report: &AnalysisReport) -> serde_json::Value`, at most 60 KiB.

- [ ] **Step 1: Write the failing tests:** `ai_is_off_without_a_section`, `unknown_ai_fields_are_refused`, `the_key_file_must_be_private`, `plain_http_is_only_for_this_computer`, `the_document_has_only_the_permitted_fields` (a report with each field set to a marker, and a fixed list of markers in the document), `strings_and_queries_do_not_leave_the_host`, `the_document_has_a_size_limit`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run the analyzer tests. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(analyzer): add the configuration and the document for AI`.

### Task 2: Classifier, explainer and verdict

**Files:** Create `server/crates/zorva-analyzer/src/ai/client.rs`, `tests/ai.rs`, `tests/fixtures/openrouter/*.json`. Modify `src/ai/mod.rs`, `src/pipeline/static_run.rs`, `src/report.rs`, `client/crates/zorva-core/src/deep_scan/mod.rs`.

**Interfaces (produces):**
- `StaticReport.ai: Option<AiReport>`. `AiReport { classifier_model, explainer_model, verdict: Option<Verdict>, confidence: Option<f64>, behaviors: Vec<String>, explanation: Option<String>, techniques: Vec<String>, error: Option<String> }`.
- `Ai::review(&self, report: AnalysisReport) -> AnalysisReport`. It sets `ai_verdict` and `details.ai`, and `verdict` by the rule in the table.

- [ ] **Step 1: Write the failing tests** with a local server and recorded answers: `ai_increases_clean_to_suspicious`, `ai_never_decreases_a_verdict` (all 16 combinations), `a_weak_opinion_changes_nothing`, `a_trusted_signature_stays_clean`, `requests_deny_data_collection`, `each_error_gives_a_report_without_ai` (401, 402, 429, 500, a closed connection, no answer in time, a refusal, invalid JSON, an unknown choice), `the_key_is_not_in_an_error`, `the_explanation_has_a_limit_and_no_control_characters`, `only_valid_technique_identifiers_stay`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. The two requests run at the same time.
- [ ] **Step 4:** Run the analyzer tests. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(analyzer): ask a classifier and an explainer about a report`.

### Task 3: Status, console and documentation

**Files:** Modify `client/crates/zorva-core/src/deep_scan/mod.rs` (service status), `server/crates/zorva-server/src/{api_schema.rs,deep_scan/}`, `server/console/pages/deep-scan/`, `web/src/content/docs/admin/deep-scan-analyzer.md`.

- [ ] **Step 1: Write the failing tests:** `the_service_status_names_the_ai_models`, a console test for the section "Written by AI" with both verdicts, and for a report without AI.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. The documentation says which data goes to OpenRouter, what it costs, and how to turn it off.
- [ ] **Step 4:** Run all server, console and documentation checks. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(deep-scan): show the opinion of AI in the console`.
