# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [e.g., Python 3.11, Swift 5.9, Rust 1.75 or NEEDS CLARIFICATION]

**Primary Dependencies**: [e.g., FastAPI, UIKit, LLVM or NEEDS CLARIFICATION]

**Storage**: [if applicable, e.g., PostgreSQL, CoreData, files or N/A]

**Testing**: [e.g., pytest, XCTest, cargo test or NEEDS CLARIFICATION]

**Target Platform**: [e.g., Linux server, iOS 15+, WASM or NEEDS CLARIFICATION]

**Project Type**: [e.g., library/cli/web-service/mobile-app/compiler/desktop-app or NEEDS CLARIFICATION]

**Performance Goals**: [domain-specific, e.g., 1000 req/s, 10k lines/sec, 60 fps or NEEDS CLARIFICATION]

**Constraints**: [domain-specific, e.g., <200ms p95, <100MB memory, offline-capable or NEEDS CLARIFICATION]

**Scale/Scope**: [domain-specific, e.g., 10k users, 1M LOC, 50 screens or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Mark each gate PASS / FAIL / N/A. Any FAIL must appear in Complexity Tracking with a
justification, or the plan must change. See `.specify/memory/constitution.md` v1.0.0.

| # | Gate | Status |
|---|------|--------|
| I | Layering respected: new code placed in `domain`/`data`/`presentation`; `domain` free of Flutter/IO/plugin imports; no logic in `build()`; file ≤ 400 lines, function ≤ 50 lines | |
| II | Backend NOT modified; missing backend capability raised as a question; tolerant JSON (unknown fields ignored); risky sync/auth/write path gated by a remote flag with a removal date | |
| III | "Offline behavior" table below is filled in: loading/empty/error/offline states per screen, persistence point per mutation, `Idempotency-Key` on every non-GET, timeouts and retry policy applied | |
| IV | Domain/controller work is test-first; contract test exists for every endpoint called; unit tests inject clock/uuid/transport/storage; coverage thresholds met (85% domain, 100% branch on auth/entitlement/sync/draft/quantity paths) | |
| V | Tokens only in secure storage; no secrets in repo or binary; authorization decided server-side; PII limited to the collection list; new dependencies justified | |
| VI | Performance budgets unaffected or re-measured; structured logging with `X-Correlation-Id`; no PII/tokens in logs or telemetry; release health observable | |
| VII | Screens use design-system tokens; 200% text scale, semantic labels, ≥48dp/44pt targets, contrast ≥4.5:1; no color-only meaning; Spanish copy externalized | |

### Offline behavior *(mandatory when the feature performs I/O)*

| Screen / flow | Loading | Empty | Error | Offline | Mutation persisted at | Idempotency key source |
|---|---|---|---|---|---|---|
| [screen] | [what shows] | [what shows] | [what shows] | [what shows] | [file:line or component] | [where the UUID is generated and stored] |

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Single project (DEFAULT)
src/
├── models/
├── services/
├── cli/
└── lib/

tests/
├── contract/
├── integration/
└── unit/

# [REMOVE IF UNUSED] Option 2: Web application (when "frontend" + "backend" detected)
backend/
├── src/
│   ├── models/
│   ├── services/
│   └── api/
└── tests/

frontend/
├── src/
│   ├── components/
│   ├── pages/
│   └── services/
└── tests/

# [REMOVE IF UNUSED] Option 3: Mobile + API (when "iOS/Android" detected)
api/
└── [same as backend above]

ios/ or android/
└── [platform-specific structure: feature modules, UI flows, platform tests]
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
