# Trust Trace

**Trust Trace** is a proposed developer-assurance platform for making AI-assisted software work more traceable. It aims to connect a user's task requirements with observable agent activity, supporting evidence, code changes, and verification results.

## Initial project status

**Stage: Requirements and planning**

The current project materials define the product scope, architecture, requirements, and implementation backlog. Implementation, working integrations, and acceptance tests have not yet been demonstrated in this workspace. The capabilities below describe the intended V1, not features currently available.

## Planned V1

- **TrustChain:** Turn a task prompt into a reviewable contract, capture supported agent activity, link evidence, and report requirement-level verification.
- **Impact Trace:** Index supported repositories, identify selected code or API changes, and explain likely impacts on components, tests, and requirements.
- **Shared traceability:** Connect tasks, requirements, sessions, evidence, code, tests, changes, and impact findings.
- **Desktop and mobile:** Provide a desktop dashboard and a paired Android companion for session status and request-specific approvals.
- **TrustGate:** Control supported operations through explicit, scoped decisions. Unsupported integration paths must be reported rather than presented as fully monitored or controlled.

The initial demonstration is planned around a weather application and controlled code/API changes.

## Proposed technology

The current baseline proposes Python with FastAPI for services, React and TypeScript for the dashboard, a VS Code extension for desktop integration, and Kotlin with Jetpack Compose for Android. SQLite is proposed for local data and PostgreSQL for central persistence. These choices remain subject to project decisions and feasibility testing.

## Getting started

There is not yet an implementation or verified setup command in this workspace. For the proposed development environment, see [required setup](<required setup.pdf>). Review the [requirements baseline](requirements.md) and [implementation backlog](tasks.md) before development.

## Key project documents

- [Requirements](requirements.md) — product scope, acceptance criteria, constraints, and open decisions.
- [Tasks and milestones](tasks.md) — sequenced backlog and completion gates.
- [Architecture and design](<Trust Trace Architecture and Design.pdf>)
- [Project presentation](<Batch-9-TTV1-Major Project ppt.pptx>)
- [Project proposal](<TRUST TRACE V1.docx>)

## Important limitations

- Agent observation is limited to supported integrations and events; Trust Trace does not claim access to hidden model reasoning.
- Copilot hook coverage and decision/timeout behavior must be validated before relying on hooks for enforcement.
- Mobile approval is intended to authorize one specific stored operation, not provide general desktop control.
- Candidate changes require human review; automatic merge and deployment are outside the V1 scope.
