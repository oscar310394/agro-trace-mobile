<!--
SYNC IMPACT REPORT
==================
Version change: (unratified template) → 1.0.0
Bump rationale: MAJOR — initial ratification. No prior principles existed; the file
was an unfilled scaffold. First adoption establishes the baseline at 1.0.0.

Modified principles: none (initial adoption)

Added sections:
  - Core Principles I–VII
      I.   Layered Architecture & Code Quality
      II.  API Contract & Version Skew
      III. Offline-First Runtime Reality
      IV.  Test-First Discipline
      V.   Security & Data Protection
      VI.  Performance & Observability
      VII. Accessibility & UX Consistency
  - Technology Constraints & Non-Negotiables
  - Development Workflow & Quality Gates
  - Governance

Removed sections: none

Template propagation:
  ✅ .specify/templates/plan-template.md   — Constitution Check gate list filled in
  ✅ .specify/templates/spec-template.md   — mandatory async-state + a11y + offline
                                             requirement guidance added
  ✅ .specify/templates/tasks-template.md  — "Tests are OPTIONAL" corrected to
                                             mandatory for domain/application layers
                                             per Principle IV
  ✅ .specify/templates/checklist-template.md — no constitution-dependent content

Deferred TODOs (must be resolved before the referenced gate can be enforced):
  - TODO(CONFIG_ENDPOINT)   — exact path + response schema of the existing backend
                              configuration endpoint used for minimum-supported-version
                              and feature flags (Principle II)
  - TODO(REFERENCE_DEVICE)  — exact Android reference device model for performance
                              budgets (Principle VI)
  - TODO(ENTITLEMENT_SOURCE)— whether entitlements come from store IAP receipts or
                              backend contract billing (Principle V)
  - TODO(PII_RETENTION)     — retention period for farmer PII and geolocation, and the
                              legal basis under Costa Rica Ley 8968 (Principle V)
  - TODO(STATE_LIBRARY)     — the single state-management library for the project
                              (Principle I)
  - TODO(BACKEND_BASE_URL)  — staging base URL for the contract-diff CI job (Principle II)
-->

# agro_trace_mobile Constitution

Pineapple production traceability for farmers in Costa Rica, delivered as a SaaS mobile
application on iOS 16+ and Android 10+ (Flutter), backed by an existing JHipster
Spring Boot monolith that this project does not own.

## Core Principles

### I. Layered Architecture & Code Quality

**Layers and dependency direction.** All Dart code under `lib/` MUST live in exactly one of
three layers, organized feature-first as
`lib/features/<feature>/{domain,data,presentation}/` plus a `lib/core/` for shared code that
follows the same three-layer split. The only permitted dependency direction is:

```text
presentation ──▶ domain ◀── data
```

- `domain/` MUST contain only entities, value objects, use cases, and repository
  *interfaces*. It MUST NOT import `package:flutter/*`, `dart:ui`, `dart:io`,
  `package:dio`, `package:http`, `package:sqflite`, `package:drift`,
  `package:shared_preferences`, `package:firebase_*`, or any other platform, UI, I/O, or
  plugin package. Only `dart:core`, `dart:async`, `dart:convert`, `dart:math`, and pure
  Dart packages are allowed.
- `data/` MAY import `domain/` and implements its repository interfaces. `data/` MUST NOT
  import `presentation/`.
- `presentation/` MAY import `domain/`. `presentation/` MUST NOT import `data/`; concrete
  repositories are supplied by dependency injection at the composition root
  (`lib/main.dart` or `lib/core/di/`).
- Cross-feature imports MUST go through `lib/core/` or another feature's `domain/`. A
  feature MUST NOT import another feature's `data/` or `presentation/`.

**State.** Application state MUST live in the domain or presentation-controller layer, never
in `State<T>` fields of widgets. Widgets MAY hold only ephemeral UI state
(`TextEditingController`, `ScrollController`, `AnimationController`, focus nodes, form
keys). State flows one direction: controller emits an immutable state object → widget
renders it → widget dispatches an intent back to the controller. Exactly one
state-management library is permitted in `pubspec.yaml`; adding a second is a constitution
violation. TODO(STATE_LIBRARY): choose the single library at the first feature plan and
record it here.

**Logic in views.** A `build()` method MUST NOT contain: network or database calls,
`await`, business branching on domain rules, arithmetic on money or quantities, or
date arithmetic beyond formatting. Formatting an already-computed value for display
(`intl` number/date formatting, string interpolation, choosing a color from an
already-decided status enum) is permitted.

**Size and complexity limits.** These are hard limits, not targets:

| Limit | Value |
|---|---|
| Dart file length | ≤ 400 lines |
| Function/method body | ≤ 50 lines |
| Cyclomatic complexity per function | ≤ 10 |
| Function parameters | ≤ 5 (use a parameter object beyond that) |
| Nesting depth in a function | ≤ 4 |
| `build()` method length | ≤ 60 lines (extract widgets beyond that) |

**Naming.** Files `snake_case.dart`; types `PascalCase`; members and locals `lowerCamelCase`;
constants `lowerCamelCase` with `const`. Suffixes are mandatory and reserved:
`*_screen.dart` (routed page), `*_view.dart` (composed sub-tree), `*_controller.dart`
(presentation state holder), `*_repository.dart` (domain interface),
`*_repository_impl.dart` (data implementation), `*_dto.dart` (wire model),
`*_use_case.dart` (domain operation). A DTO MUST NOT escape the `data/` layer; mapping
DTO ↔ domain entity happens in `data/`.

**Shared abstraction vs duplication.** A shared abstraction MUST NOT be created until the
same logic appears in **three** places (rule of three). Two occurrences MUST be duplicated.
Any abstraction with exactly one caller MUST be inlined and deleted.

**Rationale**: A single engineer maintaining both a Flutter client and its traceability
domain will otherwise end up with harvest-lot and audit rules trapped inside widget trees,
where they can only be exercised on a physical device in a pineapple field — which is
exactly where debugging is impossible.

**Verification**: CI job `arch-check` runs
`grep -rlE "package:(flutter|dio|http|sqflite|drift|shared_preferences|firebase)|dart:(io|ui)" lib/features/*/domain lib/core/domain`
and fails if it produces any output; `dart analyze` runs with `fatal-infos: true` and the
`dart_code_metrics` limits above configured in `analysis_options.yaml`. Reviewer question:
"Does any `build()` in this diff contain `await`, an `if` on a business rule, or arithmetic?"

### II. API Contract & Version Skew

**The backend is read-only to this project.** No change to the JHipster/Spring Boot service,
its Liquibase changelogs, or its database MAY be made from this repository. When a feature
needs a backend capability that does not exist, work MUST stop and the gap MUST be raised
as a written question to the backend owner before any client code is written.

**Tolerant client.** JSON deserialization MUST ignore unknown fields and MUST NOT throw on
their presence. Every DTO field that is not proven non-null by the backend contract MUST be
nullable in Dart with an explicit fallback. Adding a field to a backend response MUST NOT
require an app release.

**Contract snapshot.** The backend OpenAPI document MUST be committed at
`contracts/openapi.json` and refreshed as a deliberate, reviewed commit. A CI job MUST fetch
the live document and fail the build when a *breaking* difference appears — a removed path,
a removed or renamed response field, a widened required-request-field set, or a changed
field type. Additive differences MUST NOT fail the build; they MUST be reported in the job
log. TODO(BACKEND_BASE_URL): staging base URL for this job.

**Version skew.** Old installs cannot be migrated on the server's schedule, therefore:

- The client MUST send its app version and build number on every request via an
  `X-App-Version: <semver>+<build>` header.
- The app MUST fetch a remote configuration document within 3 seconds of cold start (and at
  most once per 15 minutes thereafter) that supplies at minimum
  `minimumSupportedVersion`, `recommendedVersion`, and a flag map.
  TODO(CONFIG_ENDPOINT): confirm the path and schema of the existing backend endpoint that
  serves this; if none exists, this is a blocking question for the backend owner, not a
  reason to modify the backend.
- When the running version is below `minimumSupportedVersion`, the app MUST show a blocking
  full-screen upgrade wall with a store link and MUST NOT allow any other navigation. The
  cached previous config MUST be used when the fetch fails, and a config fetch failure MUST
  NOT block app launch.
- `minimumSupportedVersion` MUST NOT be raised to a value that strands a release younger
  than **90 days**, except for a security or data-corruption incident, which MUST be
  recorded as a governed exception.
- Every app version MUST remain functional for at least **12 months** after its release date
  or until it drops below `minimumSupportedVersion`, whichever comes first.

**Feature flags.** Any change to a sync, authentication, data-write, or billing path MUST
ship behind a remote flag that defaults to **off**, and MUST be removed from the codebase
within **60 days** of reaching 100% rollout. A flag with no removal date in
`docs/flags.md` MUST NOT be merged.

**Rationale**: Farmers in rural Costa Rica update apps rarely and on poor connections; a
release that assumes everyone upgraded, or a bad sync path with no off switch, means waiting
days for store review while traceability records are being corrupted in the field.

**Verification**: CI job `contract-diff` (breaking-change detector above); reviewer question:
"Does this diff touch a sync, auth, write, or billing path, and if so which flag key gates
it and what is its removal date in `docs/flags.md`?" Release checklist confirms the upgrade
wall was exercised on a build with a deliberately low version number.

### III. Offline-First Runtime Reality

**Offline-first is the default, not a fallback.** Every data-capture flow MUST complete end
to end with the device in airplane mode. Capture writes to a local durable store first, then
the app returns success to the user; synchronization happens afterward.

- Every user-facing screen that performs I/O MUST implement four distinct states: loading,
  empty, error, offline. "Offline" MUST be visually and textually distinct from "error".
- A mutation MUST be persisted to local durable storage **before** the UI acknowledges it.
  In-memory-only pending work is forbidden.
- The sync queue MUST survive process death and device reboot. Queue entries MUST NOT be
  deleted until the server has acknowledged them with a 2xx response.

**Retries, timeouts, idempotency.**

| Rule | Value |
|---|---|
| Connect timeout | 10 s |
| Read/write request timeout | 30 s |
| Photo/attachment upload timeout | 120 s |
| Retry attempts (automatic) | 3, then the item stays queued for the next sync cycle |
| Backoff | exponential from 1 s, factor 2, full jitter, cap 60 s |
| Retryable | network errors, timeouts, HTTP 408, 429, 502, 503, 504 |
| Non-retryable | all other 4xx — the item MUST move to a user-visible failed state, never be silently dropped |

- Every non-GET request MUST carry an `Idempotency-Key` header holding a client-generated
  UUIDv4 that is generated once, persisted with the queued mutation, and reused verbatim on
  every retry of that mutation. Regenerating the key on retry is forbidden.
- Background sync MUST wake at most once per **15 minutes** and MUST NOT run when the
  battery saver is enabled.

**Caching.**

| Data class | TTL / policy | Invalidation |
|---|---|---|
| Reference data (crop varieties, phytosanitary catalogs, farm/plot lists) | 24 h soft TTL; stale data remains readable offline indefinitely | On successful refetch, or on explicit pull-to-refresh |
| User profile and permissions | 15 min soft TTL | On refetch, on login, on logout (purged) |
| Traceability records authored on-device | Never expires until server-acknowledged | On server acknowledgement |
| Attachments/photos | Retained until synced, then evicted LRU above 500 MB | LRU eviction; synced items only |

Stale-but-readable data MUST be labelled in the UI with the timestamp of its last successful
refresh. Logging out MUST purge cached user data and permissions but MUST NOT discard
unsynced local mutations.

**Interruption.** Any multi-step form MUST persist its draft to durable storage on every
step transition and on `AppLifecycleState.paused`. Relaunching after a kill MUST restore the
draft at the step where the user left it. A queued item unsynced for more than **7 days**
MUST surface a persistent in-app warning.

**Rationale**: A farmer records a harvest lot at the far end of a plantation with no signal
and the OS reclaims the app; if that record only lived in memory, the traceability chain
has a hole that cannot be reconstructed after the fruit has shipped.

**Verification**: Each feature's `plan.md` MUST contain an "Offline behavior" table listing
the four states and the persistence point for every mutation. Integration test suite
`test/integration/offline/` runs the critical journeys against a fake transport in offline,
slow (2 s latency), and mid-request-kill modes and MUST pass in CI. Reviewer question:
"Point to the line where this mutation is persisted before the UI acknowledges it."

### IV. Test-First Discipline

**Test-first is mandatory for `domain/` and for presentation controllers.** The commit (or
commit sequence) that introduces a use case, entity invariant, or controller MUST show the
failing test authored before the implementation. Tests written after the fact for these
layers are a violation. `data/` mappers and `presentation/` widgets MAY be tested after
implementation.

**Pyramid.** Approximate proportions of the test suite by count:

| Level | Share | Runtime budget |
|---|---|---|
| Unit (domain, controllers, mappers) | ~70% | full suite ≤ 60 s |
| Widget + integration (fake transport, fake storage) | ~25% | ≤ 5 min |
| E2E on device/emulator | ~5%, at most **10** scenarios total | ≤ 15 min |

**Purity of unit tests.** A test under `test/unit/` MUST NOT touch the real network,
`DateTime.now()`, the real filesystem, real secure storage, real platform channels, or any
device service. Time, uuid generation, connectivity, storage, and transport MUST be injected
as interfaces and faked. `DateTime.now()` and `Uuid().v4()` MUST NOT appear anywhere in
`lib/features/*/domain/`; a `Clock` and an `IdGenerator` abstraction MUST be used instead.

**Contract tests.** For every backend endpoint the app calls there MUST be a test in
`test/contract/` that deserializes a golden JSON fixture captured from the real backend and
asserts the resulting domain entity. Fixtures live in `test/contract/fixtures/` and MUST be
regenerated whenever `contracts/openapi.json` is refreshed. An endpoint called from `data/`
with no contract test MUST NOT be merged.

**Flakiness.** Automatic retry of a failing test is forbidden; `flutter test` MUST NOT be
invoked with a retry wrapper in CI. A test that fails intermittently MUST be moved to the
`quarantine` tag within **24 hours** of the second observed failure, with a linked issue and
an owner, and MUST be fixed or deleted within **7 days**. More than **3** quarantined tests
blocks all merges until the count is back at or below 3.

**Coverage.**

- Line coverage MUST be ≥ **85%** over `lib/features/*/domain/` and
  `lib/features/*/presentation/*_controller.dart`, measured by
  `flutter test --coverage`. The overall repository figure is reported but is not a gate.
- Coverage MUST be **100%** of branches on: authentication and token refresh; entitlement
  and role checks; the sync queue (enqueue, retry, acknowledge, failure, purge); draft
  persistence and restore; and any code that computes quantities, weights, or amounts on a
  traceability record.

**No merge on red.** A branch with a failing `dart analyze`, a failing test, or coverage
below the thresholds MUST NOT be merged, and MUST NOT be merged by lowering a threshold in
the same commit that breaks it.

**Rationale**: With one engineer and no second pair of eyes, the test suite is the only
reviewer that runs every time, and a traceability record that silently loses a weight or a
lot ID is discovered months later during an export audit, not at the keyboard.

**Verification**: CI jobs `analyze`, `test`, `coverage-gate` (fails below thresholds and
fails if any file in the critical list is below 100% branch coverage), `quarantine-count`
(fails above 3). Reviewer question: "Show me the commit where this use case's test failed
before it passed."

### V. Security & Data Protection

**Credentials.** Access tokens, refresh tokens, and any credential MUST be stored using
`flutter_secure_storage` (Keychain on iOS, EncryptedSharedPreferences/Keystore on Android)
and MUST NOT be written to `SharedPreferences`, a plain file, an unencrypted local database,
a URL query string, an analytics event, or any log at any level. Tokens MUST be cleared on
logout and on receipt of a 401 that survives one refresh attempt.

**Secrets in the binary.** Everything shipped to a device is public. The repository MUST NOT
contain an API secret, private key, service-account file, or signing credential; build-time
values MUST arrive via `--dart-define` from CI secrets. There MUST NOT be a code path where
the app authenticates as anything other than the end user.

**Transport.** All traffic MUST use HTTPS with TLS 1.2 or higher. Android
`usesCleartextTraffic` MUST be `false` and iOS `NSAllowsArbitraryLoads` MUST be absent or
`false`. **Certificate pinning is deliberately NOT enabled** for v1: a single engineer
cannot guarantee a rotation response fast enough to avoid bricking every installed app when
the backend certificate changes. Enabling pinning later MUST be accompanied by a committed
rotation runbook with at least two pinned backup keys and a remote flag to disable pinning
without a store release.

**Authorization.** Every authorization decision MUST be made server-side. The client MAY hide
or disable UI based on cached role/entitlement data, but MUST treat a 401/403 as the
authoritative answer and MUST handle it on every call site. The client MUST NOT compute,
extend, or grant an entitlement locally. TODO(ENTITLEMENT_SOURCE): monetization is undecided
— if store IAP is adopted, subscription state MUST be validated server-side against
App Store/Play receipts and the client MUST NOT unlock any paid capability from local
purchase state or a local receipt check.

**PII.** Data collected is limited to what traceability requires: farmer/operator name and
identifier, farm and plot identity, plot geolocation, harvest and application records, and
attached photographs. Collecting anything beyond that list requires a spec-level
justification and a constitution exception.

- Location MUST be requested only at the moment a flow needs it (`whenInUse`), never
  `always`, and MUST NOT be collected in the background.
- iOS App Tracking Transparency MUST NOT be triggered because the app MUST NOT perform
  cross-app tracking; no advertising or attribution SDK MAY be added.
- Analytics events MUST carry a pseudonymous install ID, never a name, phone number,
  national ID, email, or precise coordinate.
- The app MUST expose an in-app account-and-data deletion path reachable within 3 taps from
  settings, and the Play Store data-deletion URL MUST be published.
- TODO(PII_RETENTION): retention period for farmer PII and plot geolocation, plus the
  consent text and legal basis under Costa Rica Ley 8968 (Protección de la Persona frente al
  tratamiento de sus datos personales). Required before the first public release.

**Dependencies.** CI MUST run `flutter pub outdated` and a vulnerability scan on every pull
request. A dependency with a known **critical or high** advisory MUST be upgraded or removed
within **7 days**; the build MUST fail after that window. New dependencies require a
one-line justification in the pull request describing what would be written by hand instead.

**Rationale**: The app holds identity and land-location data for farmers and the audit trail
that certifies their fruit for export; a leaked token or a plaintext-stored credential is not
an inconvenience, it is a falsifiable traceability chain.

**Verification**: CI job `secrets-scan` (gitleaks) plus
`grep -rE "SharedPreferences|shared_preferences" lib/` reviewed for token writes; CI job
`deps-audit`; reviewer questions: "Where is this token written, and is it
`flutter_secure_storage`?" and "Is there any client-side branch that grants access without a
server response?" Release checklist verifies cleartext traffic disabled on both platforms.

### VI. Performance & Observability

**Budgets.** Measured on the reference device — TODO(REFERENCE_DEVICE): pin the exact
Android model (Android 10, ≤ 3 GB RAM, mid-range, representative of the field fleet) and
iPhone SE 2nd gen for iOS — in release mode:

| Budget | Threshold |
|---|---|
| Cold start to first interactive frame | ≤ 2500 ms |
| Warm start | ≤ 1000 ms |
| Screen transition: skeleton or content visible | ≤ 100 ms |
| Screen transition: content settled | ≤ 300 ms (local data) |
| Frame rendering | ≥ 99% of frames under 16 ms; no jank burst > 3 consecutive dropped frames |
| Android download size (AAB, arm64) | ≤ 40 MB |
| iOS thinned install size | ≤ 60 MB |
| Steady-state memory during photo capture | ≤ 250 MB |
| Background wakeups for sync | ≤ 4 per hour, none under battery saver |

A pull request that pushes a budget over its threshold MUST NOT be merged without a governed
exception. Binary size is measured in CI on every release build and compared to the previous
release; a growth of more than **10%** in one release requires written justification.

**Release health.** Crash-free sessions MUST be ≥ **99.5%** and crash-free users ≥ **99.0%**
over the 7 days following a release. These are release gates: a staged rollout MUST NOT be
advanced while either figure is below target.

**Rollout and rollback.** Every release MUST be a staged rollout: 10% → 50% → 100% with at
least 24 hours at each stage. Falling below a release-health target, or a new crash affecting
more than 0.5% of sessions, MUST trigger within 24 hours one of: halt the rollout, disable
the responsible feature flag, or raise `minimumSupportedVersion` past the bad build. Waiting
for a store review is not an acceptable response.

**Observability.**

- Logging MUST be structured (key–value or JSON), never free-form `print`. `avoid_print`
  MUST be enabled in `analysis_options.yaml`.
- Every outbound request MUST carry an `X-Correlation-Id` (UUIDv4) that is logged client-side
  and propagated to the backend, and every logged error on a network path MUST include it.
- A crash and error reporting SDK MUST be initialized in every release build, and iOS dSYMs
  and Android mapping files MUST be uploaded as part of the release job — a release job that
  skips symbol upload MUST fail.
- Traces or timing spans MUST be emitted for: cold start, login, record capture → local
  persist, and sync-queue flush.
- Logs, analytics, breadcrumbs, and crash metadata MUST NOT contain tokens, passwords,
  national IDs, precise coordinates, or payment data. Redaction MUST happen at the logger,
  not at the call site.

**Answering "is this build worse?"** Within **24 hours** of a release reaching 10%, a
dashboard MUST show, for the new build versus the previous one: crash-free sessions,
crash-free users, cold-start p50/p95, sync-failure rate, and 4xx/5xx rate by endpoint. A
release that cannot be compared on those five figures MUST NOT be advanced past 10%.

**Rationale**: A single engineer cannot notice a regression by feel across a fleet of
low-end devices in the field; without a same-day comparison, a bad sync build silently loses
a week of harvest records before anyone reports it.

**Verification**: CI job `size-check` (fails over budget or >10% growth); startup and frame
budgets asserted by `flutter test integration_test/performance/` on the reference device in
the release job; release checklist requires the five-metric dashboard link and a symbol-upload
confirmation before advancing past 10%.

### VII. Accessibility & UX Consistency

- Every screen MUST render correctly at an OS text scale of **200%** with no clipped or
  overlapping text and no unreachable controls. Fixed-height containers around text are
  forbidden; use intrinsic or scrollable layouts.
- Every interactive element MUST expose a `Semantics` label; icon-only buttons MUST have an
  explicit `tooltip` or semantic label. Decorative images MUST be marked
  `ExcludeSemantics`. Every critical journey MUST be completable end to end with
  VoiceOver and TalkBack.
- Contrast MUST be ≥ **4.5:1** for text under 18 pt (or 14 pt bold) and ≥ **3:1** for larger
  text and for the non-text parts of controls.
- Touch targets MUST be ≥ **48 × 48 dp** on Android and ≥ **44 × 44 pt** on iOS, including
  when the element appears inside a list row.
- Status, validity, and error MUST NOT be conveyed by color alone; every color-coded state
  MUST also carry an icon or text label. This applies directly to traceability record
  states (pending, synced, rejected).
- All colors, typography, spacing, and component variants MUST come from the design-system
  tokens in `lib/core/design_system/`. A hard-coded `Color(0x…)`, `TextStyle`, or raw
  `EdgeInsets` numeric literal in `lib/features/**` MUST NOT be merged without a one-line
  justification comment on the line.
- Every asynchronous surface MUST implement the four states from Principle III (loading,
  empty, error, offline) with copy in **Spanish** as the primary language.

**Rationale**: The users are farm operators working outdoors in bright sun with dirty or
gloved hands on cheap devices, where a 32 dp target, a 3:1 contrast label, or a
color-only "synced" dot is simply not usable.

**Verification**: CI job `a11y-test` runs Flutter's `meetsGuideline` checks
(`textContrastGuideline`, `androidTapTargetGuideline`, `iOSTapTargetGuideline`,
`labeledTapTargetGuideline`) over every routed screen's widget test — a new screen without
these assertions MUST NOT be merged; CI job `design-tokens` runs
`grep -rnE "Color\(0x|TextStyle\(|EdgeInsets\.(all|symmetric|only)\([0-9]" lib/features/`
and fails on any hit lacking a `// design-exception:` comment on the same line. Reviewer
question: "Screenshot this screen at 200% text scale."

## Technology Constraints & Non-Negotiables

- **Platforms**: iOS 16+ and Android 10 (API 29)+. Flutter, Dart SDK `^3.12.2`. The
  `web/`, `linux/`, `macos/`, and `windows/` targets are not shipped and MUST NOT gain
  feature code or block a build.
- **Backend**: existing JHipster / Spring Boot 4 / Java 21 monolith with PostgreSQL and
  Liquibase, owned outside this repository. **This project MUST NOT modify the backend**, its
  schema, or its migrations. Missing backend capability is a blocking question, never a
  reason to reach across.
- **Language**: user-facing copy is Spanish (Costa Rica) first. Strings MUST be externalized
  through the localization layer; a user-visible string literal in a widget MUST NOT be
  merged.
- **Ask, do not assume**: when a specification is ambiguous on behavior, data meaning, or a
  backend contract, work MUST stop and a written question MUST be raised. Assumptions that
  are made anyway MUST be recorded in the feature's `spec.md` Assumptions section, one line
  each. Silent guessing on traceability semantics is a violation.

## Development Workflow & Quality Gates

- Work proceeds through the Spec Kit flow: `/speckit-specify` → `/speckit-clarify` →
  `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`. A feature branch MUST have a
  `spec.md` and a `plan.md` before implementation code is written.
- Every `plan.md` MUST complete its Constitution Check gate before Phase 0 and again after
  Phase 1 design. Any unchecked gate MUST appear in the Complexity Tracking table with a
  justification, or the plan MUST change.
- Merges happen via pull request even with a single engineer, so CI runs and the diff is
  reviewable after the fact. Direct pushes to `main` are forbidden.
- Required CI jobs on every pull request, all of which MUST be green to merge:
  `analyze`, `test`, `coverage-gate`, `arch-check`, `contract-diff`, `secrets-scan`,
  `deps-audit`, `a11y-test`, `design-tokens`, `size-check`, `quarantine-count`.
- Release checklist (blocking, per release): staged rollout configured; symbol/dSYM upload
  confirmed; upgrade-wall behavior exercised; new feature flags default off and listed in
  `docs/flags.md`; five-metric comparison dashboard reachable; offline journey suite green
  on a physical device.
- Self-review question before opening a pull request: for each changed file, which principle
  governs it and which verification proves it.

## Governance

**Authority.** This constitution supersedes any conflicting habit, template default, tool
default, or prior practice in this repository. Where a Spec Kit template and this document
disagree, this document wins and the template MUST be corrected.

**Versioning.** This constitution is versioned with semantic versioning:

- **MAJOR** — a principle is removed or redefined in a way that invalidates existing
  compliant code, or a governance rule is made backward-incompatible.
- **MINOR** — a principle or section is added, or existing guidance is materially expanded
  or tightened (including lowering a numeric budget).
- **PATCH** — clarification, wording, typo, or a non-semantic refinement that changes no
  obligation.

**Amendment process.** An amendment MUST: (1) be proposed as a pull request that changes only
this file and any template it forces to change; (2) state the version bump and its rationale;
(3) update the Sync Impact Report comment at the top; (4) set `Last Amended` to the merge
date in `YYYY-MM-DD`; and (5) list any code that becomes non-compliant along with a migration
deadline. An amendment that tightens a rule MUST NOT retroactively block unrelated merges —
it MUST specify a compliance deadline of at least 30 days for existing code.

**Compliance checks.** At review time: the pull request template's constitution checklist,
plus the eleven required CI jobs. At release time: the release checklist above. Both MUST be
completed before the corresponding action; a skipped check MUST be recorded as an exception,
not left implicit.

**Exceptions.** Any deviation MUST be recorded in `docs/exceptions.md` as a row containing:
the rule deviated from, the rationale, the named owner, the ISO expiry date, and the link to
the pull request. **An exception without an expiry date is not permitted and MUST be
rejected.** Maximum initial expiry is **90 days**; a renewal requires a new row with a new
rationale. On expiry the deviation MUST be fixed or the constitution MUST be amended — an
expired, unaddressed exception blocks all merges. CI job `exceptions-expiry` fails the build
when any row's expiry date is in the past.

**Runtime guidance.** Day-to-day agent and developer guidance lives in `CLAUDE.md` at the
repository root; it MUST NOT contradict this document and MUST be updated in the same pull
request as any amendment that affects it.

**Version**: 1.0.0 | **Ratified**: 2026-08-16 | **Last Amended**: 2026-08-16
