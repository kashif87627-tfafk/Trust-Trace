# Trust Trace V1 — Project Tasks

This backlog converts the consolidated requirements in `requirements.md` into sequenced, verifiable work. It is organized by dependency and exit criteria, not fixed calendar dates. Baseline the actual dates against the academic review schedule and mentor availability before implementation.

## 1. Planning conventions

- **Priority:** P0 = gate or safety-critical; P1 = core V1; P2 = include when capacity permits.
- **Owners:** proposed ownership follows the submitted team plan and must be confirmed by the team:
  - **A — Mohammed Kashif, TrustChain/agent integration:** task contracts, supported agent adapter, evidence, verification.
  - **B — Pabbu Manikanta, frontend/mobile UX:** dashboard, visualization, Android UI and user flows.
  - **C — Kolaghani Haripriya, backend/Impact Trace:** APIs, persistence, repository analysis, graph, change impact, relay foundation.
  - **All:** architecture decisions, integration, testing, evaluation, documentation, and demonstration.
- A task is complete only when its output is integrated, acceptance checks pass, and relevant limitations/errors are documented.
- Do not start broad Android/relay implementation until the Copilot hook and TrustGate feasibility gate is tested.
- Do not expose secrets in task fixtures, logs, screenshots, sample payloads, or documentation.

## 2. Milestones and exit gates

| Milestone | Outcome | Exit gate |
|---|---|---|
| M0 — Baseline and feasibility | Agreed scope, shared contracts, and proven agent-hook boundaries | Team reviews requirements; actual Copilot payload/timeout tests are recorded; strict-approval fallback is selected. |
| M1 — Foundation | Reproducible project structure, schemas, persistence, CI, and local service skeleton | Each member can run the starter workflow; migrations and automated checks pass. |
| M2 — TrustChain slice | Prompt → approved contract → observed session → evidence → verification report | Weather task produces a versioned contract, event history, per-requirement results, and focused feedback. |
| M3 — Impact Trace slice | Repository index → change → graph traversal → impact report | Controlled API/code change finds expected affected components/tests/requirements and reports uncertainty. |
| M4 — Shared dashboard | Unified project/task, timeline, verification, graph, impact, and patch-review views | Desktop/web flow can complete the main TrustChain and Impact Trace demonstration without mock-only state. |
| M5 — Mobile/TrustGate | Pairing, scoped request, decision, audit, and LAN/remote delivery | Valid decision affects only one stored operation; negative security cases remain blocked. |
| M6 — Hardening and delivery | Packaging, security/reliability tests, evaluation, and final project materials | End-to-end acceptance scenarios pass; benchmark and limitations are reproducible and documented. |

## 3. Detailed backlog

### M0 — Scope, design, and feasibility

| ID | Pri. | Task and owner | Depends on | Deliverable and completion check |
|---|---:|---|---|---|
| T-001 | P0 | Review and approve requirements baseline — All | — | Team reviews `requirements.md`, records scope changes/open decisions, and confirms V1 must-haves versus deferrals. |
| T-002 | P0 | Confirm role ownership and academic checkpoints — All | T-001 | Named owners and review dates are agreed; schedule reflects academic calendar/mentor input without changing technical acceptance criteria. |
| T-003 | P0 | Define shared domain entities and event/approval schemas — A + C, reviewed by B | T-001 | Versioned schemas exist for project, task/contract, requirement, session/event, evidence, code/graph/change/impact, device, approval request/decision; examples and validation tests pass. |
| T-004 | P0 | Run Copilot hook proof of concept — A + C | T-003 | In a trusted VS Code workspace, record actual prompt/pre-tool/post-tool/failure/lifecycle payloads, supported decisions, timeout behavior, and service-unavailable behavior; attach evidence to project docs/issues. |
| T-005 | P0 | Decide monitoring and strict-approval integration boundary — All | T-004 | Document supported hook coverage and whether strict approvals use bounded hooks or TrustGate-controlled execution; explicitly reject unsupported assumptions. |
| T-006 | P0 | Threat-model pairing, relay, logs, repository access, and execution — C + A, reviewed by All | T-003 | Threats, trust boundaries, data-flow, mitigations, and negative test cases are recorded before remote approval implementation. |
| T-007 | P1 | Define API catalog and local/central deployment boundary — C + A | T-003, T-005 | Versioned API/WS routes, auth expectations, error model, idempotency, correlation and local-vs-relay behavior are reviewed by consumers. |

### M1 — Repository and platform foundation

| ID | Pri. | Task and owner | Depends on | Deliverable and completion check |
|---|---:|---|---|---|
| T-008 | P0 | Create repository structure and contributor setup — All (C coordinates) | T-001 | Repository has agreed app/service/package layout, setup instructions, environment examples without secrets, and a clean clone can be prepared from the setup guide. |
| T-009 | P0 | Add CI, formatting, lint, type, and test entry points — C + B | T-008 | Automated checks run on a small change; Python Ruff/Pytest and frontend checks are wired; failures are visible and block the agreed integration path. |
| T-010 | P0 | Implement shared typed models and schema validation — A + C | T-003, T-008 | Services validate versioned event/contract/approval schemas; invalid payload tests fail explicitly; compatibility/version handling is documented. |
| T-011 | P0 | Implement database migrations and core persistence — C | T-007, T-010 | SQLite local and PostgreSQL central persistence approach is runnable; initial migrations cover core records; migration and round-trip tests pass. |
| T-012 | P1 | Add authentication and project authorization foundation — C | T-007, T-011, T-006 | Non-health APIs require authorization; project ownership/access checks have positive and negative tests; secrets are not hard-coded. |
| T-013 | P1 | Build local service skeleton and health/diagnostic endpoints — C | T-008, T-010 | Local HTTP/WebSocket service starts, reports readiness, and returns actionable diagnostics for unavailable components. |
| T-014 | P1 | Implement normalized event intake, redaction, and correlation — A + C | T-010, T-013 | Supported test payloads become correlated persisted events; secret fixtures are redacted; malformed payload and retry cases are explicit. |

### M2 — Copilot/desktop integration and TrustChain

| ID | Pri. | Task and owner | Depends on | Deliverable and completion check |
|---|---:|---|---|---|
| T-015 | P0 | Create VS Code extension health/status and commands — B + A | T-013, T-014, T-005 | Extension detects workspace/service status, links a task/session, exposes start/stop/open-dashboard diagnostics, and reports unsupported/untrusted conditions. |
| T-016 | P0 | Implement Copilot adapter and hook setup guidance — A | T-004, T-010, T-014, T-015 | Adapter validates real supported hook payloads, maps them to internal events, reports coverage, and does not silently overwrite existing hook configuration. |
| T-017 | P0 | Implement task and contract proposal workflow — A + C | T-010, T-011, T-012 | Prompt yields a structured contract proposal with requirements, acceptance criteria, verification, constraints, evidence needs, and ambiguities; proposal is validated and persisted. |
| T-018 | P0 | Implement contract edit, approval, and immutable versioning — A + B + C | T-017 | User can edit/approve/reject; approval stores immutable version and later edits create a new version; history tests pass. |
| T-019 | P1 | Implement session lifecycle and execution timeline API — A + C | T-014, T-016, T-011 | Session start/stop and supported events are queryable in order, correlated to task/project, with gaps/errors visible. |
| T-020 | P1 | Implement evidence records and requirement associations — A + C | T-018, T-019 | Evidence stores source/type/time/locator/hash or redacted summary; association rules avoid unsupported attribution; coverage can be queried by requirement. |
| T-021 | P0 | Implement deterministic requirement verification — A | T-018, T-020 | Exact/structured checks and test-based checks produce Passed/Failed/Partial/Unverified with explanation; focused weather fixtures include a missing location and malformed API response. |
| T-022 | P1 | Add selective semantic evaluation adapter — A | T-021 | Semantic evaluation is optional, identified as such, and cannot override deterministic failure without recorded rationale; provider is isolated behind an adapter. |
| T-023 | P1 | Implement targeted feedback and repeated verification history — A | T-021, T-020 | Failed/partial criteria produce focused correction guidance; each re-run is stored separately and results remain traceable to contract version. |
| T-024 | P1 | Build TrustChain dashboard views — B | T-017, T-018, T-019, T-021 | User can create/review contract, inspect timeline and per-requirement result/evidence, and see partial/unavailable monitoring states. |

### M3 — Impact Trace and shared traceability

| ID | Pri. | Task and owner | Depends on | Deliverable and completion check |
|---|---:|---|---|---|
| T-025 | P0 | Implement repository onboarding, boundaries, and indexing report — C | T-011, T-012 | A sample Git repository is validated/indexed; ignore rules, inaccessible paths, unsupported files, and parser warnings are reported safely. |
| T-026 | P0 | Implement Python AST symbol and import extraction — C | T-025 | Index captures Python modules, functions/classes/signatures and selected imports; fixtures cover syntax errors and nested symbols. |
| T-027 | P1 | Implement Git change detection and incremental re-indexing — C | T-026 | Controlled commit/working-tree changes identify changed files/symbols; unchanged files are not needlessly reparsed where feasible; scan work is measured. |
| T-028 | P1 | Implement OpenAPI/JSON Schema change comparison — C | T-025 | Test schemas detect selected added/removed/renamed/type-changed fields with a readable change record; unsupported schema constructs are disclosed. |
| T-029 | P1 | Build dependency and traceability graph model — C + A | T-010, T-020, T-026 | Graph supports the defined node/edge types and stores provenance/relationship method; graph integrity and traversal tests pass. |
| T-030 | P0 | Implement direct/transitive impact analysis and explanations — C | T-027, T-028, T-029 | Controlled API and code changes traverse graph to expected components/tests; report includes path/reason, direct-vs-inferred distinction, and uncertainty. |
| T-031 | P1 | Map requirements to implementation components and tests — A + C | T-018, T-021, T-029 | User/system-supported mapping links requirements to code/tests without fabricating automatic certainty; links can be reviewed and queried. |
| T-032 | P1 | Implement candidate-fix generation and reviewable diff — A + C | T-030 | Candidate patch includes rationale and diff, is not silently applied, and can be accepted/rejected by a human. |
| T-033 | P0 | Implement controlled targeted test execution and result capture — C | T-006, T-030 | Tests run only in the selected constrained environment/worktree; command, exit result, output summary, and environment are persisted; unsafe host execution is prevented. |
| T-034 | P0 | Implement impact-triggered requirement re-verification — A + C | T-031, T-033 | Impacted requirements are rechecked with linked test/evidence and new run; previous result and contract version remain accessible. |
| T-035 | P1 | Build graph and impact-report UI — B | T-029, T-030, T-031 | UI navigates requirement/code/test/evidence/change relationships and shows impact rationale, confidence/uncertainty, and selected validation. |

### M4 — Unified desktop experience and reporting

| ID | Pri. | Task and owner | Depends on | Deliverable and completion check |
|---|---:|---|---|---|
| T-036 | P1 | Build project/workspace overview and repository status — B | T-025, T-024 | Dashboard shows projects, repository/index status, active sessions, pending approvals, and recent summaries with empty/error states. |
| T-037 | P1 | Build change review and patch review workflow — B | T-032, T-033, T-035 | User can inspect candidate diff, rationale, test output, and choose accept/reject; no automatic merge/deploy control exists. |
| T-038 | P2 | Add report export for verification and impact — B + C | T-013, T-024, T-035 | Export includes context, results, evidence references, limitations, and generated time; seeded secrets do not leak. |
| T-039 | P1 | Complete unified weather-project workflow — All | T-024, T-030, T-034, T-036 | Demonstration runs task contract → supported agent events → verification → API change → impact → reviewed fix/test → re-verification. |

### M5 — TrustGate, Android, pairing, and relay

| ID | Pri. | Task and owner | Depends on | Deliverable and completion check |
|---|---:|---|---|---|
| T-040 | P0 | Define action policy and request state machine — C + A | T-005, T-006, T-010 | Allow/deny/review categories and `PENDING → APPROVED/DENIED/EXPIRED/CANCELLED` transitions are defined; duplicate/terminal transitions are rejected in tests. |
| T-041 | P0 | Implement TrustGate request creation and stored-action binding — C + A | T-040, T-013, T-014 | Review request captures exact stored operation, hash, session/project, scope, risk, expiry and correlation; request cannot execute while pending. |
| T-042 | P0 | Implement local/controlled approval decision validation — C | T-041, T-012 | Decision checks authorization, device/user, request hash, expiry, state, and idempotency; invalid, replayed, revoked, denied, or expired cases remain blocked. |
| T-043 | P1 | Implement bounded hook decision integration or controlled-executor fallback — A + C | T-004, T-005, T-041, T-042 | Demonstrate supported pre-tool decisions and measured timeout behavior; where strict wait is unsupported, the controlled execution adapter blocks until decision and executes only stored payload. |
| T-044 | P0 | Implement single-use QR pairing and device registry — C + B | T-006, T-012, T-040 | QR token is short-lived, single-use, account/desktop-bound; device credential is separate/revocable; expiry, reuse, and revocation tests pass. |
| T-045 | P1 | Build Android pairing and secure credential storage — B | T-044 | Kotlin/Compose app scans the pairing QR and stores device credentials using Android Keystore-backed storage; permission denied/camera errors are handled. |
| T-046 | P1 | Build Android status, request-detail, and decision screens — B | T-041, T-042, T-045 | App displays connection/session state and exact operation/scope/expiry; Allow/Deny is request-specific, confirmed, accessible, and updates authoritative status. |
| T-047 | P1 | Implement LAN realtime status and approval channel — C + B | T-042, T-045, T-046 | Same-network desktop/mobile flow passes; unauthenticated clients cannot view/decide; disconnect/reconnect does not duplicate a decision. |
| T-048 | P1 | Implement remote relay and authenticated desktop outbound connection — C | T-007, T-012, T-042, T-047 | Desktop connects outbound over authenticated WSS; Android can fetch status and submit a decision remotely; relay outage never becomes approval. |
| T-049 | P1 | Add FCM notification hints and authoritative refresh — B + C | T-046, T-048 | Pending/failure/completion/connection events can notify; notification tap refreshes authoritative state; delayed/duplicate push cannot authorize action. |
| T-050 | P1 | Implement approval audit/history and device revocation UI — C + B | T-044, T-046, T-047 | Approved/denied/expired/cancelled decisions show request/device/time/outcome; revocation blocks subsequent calls and is audited. |
| T-051 | P1 | Execute mobile-approval security test matrix — All (C coordinates) | T-042, T-047, T-048, T-050 | Tests cover expiry, replay, altered payload, duplicate decision, stolen/revoked credential, device mismatch, offline PC, relay outage, notification delay, and decision race. |

### M6 — Packaging, evaluation, and delivery

| ID | Pri. | Task and owner | Depends on | Deliverable and completion check |
|---|---:|---|---|---|
| T-052 | P1 | Package Windows desktop and manage local-service lifecycle — B + C | T-013, T-015, T-039, T-043 | Installable test build starts/stops the local service predictably, preserves local state, and surfaces startup/upgrade failures. |
| T-053 | P1 | Run end-to-end, reliability, accessibility, and performance verification — All | T-039, T-051, T-052 | Acceptance scenarios and key NFR targets are measured; results and failures are recorded; no claim of pass without execution evidence. |
| T-054 | P1 | Create evaluation dataset and labelled expected outcomes — All (A/C coordinate) | T-001, T-026, T-030 | Build documented sample of development tasks and code/API change cases with criteria, expected impact labels, and reproducible setup. |
| T-055 | P1 | Compare verification and impact-analysis baselines — A + C | T-021, T-027, T-030, T-054 | Report requirement satisfaction/verification metrics, impact precision/recall, latency, re-indexed files, correction iterations, and token/API usage where available. |
| T-056 | P1 | Evaluate mobile approval latency and usability — B + C | T-047, T-048, T-051 | LAN and remote latency measured separately; usability/failed attempts and security-test outcomes reported with sample size and limitations. |
| T-057 | P1 | Complete technical documentation, final report, and demo script — All | T-053, T-055, T-056 | Setup, architecture, API/security notes, limitations, experiment results, and reproducible demonstration are reviewed and delivered. |

## 4. Dependency and sequencing notes

- **Critical path:** T-001 → T-003/T-004/T-006 → T-005 → foundation → vertical slices → integration → validation.
- **Validate hooks early:** T-004 and T-005 precede the design commitment in T-043 and large-scale mobile approval work. Do not equate event observation with guaranteed enforcement.
- **Schema before parallelism:** T-003 and T-010 unblock independent TrustChain, Impact Trace, UI, and mobile implementation while preventing incompatible interfaces.
- **TrustChain and Impact Trace can proceed in parallel** after shared schemas and foundation are stable, but the shared requirement/code/test/evidence graph is required before the unified demonstration.
- **Remote approval depends on local semantics:** implement request state, exact-action binding, and negative cases before LAN/relay/FCM.
- **FCM is not authoritative:** push notifications may be delayed or duplicated; decision state always comes from the authenticated API/relay.
- **Security gates cannot be deferred:** threat model, redaction, project authorization, restricted test execution, and replay/expiry controls must be implemented with their dependent features.
- **No fixed estimates are assigned:** three-member capacity and academic review dates were not fully specified. Estimate and calendar-schedule these tasks during T-002.

## 5. Definition of done

A feature/task is done when:

1. Its acceptance criteria are met by automated or documented manual tests appropriate to the feature.
2. Errors and unsupported behavior are visible; no silent success-shaped fallback is introduced.
3. Relevant schemas, API/UI behavior, and directly related documentation are updated.
4. Security/privacy effects are reviewed for data collection, execution, and network features.
5. Changes are integrated and reviewed by the relevant module owner.
6. Demonstration/evaluation claims match recorded evidence and known limitations.

