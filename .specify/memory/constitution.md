<!--
SYNC IMPACT REPORT
==================
Version change: 1.0.0 → 1.1.0
Bump rationale: MINOR — no principle removed or redefined incompatibly. Six deferred
TODOs were resolved into enforceable rules, two rules were corrected against the actual
backend, and a new Environments & Build Flavors section was added. Existing compliant
code stays compliant.

Modified principles (all names unchanged):
  I.   Layered Architecture & Code Quality
       - TODO(STATE_LIBRARY) resolved: Riverpod is the single permitted state library;
         added concrete Riverpod rules and a grep-enforceable `setState` ban.
  II.  API Contract & Version Skew
       - TODO(BACKEND_BASE_URL) resolved for dev (http://localhost:8080/); staging and
         prod hosts deferred as TODO(STAGING_PROD_HOSTS).
       - Contract source pinned to a non-prod instance running the `api-docs` profile
         (springdoc is disabled outside it — application.yml lines 18-25).
       - Recorded the real endpoint surface and the absence of path-level API versioning.
       - TODO(CONFIG_ENDPOINT) restated as an explicit RELEASE BLOCKER: no such endpoint
         exists in the backend today (verified against web/rest controller list).
  III. Offline-First Runtime Reality
       - CORRECTED: the backend does not honour `Idempotency-Key`. Auto-retry of POST is
         now forbidden and replaced by a mandatory reconcile-read on ambiguous outcomes;
         PUT/PATCH/DELETE by id remain auto-retryable.
  IV.  Test-First Discipline
       - Contract tests bound to the real resources and to the `api-docs` profile source.
  V.   Security & Data Protection
       - CORRECTED: the backend has no refresh-token endpoint (JWT with fixed validity),
         so the "one refresh attempt" rule is replaced by re-authentication rules.
       - Cleartext carve-out added for the dev flavor only (localhost is http).
       - TODO(ENTITLEMENT_SOURCE) retained; confirmed still pending.
  VI.  Performance & Observability
       - TODO(REFERENCE_DEVICE) resolved: Tier A mid-range floor defined for both
         platforms; cold start tightened 2500 ms → 2000 ms and memory ceiling revised
         250 MB → 300 MB steady / 400 MB peak, because the device floor moved from
         3 GB to 6 GB RAM.
  VII. Accessibility & UX Consistency
       - Multilingual requirement added: Spanish (CR) default plus English, ARB-based,
         with a key-parity CI gate and both locales asserted in a11y tests.

Added sections:
  - Environments & Build Flavors (under Technology Constraints & Non-Negotiables)

Removed sections: none

Template propagation:
  ✅ .specify/templates/plan-template.md   — gate table updated for Riverpod, POST
                                             reconcile rule, flavors, and l10n parity
  ✅ .specify/templates/spec-template.md   — FR-I18N updated to ES+EN parity
  ✅ .specify/templates/tasks-template.md  — l10n and flavor tasks added to polish phase
  ✅ .specify/templates/checklist-template.md — no constitution-dependent content

Deferred TODOs:
  - TODO(CONFIG_ENDPOINT)     — RELEASE BLOCKER. No backend endpoint serves
                                minimumSupportedVersion or feature flags. Decide the
                                mechanism before the first public release (Principle II).
  - TODO(STAGING_PROD_HOSTS)  — staging and production base URLs; not yet deployed
                                (Environments & Build Flavors).
  - TODO(ENTITLEMENT_SOURCE)  — store IAP vs contract billing; confirmed still pending
                                (Principle V).
  - TODO(PII_RETENTION)       — retention period, consent text, and Ley 8968 legal basis
                                (Principle V).
-->

# agro_trace_mobile Constitution

Pineapple production traceability for farmers in Costa Rica, delivered as a SaaS mobile
application on iOS 16+ and Android 10+ (Flutter, Riverpod), backed by the existing
`traceability-pineapple` JHipster Spring Boot monolith, which this project does not own.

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
  `package:flutter_riverpod`, `package:riverpod*`, `package:dio`, `package:http`,
  `package:sqflite`, `package:drift`, `package:shared_preferences`,
  `package:flutter_secure_storage`, or `package:firebase_*`. Only `dart:core`,
  `dart:async`, `dart:convert`, `dart:math`, and pure Dart packages are allowed.
- `data/` MAY import `domain/` and implements its repository interfaces. `data/` MUST NOT
  import `presentation/`.
- `presentation/` MAY import `domain/`. `presentation/` MUST NOT import `data/`; concrete
  repositories are bound to their interfaces by provider overrides at the composition root
  (`lib/main.dart` / `lib/core/di/`).
- Cross-feature imports MUST go through `lib/core/` or another feature's `domain/`. A
  feature MUST NOT import another feature's `data/` or `presentation/`.

**State — Riverpod is the only state library.** `flutter_riverpod` (with
`riverpod_annotation` and `riverpod_generator`) is the single permitted state-management
dependency. `provider`, `bloc`, `flutter_bloc`, `get`, `getx`, `mobx`, `redux`,
`state_notifier` as a standalone, and `get_it` used as an app-state holder MUST NOT appear
in `pubspec.yaml`.

- Exactly one `ProviderScope` MUST exist, at the root of `main()`. Nested `ProviderScope`
  is permitted only in tests.
- Application state MUST live in a `Notifier` / `AsyncNotifier` in
  `*_controller.dart` under `presentation/`. Controller state objects MUST be immutable.
- **`setState(` MUST NOT appear anywhere under `lib/features/`.** Ephemeral UI needs
  (`TextEditingController`, `ScrollController`, `AnimationController`, `FocusNode`,
  `GlobalKey<FormState>`) do not require it. A genuine exception requires a
  `// state-exception: <reason>` comment on the same line.
- `ref.watch` MUST be used only inside `build`; `ref.read` MUST be used in callbacks and
  lifecycle methods. `ref.watch` in a callback MUST NOT be merged.
- Providers MUST NOT be declared in `domain/`. `Ref`, `WidgetRef`, and `BuildContext` MUST
  NOT be passed into a use case or repository.
- Repository access from a widget MUST go through a controller provider; a widget MUST NOT
  read a repository provider directly.

**Logic in views.** A `build()` method MUST NOT contain: network or database calls,
`await`, business branching on domain rules, arithmetic on quantities, weights, or areas,
or date arithmetic beyond formatting. Formatting an already-computed value for display
(`intl` number/date formatting, string interpolation, choosing a color from an
already-decided status enum) is permitted.

**Size and complexity limits.** Hard limits, not targets:

| Limit | Value |
|---|---|
| Dart file length | ≤ 400 lines |
| Function/method body | ≤ 50 lines |
| Cyclomatic complexity per function | ≤ 10 |
| Function parameters | ≤ 5 (use a parameter object beyond that) |
| Nesting depth in a function | ≤ 4 |
| `build()` method length | ≤ 60 lines (extract widgets beyond that) |

Generated files (`*.g.dart`, `*.freezed.dart`, `lib/l10n/generated/`) are exempt and MUST
be excluded in `analysis_options.yaml`.

**Naming.** Files `snake_case.dart`; types `PascalCase`; members and locals
`lowerCamelCase`. Suffixes are mandatory and reserved: `*_screen.dart` (routed page),
`*_view.dart` (composed sub-tree), `*_controller.dart` (Riverpod notifier),
`*_repository.dart` (domain interface), `*_repository_impl.dart` (data implementation),
`*_dto.dart` (wire model), `*_use_case.dart` (domain operation), `*_provider.dart`
(provider declarations). A DTO MUST NOT escape the `data/` layer; DTO ↔ domain entity
mapping happens in `data/`.

**Shared abstraction vs duplication.** A shared abstraction MUST NOT be created until the
same logic appears in **three** places (rule of three). Two occurrences MUST be duplicated.
Any abstraction with exactly one caller MUST be inlined and deleted.

**Rationale**: A single engineer maintaining both a Flutter client and its traceability
domain will otherwise end up with harvest-lot and plot-area rules trapped inside widget
trees, where they can only be exercised on a physical device in a pineapple field — which is
exactly where debugging is impossible.

**Verification**: CI job `arch-check` runs
`grep -rlE "package:(flutter|riverpod|flutter_riverpod|dio|http|sqflite|drift|shared_preferences|flutter_secure_storage|firebase)|dart:(io|ui)" lib/features/*/domain lib/core/domain`
and fails on any output; `grep -rn "setState(" lib/features/ | grep -v "state-exception:"`
MUST be empty; `grep -nE "^  (provider|bloc|flutter_bloc|get|getx|mobx|redux):" pubspec.yaml`
MUST be empty. `dart analyze` runs with `fatal-infos: true` and the size/complexity limits
configured in `analysis_options.yaml`. Reviewer question: "Does any `build()` in this diff
contain `await`, an `if` on a business rule, or arithmetic on an area or weight?"

### II. API Contract & Version Skew

**The backend is read-only to this project.** No change to `traceability-pineapple` — its
Java sources, `application*.yml`, Liquibase changelogs, or database — MAY be made from this
repository. When a feature needs a backend capability that does not exist, work MUST stop
and the gap MUST be raised as a written question to the backend owner before any client
code is written. "The backend already almost does it" is not authorization to edit it.

**Known contract surface.** The client integrates against exactly these resources, and any
call to a path not on this list requires the constitution to be amended first:

| Area | Paths |
|---|---|
| Auth | `POST /api/authenticate`, `GET /api/authenticate` |
| Account | `POST /api/register`, `GET /api/activate`, `GET|POST /api/account`, `POST /api/account/change-password`, `POST /api/account/reset-password/init`, `POST /api/account/reset-password/finish` |
| Domain | `/api/properties`, `/api/production-units`, `/api/protected-areas`, `/api/seed-batches` — each with `POST ""`, `GET ""`, `GET /{id}`, `PUT /{id}`, `PATCH /{id}` (`application/merge-patch+json`), `DELETE /{id}` |
| Admin | `/api/admin/**` — requires `ROLE_ADMIN`; the app MUST NOT call these |
| Public | `GET /management/info`, `GET /management/health` |

The backend exposes **no path-level API versioning** (`/api/**`, not `/api/v1/**`).
Therefore additive-only evolution is the only compatibility mechanism available, and the
client MUST NOT depend on any behaviour that a backend maintainer could reasonably consider
an implementation detail.

**Tolerant client.** JSON deserialization MUST ignore unknown fields and MUST NOT throw on
their presence. Every DTO field not proven non-null by the contract MUST be nullable in Dart
with an explicit fallback. Adding a field to a backend response MUST NOT require an app
release. Partial updates MUST use `PATCH` with `application/merge-patch+json` rather than
`PUT`, so concurrent edits do not silently blank fields the client did not load.

**Contract snapshot.** The backend OpenAPI document MUST be committed at
`contracts/openapi.json` and refreshed as a deliberate, reviewed commit. CI job
`contract-diff` MUST fetch `GET {API_BASE_URL}/v3/api-docs` from a **non-production instance
running the `api-docs` Spring profile** — springdoc is disabled on every other profile
(`application.yml`, `on-profile: '!api-docs'`), and the `api-docs` profile is part of the
`dev` profile group only. The job MUST fail on a *breaking* difference — a removed path, a
removed or renamed response field, a widened required-request-field set, or a changed field
type — and MUST report additive differences in the log without failing.

**Version skew.** Old installs cannot be migrated on the server's schedule, therefore:

- The client MUST send `X-App-Version: <semver>+<build>` on every request.
- The app MUST fetch a remote configuration document within 3 seconds of cold start, and at
  most once per 15 minutes thereafter, supplying at minimum `minimumSupportedVersion`,
  `recommendedVersion`, and a flag map. A config fetch failure MUST fall back to the last
  cached document and MUST NOT block app launch.
- When the running version is below `minimumSupportedVersion`, the app MUST show a blocking
  full-screen upgrade wall with a store link and MUST NOT permit any other navigation.
- `minimumSupportedVersion` MUST NOT be raised to a value that strands a release younger
  than **90 days**, except for a security or data-corruption incident, which MUST be
  recorded as a governed exception.
- Every app version MUST remain functional for at least **12 months** after its release date
  or until it drops below `minimumSupportedVersion`, whichever comes first.
- **TODO(CONFIG_ENDPOINT) — RELEASE BLOCKER.** No endpoint in `web/rest` serves this
  document today; the controller set is Account, Authenticate, Authority, ProductionUnit,
  Property, ProtectedArea, PublicUser, SeedBatch, User. `GET /management/info` is already
  public (`SecurityConfiguration.java:54`) and is the cheapest candidate, but populating it
  means editing the backend's `application.yml`, which this constitution forbids without a
  governed exception owned by the backend owner. The mechanism MUST be decided and this
  TODO removed before the first public release. Until then the app MUST NOT be published to
  either store.

**Feature flags.** Any change to a sync, authentication, data-write, or entitlement path
MUST ship behind a remote flag defaulting to **off**, and MUST be removed from the codebase
within **60 days** of reaching 100% rollout. A flag with no removal date in `docs/flags.md`
MUST NOT be merged.

**Rationale**: Farmers in rural Costa Rica update apps rarely and on poor connections; a
release that assumes everyone upgraded, or a bad write path against an unversioned API with
no off switch, means waiting days for store review while traceability records are being
corrupted in the field.

**Verification**: CI job `contract-diff` (above); reviewer question: "Does this diff touch a
sync, auth, write, or entitlement path, and if so which flag key gates it and what is its
removal date in `docs/flags.md`?"; reviewer question: "Is every path this diff calls on the
Known contract surface table?" Release checklist confirms the upgrade wall was exercised on
a build with a deliberately low version number.

### III. Offline-First Runtime Reality

**Offline-first is the default, not a fallback.** Every data-capture flow MUST complete end
to end with the device in airplane mode. Capture writes to a local durable store first, the
app then returns success to the user, and synchronization happens afterward.

- Every screen that performs I/O MUST implement four distinct states: loading, empty, error,
  offline. "Offline" MUST be visually and textually distinct from "error".
- A mutation MUST be persisted to local durable storage **before** the UI acknowledges it.
  In-memory-only pending work is forbidden.
- The sync queue MUST survive process death and device reboot. Queue entries MUST NOT be
  deleted until the server has acknowledged them with a 2xx response.

**Retries, timeouts, and duplicate protection.**

| Rule | Value |
|---|---|
| Connect timeout | 10 s |
| Read/write request timeout | 30 s |
| Photo/attachment upload timeout | 120 s |
| Retry attempts (automatic) | 3, then the item stays queued for the next sync cycle |
| Backoff | exponential from 1 s, factor 2, full jitter, cap 60 s |
| Retryable status | network errors, timeouts, HTTP 408, 429, 502, 503, 504 |
| Non-retryable status | all other 4xx — the item MUST move to a user-visible failed state, never be silently dropped |

**Duplicate protection.** The backend does **not** honour an `Idempotency-Key` header; a
replayed `POST /api/properties` creates a second row. Therefore:

- `PUT /{id}`, `PATCH /{id}`, and `DELETE /{id}` are naturally idempotent and MAY be
  auto-retried under the table above.
- **A `POST` whose outcome is ambiguous — sent, but no response received (timeout, socket
  drop, process death) — MUST NOT be auto-retried.** It MUST first run a *reconcile read*:
  `GET` the collection and match on the entity's unique business key
  (`ProductionUnit.code`, `SeedBatch.code`, `Property.sfeCode`). Re-`POST` only if no match
  is found. A `POST` retry path with no reconcile read MUST NOT be merged.
- For an entity with no unique business key (`ProtectedArea`), an ambiguous `POST` MUST be
  surfaced to the user as "needs confirmation" rather than resolved automatically.
- Every queued mutation MUST carry a client-generated UUIDv4, persisted with the mutation,
  used as the **local** dedupe key so the same user action cannot enqueue twice, and sent as
  `Idempotency-Key` for forward compatibility. Regenerating that UUID on retry is forbidden.
- Background sync MUST wake at most once per **15 minutes** and MUST NOT run under battery
  saver.

**Caching.**

| Data class | TTL / policy | Invalidation |
|---|---|---|
| Reference data (enums, catalogs, property and production-unit lists) | 24 h soft TTL; stale data remains readable offline indefinitely | Successful refetch, or explicit pull-to-refresh |
| Account and authorities (`GET /api/account`) | 15 min soft TTL | Refetch, login, logout (purged) |
| Records authored on-device | Never expires until server-acknowledged | Server acknowledgement |
| Attachments/photos | Retained until synced, then evicted LRU above 500 MB | LRU eviction; synced items only |

Stale-but-readable data MUST be labelled in the UI with its last successful refresh
timestamp. Logging out MUST purge cached account data and authorities but MUST NOT discard
unsynced local mutations.

**Interruption.** Any multi-step form MUST persist its draft to durable storage on every step
transition and on `AppLifecycleState.paused`. Relaunching after a kill MUST restore the draft
at the step where the user left it. A queued item unsynced for more than **7 days** MUST
surface a persistent in-app warning.

**Rationale**: A farmer records a seed batch at the far end of a plantation with no signal and
the OS reclaims the app; if that record only lived in memory — or if the retry silently
created it twice — the traceability chain has a hole or a phantom lot that cannot be
reconciled after the fruit has shipped.

**Verification**: Each feature's `plan.md` MUST contain the "Offline behavior" table listing
the four states and the persistence point for every mutation. Suite
`test/integration/offline/` runs the critical journeys against a fake transport in offline,
slow (2 s latency), and mid-request-kill modes, including an ambiguous-POST case asserting
that exactly one entity exists afterward. Reviewer question: "Point to the line where this
mutation is persisted before the UI acknowledges it, and to the reconcile read for its POST."

### IV. Test-First Discipline

**Test-first is mandatory for `domain/` and for Riverpod controllers.** The commit (or commit
sequence) introducing a use case, entity invariant, or controller MUST show the failing test
authored before the implementation. Tests written afterward for those layers are a violation.
`data/` mappers and widgets MAY be tested after implementation.

**Pyramid.** Approximate proportions by test count:

| Level | Share | Runtime budget |
|---|---|---|
| Unit (domain, controllers, mappers) | ~70% | full suite ≤ 60 s |
| Widget + integration (fake transport, fake storage) | ~25% | ≤ 5 min |
| E2E on device/emulator | ~5%, at most **10** scenarios total | ≤ 15 min |

**Purity of unit tests.** A test under `test/unit/` MUST NOT touch the real network,
`DateTime.now()`, the real filesystem, real secure storage, real platform channels, or any
device service. Time, UUID generation, connectivity, storage, and transport MUST be injected
as interfaces and faked — in Riverpod terms, overridden via `ProviderContainer` overrides.
`DateTime.now()` and `Uuid().v4()` MUST NOT appear anywhere in `lib/features/*/domain/`; a
`Clock` and an `IdGenerator` abstraction MUST be used instead.

**Contract tests.** Every endpoint on the Known contract surface that the app calls MUST have
a test in `test/contract/` that deserializes a golden JSON fixture captured from a real
backend response and asserts the resulting domain entity. Fixtures live in
`test/contract/fixtures/` and MUST be regenerated whenever `contracts/openapi.json` is
refreshed. An endpoint called from `data/` with no contract test MUST NOT be merged.

**Flakiness.** Automatic retry of a failing test is forbidden; `flutter test` MUST NOT be
invoked with a retry wrapper in CI. A test failing intermittently MUST be moved to the
`quarantine` tag within **24 hours** of the second observed failure, with a linked issue and
an owner, and MUST be fixed or deleted within **7 days**. More than **3** quarantined tests
blocks all merges until the count is back at or below 3.

**Coverage.**

- Line coverage MUST be ≥ **85%** over `lib/features/*/domain/` and
  `lib/features/*/presentation/*_controller.dart`, measured by `flutter test --coverage`.
  The overall repository figure is reported but is not a gate.
- Coverage MUST be **100%** of branches on: authentication, token expiry and
  re-authentication; authority/role checks; the sync queue (enqueue, retry, reconcile,
  acknowledge, failure, purge); draft persistence and restore; and any code computing
  quantities, weights, or areas on a traceability record.

**No merge on red.** A branch with a failing `dart analyze`, a failing test, or coverage below
threshold MUST NOT be merged, and MUST NOT be merged by lowering a threshold in the same
commit that breaks it.

**Rationale**: With one engineer and no second reviewer, the test suite is the only reviewer
that runs every time, and a record that silently loses an area or a batch code is discovered
months later during an export audit, not at the keyboard.

**Verification**: CI jobs `analyze`, `test`, `coverage-gate` (fails below thresholds and fails
if any file in the critical list is below 100% branch coverage), `quarantine-count` (fails
above 3). Reviewer question: "Show me the commit where this use case's test failed before it
passed."

### V. Security & Data Protection

**Credentials.** The JWT returned by `POST /api/authenticate` MUST be stored using
`flutter_secure_storage` (Keychain / EncryptedSharedPreferences-Keystore) and MUST NOT be
written to `SharedPreferences`, a plain file, an unencrypted local database, a URL query
string, an analytics event, or any log at any level. It MUST be sent as
`Authorization: Bearer <token>` and cleared on logout.

**Token expiry — there is no refresh endpoint.** The backend issues a JWT with a fixed
validity (`token-validity-in-seconds`, or the remember-me variant) and exposes no refresh
path. Therefore:

- The client MUST NOT implement, simulate, or retry a token refresh.
- On a 401 from any `/api/**` call, the app MUST clear the stored token, route to login, and
  **preserve every unsynced local mutation and draft**. Logging out on 401 MUST NOT purge the
  sync queue.
- The token's expiry MUST be read from its `exp` claim and re-authentication prompted before
  a queued sync flush begins, so a batch of writes does not fail halfway.
- `GET /api/authenticate` MAY be used as a cheap token-validity probe; it MUST NOT be used as
  an authorization check.

**Secrets in the binary.** Everything shipped to a device is public. The repository MUST NOT
contain an API secret, private key, service-account file, or signing credential; build-time
values MUST arrive via `--dart-define` from CI secrets. There MUST NOT be a code path where
the app authenticates as anything other than the end user.

**Transport.** All traffic MUST use HTTPS with TLS 1.2 or higher, **except the `dev` flavor**,
whose base URL is `http://localhost:8080/`. Cleartext MUST be enabled only in the `dev`
flavor's debug manifest (`android:usesCleartextTraffic="true"` scoped to the dev flavor's
`AndroidManifest.xml`, and an iOS ATS localhost exception). The `staging` and `prod` flavor
manifests MUST NOT permit cleartext, and `NSAllowsArbitraryLoads` MUST be absent or `false` in
both. **Certificate pinning is deliberately NOT enabled** for v1: a single engineer cannot
guarantee a rotation response fast enough to avoid bricking every installed app when the
backend certificate changes. Enabling pinning later MUST come with a committed rotation
runbook, at least two pinned backup keys, and a remote flag to disable pinning without a store
release.

**Authorization.** Every authorization decision MUST be made server-side. The client MAY hide
or disable UI from the authorities in `GET /api/account`, but MUST treat 401/403 as the
authoritative answer and MUST handle both at every call site. The client MUST NOT compute,
extend, or grant an authority locally, and MUST NOT call `/api/admin/**`.
TODO(ENTITLEMENT_SOURCE): monetization is still pending — if store IAP is adopted,
subscription state MUST be validated server-side against App Store / Play receipts and the
client MUST NOT unlock any paid capability from local purchase state or a local receipt check.

**PII.** Collection is limited to what traceability requires: account identity (login, name,
email as held by `UserResource`/`AccountResource`), property name and address, plot
geolocation and area, protected-area distances, seed-batch and production-unit records, and
attached photographs. Collecting anything beyond that list requires a spec-level
justification and a constitution exception.

- Location MUST be requested only at the moment a flow needs it (`whenInUse`), never
  `always`, and MUST NOT be collected in the background.
- iOS App Tracking Transparency MUST NOT be triggered, because the app MUST NOT perform
  cross-app tracking; no advertising or attribution SDK MAY be added.
- Analytics events MUST carry a pseudonymous install ID, never a name, email, phone number,
  national ID, property address, or precise coordinate.
- The app MUST expose an in-app account-and-data deletion path reachable within 3 taps from
  settings, and the Play Store data-deletion URL MUST be published.
- TODO(PII_RETENTION): retention period for account PII and plot geolocation, plus consent
  copy in both Spanish and English and the legal basis under Costa Rica Ley 8968. Required
  before the first public release.

**Dependencies.** CI MUST run `flutter pub outdated` and a vulnerability scan on every pull
request. A dependency with a known **critical or high** advisory MUST be upgraded or removed
within **7 days**; the build MUST fail after that window. New dependencies require a one-line
pull-request justification describing what would be hand-written instead.

**Rationale**: The app holds account identity, property addresses, and plot coordinates for
farmers plus the audit trail that certifies their fruit for export; a leaked token or a
plaintext-stored credential is not an inconvenience, it is a falsifiable traceability chain.

**Verification**: CI job `secrets-scan` (gitleaks); `grep -rn "shared_preferences" lib/`
reviewed for any token write; CI job `deps-audit`; CI job `cleartext-check` asserts
`usesCleartextTraffic` appears only under the dev flavor's source set. Reviewer questions:
"Where is this token written, and is it `flutter_secure_storage`?"; "Does this 401 handler
preserve the sync queue?"; "Is there any client-side branch granting access without a server
response?"

### VI. Performance & Observability

**Reference devices.** All budgets are measured on **Tier A**, the lowest supported tier —
high-end devices are not a measurement target:

- **Android Tier A**: mid-range, ≥ 6 GB RAM, Snapdragon 6-series or equivalent, released
  within the last four years (Samsung Galaxy A54 / Motorola G84 / Redmi Note 13 class),
  running Android 10 or later.
- **iOS Tier A**: iPhone SE (3rd generation) or iPhone 11, running iOS 16 or later.

A budget MUST be measured in release mode on one device from each Tier A line before a
release is cut.

| Budget | Threshold (Tier A, release mode) |
|---|---|
| Cold start to first interactive frame | ≤ 2000 ms |
| Warm start | ≤ 800 ms |
| Screen transition: skeleton or content visible | ≤ 100 ms |
| Screen transition: content settled (local data) | ≤ 300 ms |
| Frame rendering | ≥ 99% of frames under 16 ms; no burst of > 3 consecutive dropped frames |
| Android download size (AAB, arm64) | ≤ 40 MB |
| iOS thinned install size | ≤ 60 MB |
| Memory, steady state | ≤ 300 MB |
| Memory, peak during photo capture/encode | ≤ 400 MB |
| Background wakeups for sync | ≤ 4 per hour, none under battery saver |

A pull request pushing a budget over threshold MUST NOT be merged without a governed
exception. Binary size is measured in CI on every release build against the previous release;
growth over **10%** in one release requires written justification.

**Release health.** Crash-free sessions MUST be ≥ **99.5%** and crash-free users ≥ **99.0%**
over the 7 days following a release. These are release gates: a staged rollout MUST NOT be
advanced while either figure is below target.

**Rollout and rollback.** Every release MUST be a staged rollout: 10% → 50% → 100%, at least
24 hours per stage. Falling below a release-health target, or a new crash affecting more than
0.5% of sessions, MUST trigger within 24 hours one of: halt the rollout, disable the
responsible feature flag, or raise `minimumSupportedVersion` past the bad build. Waiting for
store review is not an acceptable response.

**Observability.**

- Logging MUST be structured (key–value or JSON), never free-form `print`. `avoid_print` MUST
  be enabled in `analysis_options.yaml`.
- Every outbound request MUST carry `X-Correlation-Id` (UUIDv4), logged client-side and
  propagated to the backend, and every logged error on a network path MUST include it.
- A crash and error reporting SDK MUST be initialized in the `staging` and `prod` flavors, and
  iOS dSYMs and Android mapping files MUST be uploaded as part of the release job — a release
  job that skips symbol upload MUST fail.
- Traces or timing spans MUST be emitted for: cold start, login, record capture → local
  persist, and sync-queue flush.
- Logs, analytics, breadcrumbs, and crash metadata MUST NOT contain tokens, passwords,
  national IDs, property addresses, or precise coordinates. Redaction MUST happen at the
  logger, not at the call site.

**Answering "is this build worse?"** Within **24 hours** of a release reaching 10%, a dashboard
MUST show, for the new build versus the previous one: crash-free sessions, crash-free users,
cold-start p50/p95, sync-failure rate, and 4xx/5xx rate by endpoint. A release that cannot be
compared on those five figures MUST NOT be advanced past 10%.

**Rationale**: A single engineer cannot notice a regression by feel across a fleet of mixed
mid-range and high-end devices in the field; without a same-day comparison, a bad sync build
silently loses a week of production records before anyone reports it.

**Verification**: CI job `size-check` (fails over budget or above 10% growth); startup and
frame budgets asserted by `integration_test/performance/` on a Tier A device in the release
job; release checklist requires the five-metric dashboard link and a symbol-upload
confirmation before advancing past 10%.

### VII. Accessibility & UX Consistency

**Localization — Spanish default, English required.** The app is multilingual. Spanish
(`es`, Costa Rica) is the template and default locale; English (`en`) is a first-class
supported locale, not a fallback.

- All user-facing copy MUST come from ARB files: `lib/l10n/app_es.arb` (template) and
  `lib/l10n/app_en.arb`. A user-visible string literal in a widget MUST NOT be merged.
- Every key in `app_es.arb` MUST exist in `app_en.arb` and vice versa. A missing translation
  MUST fail CI, not fall back silently to the other language.
- Dates, numbers, areas, and weights MUST be formatted through `intl` with the active locale,
  never with string concatenation or a hardcoded separator.
- The app MUST follow the device locale when it is `es` or `en`, MUST fall back to `es`
  otherwise, and MUST offer an in-app language override in settings.

**Accessibility.**

- Every screen MUST render correctly at an OS text scale of **200%** in **both locales**, with
  no clipped or overlapping text and no unreachable control. Fixed-height containers around
  text are forbidden; use intrinsic or scrollable layouts. German-length strings are not a
  concern, but English and Spanish differ in length by up to ~25% and both MUST fit.
- Every interactive element MUST expose a `Semantics` label; icon-only buttons MUST have an
  explicit tooltip or semantic label. Decorative images MUST be `ExcludeSemantics`. Every
  critical journey MUST be completable end to end with VoiceOver and TalkBack.
- Contrast MUST be ≥ **4.5:1** for text under 18 pt (or 14 pt bold) and ≥ **3:1** for larger
  text and the non-text parts of controls.
- Touch targets MUST be ≥ **48 × 48 dp** on Android and ≥ **44 × 44 pt** on iOS, including
  inside list rows.
- Status, validity, and error MUST NOT be conveyed by color alone; every color-coded state
  MUST also carry an icon or text label. This applies directly to record states (pending,
  synced, rejected) and to `ProductionUnitStatus`.

**Design system.** All colors, typography, spacing, and component variants MUST come from the
tokens in `lib/core/design_system/`. A hardcoded `Color(0x…)`, `TextStyle`, or raw numeric
`EdgeInsets` in `lib/features/**` MUST NOT be merged without a `// design-exception: <reason>`
comment on the same line.

**States.** Every asynchronous surface MUST implement the four states from Principle III
(loading, empty, error, offline), each with localized copy in both locales.

**Rationale**: The users are farm operators working outdoors in bright sun with dirty or
gloved hands on mixed hardware, and the product is also read by agronomists and export
auditors who may work in English — a 32 dp target, a 3:1 label, a color-only "synced" dot, or
an untranslated error screen is simply not usable.

**Verification**: CI job `a11y-test` runs Flutter's `meetsGuideline` checks
(`textContrastGuideline`, `androidTapTargetGuideline`, `iOSTapTargetGuideline`,
`labeledTapTargetGuideline`) over every routed screen's widget test, parameterized over both
locales at 1.0× and 2.0× text scale — a new screen without these assertions MUST NOT be
merged. CI job `l10n-parity` fails when the key sets of `app_es.arb` and `app_en.arb` differ.
CI job `design-tokens` runs
`grep -rnE "Text\(\s*['\"]|Color\(0x|TextStyle\(|EdgeInsets\.(all|symmetric|only)\([0-9]" lib/features/`
and fails on any hit lacking a `// design-exception:` or `// l10n-exception:` comment on the
same line. Reviewer question: "Screenshot this screen in both locales at 200% text scale."

## Technology Constraints & Non-Negotiables

- **Platforms**: iOS 16+ and Android 10 (API 29)+. Flutter, Dart SDK `^3.12.2`, Riverpod. The
  `web/`, `linux/`, `macos/`, and `windows/` targets are not shipped and MUST NOT gain feature
  code or block a build.
- **Backend**: the existing `traceability-pineapple` JHipster 9.1.0 / Spring Boot / Java 21
  monolith at `/Users/oscar/Documents/projects/traceability-pineapple`, PostgreSQL via Docker
  Compose, Liquibase, JWT auth, owned outside this repository. **This project MUST NOT modify
  it** — not its Java sources, not `application*.yml`, not its changelogs, not its database.
  Missing backend capability is a blocking question, never a reason to reach across.
- **Domain vocabulary** is fixed by the backend JDL and MUST be used verbatim in Dart code and
  in specs: `Property`, `ProductionUnit`, `ProtectedArea`, `SeedBatch`, and the enums
  `ProtectedAreaType`, `SeedClass`, `HydrogeologicalVulnerability`, `SoilClass`,
  `ProductionUnitStatus`. Inventing a synonym (for example "Farm" for `Property`, or "Lot" for
  `SeedBatch`) in code or in a spec MUST NOT be merged; translated *display* labels live in the
  ARB files, not in type names.
- **Ask, do not assume**: when a specification is ambiguous on behavior, data meaning, or a
  backend contract, work MUST stop and a written question MUST be raised. Assumptions made
  anyway MUST be recorded in the feature's `spec.md` Assumptions section, one line each.
  Silent guessing on traceability semantics is a violation.

### Environments & Build Flavors

Three flavors MUST exist — `dev`, `staging`, `prod` — with distinct application IDs
(`…​.dev`, `…​.staging`, and the base ID) so all three can be installed side by side.

| Flavor | `API_BASE_URL` | Cleartext | Crash reporting | Backend `api-docs` profile |
|---|---|---|---|---|
| dev | `http://10.0.2.2:8080/` (Android emulator), `http://localhost:8080/` (iOS simulator / desktop) | Allowed, debug only | Off | On |
| staging | TODO(STAGING_PROD_HOSTS) — HTTPS | Forbidden | On | On |
| prod | TODO(STAGING_PROD_HOSTS) — HTTPS | Forbidden | On | Off |

- The base URL MUST be supplied at build time via `--dart-define=API_BASE_URL=…` and read in
  exactly one place (`lib/core/config/app_config.dart`). A scheme-and-host literal anywhere
  else under `lib/` MUST NOT be merged.
- The flavor MUST be visible in-app (a build banner or a settings row) in `dev` and `staging`,
  and MUST NOT be visible in `prod`.
- `prod` builds MUST NOT be able to reach a non-production host: the config layer MUST reject a
  non-HTTPS `API_BASE_URL` at startup in `staging` and `prod` by failing fast, not by warning.
- TODO(STAGING_PROD_HOSTS): staging and production hostnames are unknown because neither
  environment is deployed yet. They MUST be filled in before the first non-local build is cut.

## Development Workflow & Quality Gates

- Work proceeds through the Spec Kit flow: `/speckit-specify` → `/speckit-clarify` →
  `/speckit-plan` → `/speckit-tasks` → `/speckit-implement`. A feature branch MUST have a
  `spec.md` and a `plan.md` before implementation code is written.
- Every `plan.md` MUST complete its Constitution Check gate before Phase 0 and again after
  Phase 1 design. Any unchecked gate MUST appear in the Complexity Tracking table with a
  justification, or the plan MUST change.
- Merges happen via pull request even with a single engineer, so CI runs and the diff is
  reviewable after the fact. Direct pushes to `main` are forbidden.
- Required CI jobs on every pull request, all green to merge: `analyze`, `test`,
  `coverage-gate`, `arch-check`, `contract-diff`, `secrets-scan`, `deps-audit`,
  `cleartext-check`, `a11y-test`, `l10n-parity`, `design-tokens`, `size-check`,
  `quarantine-count`, `exceptions-expiry`.
- Release checklist (blocking, per release): staged rollout configured; symbol/dSYM upload
  confirmed; upgrade-wall behavior exercised; new feature flags default off and listed in
  `docs/flags.md`; five-metric comparison dashboard reachable; offline journey suite green on a
  Tier A physical device; both locales screenshotted at 200% text scale.
- Self-review question before opening a pull request: for each changed file, which principle
  governs it and which verification proves it.

## Governance

**Authority.** This constitution supersedes any conflicting habit, template default, tool
default, or prior practice in this repository. Where a Spec Kit template and this document
disagree, this document wins and the template MUST be corrected.

**Versioning.** Semantic versioning applies to this document:

- **MAJOR** — a principle is removed or redefined in a way that invalidates existing compliant
  code, or a governance rule is made backward-incompatible.
- **MINOR** — a principle or section is added, or existing guidance is materially expanded,
  tightened, or corrected against reality (including changing a numeric budget).
- **PATCH** — clarification, wording, typo, or a non-semantic refinement that changes no
  obligation.

**Amendment process.** An amendment MUST: (1) be proposed as a pull request changing only this
file and any template it forces to change; (2) state the version bump and its rationale;
(3) update the Sync Impact Report comment at the top; (4) set `Last Amended` to the merge date
in `YYYY-MM-DD`; and (5) list any code that becomes non-compliant along with a migration
deadline. An amendment that tightens a rule MUST NOT retroactively block unrelated merges — it
MUST specify a compliance deadline of at least 30 days for existing code.

**Compliance checks.** At review time: the pull-request constitution checklist plus the
fourteen required CI jobs. At release time: the release checklist above. Both MUST be completed
before the corresponding action; a skipped check MUST be recorded as an exception, not left
implicit.

**Exceptions.** Any deviation MUST be recorded in `docs/exceptions.md` as a row containing: the
rule deviated from, the rationale, the named owner, the ISO expiry date, and the pull-request
link. **An exception without an expiry date is not permitted and MUST be rejected.** Maximum
initial expiry is **90 days**; renewal requires a new row with a new rationale. On expiry the
deviation MUST be fixed or the constitution MUST be amended — an expired, unaddressed exception
blocks all merges. CI job `exceptions-expiry` fails the build when any row's expiry date is in
the past.

**Release blockers.** A `TODO(...)` marked RELEASE BLOCKER in this document MUST be resolved and
removed before the app is submitted to either store. Shipping with one outstanding is not an
exception that can be granted.

**Runtime guidance.** Day-to-day agent and developer guidance lives in `CLAUDE.md` at the
repository root; it MUST NOT contradict this document and MUST be updated in the same pull
request as any amendment affecting it.

**Version**: 1.1.0 | **Ratified**: 2026-08-16 | **Last Amended**: 2026-08-16
