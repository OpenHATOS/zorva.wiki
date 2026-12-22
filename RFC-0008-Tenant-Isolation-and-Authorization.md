# RFC-0008: Tenant Isolation and Authorization

- **Status:** implemented
- **Date:** 2026-12-15
- **Authors:** Zorva contributors
- **Reviewers:** Not yet assigned
- **PRD:** None
- **Target milestones:** None
- **Tracking issues:** [Zorva #12](https://github.com/OpenHATOS/zorva/issues/12)
- **Background research:** None

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in BCP 14
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119)
[RFC 8174](https://www.rfc-editor.org/rfc/rfc8174) when, and only when,
they appear in all capitals, as shown here.

## 1. Summary

This draft proposes a tenant boundary for the management server.
It identifies the data, authorization, migration, and test work for issue #12.
The current server does not have this tenant boundary.

## 2. Motivation

An operator can currently manage the full server fleet.
The server has `Owner`, `Admin`, and `Viewer` roles.
The database does not give a tenant to each device or administrator.
Thus, the current server does not isolate different organizations.

## 3. Goals and non-goals

### Goals

- Isolate each tenant's devices, policies, events, and administration data.
- Add explicit permissions for the roles in issue #12.
- Keep the single-organization self-hosted setup usable.
- Keep existing device identities and offline client behavior.

### Non-goals

- Claim isolation from a database superuser or server host administrator.
- Change local device policy when the server is offline.
- Enable new telemetry or log collection.

## 4. Requirements

| ID | Requirement | Implements |
|----|-------------|------------|
| RFC-0008-R1 | When an operator requests tenant data, the server SHALL authorize the operator for that tenant before it returns the data. | Issue #12 |
| RFC-0008-R2 | When an operator requests a mutation, the server SHALL authorize the action for the operator's role and tenant. | Issue #12 |
| RFC-0008-R3 | When a request names a resource from another tenant, the server SHALL return an RFC 9457 `403 Forbidden` response. | Issue #12 |
| RFC-0008-R4 | When the server processes device traffic, the server SHALL derive the tenant from the authenticated device identity. | Issue #12 |
| RFC-0008-R5 | When the server creates a tenant-owned resource, the server SHALL bind the resource to the authorized tenant. | Issue #12 |
| RFC-0008-R6 | When a database relationship connects tenant-owned resources, the database SHALL reject relationships across tenants. | Issue #12 |
| RFC-0008-R7 | When a background task processes tenant data, the task SHALL use the tenant of the associated resource. | Issue #12 |
| RFC-0008-R8 | When a migration assigns existing data to a default tenant, the migration SHALL preserve the existing resource identities. | Issue #12 |
| RFC-0008-R9 | When an operator action changes tenant data, the server SHALL record the actor, tenant, action, result, and time. | Issue #12 |
| RFC-0008-R10 | When an operator requests an action without the required permission, the server SHALL return an RFC 9457 `403 Forbidden` response. | Issue #12 |
| RFC-0008-R11 | When the server cannot establish the tenant context, the server SHALL deny the request. | Issue #12 |
| RFC-0008-R12 | When a server restarts or a database connection returns to the pool, the server SHALL NOT reuse a tenant context for another request. | Issue #12 |
| RFC-0008-R13 | When the device has no server connection, the client SHALL continue to apply its last local policy. | Mission |
| RFC-0008-R14 | When the server records an operator action, the server SHALL make an unauthorized change to that record detectable. | Issue #12 |

## 5. Guide-level explanation

This section describes the target behavior, not current behavior.
An administrator selects an organization for a session.
The console shows only resources for that organization.
A user with no permission for an action receives a `403` response.
A self-hosted server can use one default organization.
The server does not need a hosted service for this mode.

## 6. Reference-level explanation

### Current boundary

PR #171 ([commit 0f64819](https://github.com/OpenHATOS/zorva/commit/0f64819), issue #147) adds multi-tenant isolation across PostgreSQL, the memory store, device sync, background workers, and the administrator console.
Migration `0040_tenants_and_isolation.sql` creates the `tenants` and `tenant_memberships` tables and seeds a `default` tenant (`00000000-0000-0000-0000-000000000001`).
The migration assigns all existing devices, packs, groups, alerts, enrollment codes, mesh records, and administrators to the `default` tenant and keeps their original IDs.
Composite foreign keys and triggers in PostgreSQL prevent cross-tenant links across device assignments, groups, rollouts, and checks.
Per-request middleware resolves `TenantContext` from the session or `X-Zorva-Tenant-Id` header, checks membership, and returns RFC 9457 `403 Forbidden` for cross-tenant paths.
Device sync, mesh maps, alert dispatch, and webhook delivery derive their tenant from the authenticated device identity.
The administrator console shows an organization selector only when the signed-in operator belongs to more than one tenant.
PR #172 ([commit 05b9af6](https://github.com/OpenHATOS/zorva/commit/05b9af6), issue #148) adds the fail-closed five-role RBAC permission matrix (`server/crates/zorva-server/src/rbac.rs`) and HMAC-SHA256 tamper-evident audit chain (migration `0041_rbac_and_audit_integrity.sql`, `audit_integrity.rs`).
PR #173 ([commit 9700174](https://github.com/OpenHATOS/zorva/commit/9700174), issues #146 and #12) adds pure-`ring` OIDC ID-token verification (`oidc_verify.rs`, zero new dependencies) and explicit session-bound `(issuer, subject)` account linking (`0042_oidc_bindings.sql`, `oidc_binding.rs`, and `server/console/pages/settings.vue`).

### Resource inventory

This inventory uses the migrations through `0029_admin_auth_challenges.sql`.
It is a review list, not a claim that the current tables enforce tenant scope.
Each name below must have an approved scope before multi-tenant release.

| Resource group | Tables | Scope decision for review |
|---|---|---|
| Device identity | `devices`, `device_certificates`, `device_certificate_usage`, `unenroll_tokens`, `enrollment_codes` | Bind each device and enrollment code to one tenant. |
| Device records | `tamper_events`, `recovery_key_escrows`, `recovery_key_audit`, `check_results`, `check_result_changes`, `device_check_catalogs`, `host_isolation_events`, `device_commands`, `protection_events` | Follow the device tenant. Check each read and mutation. |
| Administrators | `admin_users`, `admin_passkeys`, `admin_sessions`, `admin_bootstrap_tokens`, `admin_auth_challenges`, `admin_oidc_states`, `admin_audit_events` | Define global identity, membership, session tenant, bootstrap, and audit scope. |
| Checks and fleet | `check_retention_settings`, `check_packs`, `device_assignments`, `device_groups`, `device_group_members`, `rollout_rings`, `check_exceptions` | Define tenant ownership and the rules for built-in packs. |
| Audit and alerts | `audit_events`, `audit_sinks`, `alert_channels`, `alert_deliveries`, `alert_digest_queue`, `scheduled_alerts`, `webhook_outbox` | Bind each event, destination, queue item, and task to its tenant. |
| Mesh | `mesh_nodes`, `mesh_certificates`, `private_resources`, `access_grants`, `dns_records` | Define tenant ownership and address, name, and key allocation. |

A device foreign key alone does not prove the tenant of a second related resource.
For example, `device_group_members` connects a group and a device.
The database must reject a group and device from different tenants.
The `webhook_outbox` refers to a device event and also needs a tenant-scoped destination.
An `admin_auth_challenges` row can have no user ID.
The design must establish its context before it can authorize a tenant session.
The `admin_oidc_states` table has no user or tenant column in the current schema.
The OIDC flow must bind its state to the correct tenant context.
[Commit 4f99e5d](https://github.com/OpenHATOS/zorva/commit/4f99e5d) binds the login state to a browser cookie.
[Commit 75aad70](https://github.com/OpenHATOS/zorva/commit/75aad70) adds PKCE to the authorization code flow.
The server stores the verifier with the single-use login state.
A local browser test at `75aad70` used a mock provider and an HTTPS server with a self-signed certificate.
The mock provider checked the PKCE verifier before it returned an access token.
The mock provider used HTTP on the local host.
The test reached the console and received an Owner session from the in-memory store.
[Commit e9bc2b4](https://github.com/OpenHATOS/zorva/commit/e9bc2b4) requires Owner setup before an OIDC sign-in.
A new OIDC account starts with the Viewer role.
The test did not use an external identity provider or prove tenant isolation.
The server does not validate an ID token or associate accounts with an issuer and subject.
A verifier must check the signature, issuer, audience, expiry, nonce, and user-info subject.
It must also check the authorized party and the token issue time.
The verifier must use the configured issuer and trusted provider keys.
The account migration must not associate an existing account from an email claim alone.

### Proposed OIDC account binding and migration

PR #173 ([commit 9700174](https://github.com/OpenHATOS/zorva/commit/9700174), issues #146 and #12) implements this design in `server/crates/zorva-server/src/oidc_verify.rs`, `oidc_binding.rs`, and migration `0042_oidc_bindings.sql`.
The verifier uses `ring::signature` from the existing vetted dependency set (`RS256`, `ES256`, `ES384`, and `EdDSA`) with JWKS caching and refresh on unknown `kid`, so `cargo vet`, `cargo audit`, and `cargo deny` pass without new crates or `RUSTSEC-2023-0071` exposure.
The callback verifies exact `iss`, `aud`, `azp`, `exp`, bounded `iat` (10-minute maximum age), single-use `nonce`, and `UserInfo` `sub` equality.
Account lookup uses `(issuer, subject)` in `admin_oidc_identities`, rejects email collisions with `403 Forbidden`, supports cross-site `SameSite=Strict` pending links confirmed with a link-bound sign-in-key challenge, supports passkey-guarded unlinking, and provides an Owner/GlobalAdmin recovery endpoint (`POST /api/v1/admin/users/{id}/oidc-identities`) for existing OIDC-only accounts without sign-in keys.
Each binding, provisioning, recovery, or unlink writes a sealed audit record in the same transaction.
The server stores the issuer and subject from a verified ID token with an administrator user ID.
The issuer and subject pair is unique across administrator users.
The server compares the two values with the rules in the [OIDC Core specification](https://openid.net/specs/openid-connect-core-1_0.html).
An email address is user data. It does not select an existing account.
The user-info subject must equal the subject in the verified ID token.

An existing user starts a binding from a session that used a sign-in key.
The start request checks the session and CSRF token.
The current session record does not identify the sign-in method.
A session alone cannot prove that its user used a sign-in key.
The binding flow needs a new sign-in-key assertion for the initiating session.
The assertion challenge must expire and must be usable only one time.
The challenge must identify the binding request and cannot authorize a different request.
The server must consume the challenge in one atomic operation.
The server must reject an assertion from a different session or user.
A new OIDC authorization flow returns the verified provider identity.
The flow state is single-use, expires, and identifies the session that started it.
The user confirms the identity in the same session before the server saves the binding.
The administrator session cookie uses `SameSite=Strict`.
A browser does not send this cookie on a cross-site provider callback.
The callback must use the single-use state to find the pending link request.
The callback must not save the binding or issue a new session.
The next same-origin request must check the initial session, CSRF token, and sign-in-key assertion.
A browser test must check this flow with a provider on a different site.

[MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie) describes the cookie behavior.
The server rejects a binding if a different user owns the issuer and subject pair.
The server records the binding and its audit event in one transaction.
The server does not move a binding when the provider changes an email address.

On upgrade, existing users and sign-in keys stay available.
The migration does not make bindings from existing email addresses.
An OIDC identity without a binding cannot access an existing account.
Before new-user provisioning, the design must specify if an invitation is necessary for a new identity.
The design must also specify binding removal, provider replacement, recovery, and administrator review.
The Owner sign-in key remains a recovery path during the migration.

Tests cover invalid signatures and claims, nonce and subject mismatches, and signing key changes.
Tests also cover email collisions, concurrent bindings, a second binding, and a rejected audit write.
Tests reject expired state and confirmation from a different session.
Tests check the migration with existing Owner, Admin, and Viewer accounts.
Tests do not use a verified email address as proof that an existing user owns an identity.

A dependency check on 2026-12-15 found 65 unvetted packages with `openidconnect` 4.0.1.
The check used `cargo vet --locked` with default features disabled.
`jsonwebtoken` 9.3.1 added one unvetted package but has [CVE-2026-25537](https://nvd.nist.gov/vuln/detail/CVE-2026-25537).
`jsonwebtoken` 12.0.0 with AWS-LC added seven unvetted packages.
These results are not an audit and do not give approval for a dependency.
No candidate is part of the server at this time.

A detached trial uses `openidconnect` 4.1.0 with default features disabled.
The server dependency license check passed on 2026-12-16.
The locked `cargo vet` check found 69 package versions without audit coverage.
The advisory database from 2026-12-14 reported [RUSTSEC-2023-0071](https://rustsec.org/advisories/RUSTSEC-2023-0071.html) for the trial's `rsa` dependency.
The trial uses public keys for signature verification, but the advisory check still fails.
The trial must pass the project dependency checks before it can merge.

A disposable PostgreSQL 18 test applied server migrations 1 through 32.
The test added an Owner, an Admin, a Viewer, and their sign-in keys.
It then applied the trial migrations through version 38.
The test preserved the account IDs, roles, keys, and key counters.
It created no identity binding from an email address.
The test ran in a transaction and rolled back the test schema.
The PostgreSQL server stopped after the test.
The trial remains outside `main` and does not provide tenant isolation.

A browser test used the trial server and a synthetic OIDC provider.
The server and provider used different loopback IP addresses.
The browser opened a page on the provider site before the callback.
The callback did not contain the strict administrator session cookie.
The original session showed the pending provider identity.
The browser sign-in key confirmed the link.
A later OIDC sign-in returned the linked Owner account.
The test used an in-memory store and HTTP on loopback.
It did not test a public provider, HTTPS deployment, or PostgreSQL browser flow.
The test services stopped after the test.

The `openidconnect` 4.0.1 ID token verifier needs more policy checks.
Its default issue-time verifier accepts each issue time.
It does not check the authorized party claim by default.
The application must configure an issue-time limit and check the authorized party.
The [verifier source](https://docs.rs/crate/openidconnect/4.0.1/source/src/verification/mod.rs) documents these defaults.
These observations do not give approval for the dependency or show that the verifier is complete.

The memory store has separate maps for devices, authentication, checks, packs, fleet, alerts, and mesh.
Each store operation must use the same tenant rules as PostgreSQL.
The review must also cover generated OpenAPI, audit exports, and background workers.
A new migration or resource must update this inventory before multi-tenant release.

### Proposed context and data model

The server authenticates an administrator before it selects a tenant context.
A tenant membership binds the administrator, tenant, and role.
A client-supplied tenant ID alone does not prove membership.
Device enrollment binds a device and its certificate to one tenant.
Device sync derives its context from the verified certificate and device record.
The application uses that context for every tenant-owned resource operation.
The database enforces tenant-consistent relationships.
The design review must classify each table, cache, queue, file, and background task.
A global resource needs an explicit owner and a documented access rule.

PostgreSQL row security is a possible second boundary.
The application cannot rely on it until the connection role and pool behavior have tests.
PostgreSQL states that superusers and roles with `BYPASSRLS` bypass row security.
A table owner normally bypasses row security unless it forces that policy.
See [PostgreSQL row security](https://www.postgresql.org/docs/18/ddl-rowsecurity.html).
The final design must also define transaction and connection reset behavior.

### Roles and audit

The requested roles are Read-Only, Triage Analyst, Reverse Engineer, Incident Responder, and Global Admin.
An examination of each action in the permission matrix is necessary before implementation.
A migration map is necessary for the current `Owner`, `Admin`, and `Viewer` roles.
A role name alone does not give access to a resource in a different tenant.
[Commit dc29694](https://github.com/OpenHATOS/zorva/commit/dc29694) prevents role changes that remove the last Owner.
The role update checks that the requester is a current Owner.
The memory and PostgreSQL tests include concurrent role changes.
[Commit b28f88a](https://github.com/OpenHATOS/zorva/commit/b28f88a) commits a role change and its success audit record together.
A PostgreSQL test rejects the audit record and checks that the role does not change.
[Commit 7346f0e](https://github.com/OpenHATOS/zorva/commit/7346f0e) adds the success audit record to the Owner setup transaction.
A PostgreSQL test rejects the audit record and checks the setup token, account, and key.
The test then uses the same token to complete setup.
[Commit 95c6111](https://github.com/OpenHATOS/zorva/commit/95c6111) records a sign-in key registration with its success audit record.
A PostgreSQL test rejects the audit record and checks that the key is not added.
The registration challenge is single-use. A retry needs a new challenge.
[Commit 105f3f5](https://github.com/OpenHATOS/zorva/commit/105f3f5) commits each passkey or OIDC session with its success audit record.
A PostgreSQL test rejects the audit record and checks that no session remains.
The test does not cover account creation or passkey counter changes.
To retry, start a new challenge or OIDC sign-in.
[Commit 0509dde](https://github.com/OpenHATOS/zorva/commit/0509dde) commits a webhook retry with its success audit record.
A PostgreSQL test rejects the audit record and checks that the delivery stays dead.
The test then retries the same delivery and checks the audit record.
This change does not make the audit records immutable or cover all administrator actions.
PR #172 ([commit 05b9af6](https://github.com/OpenHATOS/zorva/commit/05b9af6), issue #148) enforces the five-role permission matrix below in `rbac.rs`, protects the last `Owner` or `GlobalAdmin` across role and membership endpoints, and seals operator audit events in a per-tenant HMAC-SHA256 hash chain verifiable at `GET /api/v1/admin/audit/verify`.
The server derives the audit HMAC key from `ZORVA_AUDIT_INTEGRITY_KEY` (or a domain-separated subkey of `MDM_ESCROW_MASTER_KEY` when unset).
Legacy `Owner` and `Admin` accounts map to `GlobalAdmin`, legacy `Viewer` keeps read-only triage access without write permissions, and unrecognized roles or unmapped routes fail closed with RFC 9457 `403 Forbidden`.

The following matrix is a draft for review.
It does not change the current server permissions.
Each permission applies only to an approved tenant membership.
A blank permission means the role cannot do that action.

| Action group | Read-Only | Triage Analyst | Reverse Engineer | Incident Responder | Global Admin |
|---|---|---|---|---|---|
| Read device inventory, check status, and compliance reports | Yes | Yes | Yes | Yes | Yes |
| Read protection events and triage data |  | Yes | Yes | Yes | Yes |
| Read device secrets or recovery keys |  |  |  |  | Yes, with a separate approval |
| Change isolation state |  |  |  | Yes | Yes |
| Create a remote command |  |  |  | Yes, for approved command types | Yes |
| Change packs, assignments, exceptions, or rollouts |  |  |  |  | Yes |
| Change enrollment, administrator roles, mesh grants, or destinations |  |  |  |  | Yes |
| Read or export administrator audit records |  |  |  |  | Yes |
| Register the operator's own sign-in key or end the operator's session | Yes | Yes | Yes | Yes | Yes |

The current server has no reverse-engineering sample API.
The matrix gives no sample permission until that API and its privacy controls exist.
The matrix gives no role a cross-tenant permission by itself.
The review must define the approved remote command types and secret approval process.
The review must also assign each route and HTTP method to an action group.
The current `Viewer` can read more data than the proposed Read-Only role.
A migration must not silently remove that access from an existing administrator.
The migration plan must show the changes and give a recovery path.
Unknown roles and unmapped actions must not receive access.

The audit design must identify the integrity key, verification process, and recovery behavior.
A local hash chain alone does not protect records from an administrator who controls its key.

### Migration and rollout

The migration creates a default tenant for existing deployments.
It assigns each existing tenant-owned row before it enforces non-null constraints.
A preflight inventory and a backup are necessary before a production migration.
The migration must stop if it cannot assign an existing resource safely.
The rollout must not permit multiple tenants until all resource paths have isolation tests.
Rollback and restore need a tested procedure before release.

## 7. Mission alignment

- **Client without a server:** The local agent keeps its last policy when offline.
- **Self-hosting:** The default tenant supports one self-hosted organization.
- **Transparency to the device user:** The device user can see the local managed-device status.
- **License zone:** Server data and authorization code remain AGPL-3.0-only. Shared types stay permissive.

## 8. Security and privacy

The tenant context comes from authenticated membership or device identity.
The server denies access when the context is missing or ambiguous.
The permission matrix limits each operator action.
The audit record contains the actor and action for accountability.
Tenant isolation does not protect against a hostile server host administrator.
The design must prevent a background job from mixing data from separate tenants.

## 9. Testing

Unit tests cover the role matrix, context selection, and invalid memberships.
Router tests cover cross-tenant reads and mutations for each resource class.
PostgreSQL tests cover tenant constraints, pool reuse, and database role permissions.
Memory-store tests use the same isolation cases.
Tests cover enrollment, device sync, webhooks, queues, exports, mesh, and audit data.
Migration tests start with existing data and verify identities and access after migration.
Restore tests verify the default tenant and audit verification after recovery.
A bounded Fedora guest test confirms that an existing device can sync after migration.
No test may claim full isolation until every tenant-owned path has coverage.

## 10. Drawbacks

The migration changes many tables and queries.
The permission matrix and audit verification add operational work.
An incorrect migration can prevent access to existing devices.

## 11. Rationale and alternatives

A shared server needs an explicit boundary for each tenant-owned resource.
Separate servers give a stronger operational boundary but need more resources.
Application checks alone do not give a database-enforced boundary.
PostgreSQL row security can add a boundary when roles and connections are correct.

## 12. Prior art

The [OWASP multi-tenant security guidance](https://cheatsheetseries.owasp.org/cheatsheets/Multi_Tenant_Security_Cheat_Sheet.html) describes tenant context and isolation boundaries.
The [PostgreSQL row security documentation](https://www.postgresql.org/docs/18/ddl-rowsecurity.html) describes policy and bypass behavior.
These sources do not verify the Zorva implementation.

## 13. Unresolved questions

- Which resources are global and which belong to one tenant?
- Can an administrator belong to more than one tenant?
- Which exact actions does each requested role permit?
- How does an administrator move a device between tenants?
- Which database role and pool model enforce the tenant context?
- Where does the audit integrity key reside, and how does a restore verify it?
- How do enrollment codes, webhook destinations, and mesh addresses receive tenant scope?

## 14. Future possibilities

A subsequent proposal can examine delegated cross-tenant support access.
That proposal needs its own consent, audit, and expiry rules.

## 15. Implementation plan

1. Classify all resources and operations by tenant scope.
2. Define the role permission matrix and audit integrity model.
3. Design and test the default-tenant migration and rollback.
4. Add tenant context to authenticated administrator and device requests.
5. Add tenant constraints to stores, queues, and background tasks.
6. Add cross-tenant and role tests for each resource class.
7. Update the console and self-hosted administrator guide.
8. Validate migration and device sync before multi-tenant release.
