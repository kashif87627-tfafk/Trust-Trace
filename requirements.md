# Trust Trace V1 — Requirements

| Field | Value |
|---|---|
| Product | Trust Trace V1 |
| Document | Product and system requirements |
| Baseline | Consolidated project baseline for team review |
| Target period | 2026–2027 major project |
| Primary desktop target | Windows 11 |
| Initial agent integration | GitHub Copilot in VS Code, subject to hook feasibility validation |

## 1. Purpose

Trust Trace is a developer-assurance platform that connects what a user asked an AI agent to do with the agent activity that can be observed, evidence supporting the result, code implementing the requirements, and the effect of later software changes. It adds a lightweight Android companion for session status and request-specific permission decisions.

The V1 product comprises:

1. **TrustChain** — task contracts, supported agent observation, evidence capture, requirement verification, and targeted feedback.
2. **Impact Trace** — repository indexing, selected code/API change detection, dependency analysis, impact explanation, and targeted validation.
3. **Shared Traceability Engine** — relationships among requirements, execution, evidence, code, tests, changes, and impact findings.
4. **Desktop integration and TrustGate** — VS Code integration, local service, session management, and permission control for supported operations.
5. **Desktop dashboard and Android companion** — project analysis and reporting on desktop; session status, notifications, and scoped approvals on mobile.
6. **Backend and relay** — authenticated APIs, durable project data, and optional remote event/approval delivery.

This document combines the submitted project proposal, architecture/design baseline, setup guide, registration abstract, presentation, and `Pasted text #1`. It turns the proposed capabilities into an implementation-oriented requirements baseline; it does not assert that any feature is already implemented.

## 2. Source reconciliation and baseline

The source documents describe the original TrustChain/Impact Trace project and the later mobile/desktop permission capability. This requirements baseline consolidates them as follows:

- The **Architecture and Design v1.0** document is the most detailed design baseline for Copilot hooks, the local service, TrustGate, Android pairing, relay behavior, and security constraints.
- The **Trust Trace V1 proposal** and **major project abstract** define the core academic scope, expected outcomes, research questions, and initial team ownership.
- **required setup.pdf** defines the proposed development environment and technology options.
- **Pasted text #1** adds remote mobile monitoring and one-action approval. Its technology-stack list is incomplete; the more detailed architecture/setup documents are used for that detail.
- The **presentation** provides a high-level summary and confirms the project identity/team context; it does not override the detailed architecture.

Where the source documents describe a capability as a recommendation, example, or decision to confirm, this document preserves that status instead of treating it as a guaranteed platform capability. In particular, Copilot hooks are a preview/runtime-dependent integration point, not a universal security boundary. The team must prove actual event coverage and decision/timeout behavior before relying on hooks for a blocking remote-approval flow.

## 3. Product goals and users

### 3.1 Goals

- Make supported AI-agent work observable without claiming access to hidden model reasoning.
- Convert user intent into reviewable, versioned, verifiable requirements before execution.
- Show evidence and explain why each requirement passed, failed, was partial, or remains unverified.
- Identify plausible downstream effects of selected code/API changes and link them to requirements and tests.
- Support corrections and focused re-verification without automatically modifying or deploying production code.
- Give a paired mobile user a secure way to monitor sessions and decide a specific pending operation.
- Produce a demonstrable and measurable academic prototype with limitations stated honestly.

### 3.2 Primary users

| User | Needs |
|---|---|
| Developer | Create projects/tasks, monitor supported agent sessions, inspect evidence, review changes and impacts. |
| Project reviewer | Review contracts, verification outcomes, impact findings, proposed fixes, and approval audit history. |
| Paired mobile user | See desktop/session state and approve or deny one clearly identified pending operation. |
| Academic evaluator | Understand the architecture, traceability contribution, evaluation method, and system limitations. |

## 4. Scope

### 4.1 Included in V1

- Local project and Git repository registration.
- Python-first repository indexing, with selected additional language parsing only if time permits.
- Versioned task-contract proposal, user editing/approval, and ambiguity reporting.
- GitHub Copilot in VS Code as the first supported agent integration, using documented hooks/extension integration where feasible.
- Local event intake, normalized event history, visible integration/coverage status, and supported execution metadata.
- Evidence records and hybrid requirement verification using deterministic checks first and selective semantic evaluation where appropriate.
- Git-based change detection, selected API/OpenAPI/JSON Schema comparison, Python AST analysis, and dependency graph traversal.
- Requirement/code/test/evidence/change relationships and requirement revalidation after changes.
- Explainable impact reports, candidate fixes, reviewable diffs, and controlled test execution.
- React/TypeScript desktop dashboard, Windows desktop packaging as a target, and a lightweight Kotlin/Compose Android companion.
- QR device pairing, device revocation, session/status notifications, scoped approval requests, decision history, and LAN/remote communication subject to feasibility.
- Local persistence and central persistence, with secure relay for remote use if selected and implemented.
- Controlled weather-application demonstration and measured evaluation.

### 4.2 Excluded from V1

- Capturing hidden chain-of-thought, model internals, or private training data.
- Guaranteed monitoring of every IDE, extension, external process, agent, or tool.
- Bypassing Windows UAC, antivirus, OS security prompts, or arbitrary native permission dialogs.
- Mobile code editing, repository administration, remote desktop/screen streaming, or arbitrary remote terminal access.
- Automatic code merge, production deployment, or unattended high-risk changes.
- Fully autonomous multi-agent repair, enterprise-scale multi-repository monitoring, complete language coverage, or production observability.
- Mandatory local LLM hosting, custom model training, Kubernetes, microservice decomposition, Neo4j, or Redis without evidence of need.

## 5. System context and design constraints

### 5.1 Logical components

| Component | Responsibility |
|---|---|
| VS Code extension | Workspace/session commands, status, local-service connection, diagnostics, and hook setup guidance. |
| Copilot hook adapter | Translate supported hook payloads to versioned Trust Trace events and return supported pre-tool decisions. |
| Local Trust Trace service | Event intake, local API/WebSocket, session state, TrustGate, local queue/persistence, repository access, and relay connection. |
| TrustChain | Contract lifecycle, evidence association, verification, correction guidance, and reports. |
| Impact Trace | Repository indexing, change detection, graph building/traversal, impact reporting, and validation selection. |
| Shared traceability layer | Store and query relationships across requirements, evidence, code, tests, sessions, changes, and findings. |
| Backend/relay | Authenticated project APIs, central records, device pairing, approval coordination, and optional remote delivery. |
| Desktop dashboard | Project/task management, contract review, timeline, verification, graph, impacts, patch review, and devices. |
| Android companion | Pairing, connection/session status, notifications, exact request detail, scoped Allow/Deny, history, and revocation. |

### 5.2 Initial technology baseline

These are proposed choices from the source documents, not permission to add every listed technology at once.

| Area | Proposed baseline |
|---|---|
| Backend/local service | Python 3.12, FastAPI, Uvicorn, Pydantic |
| Frontend/desktop UI | React, TypeScript, Vite, Tailwind CSS; Tauri 2 for desktop packaging |
| VS Code integration | VS Code Extension API and supported GitHub Copilot Agent Hooks |
| Agent workflow | LangGraph reference integration; isolate agent-specific adapters |
| Telemetry | OpenTelemetry plus a versioned internal event schema |
| Persistence | SQLite for local state/queue; PostgreSQL for central project/traceability records |
| Repository analysis | Git/GitPython, Python AST, Tree-sitter where needed |
| API contracts and graph | OpenAPI/JSON Schema comparisons; NetworkX; `@xyflow/react` visualization |
| Android | Kotlin, Jetpack Compose, CameraX/ML Kit QR scanning, OkHttp, Android Keystore |
| Notifications | Firebase Cloud Messaging (FCM) as a notification hint, not an authoritative decision channel |
| Testing/quality | Pytest, HTTPX, Ruff; Android/TypeScript checks as adopted in the project |
| Isolation | Restricted test execution; introduce Docker when sandboxed execution is implemented and the environment supports it |

The setup guide also recommends Git, Node.js LTS, stable Rust, Microsoft C++ Build Tools, Android Studio, and PostgreSQL. Figma/Postman are supporting tools. Redis, Neo4j, Docker Desktop, Kubernetes, local model hosting, and cloud hosting are deliberately deferred or decision-gated.

### 5.3 Key operating constraints

- Initial desktop target is Windows 11; backend/core packages should remain OS-independent where practical.
- A remote approval requires the PC to be powered on, online, and running the local service.
- Remote communication should use an outbound authenticated desktop connection; do not expose an inbound PC port.
- Copilot hook availability, payloads, workspace trust, timeout, and failure semantics vary. Integration health and coverage must be visible.
- If an indefinite or fail-closed remote wait cannot be guaranteed in the hook runtime, strict approval must be implemented through a TrustGate-controlled execution adapter instead.
- All code/repository content, retrieved documents, hook payloads, and tool outputs are untrusted input.

## 6. Functional requirements

Priorities: **P0** = foundational/safety-critical; **P1** = core V1; **P2** = valuable V1 if capacity permits. The priorities are sequencing guidance, not a reduction of security controls.

### 6.1 Projects, contracts, and agent observation

| ID | Priority | Requirement | Acceptance criteria |
|---|---:|---|---|
| FR-01 | P0 | The system shall let an authorized user create, view, and update a project and associate a local Git repository. | A project can be created, reopened, and associated with a readable repository; invalid/inaccessible paths return a visible error and are not indexed. |
| FR-02 | P1 | The system shall index supported repository content and report coverage. | An indexing report lists indexed/skipped files, detected symbols, and parser warnings; configured ignore rules and repository boundaries are respected. |
| FR-03 | P0 | The system shall accept a natural-language task prompt associated with a project. | The prompt, project, creator, timestamp, and task state are persisted and retrievable. |
| FR-04 | P0 | The system shall propose a structured, versioned task contract from a prompt. | The proposal contains functional/non-functional requirements as applicable, acceptance criteria, constraints, expected outcomes, verification methods, required evidence, and ambiguities/assumptions. |
| FR-05 | P0 | The system shall require user review before a contract is treated as approved for tracked execution. | Users can edit/confirm or reject a proposal; approval creates an immutable version; later edits create a new version and do not rewrite history. Ambiguities are surfaced for clarification or explicit assumption confirmation. |
| FR-06 | P0 | The system shall link a supported VS Code Copilot session to a project/task. | A session can be started/linked and its agent type, external session identifier when available, and start/end state are recorded. Unsupported or unavailable sessions are reported clearly. |
| FR-07 | P0 | The system shall capture supported lifecycle, prompt, pre-tool, post-tool, failure, and stop events through the adapter. | Valid hook payloads produce timestamped normalized events with source, schema version, correlation/session identifiers, and available outcome metadata; malformed/unsupported events produce diagnostics rather than silent success. |
| FR-08 | P0 | The system shall communicate monitoring coverage and connection state. | The UI distinguishes active, partial, unsupported, paused, disconnected/reconnecting, and error states; disabling hooks or an untrusted workspace cannot be presented as complete monitoring. |
| FR-09 | P1 | The system shall retain an inspectable execution timeline. | Events are ordered by occurrence time and can be filtered by session/event type; tool details are limited to data actually exposed and retained under privacy rules. |
| FR-10 | P1 | The system shall collect evidence and provenance only from observable sources. | Each evidence item records its type, source/event/test reference, timestamp or locator where available, content hash or redacted summary, and related requirement when defensible. Hidden reasoning/training provenance is never claimed. |
| FR-11 | P0 | The system shall verify each contract requirement independently. | Each requirement receives **Passed, Failed, Partial, or Unverified**, an explanation, verifier/method, and evidence links or an explicit reason evidence is insufficient. Deterministic checks/tests run before optional semantic evaluation where applicable. |
| FR-12 | P1 | The system shall provide targeted correction guidance for unmet requirements and support re-verification. | Failed/partial/unverified criteria can be summarized as focused feedback; a later verification run is stored separately and does not erase the earlier result. |
| FR-13 | P1 | The system shall provide a verification report and execution history. | A report shows contract version, per-requirement results, evidence, gaps, verification method, execution history, and correction attempts; results are not reduced to an unsupported single confidence score. |

### 6.2 Repository analysis and change impact

| ID | Priority | Requirement | Acceptance criteria |
|---|---:|---|---|
| FR-14 | P0 | The system shall create a persistent index for supported repository structures. | Initial indexing records supported source files, modules/imports, Python functions/classes/signatures, selected API/schema fields, tests, and identifiable dependencies; unsupported constructs are reported. |
| FR-15 | P1 | The system shall identify selected repository and API/schema changes. | A controlled Git change and supported OpenAPI/JSON Schema change are classified with changed path/symbol/schema details; selected dependency/configuration changes are reported when detectable. |
| FR-16 | P0 | The system shall build and maintain a dependency/traceability graph. | The graph supports at minimum requirement–implemented-by–component, requirement–verified-by–test, evidence–supports–requirement, component–depends-on–component, component–reads–API-field, change–modifies–component, and finding–affects–requirement/component/test relationships where evidence permits. |
| FR-17 | P0 | The system shall analyse direct and transitive impacts for supported changes. | For the controlled demonstration change, the report identifies expected affected components/tests and linked requirements with an explanation of each dependency path; uncertain/inferred links are distinguished from direct findings. |
| FR-18 | P1 | The system shall update repository analysis incrementally after initial indexing. | For a change set, only changed files/symbols and affected graph areas are reprocessed where feasible; analysis records what was re-analysed and supports comparison against a full-scan baseline in evaluation. |
| FR-19 | P1 | The system shall provide candidate fix suggestions without silently applying them to the main project. | A suggestion includes rationale and reviewable before/after diff; a developer can reject it; no automatic merge or deployment occurs. |
| FR-20 | P0 | The system shall validate selected fixes/tests in a controlled environment and preserve results. | Test execution is constrained to an approved project/worktree; selected test commands, outputs, exit status, and environment limitations are recorded; untrusted code is not automatically executed with unrestricted host privileges. |
| FR-21 | P0 | The system shall re-verify requirements affected by a change or accepted fix. | The report links the triggering change, impacted requirement, selected test/evidence, and new verification result; prior contract and verification history remain available. |
| FR-22 | P1 | The system shall visualize and report traceability and impact findings. | Users can inspect requirement-to-code/test/evidence/change links, changed files, affected components, rationale, confidence/uncertainty, and suggested validation. |

### 6.3 Desktop, TrustGate, Android, and approval

| ID | Priority | Requirement | Acceptance criteria |
|---|---:|---|---|
| FR-23 | P1 | The desktop experience shall provide project, contract, session, verification, graph, impact, patch-review, and device views. | A user can reach the listed workflows from the desktop dashboard; state and errors are visible and do not depend on Android availability. |
| FR-24 | P0 | The system shall pair an Android device using a short-lived, single-use QR pairing credential. | Pairing token is cryptographically random, expires, cannot be reused, is bound to the intended user/desktop, and is exchanged for a separate revocable device credential; the QR does not contain a permanent reusable secret. |
| FR-25 | P0 | The system shall authenticate paired devices and permit device revocation. | Device credentials are stored using Android Keystore-backed storage where applicable; revocation blocks later reads/decisions; pairing, last-seen, and revocation status are visible/audited. |
| FR-26 | P1 | The Android app shall show paired-desktop connection and active-session status. | The app can display connection state, current task/activity/tool when available, elapsed time, current requirement when known, recent events, pending request count, and execution/error/completion states. Missing data is labelled unavailable rather than fabricated. |
| FR-27 | P1 | The Android app shall notify the user of pending approvals, agent failures, important events, task completion, and connection loss. | Notifications are preference/permission aware; opening one fetches authoritative current state from the authenticated service. FCM is a delivery hint only. |
| FR-28 | P0 | TrustGate shall intercept only supported operations that pass through its policy/execution boundary. | A supported action is evaluated before execution as allow, deny, or require-review; the system records the exact operation, project/session, relevant path/working directory, risk context, request hash, and expiry. Unsupported paths are clearly identified and are not claimed to be controlled. |
| FR-29 | P0 | A review-required operation shall remain unexecuted until an authorized, request-specific decision is validated. | The user sees the exact command/operation and scope; allow authorizes only the stored action payload for that request; deny, expiry, cancellation, lost connectivity, invalid/replayed decision, or revoked device does not authorize execution. |
| FR-30 | P0 | The system shall accept at most one valid decision transition per approval request. | Valid transitions are `PENDING` to `APPROVED`, `DENIED`, `EXPIRED`, or `CANCELLED`; decisions are bound to request ID/hash, user, device, and expiry; duplicate or altered decisions are rejected and audited. |
| FR-31 | P1 | The system shall provide authenticated LAN approval and remote approval through a secure relay when deployed. | LAN and relay paths are tested separately; remote desktop connection is outbound; the PC must be online; relay/push outage leaves the request pending until expiry or explicitly failed, never implicitly approved. |
| FR-32 | P1 | The Android app shall show approval history. | The history includes approved, denied, expired, and cancelled requests, action summary, decision time, device, and final execution outcome where known. |
| FR-33 | P0 | The system shall preserve an audit trail for pairing, approval decisions, revocation, and operation outcomes. | Records are append-only for decisions/events; timestamps and correlations link request, decision, desktop execution result, and related session; secrets are excluded. |
| FR-34 | P0 | The mobile app shall not provide arbitrary desktop control. | V1 mobile screens permit status, notifications, request inspection, scoped Allow/Deny, history, and device settings only; no remote terminal, desktop streaming, file editor, or broad “approve all” permission is exposed. |
| FR-35 | P1 | The system shall export verification and impact reports. | A user can export a report containing its project/task/change context, results, evidence references, limitations, and generation time without exposing redacted secrets. |

## 7. Non-functional requirements

Targets below are proposed baselines from the architecture document. They must be measured and revised if the prototype environment demonstrates that they are unrealistic; security behavior must not be weakened to meet latency targets.

| ID | Requirement / target | Verification |
|---|---|---|
| NFR-01 Performance | Typical local dashboard views for a small sample project target under 3 seconds. | Measure representative views on documented hardware/data; report percentiles and sample size. |
| NFR-02 Event latency | Local hook-to-service event intake targets under 1 second, excluding model/provider time. | Timestamp event at hook and local service; run repeated samples and report distribution. |
| NFR-03 Approval responsiveness | LAN decision delivery targets under 2 seconds under normal conditions. Remote relay latency is measured and reported separately, not assumed equal. | Measure request-to-desktop-decision delivery; include reconnect and notification delay separately. |
| NFR-04 Reliability | Pending requests and unsent local events survive service restarts where persisted; retry does not duplicate decisions or events. | Restart/network-failure integration tests; verify idempotency and terminal-state invariants. |
| NFR-05 Security | Every approval is authenticated, scoped to one stored action, expiry-checked, replay-resistant, and audited. | Negative tests for unauthorized, expired, replayed, modified, duplicated, and revoked-device decisions. |
| NFR-06 Privacy | Redact secrets by default, collect only necessary data, support documented retention settings, and do not capture hidden reasoning. | Inspect representative logs/notifications/exports using seeded secrets; verify redaction and retention behavior. |
| NFR-07 Maintainability | Use modular package boundaries, typed/versioned schemas, documented APIs, migrations, and automated tests. | CI/static checks and review of module contracts; schema compatibility tests. |
| NFR-08 Portability | V1 desktop targets Windows 11; core analysis/backend code should avoid unnecessary OS coupling. | Run core unit tests outside the desktop shell where project CI permits; record desktop-specific constraints. |
| NFR-09 Usability | A mobile user can inspect and decide a pending request in a small number of clear steps. | Task-based usability test; record completion/errors and feedback. |
| NFR-10 Scalability | Support multiple projects and sessions within a modular monolith; do not require microservices for the capstone prototype. | Load/sample test using the project’s documented demonstration dataset. |
| NFR-11 Observability | Provide health/readiness endpoints, structured logs, correlation IDs, and actionable integration diagnostics. | Simulate missing hooks, unavailable service, failed relay, and parser errors; confirm surfaced diagnostics. |
| NFR-12 Accessibility | Controls have readable labels, adequate contrast, clear confirmation, and do not rely on colour alone. | Accessibility review of desktop and Android approval paths. |
| NFR-13 Analysis transparency | Distinguish deterministic results, semantic judgments, direct dependencies, inferred impacts, and unsupported cases. | Verify reports include method/reason/limitations and avoid presenting inference as certainty. |

## 8. Data and integrity requirements

The system should use stable identifiers (UUIDs where applicable) and UTC ISO-8601 timestamps. The normalized event envelope should be versioned and include event ID, source, type, project/session, occurrence time, correlation ID, and a redacted payload.

Core records include: Project, Task, ContractVersion, Requirement, AgentSession, ExecutionEvent, Evidence, VerificationRun, RequirementResult, CodeComponent, APIField/Schema, Test, GraphEdge, ChangeEvent, ImpactFinding, Device, ApprovalRequest, and ApprovalDecision.

Integrity rules:

- Approved contract versions are immutable; edits create new versions.
- Execution events and approval decisions are append-only; corrections/outcomes are new records.
- Approval state transitions happen once and are concurrency-safe.
- Store redacted payloads/content hashes where suitable; never store credentials in ordinary logs or mobile notifications.
- Persist enough information to explain a result and its provenance, but keep retention configurable.
- Use pagination for event/graph queries and idempotency keys for retryable operations/decisions.

## 9. Core workflows and acceptance scenarios

### 9.1 Requirement verification

1. User registers a sample project and submits a task prompt.
2. TrustChain proposes a structured contract and surfaces ambiguity.
3. User edits and approves a version.
4. A supported Copilot session is linked to the task; available prompt/tool/lifecycle events appear in the timeline.
5. Evidence and verification methods are associated with requirements.
6. The system reports each requirement as Passed, Failed, Partial, or Unverified with reasons.
7. The user can request focused corrections and run a new verification without losing the prior run.

**Pass condition:** A controlled weather application demonstrates requirement-wise outcomes for fetching weather, Celsius temperature, condition, location, and network/API error handling, including at least one intentionally incomplete requirement.

### 9.2 Change impact

1. Impact Trace indexes the weather sample repository and creates supported code/dependency/API/test relationships.
2. A controlled API response schema change or selected code change is introduced.
3. The system identifies changed fields/symbols and direct/transitive dependants.
4. A report links likely affected components, tests, and original requirements with explanations.
5. A candidate patch is reviewed, tested in a controlled environment, and rejected or accepted by a human.
6. TrustChain re-verifies affected requirements.

**Pass condition:** The demonstration can trace a changed API field through a parser/service/UI or test relationship to an affected requirement; unsupported/dynamic relationships are disclosed.

### 9.3 Mobile approval

1. Desktop generates a temporary QR credential; Android scans and pairs.
2. A supported tool request is intercepted before execution and shown with exact action, project/session, reason/risk context, and expiry.
3. The user allows or denies that one request in Android.
4. TrustGate validates the device, request ID/hash, scope, state, and expiry before acting.
5. The resulting operation outcome and decision are visible in history/audit.
6. Expiry, denial, device revocation, service outage, replay, and unsupported hook behavior are tested.

**Pass condition:** An allowed request executes only the stored operation once; denied, expired, altered, replayed, revoked, or unavailable cases do not become approvals. Strict blocking is demonstrated through a controlled execution path if Copilot hook behavior cannot guarantee the required wait.

## 10. Security and safety requirements

- Use TLS for remote communication and authenticated local communication where feasible.
- Use short-lived access credentials and separate revocable desktop/mobile credentials.
- Bind approvals to the exact request, action payload/hash, user, device, and expiry.
- Do not infer approval from pairing, notification delivery, relay availability, or a timeout.
- Never execute a replacement command supplied by the mobile client; execute only the action payload retained by TrustGate.
- Classify operations using context and structured policy, not command-string matching alone.
- Protect repository boundaries; do not run untrusted code directly on the host without restrictions.
- Treat repository files and retrieved content as untrusted; account for prompt injection.
- Redact API keys, environment secrets, and sensitive output in logs, notifications, and exports.
- Do not expose terminal, screen, arbitrary file, or general PC control through Android.
- Require human review before applying candidate changes to the main project; no automatic merge/deploy in V1.
- Report the limits of Copilot hooks, including untrusted workspaces, disabled hooks, unsupported events, timeouts, and event coverage.

## 11. Research and evaluation requirements

The project evaluation should compare like-for-like tasks, agent/model, and conditions where possible. Results must include limitations and sample sizes; an iteration reduction counts as an improvement only when acceptance criteria still pass.

Recommended controlled dataset from the proposal/design:

- Approximately 30–50 natural-language development tasks with acceptance criteria and requirement tests.
- Approximately 20–30 API/schema/code change scenarios, including breaking and non-breaking changes and labelled expected impacts.

Measure, as applicable:

- Requirement satisfaction rate; verification precision and recall; evidence coverage.
- Correction iterations and time to verified completion.
- Impact precision/recall, missed impacts, affected-component/test detection.
- Analysis latency, files re-analysed, and LLM/API token/cost usage.
- Fix validation/acceptance rate.
- Approval delivery latency, replay/expiry rejection, completion rate, and usability feedback.

## 12. Open decisions and implementation gates

These decisions must be resolved or experimentally validated during implementation:

1. Actual Copilot hook coverage, payload schema, session target, trusted-workspace behavior, and pre-tool timeout/failure semantics.
2. Use of a bounded hook wait versus TrustGate-controlled execution for operations requiring guaranteed remote approval.
3. Authentication provider/account model and project authorization model.
4. Cloud relay host, deployment approach, and FCM configuration.
5. Which tool/action categories require review, are allowed, or are denied by default.
6. Supported language/API-schema scope after the Python-first vertical slice.
7. LLM provider/model and retention/privacy settings.
8. Local-service packaging/lifecycle (Tauri sidecar versus separately managed process).
9. Android target SDK/minimum supported Android version and device test plan.
10. Academic schedule, team capacity, and final role assignments.

The hook feasibility proof is an early gate. If required interception or blocking behavior is not supported reliably, the team must use the controlled execution boundary for strict approval and must not describe hooks as complete enforcement.

## 13. Source documents reviewed

- `Batch-9-TTV1-Major Project ppt.pptx`
- `TRUST TRACE V1 IPDF.pdf`
- `TRUST TRACE V1.docx`
- `Trust Trace Architecture and Design.pdf` (Architecture and Design v1.0, proposed baseline)
- `major project-Batch_9.docx`
- `required setup.pdf`
- `Pasted text #1` (user-provided attachment)

