# CI migration plan

- **Status:** draft
- **Related design:** [RFC-0001](RFC-0001-Unify-MDM-and-EEP-into-Zorva), phases 0 to 7
- **Rust version:** [ADR-0004](ADR-0004-Set-the-Minimum-Supported-Rust-Version)

## Start condition

The freeze date is open. Prepare this plan before the freeze. Compare import results with the results at the MDM and EEP tags.

Zorva has four required checks on `main`. The documentation jobs build the Astro site with npm and with the GitHub Pages action. The Rust jobs skip their Cargo steps until a workspace exists. CodeQL scans Actions and JavaScript/TypeScript. CodeRabbit reports on Zorva pull requests.

- [Zorva ruleset](https://github.com/OpenHATOS/zorva/rules/29050510)
- [Zorva CI run and skipped steps](https://github.com/OpenHATOS/zorva/actions/runs/48152173883)
- [MDM workflows](https://github.com/OpenHATOS/mdm/tree/main/.github/workflows)
- [EEP workflows](https://github.com/OpenHATOS/EEP/tree/main/.github/workflows)

## Before the freeze

1. List the CI jobs, local commands, test suites and fixtures in each source repository.
2. Record the runner, toolchain, system packages, credentials and hardware for each job.
3. Check the last result of each source job. Record failures and jobs that skip steps.
4. Use the final source commits to update this list at the freeze.
5. Record the planned Zorva job and the migration phase for each source check. Record the reason for each replacement or deferral.

Before the freeze, prepare checks that can run without the imported code. Check workflow lint, the CodeRabbit integration and access to the scan services.

Keep source logs and test results that identify their commit. Use those results to compare source and Zorva behavior after the import.

## Phase 1 — Rust and supply chain

| Work | Acceptance |
|------|------------|
| Set up the client and server jobs. Pin the development toolchain. Install the GUI build libraries where necessary. | Each job installs its prerequisites on a clean runner. The log identifies the toolchain and workspace. |
| Add format checks, all-target and all-feature Clippy, and Rustdoc with warnings as errors. | The checks run for both workspaces with locked dependencies where Cargo supports the lockfile check. |
| Run nextest with default features and with all features. Run the doctests as a separate Cargo command. | Each run reports executed tests. Compare the selected tests with the source suites and record any differences. |
| Add a minimum Rust version job for each workspace. Use the version in ADR-0004 after acceptance. | Each job reports the actual Rust version and compiles and tests with that version. Check that the runner has no conflicting toolchain override. |
| Port `cargo-deny`, `cargo-audit`, `cargo-vet` and `zizmor`. Reconcile the two source policy sets and audit records. Add the EEP Trivy filesystem scan. | Check both lockfiles. Scan the repository for vulnerabilities and secrets. Retain the license and dependency rules for each zone. |
| Add the client dependency check. | Cargo metadata confirms that no client crate depends on a server crate, directly or through another crate. |
| Add root `just` recipes for the local checks. | A contributor can start the same checks that CI runs. Each recipe identifies its prerequisites. |

Keep the documentation jobs and their required check names. When a Rust workspace lands, change its job to fail if its manifest is absent. Use the import as the first end-to-end CI run for that workspace.

Use Linux runners for the Rust checks and Fedora for the product VM tests. Defer the EEP macOS and Windows test jobs. Add these jobs when Zorva needs test results for those platforms.

## Phases 2 to 6 — Product tests

| Phase | Work | Acceptance |
|-------|------|------------|
| 2 | Port the MDM two-VM Fedora harness and its test repository fixtures. | A server VM and a client VM complete the existing end-to-end tests with the Zorva paths and service names. |
| 3 | Port the EEP Fedora guest suite and the prerequisites for its protection tests. | All 13 guest tests run against the unified agent. Test local policy on an unenrolled device and cached policy on a disconnected enrolled device. |
| 4 | Add joint tests for the firewall and DNS changes. | The tests in RFC-0001 section 9 pass against the merged agent. |
| 5 | Build the Nuxt console. Lint and render the Helm chart. Test the single-host Compose and Quadlet deployment, backup and restore. | The console build and Helm checks pass. A restore test and an enrolment test pass on a clean deployment. |
| 6 | Port the mesh checks. | The mesh acceptance tests in RFC-0001 pass for direct and relay access, MagicDNS, internal TLS and posture grants. |

Keep the VM commands available through `just`. Start with a manual CI job on a runner with KVM. Record the Fedora image and runner requirements. Keep the result and guest logs for each run. Set the scheduled run and release gate after the jobs pass on clean runners.

## Check services and release

- **CodeQL.** Check Rust coverage after the first import. Use one configuration for each language. Confirm a successful analysis of the imported client and server Rust code.
- **Bessemer and PR titles.** Port the maturity policy and conventional title check. Verify them on the first Zorva pull request before they become required checks.
- **CodeRabbit.** Check the existing integration on an import review. Include both Rust workspaces and the console.
- **SonarCloud and Snyk.** Set up Zorva project access and credentials. Check the coverage report and scan results. Resolve the upstream SonarCloud authorization error in the Zorva setup before use as a gate.
- **Release.** The release-plz workflow has separate jobs for the client and server workspaces. Set up the release GitHub App before the first automated release PR. Publish the first version of each crate before you set up its crates.io trusted publisher. Do a dry run of the release after import. Check package metadata, licenses, tags, artifacts and registry access. Use the [release instructions](https://github.com/OpenHATOS/zorva/blob/main/CONTRIBUTING.md#rust-releases) to configure the credentials.

## Enable required checks

1. Run each new check on the imported code before you add it to the ruleset.
2. Confirm that an adverse result fails the check and blocks an eligible dependency pull request.
3. Confirm that a passing dependency pull request can use Renovate auto-merge.
4. Record the check name, its trigger and the applicable workspace.
5. Recheck the ruleset and bypass actors before the change to a pull-request workflow.

During direct development on `main`, run the applicable `just` checks before the push. Confirm the CI results after the push.

Keep code-independent checks active during the import. Add merge queue triggers if the project enables a merge queue. Confirm that a required check can run for every applicable merge event.

## Completion

The migration is complete when each source check has a Zorva result, a replacement result or a recorded deferral. The Rust jobs execute their tests. The console, deployment and VM jobs pass. The ruleset enforces the selected checks. The draft release passes without publication.
