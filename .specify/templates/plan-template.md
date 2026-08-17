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
justification, or the plan must change. See `.specify/memory/constitution.md` v1.1.0.

| # | Gate | Status |
|---|------|--------|
| I | Layering respected: code placed in `domain`/`data`/`presentation`; `domain` free of Flutter/Riverpod/IO/plugin imports; state in a Riverpod `Notifier`/`AsyncNotifier`; no `setState(` under `lib/features/`; no logic in `build()`; file ≤ 400 lines, function ≤ 50 lines | |
| II | Backend NOT modified (no Java, no `application*.yml`, no changelogs); every path called is on the Known contract surface; missing capability raised as a written question; tolerant JSON; partial updates use `PATCH` merge-patch; risky sync/auth/write path gated by a remote flag with a removal date in `docs/flags.md` | |
| III | "Offline behavior" table below filled in: four states per screen, persistence point per mutation, **reconcile read defined for every POST**, timeouts and backoff applied, no auto-retry of an ambiguous POST | |
| IV | Domain/controller work is test-first; contract test per endpoint called; unit tests override clock/uuid/transport/storage via `ProviderContainer`; coverage met (85% domain+controllers, 100% branch on auth/authority/sync/draft/quantity paths) | |
| V | JWT only in secure storage; no refresh-token logic invented; 401 preserves the sync queue; no secrets in repo or binary; cleartext only in the `dev` flavor; authorization decided server-side; no `/api/admin/**` calls; PII within the collection list | |
| VI | Performance budgets unaffected or re-measured on a Tier A device; structured logging with `X-Correlation-Id`; no PII/tokens/addresses/coordinates in logs or telemetry; release health observable | |
| VII | Design-system tokens used; both `app_es.arb` and `app_en.arb` updated with identical key sets; no string literals in widgets; 200% text scale in **both locales**; semantic labels, ≥48dp/44pt, contrast ≥4.5:1, no color-only meaning | |
| — | Backend domain vocabulary used verbatim (`Property`, `ProductionUnit`, `ProtectedArea`, `SeedBatch` and the JDL enums) — no invented synonyms in type names | |
| — | `API_BASE_URL` read only from `lib/core/config/app_config.dart`; no scheme+host literal elsewhere in `lib/` | |

### Offline behavior *(mandatory when the feature performs I/O)*

| Screen / flow | Loading | Empty | Error | Offline | Mutation persisted at | Ambiguous-POST reconcile |
|---|---|---|---|---|---|---|
| [screen] | [what shows] | [what shows] | [what shows] | [what shows] | [file:line or component] | [unique business key used for the reconcile read, or "N/A — PUT/PATCH/DELETE only"] |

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
lib/
├── main.dart                       # composition root: single ProviderScope
├── core/
│   ├── config/app_config.dart      # the ONLY place API_BASE_URL is read
│   ├── design_system/              # tokens: colors, typography, spacing, components
│   ├── di/                         # provider overrides binding domain interfaces to data impls
│   ├── domain/                     # cross-feature pure Dart (Clock, IdGenerator, failures)
│   └── data/                       # http client, secure storage, local db, sync queue
├── l10n/
│   ├── app_es.arb                  # template locale (default)
│   └── app_en.arb                  # must have an identical key set
└── features/<feature>/
    ├── domain/                     # entities, value objects, use cases, repository interfaces
    │                               # pure Dart — no flutter/riverpod/io/plugin imports
    ├── data/                       # *_dto.dart, *_repository_impl.dart, mappers
    └── presentation/               # *_screen.dart, *_view.dart, *_controller.dart, *_provider.dart

test/
├── unit/                           # ~70% — no real network/clock/fs/device
├── contract/                       # one per backend endpoint called; fixtures/ holds golden JSON
└── integration/offline/            # offline, slow, mid-request-kill journeys

integration_test/                   # ~5% — ≤10 E2E scenarios, plus performance/
contracts/openapi.json              # committed snapshot; contract-diff CI compares against it
```

**Structure Decision**: The layout above is fixed by Constitution Principle I and is not a
per-feature choice. Name the concrete `<feature>` directories this plan creates and list any
new `core/` additions.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
