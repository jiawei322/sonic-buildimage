# SONiC User Management Development Handoff

Status: development handoff, not a requirements authority
Updated: 2026-08-13
Target branch: `202505`

## Authority and constraints

- Requirements and design authority remain under `/home/jwzhang/sonic_user_management`.
- Read its `AGENTS.md`, `README.md`, current PRD, and `docs/design/` before changing code.
- P0 remains limited to local Console/SSH login, unified Klish/RESTCONF/gNMI authorization, controlled local-admin Bash, and trusted-Console recovery.
- Do not compile, run tests, or operate devices without explicit user approval.
- Submodules are edited locally in place because the user's internal tree is not organized as submodules.
- Preserve unrelated work and the untracked `.qoder/` directory.

## Agent workflow

- Codex is the primary agent: scope control, task decomposition, integration, and final review.
- Grok is the primary implementation agent for substantial coding tasks.
- Qoder handles small, bounded implementations and static verification.
- Kimi is not used in the continuing workflow.
- Never let Grok and Qoder edit the same files concurrently. One agent owns a file set at a time.
- At the end of each work package, record results here or in another tracked handoff document, then retire the task agents before starting fresh sessions for the next package.

## Implemented code

### Unified authorization core

New package: `src/sonic-mgmt-common/translib/authorization/`

Files:

- `types.go`, `subject.go`: request, decision, reason, and trusted subject contracts.
- `capability.go`, `roles.go`, `system_rules.go`: nine P0 capabilities, four built-in roles, protected and mandatory rules.
- `entry_mapping.go`: P0 Klish, RESTCONF, and gNMI entry mappings.
- `snapshot.go`: validation, defensive copies, deterministic policy content, active/previous atomic snapshots.
- `bootstrap.go`: versioned bootstrap binding, immutable admin/channel lower bound, defensive cache copies.
- `provider.go`: authorization order, role and override resolution, channel checks, audit fail-close, Evidence issuance and verification.
- `evidence.go`: length-prefixed HMAC canonicalization, expiry, request-context and policy-version binding.
- `audit.go`: structured audit contract and sink interface.
- `authorization_test.go`, `authorization_review_test.go`: focused test source for core and review regressions. These tests have not been run.

The Qoder backup pass additionally fixed:

- defensive copies from `BootstrapBindingSource.Load` and `ProjectSubjectPolicy`;
- nil snapshot publication returning an error instead of panicking;
- deterministic `AllCapabilityIDs` ordering;
- explicit `PublishSnapshot` error handling in tests;
- bootstrap lower-bound test semantics per D-P0-46;
- snapshot concurrency, cache-copy, nil-publish, and deterministic-order test cases.

### Closed bypasses

- `src/sonic-mgmt-framework/CLI/clitree/cli-xml/enable_mode.xml`: removed arbitrary `system <linux-cmd>` execution.
- `src/sonic-gnmi/gnmi_server/server.go`: reject every P0 Subscribe request at the RPC boundary before peer/client/backend processing.
- `rules/config`: changed `ENABLE_NATIVE_WRITE` default from `y` to `n`.
- `ENABLE_TRANSLIB_WRITE` remains disabled. Enabling it requires separate user confirmation after all Set gates and negative cases exist.

### RESTCONF trusted subject and pre-translib gate

Implemented in `src/sonic-mgmt-framework/rest/`:

- successful local Basic/SSH authentication creates a server-owned RESTCONF `SubjectContext` with a random session ID, real NSS UID/GID, source address, fixed issuer, and no product roles;
- failed NSS lookup or UID/GID parsing fails closed instead of representing unknown facts as root, and successful SSH authentication connections are closed;
- Linux `admin` group membership is no longer used as product authorization authority;
- `Process` normalizes registered P0 paths, operations, fields, JSON body, and Ethernet scope before translib;
- registered bare GETs are constrained to their catalog field sets, `config/enabled` accepts only a boolean payload, and mixed, unknown, malformed, non-Ethernet, or self-targeting requests are rejected;
- an injected `AuthorizationGate` delegates to the unified Provider, requires an allow decision, checks Evidence against the decision, and invokes Provider Evidence verification before the only translib call;
- missing authentication, subject, router context, gate, Provider, decision, or valid Evidence fails closed;
- production currently injects `NewDenyAllAuthorizationGate` because snapshot, bootstrap, audit, and evidence-key deployment sources are not implemented yet;
- focused test source covers normalization, catalog alignment, subject creation, default deny, Evidence failure, middleware behavior, and preserves the community Process-to-translib regression cases with test-only entry registrations. Tests have not been run.

## Review history

Grok completed the 202505 code-location and bypass review. Its process report is retained at `/tmp/grok-sonic-user-review.md` while this host remains active. Key verified findings:

- community code has no product Provider, SubjectContext, Evidence, bootstrap binding, or EntryMapping;
- Klish arbitrary `system`, gNMI native DB writes, and gNMI Subscribe were direct P0 blockers;
- RESTCONF defaults and Klish-to-REST identity propagation are not sufficient for a trusted product subject;
- existing Linux group roles and translib `admin` checks must not become product role authority;
- RESTCONF/gNMI authentication, TLS defaults, and Provider integration remain open.

Grok also completed a read-only final review of the RESTCONF work package. Its host-local report is `/tmp/grok-restconf-final-review.md`. Codex independently fixed the actionable findings: SSH client release, real UID/GID fail-close, nil-safe router lookup, empty/non-boolean writes, catalog field drift checks, bare-GET field confinement, and preservation of existing Process/translib test coverage. Qoder was assigned a bounded API/call-site check but repeatedly stopped at its own read-only command approval UI; it was retired without treating the incomplete pass as approval. Codex directly verified all `RouterConfig` construction sites and authorization API signatures.

Kimi performed earlier fixes to the authorization core but repeatedly failed to finish later reviews because of connection, streaming, and model-switch issues. Do not treat the unfinished Kimi review as approval. Qoder's later candidate findings were independently checked by Codex: alleged missing `rawSnapshot`, `recordingAuditSink`, `capabilityIDsToStrings`, and missing scope hashing were false positives; the verified issues listed above were fixed.

## Static verification completed

- `gofmt` was applied to the authorization package.
- `gofmt` was applied to the RESTCONF work package.
- Parent, `sonic-mgmt-common`, and `sonic-mgmt-framework` `git diff --check` pass.
- No build, `go test`, `go vet`, Python test, image build, or device validation has been run.

## Open implementation work

Recommended order for fresh work packages:

1. gNMI Get/Set trusted subject creation, normalized mapping, Provider gate, Evidence validation, and native/DB rejection.
2. Klish trusted launcher context, protected Unix socket client/server, command gate, and trusted local REST propagation.
3. Read-only catalog/bootstrap image assets, container mounts, unified authorization YANG and CONFIG_DB policy loader.
4. Atomic policy transaction manager and local structured audit sink.
5. Wire the constructed production Provider into RESTCONF and gNMI after its deployment sources exist.
6. Remaining business backends, controlled Bash, trusted-Console recovery, and packaging integration.

Cross-cutting open items:

- force production RESTCONF/gNMI authentication and TLS without inventing an unfrozen certificate deployment source;
- complete `system.status.read` hostname/time/uptime/CPU/memory backend while excluding processes;
- enforce exact Ethernet fields and `config/enabled` scope across the three entries;
- do not enable `gnmi_translib_write` until Provider covers the complete Set surface and the user separately approves the build configuration change;
- add actual audit storage, bootstrap deployment path, session registry, recovery component mapping, and package/container installation rules.

## Current worktree

Expected task-related changes:

- `rules/config`
- `src/sonic-gnmi/gnmi_server/server.go`
- `src/sonic-mgmt-framework/CLI/clitree/cli-xml/enable_mode.xml`
- `src/sonic-mgmt-framework/rest/` trusted subject, normalizer, and pre-translib authorization gate changes
- untracked `src/sonic-mgmt-common/translib/authorization/`
- this handoff document

The parent repository reports nested repositories as modified/untracked. Inspect each nested repository directly; do not rely only on the parent diff stat.
