# Deep Scan Phase 8 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task by task. Each task is one commit. Steps use checkbox (`- [ ]`) syntax for tracking.

**Tracking:** epic [#107](https://github.com/OpenHATOS/zorva/issues/107), phase 8 [#115](https://github.com/OpenHATOS/zorva/issues/115).

**Goal:** An Owner can permit the server to ask public sources about a hash before a device sends the file.

**Architecture:** A new module `deep_scan::lookup` in `zorva-server` asks CIRCL hashlookup and MalwareBazaar at the same time. The submission route uses it for a device when there is no verdict for the hash. A hit becomes a list entry with the source `lookup`.

**Tech Stack:** Rust 2024, reqwest, PostgreSQL, Nuxt.

**Spec:** [RFC-0010](RFC-0010-Deep-Scan-Sample-Analysis-in-Isolated-VMs) section 6.14, requirement R35.

## Findings of 2026-12-22

- CIRCL hashlookup needs no key. For the EICAR test file, it returns a normal entry with the field `KnownMalicious`. Thus, "known" does not mean "safe".
- CIRCL says that a match does not show if a file is malicious. The field `hashlookup:trust` is from 0 to 100. A value above 50 means that more than one source has the file.
- MalwareBazaar needs the header `Auth-Key`. The key is free, but commercial use can need a subscription.

## Decisions that change the RFC

| RFC-0010 text | Decision | Reason |
|---|---|---|
| A hit adds a `lookup` entry. | A MalwareBazaar hit adds `deny`. A CIRCL hit adds `allow` only without `KnownMalicious`, and only with `hashlookup:trust` above 50. | See the findings. |
| The server does a lookup before it issues an upload URL. | Only for a device. An administrator who uploads a file wants an analysis. | The lookup must not replace a request of a person. |
| A known file does not need an upload. | A file from the quarantine never gets `allow` from a lookup. | A local scan found something. A public list must not remove that result. |
| An Owner turns the lookups on. | Each source has its own setting. | MalwareBazaar needs a key and has different terms. |

## Global constraints

- Both sources are off by default. Only the SHA-256 hash leaves the server (R35): no tenant, no device, no path and no name of the organization.
- A `lookup` entry has an expiry of 30 days, and a note with the name of the source. Entries of an administrator and of the analysis have priority.
- The lookups have a limit of 5 seconds together. After an error, the submission continues as without lookups.
- The server encrypts the MalwareBazaar key as the secret of the object store, and never returns it.
- Migration 0044. Each new route is in the route table of `rbac.rs`, only for an Owner of the default organization.
- Without a report, the verdict route answers from the `lookup` entry, so that `run-script` does not wait.

## Review focus

1. **A tool for attacks that CIRCL knows as a normal file.** The entry expires, an administrator can see its source and replace it, and local scans continue. Test in Task 2.
2. **A source is slow or not available.** The submission continues in 5 seconds or less. Test in Task 1.
3. **A source sends an answer for a different hash, or a very large answer.** The server ignores it. Test in Task 1.
4. **A second organization submits the same hash.** It gets its own entry, and it does not learn about the first one. Test in Task 2.
5. **The Owner turns a source off.** No new lookup occurs. Existing entries stay until they expire, and the console says so. Test in Task 3.

---

### Task 1: Lookup client

**Files:** Create `server/crates/zorva-server/src/deep_scan/lookup.rs`.

**Interfaces (produces):** `LookupConfig { circl: bool, bazaar_key: Option<String> }`. `lookup(&LookupConfig, &Sha256Hex, allow_permitted: bool) -> Option<Hit>`. `Hit { kind: ListKind, note: String }`. A `deny` hit has priority over an `allow` hit.

- [ ] **Step 1: Write the failing tests** with a local service: `only_the_hash_leaves_the_server` (complete request, with headers), `a_known_malicious_file_is_not_allowed`, `a_file_with_low_trust_is_not_allowed`, `a_malware_hit_wins`, `an_answer_for_another_hash_is_ignored`, `a_slow_or_large_answer_is_no_hit`, `sources_that_are_off_get_no_request`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run the server tests. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(server): ask public sources about a hash`.

### Task 2: Submissions and lists

**Files:** Modify `deep_scan/{submissions.rs,store/lists.rs,store/mod.rs}`.

**Interfaces (produces):** `store::add_lookup_entry(store, tenant, sha256, &Hit, now)`. A device gets `Known` with the verdict `clean` or `malicious` and the nil UUID as `report_id`.

- [ ] **Step 1: Write the failing tests** for the memory store and PostgreSQL: `a_hit_adds_an_entry_and_needs_no_upload`, `a_quarantined_file_gets_no_allow_entry`, `an_administrator_upload_uses_no_lookup`, `other_entries_have_priority`, `an_expired_entry_is_no_verdict`, `each_tenant_gets_its_own_entry`, `the_verdict_route_answers_from_a_lookup_entry`.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement.
- [ ] **Step 4:** Run the server and PostgreSQL tests. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(server): use public hash sources before an upload`.

### Task 3: Settings, console and documentation

**Files:** Create `server/crates/zorva-server/migrations/0044_deep_scan_lookups.sql`. Modify `deep_scan/settings.rs`, `rbac.rs`, `api_schema.rs`, `server/console/components/DeepScanSettings.vue`, `web/src/content/docs/admin/{deep-scan,hash-lists}.md`.

**Interfaces (produces):** `GET` and `PUT /api/v1/admin/deep-scan/settings/lookups` with `{ circl, malware_bazaar, has_key }` and the new key. The settings also apply when the environment sets the object store.

- [ ] **Step 1: Write the failing tests:** `lookups_are_off_by_default`, `only_an_owner_changes_lookups`, `the_key_is_never_returned`, `malware_bazaar_needs_a_key`, `the_audit_log_has_the_change_without_the_key`, and console tests for the texts.
- [ ] **Step 2:** Run them. Expected: FAIL.
- [ ] **Step 3:** Implement. The console and the documentation say that hashes leave the organization, and give the terms of MalwareBazaar.
- [ ] **Step 4:** Run all server, console and documentation checks. Expected: PASS.
- [ ] **Step 5: Commit:** `feat(deep-scan): add the settings for public hash lookups`.
