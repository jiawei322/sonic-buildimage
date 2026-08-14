# SONiC User Management Development Handoff

Status: development handoff, not a requirements authority
Updated: 2026-08-14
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

The bootstrap binding loader is additionally hardened as a strict image-file
boundary:

- opens once with `O_RDONLY|O_CLOEXEC|O_NOFOLLOW|O_NONBLOCK`, then performs
  metadata checks and the bounded read through that same descriptor;
- accepts only a non-empty regular file of at most 64 KiB, rejects group/world
  writes and world reads, and rejects symlinks;
- uses strict single-value JSON decoding with unknown-field rejection;
- validates the catalog version, canonical local subject ID, built-in unique
  roles, mandatory `builtin:admin`, and both Console/SSH CLI lower-bound flags;
- wraps every load/validation failure with `ErrBootstrapUnavailable`, does not
  cache failures, and continues to return defensive copies after success;
- focused negative test source covers unsafe file modes/types, oversize input,
  strict JSON, FIFO handling, role ordering, identity/version/channel
  mismatches, and retry behavior.
  These tests have not been run.

Snapshot compilation now also rejects duplicate role IDs, override effects
other than `allow`/`deny`, and empty or mismatched capability/role/entry/rule
catalog versions before any immutable snapshot is built. Focused test source
covers these validation boundaries and has not been run.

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

### gNMI trusted subject and pre-client gate

Implemented in `src/sonic-gnmi`:

- successful password, JWT, or client-certificate authentication records only the successful authentication method; each attempt first clears prior identity state, and Linux/JWT/certificate roles are not treated as product roles;
- after authentication, Get/Set creates a server-owned gNMI `SubjectContext` from the authenticated username, real NSS UID/GID, random session ID, peer address, fixed issuer, and request correlation ID; disabled authentication, empty users, invalid usernames, and NSS failures fail closed;
- Get/Set performs backend classification, strict catalog path/field/scope/value normalization, Provider authorization, Evidence/decision correlation checks, and Provider Evidence verification before constructing any data client;
- native `sonic-db`, DB targets, `OTHERS`, Delete, unregistered paths, non-Ethernet scope, ambiguous list keys, and non-boolean or mixed Set payloads are rejected; an unset production gate resolves to deny-all;
- after authorization, bare registered Get containers are projected to the exact catalog leaf paths before `NewTranslClient`, so backend output cannot exceed the authorized fields;
- after all Set items authorize, execution uses a copied request whose boolean values are canonical `JsonIetfVal` `true`/`false`; the authorization digest uses those same canonical bytes;
- focused test source covers subject construction, catalog alignment, backend rejection, multi-item all-or-nothing normalization, Evidence failures, Get projection, Set execution normalization, and the existing Subscribe rejection. Tests have not been run.

### Klish authorization IPC foundation

Implemented as an intentionally unwired package in `src/sonic-mgmt-framework/klish/authipc/`:

- a versioned, length-prefixed, strict JSON Unix-socket protocol exposes only `authorize` and `verify-evidence`; unknown fields, trailing data, oversized frames, timeouts, and unsupported operations fail closed;
- clients submit an opaque launcher-issued session handle plus normalized command facts and cannot upload a `SubjectContext`;
- the server resolves trusted session state through an injected `SessionResolver`, requires a Klish subject, and binds the resolved UID/GID to kernel `SO_PEERCRED` before Provider access;
- the wrapper calls the common authorization Provider without copying policy logic, fixes caller/entry type server-side, checks allow Decision/Evidence correlation, and requires Provider Evidence verification before an executor can proceed;
- no socket path, listener ownership, Provider data source, session store, daemon entry point, package installation, login launcher, Actioner integration, or Klish command hook is fabricated. These remain fail-closed deployment work;
- focused test source covers resolved-subject use, peer mismatch, attempted Subject injection, frame limits, and pre-Provider Evidence binding. Tests have not been run.

### Klish login-chain evidence and blocker

The exact 202505 launch chain was inspected before attempting further wiring:

- host `/usr/bin/sonic-cli` runs `docker exec -u $(id -u):$(id -g)` into
  `mgmt-framework /usr/sbin/cli/clish_start` and passes `CLI_USER="$USER"`;
- container `clish_start` exports that value as `KLISH_CLI_USER`;
- Actioner `CLI/actioner/cli_client.py` calls localhost REST with only the
  `sonic-cli` User-Agent, while `REST_API_ROOT` is environment-overridable;
- the wrapper is manually invoked after login and is not a PAM/sshd trusted
  launcher, so this chain cannot attest SSH source/PAM service/Console trust or
  prohibit SSH exec, SFTP, and forwarding.

Consequently, container-only session registration would turn client-controlled
environment data into product identity. Klish login P0 remains deliberately
unwired until a separate host login/sshd/device evidence path is frozen. The
existing IPC package is a fail-closed foundation, not a claim that the login
chain is complete.

### CONFIG_DB policy source evidence and blockers

The 202505 YANG/CONFIG_DB mapping path was inspected before implementing an
`AUTHZ_*` loader. The detailed-design table names remain candidates, and two
representation decisions are still required:

- sonic-yang-mgmt splits every Redis key on `|` and requires the resulting
  component count to equal the YANG list-key count. A logical subject ID such
  as `local|default|admin` therefore cannot be stored as one standard list key;
  `AUTHZ_OVERRIDE` has the same conflict. A compatible representation would
  persist `username` (and `username|capability-id`) and reconstruct the frozen
  logical subject ID in the loader, but this has not been selected on the
  user's behalf.
- mgmt-framework intentionally mounts host `/etc` at `/host_etc`; container
  `os/user.Lookup` resolves the container account database, not the host local
  management account. Policy activation therefore cannot claim NSS/PAM account
  availability until `/host_etc` parsing, a host helper, or another frozen
  trusted account source is selected. Plain `user.Lookup` also does not prove
  shadow lock/expiry state.

The confirmed representation is now implemented in the local source tree:
`AUTHZ_SUBJECT` stores `username` and `AUTHZ_OVERRIDE` stores
`username|capability-id`; the loader reconstructs `local|default|<username>`.
`sonic-authorization.yang` and its model tests are tracked under
`src/sonic-yang-models`, and `sonic-mgmt-common/models/yang/sonic/import.mk`
imports the model for translib/CVL. The loader uses a protected-account
checker interface and rejects a missing checker; no container-side
`os/user.Lookup` or fabricated host helper is used.

`AUTHZ_META.desired_revision` remains optional management metadata and is not
the active snapshot version. Production `DBTableReader` reads SUBJECT and
OVERRIDE through the batched CONFIG_DB `GetConfig` path so the loader does not
intentionally combine independent table reads; injected readers without the
batch interface retain a test-compatible fallback. Empty tables are allowed
for bootstrap-only startup, while bootstrap is still checked and enforced at
runtime. The full evidence report is retained at
`/tmp/grok-authz-policy-loader.md` while this host remains active.

The API state selector was corrected to match the YANG tree:
`/sonic-authorization:sonic-authorization/authorization/state/self-effective-permissions`
in translib, RESTCONF, gNMI, and their focused test sources.

## Review history

Grok completed the 202505 code-location and bypass review. Its process report is retained at `/tmp/grok-sonic-user-review.md` while this host remains active. Key verified findings:

- community code has no product Provider, SubjectContext, Evidence, bootstrap binding, or EntryMapping;
- Klish arbitrary `system`, gNMI native DB writes, and gNMI Subscribe were direct P0 blockers;
- RESTCONF defaults and Klish-to-REST identity propagation are not sufficient for a trusted product subject;
- existing Linux group roles and translib `admin` checks must not become product role authority;
- RESTCONF/gNMI authentication, TLS defaults, and Provider integration remain open.

Grok also completed a read-only final review of the RESTCONF work package. Its host-local report is `/tmp/grok-restconf-final-review.md`. Codex independently fixed the actionable findings: SSH client release, real UID/GID fail-close, nil-safe router lookup, empty/non-boolean writes, catalog field drift checks, bare-GET field confinement, and preservation of existing Process/translib test coverage. Qoder was assigned a bounded API/call-site check but repeatedly stopped at its own read-only command approval UI; it was retired without treating the incomplete pass as approval. Codex directly verified all `RouterConfig` construction sites and authorization API signatures.

Kimi performed earlier fixes to the authorization core but repeatedly failed to finish later reviews because of connection, streaming, and model-switch issues. Do not treat the unfinished Kimi review as approval. Qoder's later candidate findings were independently checked by Codex: alleged missing `rawSnapshot`, `recordingAuditSink`, `capabilityIDsToStrings`, and missing scope hashing were false positives; the verified issues listed above were fixed.

For the Klish IPC package, a fresh Grok session spent its turn on analysis and reported completion without creating files or a handoff report; Qoder stopped after document-read approvals without producing its requested inventory. Neither empty result is an implementation or review approval. Codex directly implemented and reviewed the IPC foundation. The exact sonic-cli login launcher, session store, Actioner hook, socket deployment path, and frozen command XML nodes still require a separate evidence-backed work package.

The follow-up Grok and Qoder Klish login-chain assignments likewise produced no
usable report before the work was recovered by Codex. Their empty/incomplete
results are not review approvals; the evidence and blocker above come from
direct source inspection.

Grok completed a read-only review of the bootstrap loader hardening at
`/tmp/grok-bootstrap-hardening-review.md`. Codex independently confirmed and
fixed its actionable findings before commit: a same-package test helper name
collision, umask-dependent permission fixtures, blocking FIFO open, missing
negative boundaries, and the direct `x/sys` dependency declaration. The final
loader uses nonblocking open before rejecting non-regular files; the focused
test source now includes FIFO, empty path/file, username, admin-role, and
channel cases. No tests or compilation were run as part of this review.

Grok then inspected the 202505 sonic-yang-models, sonic-yang-mgmt, translib DB,
and container account paths for the policy-source work package. Its report
identified the standard Redis key and host-account conflicts recorded above.
Codex limited implementation to snapshot validation that is independent of
those open representation choices; no incomplete loader or deployment path was
fabricated. Qoder was assigned a separate read-only image asset/mount inventory
but produced no report after a bounded follow-up, so it is not cited as review
or implementation evidence.

## Static verification completed

- `gofmt` was applied to the authorization package.
- `gofmt` was applied to the RESTCONF work package.
- `gofmt` was applied to the gNMI Get/Set work package.
- `gofmt` was applied to the Klish authorization IPC package.
- Parent, `sonic-mgmt-common`, and `sonic-mgmt-framework` `git diff --check` pass.
- The gNMI work package passes `git diff --check`, including its new files.
- The Klish authorization IPC package passes `git diff --check`, including its new files.
- The bootstrap loader hardening passes `gofmt` and `git diff --check`, including
  its new focused test source.
- Snapshot validation hardening passes `gofmt` and `git diff --check`, including
  its new focused test source.
- CONFIG_DB authorization loader and YANG selector changes pass `gofmt` and
  `git diff --check`; the patch manifest passes `sha256sum -c`.
- No build, `go test`, `go vet`, Python test, image build, or device validation has been run.

## Open implementation work

Recommended order for fresh work packages:

1. Wire the Klish IPC foundation to a trusted login launcher/session store, protected socket deployment, frozen command hooks, and typed executors.
2. Read-only catalog/bootstrap image assets, container mounts, and the
   policy transaction manager that invokes the new CONFIG_DB loader.
3. Atomic policy transaction manager and local structured audit sink.
4. Wire the constructed production Provider into RESTCONF and gNMI after its deployment sources exist.
5. Remaining business backends, controlled Bash, trusted-Console recovery, and packaging integration.

Cross-cutting open items:

- force production RESTCONF/gNMI authentication and TLS without inventing an unfrozen certificate deployment source;
- complete `system.status.read` hostname/time/uptime/CPU/memory backend while excluding processes;
- enforce exact Ethernet fields and `config/enabled` scope across the three entries;
- do not enable `gnmi_translib_write` until Provider covers the complete Set surface and the user separately approves the build configuration change;
- add actual audit storage, bootstrap deployment path, session registry, recovery component mapping, and package/container installation rules.

## Local Git history

Completed parent integration work through `1a8ddcf6e` is retained on local
branch `user-management-p0-codex` and pushed to the user's fork at
`origin/user-management-p0-codex`:

- `sonic-mgmt-common`: `7b2de0a Add P0 unified authorization core`
- `sonic-mgmt-common`: `55dd954 Harden bootstrap binding loader`
- `sonic-mgmt-common`: `c81c254 Harden policy snapshot validation`
- `sonic-gnmi`: `80a473d Reject gNMI Subscribe for user management P0`
- `sonic-gnmi`: `8314f7c Add gNMI P0 authorization gate`
- `sonic-mgmt-framework`: `044a2d3 Remove unrestricted Klish system command`
- `sonic-mgmt-framework`: `3eba2ec Add RESTCONF P0 authorization gate`
- `sonic-mgmt-framework`: `0c23c43 Add Klish authorization IPC foundation`
- parent integration: `5c2b26ca1 Start P0 user management authorization integration`
- parent integration: `0ba348ae4 Integrate RESTCONF P0 authorization gate`
- parent integration: `eb210fedc Integrate gNMI P0 authorization gate`
- parent integration: `95094ae6a Integrate Klish authorization IPC foundation`
- parent integration: `c6140155e Preserve user management submodule patches`
- parent integration: `1a8ddcf6e Harden bootstrap binding integration`

External repository changes are also exported under `patches/user-management-p0/`, with exact `origin/202505` base commits and SHA-256 checksums in its manifest. This is the portable source of truth for the user's internal tree where these directories are not submodules. Regenerate and commit the relevant patch series whenever a nested repository HEAD changes; never include build output or generated intermediates in that patch commit.

The current commit candidate adds the batched CONFIG_DB policy loader, unified
authorization YANG/test fixtures, and corrected RESTCONF/gNMI/translib state
selectors. Submodule commits are `6404342b`, `ccf859f0`, and `23d36380`; the
patch series and manifest are regenerated from `origin/202505`. Preserve
untracked `.qoder/`.
