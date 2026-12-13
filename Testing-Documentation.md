# Testing Documentation

## Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-10-23 | Iteration 2: test responsibility and schedule; unit and integration testing plan and first results |
| 1.1 | 2026-11-06 | Iteration 3: human evaluation (i3-P21) plan, revisions, collection and final feature review results; user study moved to Iteration 4 |
| 1.2 | 2026-11-06 | Iteration 3: heuristic evaluation (Week 10) results and areas for improvement |
| 1.3 | 2026-11-06 | Iteration 3: acceptance testing plan for the in-class UAT on 2026-11-16, from the key stories presented at the TA meeting |
| 1.4 | 2026-11-20 | Iteration 4: owners and CI for the new components; unit and integration results; Group Mode benchmark (frozen cases, criteria and results); RL evaluation status; UAT results |
| 1.5 | 2026-11-20 | Iteration 4: follow-up of the heuristic evaluation issues (Section 5.6) |
| 1.6 | 2026-11-20 | Iteration 4: decisions on the UAT feedback (Section 4.3) and the [[UAT Analysis – Iteration 4]] page |
| 1.7 | 2026-11-20 | Record deployed personal-RL training diagnostics, checkpoint provenance and synthetic dialogue examples |
| 1.8 | 2026-11-29 | Iteration 5: Section 6 links the [[Beta Testing Plan]] |
| 1.10 | 2026-12-13 | Beta results and triage (6.4); the final build's default engine (3.4) |
| 1.9 | 2026-12-04 | Iteration 5: owners of the new components; unit and integration results; the five-answer RL policy (3.4) and the status of each declared AI evaluation (3.5); UAT cycle 2 (4.4, [[UAT Analysis – Iteration 5]]); alpha plan and results, and telemetry (Section 6) |

## 1. Test Responsibility & Schedule

### Who

The author of a feature writes its tests and submits them in the same PR, as a separate `test(...)` commit, and keeps them up to date when the feature changes. A bug fix comes with a test that fails without the fix. The table lists who has written each component so far (from the git history), and so maintains its tests:

| Component | Code | Written by |
|---|---|---|
| Menu pipeline and database | `backend/menus` (preprocessing, sources, models, daily workflow) | Shinseo Kim |
| Dish features | `backend/menus/features` | Mingyu Lee (extraction), Bonjae Ku (benchmark) |
| Decision tree engine (MVP 1) | `backend/question_engines/decision_tree` | Mingyu Lee |
| LLM engine (MVP 2) | `backend/question_engines/llm` | Seungho Lee |
| REST API and sessions | `backend/recommend` | Bonjae Ku, Mingyu Lee (engine integration) |
| Benchmarks | `backend/question_engines/benchmark`, `backend/menus/features/benchmark` | Bonjae Ku |
| Android app | `client/` | Bonjae Ku |
| Personal RL engine and dish-type catalogue (Iteration 4) | `backend/question_engines/rl`, `backend/menus/personal` | Mingyu Lee |
| Group engine and its benchmark (Iteration 4) | `backend/question_engines/group` | Bonjae Ku |
| Rooms and group screens (Iteration 4) | `backend/recommend/rooms.py`, `client/…/ui/group` | Seungho Lee, Shinseo Kim |
| Accounts (Iteration 4) | `backend/accounts`, `client/…/ui/account` | Shinseo Kim |
| Bookmarks and history (Iteration 5) | `backend/accounts` (`Bookmark`, `HistoryEntry`), `client/…/ui/account/SavedScreen.kt` | Bonjae Ku, Seungho Lee |
| Areas and price ranges (Iteration 5) | `backend/recommend/areas.py`, `prices.py` | Bonjae Ku, Seungho Lee |
| Group rooms: host handoff, round time, test bots (Iteration 5) | `backend/recommend/rooms.py` | Bonjae Ku |
| Group rooms: earlier restaurants, decision popup (Iteration 5) | `backend/recommend/rooms.py`, `client/…/ui/group` | Shinseo Kim |
| Telemetry (Iteration 5) | `backend/recommend/interaction_log.py`, `interaction_report.py`, `client/…/data/telemetry` | Shinseo Kim |
| Maps and the redesigned UI (Iteration 5) | `client/…/ui/result` (NAVER map), `client/…/ui/common` (mascot, design kit) | Seungho Lee |

### When

| When | What runs | Where |
|---|---|---|
| Every PR to `main` or `feat/i*-*` that touches `backend/` (since Iteration 3; before, `MVP` and `feat/i2-*`) | Backend tests in two jobs: "Decision-tree engine tests" (menus, decision tree, RL, benchmarks, API, accounts) and "LLM engine tests" | GitHub Actions, Python 3.12 with `uv run --isolated --locked` |
| Every PR that touches `tools/` | Harness tests | GitHub Actions |
| Before every commit or push | `pytest backend`; also `./gradlew testDebugUnitTest` when `client/` changed | Author's machine |
| Before merging a PR that changes the screen | On-device UI tests (`connectedDebugAndroidTest`) | Author's machine, emulator or phone |
| End of each iteration | Everything above, with coverage, recorded in this page | Any team member |

A PR is merged only when both CI jobs pass and a teammate has reviewed it. No test needs an API key or network: LLMs are replaced by fakes and the Siksha API is patched.

## 2. Unit Testing & Integration Testing

### 2.1 Plan

**Frameworks**

| Component | Tests | Mocks and fakes | Coverage |
|---|---|---|---|
| Server (Django) | pytest 9 + pytest-django 4 (runs the Django `TestCase` classes too) | Fake LLM objects; `unittest.mock` for the Siksha API; SQLite test database | coverage.py 7 |
| Android, JVM | JUnit 4, kotlinx-coroutines-test, AndroidX core-testing | OkHttp MockWebServer, a fake `ApiService` | JaCoCo (Android Gradle Plugin) |
| Android, on device | Espresso, AndroidX JUnit | The same fake `ApiService` | JaCoCo (Android Gradle Plugin) |

Integration tests are part of the same suites:
- The REST API tests run whole sessions through Django's test client, on the real engines and a test database.
- The client contract tests parse JSON captured from the real server (`client/app/src/sharedTest/resources/contract/`).

**Coverage goals.** Targets follow the architecture: higher where the logic decides what the user sees, lower for the UI layer.

| Layer | Component | Target (line) | Why |
|---|---|:---:|---|
| Server: engines | `question_engines.decision_tree`, `question_engines.llm` | 90% | Core logic; plain Python, easy to test with fakes. |
| Server: API | `recommend` | 90% | The contract with the app. |
| Server: data | `menus` | 80% | Commands wrap external services (Siksha, LLMs) that are only faked. |
| Server: tools | Benchmarks | 80% | Research tools, but their numbers drive design decisions. |
| Android: Model | `data.model`, `data.network`, `data.repository` | 80% | Parsing and error handling. |
| Android: ViewModel | `RecommendViewModel` | 80% | All screen logic lives here. |
| Android: View | `MainActivity` (on device) | 60% | Drawing code; checked by UI tests, not unit tests. |

*Added in v1.4, no existing target changed:* the Iteration 4 components take the target of their layer. The RL and group engines are "Server: engines" (90%), `accounts` and the rooms in `recommend` are "Server: API" (90%), and `GroupViewModel` and `AccountViewModel` are "Android: ViewModel" (80%).

*Added in v1.9, no existing target changed:*
- The Iteration 5 packages `data.telemetry`, `data.location` and `data.auth` are "Android: Model" (80%).
- The Compose UI replaced the single `MainActivity` view in Iteration 3, so "Android: View" (60%) is measured over all `ui.*` packages except the three ViewModels.

**Scope and exclusions**
- Server: test files, migrations, `__init__.py`. Entry points (`manage.py`, `env.py`, `asgi.py`, `wsgi.py`) and settings are measured but have no target.
- Android: generated view-binding classes.
- External services are never called: LLMs are fakes (`question_engines/llm/tests/helpers.py`, `FakeLLM` in `menus/tests/`), `menus.sources.siksha.fetch_raw` is patched, the database is SQLite.

**Commands**

Server, from the repository root. Since Iteration 4 CI uses Python 3.12 and the lock file (`uv run --isolated --locked python -m pytest backend`); PyTorch (CPU) is now a requirement. With pip:

```bash
pip install -r backend/requirements.txt coverage
coverage run --source=backend --omit='*/tests/*,*/migrations/*,*/__init__.py' -m pytest backend
coverage report        # or: coverage html
```

Android (JDK 21; the build fails on JDK 25). Coverage needs this in `client/app/build.gradle.kts` (not committed yet):

```kotlin
buildTypes { debug { enableUnitTestCoverage = true; enableAndroidTestCoverage = true } }
```

```bash
cd client
./gradlew testDebugUnitTest createDebugUnitTestCoverageReport
# app/build/reports/coverage/test/debug/index.html
./gradlew connectedDebugAndroidTest createDebugAndroidTestCoverageReport   # needs an emulator or phone
# app/build/reports/coverage/androidTest/debug/connected/index.html
```

### 2.2 Results

#### Iteration 5 (2026-12-04)

Measured on `main` at `c36c72b` (all Iteration 5 PRs, #64–#82).
- **Server:** Python 3.13 venv with `backend/requirements.txt` (PyTorch CPU) and the commands above.
- **Android:** JDK 21, `./gradlew testDebugUnitTest createDebugUnitTestCoverageReport`, then `connectedDebugAndroidTest createDebugAndroidTestCoverageReport` on the Medium Phone emulator (Android 16). The coverage flags of 2.1 were added locally, as before.
- ViewModels are measured per source file, including their nested classes.
- **View:** the `ui.*` packages without the three ViewModels, measured on device.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|:---:|:---:|:---:|---|
| Decision tree engine | pytest, coverage.py | 90% | **95.0%** ✅ | 12/04 | `coverage run … -m pytest backend` |
| LLM engine | pytest, coverage.py | 90% | **97.3%** ✅ | 12/04 | same |
| RL engine | pytest, coverage.py | 90% | **88.2%** ❌ | 12/04 | same |
| Group engine | pytest, coverage.py | 90% | **98.4%** ✅ | 12/04 | same |
| REST API (`recommend`, incl. rooms and the interaction log) | pytest, coverage.py | 90% | **95.9%** ✅ | 12/04 | same |
| Accounts (incl. bookmarks and history) | pytest, coverage.py | 90% | **95.5%** ✅ | 12/04 | same |
| Menu pipeline (`menus`) | pytest, coverage.py | 80% | **93.6%** ✅ | 12/04 | same |
| Benchmarks | pytest, coverage.py | 80% | **98.1%** ✅ | 12/04 | same |
| Android Model (`data.model`, `.network`, `.repository`) | JUnit, MockWebServer, JaCoCo | 80% | **85.8%** ✅ | 12/04 | `./gradlew createDebugUnitTestCoverageReport` |
| Android Model, new in Iteration 5 (`data.telemetry`, `.location`, `.auth`) | same | 80% | **50.0%** ❌ | 12/04 | same |
| Android ViewModel: `RecommendViewModel` | JUnit, coroutines-test, JaCoCo | 80% | **89.7%** ✅ | 12/04 | same |
| Android ViewModel: `GroupViewModel` | same | 80% | **84.8%** ✅ | 12/04 | same |
| Android ViewModel: `AccountViewModel` | same | 80% | **87.7%** ✅ | 12/04 | same |
| Android View (`ui.*`, on device) | Espresso, Compose UI test, JaCoCo | 60% | **83.6%** ✅ | 12/04 | `./gradlew createDebugAndroidTestCoverageReport` |

Server total: 95% of 9,146 statements.

| Suite | Tests | Passed | Failed | Skipped |
|---|:---:|:---:|:---:|:---:|
| Backend, `main` `c36c72b` | 815 (+175 subtests) | 815 | 0 | 0 |
| Android JVM (`testDebugUnitTest`) | 286 | 286 | 0 | 0 |
| Android on device (`connectedDebugAndroidTest`, Medium Phone emulator) | 107 | 107 | 0 | 0 |

Short of target, and changes since Iteration 4:
- **RL engine, 88.2%:** still only `rl/benchmark.py` (32 statements, 0%). The serving files are 93–100%; without that file the engine is at 95.9%. To be tested or removed (maintainer: Mingyu Lee).
- **New Android data packages, 50.0% of 86 lines:**
  - `FirebaseTelemetry` (28 lines, 0%) needs the Firebase SDK and the project's `google-services.json`, which tests do not have. Tests use `FakeTelemetry`; `Telemetry` and `TimingInterceptor` are at 100%.
  - `GoogleSignIn.kt` (12 lines, 0%) wraps Google sign-in through Credential Manager.
  - Both are left to on-device checks. No target is lowered.
- **`AccountViewModel`** now passes (78.0% → 87.7%).
- **The on-device suite was rerun in full:** 107 tests, none failed. Of the two order-dependent failures of Iteration 4, `aSavedLlmChoiceRunsRlAfterRelaunch` passed in the full run, and the other is no longer in the suite.
- **CI gap, still open:** `backend/question_engines/group` is not in either CI job, so its tests run only in local `pytest backend`.

Evidence:

Server, `main` `c36c72b`:

[[images/coverage-i5-backend.png]]

Android, JVM unit tests:

[[images/coverage-i5-client-unit.png]]

Android, on-device UI tests:

[[images/coverage-i5-client-device.png]]

#### Iteration 4 (2026-11-20)

Measured on `main` at `23e1e92` (after PR #55; open PRs #61–#63 not included). Server: Python 3.13 venv with `backend/requirements.txt` and the commands above. Android: JDK 21, `./gradlew testDebugUnitTest createDebugUnitTestCoverageReport`.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|:---:|:---:|:---:|---|
| Decision tree engine | pytest, coverage.py | 90% | **94.9%** ✅ | 11/20 | `coverage run … -m pytest backend` |
| LLM engine | pytest, coverage.py | 90% | **97.3%** ✅ | 11/20 | same |
| RL engine | pytest, coverage.py | 90% | **87.0%** ❌ | 11/20 | same |
| Group engine | pytest, coverage.py | 90% | **98.4%** ✅ | 11/20 | same |
| REST API (`recommend`, incl. rooms) | pytest, coverage.py | 90% | **94.9%** ✅ | 11/20 | same |
| Accounts (`accounts`) | pytest, coverage.py | 90% | **93.6%** ✅ | 11/20 | same |
| Menu pipeline (`menus`) | pytest, coverage.py | 80% | **93.6%** ✅ | 11/20 | same |
| Benchmarks | pytest, coverage.py | 80% | **98.1%** ✅ | 11/20 | same |
| Android Model (`data.model`, `.network`, `.repository`) | JUnit, MockWebServer, JaCoCo | 80% | **84.1%** ✅ | 11/20 | `./gradlew createDebugUnitTestCoverageReport` |
| Android ViewModel: `RecommendViewModel` | JUnit, coroutines-test, JaCoCo | 80% | **89.5%** ✅ | 11/20 | same |
| Android ViewModel: `GroupViewModel` | same | 80% | **82.2%** ✅ | 11/20 | same |
| Android ViewModel: `AccountViewModel` | same | 80% | **78.0%** ❌ | 11/20 | same |
| Android View | Espresso, Compose UI test, JaCoCo | 60% | not measured | – | `./gradlew createDebugAndroidTestCoverageReport` |

Server total: 95% of 8,709 statements.

| Suite | Tests | Passed | Failed | Skipped |
|---|:---:|:---:|:---:|:---:|
| Backend, `main` `23e1e92` | 744 (+156 subtests) | 744 | 0 | 0 |
| Android JVM (`testDebugUnitTest`) | 173 | 173 | 0 | 0 |
| Android on device (latest full run, PR #63 branch, Medium Phone emulator) | 48 | 46 | 2 | 0 |

Short of target, and known failures:
- **RL engine, 87.0%:** the serving files are covered (`engine.py` 93%, `policy.py` 96%, `neural.py` 100%). `rl/benchmark.py` (32 statements) has no test; to be tested or removed (maintainer: Mingyu Lee).
- **`AccountViewModel`, 78.0%:** the missed lines are untested error codes (invalid username, weak password, the Google errors), coroutine-cancellation rethrows and the ViewModel factory; the error-code cases are to be added (maintainer: Shinseo Kim).
- **Android View:** the on-device coverage was not rerun this iteration. The latest full on-device run (PR #63) failed `theLanguagePickedOnTheStartScreenRunsTheSession` and `aSavedLlmChoiceRunsRlAfterRelaunch`. Both pass when run alone, so they depend on test order. The order dependence is to be fixed and the View coverage measured again.
- **CI gap:** `backend/question_engines/group` is in neither CI job; its tests run only in local `pytest backend`. To be added to the "Decision-tree engine tests" job.
- On Korean Windows outside Python's UTF-8 mode the backend failed to import; fixed in PR #62 (merged on 11/20 as `af9a46e`).

Evidence:

Server, `main` `23e1e92`:

[[images/coverage-i4-backend.png]]

Android, JVM unit tests (the View packages are covered on device, not here):

[[images/coverage-i4-client-unit.png]]

#### Iteration 2 (2026-10-23)

Measured on `MVP` at `cf060b4` (PR #12 merged). The benchmark row is from the PR #14 branch at `af16345`, merged on 2026-10-23.

| Component | Frameworks | Target | Actual | Date | Command / Report |
|---|---|:---:|:---:|:---:|---|
| Decision tree engine | pytest, coverage.py | 90% | **93.3%** ✅ | 10/23 | `coverage run … -m pytest backend` |
| LLM engine | pytest, coverage.py | 90% | **97.3%** ✅ | 10/23 | same |
| REST API (`recommend`) | pytest, coverage.py | 90% | **99.4%** ✅ | 10/23 | same |
| Menu pipeline (`menus`) | pytest, coverage.py | 80% | **90.5%** ✅ | 10/23 | same |
| Benchmarks (PR #14) | pytest, coverage.py | 80% | **96.6%** ✅ | 10/23 | same, on `af16345` |
| Android Model | JUnit, MockWebServer, JaCoCo | 80% | **92.7%** ✅ | 10/23 | `./gradlew createDebugUnitTestCoverageReport` |
| Android ViewModel | JUnit, coroutines-test, JaCoCo | 80% | **90.7%** ✅ | 10/23 | same |
| Android View | Espresso, JaCoCo | 60% | **100%** ✅ | 10/23 | `./gradlew createDebugAndroidTestCoverageReport` |

Server total: 92% of 2,776 statements, including the untargeted entry points.

| Suite | Tests | Passed | Failed | Skipped |
|---|:---:|:---:|:---:|:---:|
| Backend, `MVP` `cf060b4` | 308 (+110 subtests) | 308 | 0 | 0 |
| Backend, PR #14 `af16345` | 372 (+110 subtests) | 372 | 0 | 0 |
| Android JVM (`testDebugUnitTest`) | 59 | 59 | 0 | 0 |
| Android on device (Medium Phone emulator, Android 16) | 34 | 34 | 0 | 0 |

Known gaps:
- `benchmark_llm_engine` (0%) has no test. It is replaced by the engine benchmark of PR #14 and will be removed or tested in Iteration 3.
- `demo_decision_tree` (56%) is a manual demo command; only its main path is tested.
- Client tests do not run in CI yet; they are run by hand before a PR that changes `client/`.

Evidence:

Server, `MVP` `cf060b4`:

[[images/coverage-i2-backend.png]]

Android, JVM unit tests (the View is 0% here; it is covered on device):

[[images/coverage-i2-client-unit.png]]

Android, on-device UI tests:

[[images/coverage-i2-client-device.png]]

## 3. AI Module Testing

The tools are the feature extraction benchmark (PR #13) and the engine benchmark with simulated users (PR #14, first run on the 2026-10-20 lunch menu). The simulated benchmarks' Iteration 3 results are still to be added here. Section 3.1 is the human evaluation, which checks the same two parts with people. Iteration 4 adds the Group Mode benchmark (3.2) and the status of the new RL policy (3.3); Iteration 5 replaces that policy (3.4).

### 3.1 Human evaluation (i3-P21)

Owner: Bonjae Ku. Code and data: PR #48 (branch `feat/i3-p21-human-eval`, not merged yet). Testers: Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee. Deadline 2026-11-06. **Status: feature review complete** (2026-11-06); user study moved to Iteration 4.

#### 3.1.1 Feature extraction review

**Plan.** People judge whether the LLM's extracted features are reasonable, value by value: for each dish, each of the 32 means and 32 stds is marked X (wrong) or left blank. A mean is wrong when it is 0.3 or more off the extraction rubric; a std when it plainly contradicts how much the dish's recipes vary. Accuracy is the share of reasonable values on completed dishes.

| | Cafeteria | General (restaurants near the stations) |
|---|---|---|
| Source | 2026-11-02 snapshot (`menus_2026-11-02`) | Team export of 2026-11-04 (snapshot of 2026-11-03) |
| Pool | 127 dishes | 1,598 dishes (6,226 menus grouped by linked dish and values) |
| Frozen sample | 80 (all 39 hard dishes) | 66 (33 of 465 hard dishes) |
| Per tester | 20 | 16-17 |

- **Hard dishes** have two or more of four signals: a set; no cuisine or several at 0.3 or more; many means between 0.3 and 0.7 (top quarter); a large mean std (top quarter). Half of each sample is hard. Accuracy weights the hard and other dishes by their share of the pool, so the oversampling does not lower it. Testers were not told which dishes are hard.
- **Each tester has different dishes** (no overlap), with hard dishes split evenly (8-10 each). Rater agreement is therefore not measured.
- **Pass bar**, per source, for means and stds each, fixed before any rating: overall accuracy ≥ 95% and every feature ≥ 85%.

**Revisions.** The original plan (commit `a8050c9`) judged whole dishes (합리적 / 일부 틀림 / 비합리적 / 판단 불가) with the pass bar 합리적 ≥ 80% and 비합리적 ≤ 5%, on all 127 cafeteria dishes and 100 general dishes. It was revised on 2026-11-05, before any workbook was handed out. The changes, in order:

1. Per-value marks and the bar above: a dish verdict hid which values were wrong.
2. Proportional sampling by category: the first sample over-weighted small categories about 13 times.
3. Half the dishes per tester, to cut the workload.
4. Hard dishes oversampled.
5. No shared dishes between testers.

The [results README](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/feat/i3-p21-human-eval/feature_benchmark_results/2026-11-02-review/README.md) lists each version.

**Collection** (2026-11-06; all 8 workbooks):

| Tester | Cafeteria | General | Notes |
|---|---|---|---|
| Shinseo Kim | 20 | 17 | As filled |
| Seungho Lee | 20 | 16 | As filled |
| Mingyu Lee | 20 (converted) | 16 (converted) | Overwrote values instead of marking. Every changed value was counted as X (cafeteria 34, general 10), and the tester's values were kept in the comment column. |
| Bonjae Ku | 20 | 17 | Pre-filled by Claude Code, then checked by Bonjae Ku, who kept all 5 marks. Counted as Bonjae Ku's ratings; anchoring on the AI's marks is possible. |

**Results**:

| Source | Testers | Dishes | Mean accuracy | Std accuracy | Lowest feature (mean) | Pass |
|---|:---:|:---:|:---:|:---:|---|:---:|
| Cafeteria | 4 | 80 | 98.2% | 99.4% | large_portion 82.7% | ❌ |
| General | 4 | 66 | 98.2% | 98.9% | large_portion 90.5% | ✅ |

**Why the cafeteria fails: one feature, `large_portion`, at 82.7% against the 85% bar.** Every other feature and both overall accuracies pass.

- **One rater:** all 14 large_portion marks come from one rater, on 14 of their 20 dishes. The three other raters marked none.
- **Generous portions:** that rater judged portions larger than the LLM did, mostly fried chicken, tonkatsu, fried rice and noodle soups: 0.3–0.4 → 0.5–0.7.
- **Small gaps:** 8 of the 14 marks are below the 0.3 gap that defines a wrong mean (0.05–0.25). That rater's workbook was converted by counting every changed value as X. Counting only the 6 marks of 0.3 or more, large_portion is 93.5% and the cafeteria passes; the lowest feature is then greasy at 91.7%.
- **Underneath, the LLM barely varies `large_portion`:** 113 of the 127 cafeteria dishes (89%) get 0.3–0.4. So the feature says little, and its errors depend on how big a rater thinks a usual portion is. The rubric's reference portion is worth revisiting before the next extraction.
- **Weakest features:**
  - cafeteria: large_portion, rice 90.9%, greasy 91.7%;
  - general: large_portion 90.5% (above the bar), rice 92.7%, korean 93.9%.
  - rice errors include rice cakes (떡) scored as cooked rice.
- **Hard dishes score like the others** (cafeteria 98.2% vs 98.2%; general 98.5% vs 98.1%). The signals pick out ambiguous values, not the values people call wrong.
- **Testers differ a lot.** X on means per 20 cafeteria dishes ranged from 2 to 27, and per 16-17 general dishes from 3 to 18. With no shared dishes, this cannot be separated from differences between their dishes.

Report: [`report.md`](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/feat/i3-p21-human-eval/feature_benchmark_results/2026-11-02-review/report.md), made with `python manage.py report_feature_review --reviews …/*.xlsx`.

#### 3.1.2 Recommendation user study

**Plan.** People play the setup the simulated users play.

- **Menus:** the frozen scenario file `engine_benchmark_results/2026-11-02/scenarios.json` (2026-11-02 lunch and dinner: 103 and 86 candidates).
- **Rounds:** each tester plays four rounds, one per situation (`in_menu`, `multiple`, `not_in_menu`, `close_alternative`).
- **In each round:**
  - The tester picks a real wish that fits the situation and states their certainty (high / medium / low).
  - The same wish is played on the decision tree, the RL policy and the LLM engine, blind, in an order rotated per round.
  - Proposals are judged as the simulated user judges them; the session ends after 5 rejections.
  - After each session the tester rates satisfaction from 1 to 5.
- **Goal:** the simulated benchmark's, fixed before the study: first-pick acceptance ≥ 50% and 15% above the no-question and random baselines (as points and as a ratio).

**Status: moved to Iteration 4.** The tooling is in PR #48; Iteration 3 runs only the feature review. Shinseo Kim's 4 rounds (12 sessions) are kept for the study. Results will be reported by situation, never aggregated.

### 3.2 Group Mode benchmark (i4-P3)

Owner: Bonjae Ku. Code: PR #50 (`question_engines/group/evaluation.py`, `benchmark_group`). Run on 2026-11-12 (results `2ddb37d`); cafeteria reports replayed on 2026-11-13 (`41b1867`).

**Plan**
- **Question:** does one shared question per round find a restaurant as good as separate solo sessions, with fewer questions?
- **Frozen cases:** `engine_benchmark_results/group-2026-11-10-{cafeteria,general}-shared/cases.json`, committed in `f3c7e07` before the run (seed 20261116).
  - 3 situations × group sizes 2/4/6/8 × 12 groups = 144 groups per source.
  - `similar`: targets among each other's ten nearest menus. `conflict`: far-apart targets. `restricted`: one member has a pork, wheat, milk or egg allergy.
  - Each member wants one target menu.
- **Menus:** 2026-11-10 lunch from a read-only copy of the live database. Cafeteria: 244 menus at 22 restaurants. General: 6,227 menus at 584 restaurants.
- **Ground truth:** a member's satisfaction at a restaurant is the best similarity to their target among the menus there they can eat. Regret per member is the gap between the best restaurant's group score and the chosen one's.
- **Arms**, all on the same answers per member and question:
  - `group`: this engine.
  - `separate`: each member's own decision-tree session (≤ 20 questions), combined by the same picks.
  - `separate_matched`: separate sessions capped at the group's rounds.
  - `most_menus`: the restaurant with the most menus.
- **Members:**
  - Oracle: deterministic, no key.
  - LLM: the engine benchmark's simulated user, told only the target's name. `openai:gpt-6-luna`, prompt `45d1d4125724`, default temperature.
- **Pass criteria** (first pick, per situation, never averaged):
  1. Group questions ≤ 50% of `separate`.
  2. Group regret − `separate` ≤ .02 per member.
  3. Group regret < `separate_matched`.
  4. Group regret < `most_menus`.
  5. Told-menu similarity > `most_menus`.

  Criteria 1–3 were committed before the first run (`1789bd2`, 11/10). Criteria 4 and 5 were added before the second and third case freezes (criterion 5: `960368c`, 11/11), after earlier engine versions had been judged on earlier case sets. All five predate the final cases (`f3c7e07`, 11/12) and run.
- **Command** (from `backend/`, with `DATABASE_URL` set to the database copy):
  ```bash
  python manage.py benchmark_group --date 2026-11-10 --dir ../engine_benchmark_results/group-2026-11-10-cafeteria-shared   # oracle
  METCHU_SIMULATOR_MODEL=openai:gpt-6-luna python manage.py benchmark_group … --simulator llm                              # LLM members
  ```

**Results** (final engine, 48 groups per cell). **LLM members pass 2 of 6 situations; oracle members pass 5 of 6.**

| | Cafeteria similar | Cafeteria conflict | Cafeteria restricted | General similar | General conflict | General restricted |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| LLM members | ❌ (1, 3) | ❌ (1) | ❌ (1) | ❌ (2) | ✅ | ✅ |
| Oracle members | ✅ | ✅ | ❌ (3) | ✅ | ✅ | ✅ |
| Questions per group, group / separate (LLM) | 20.0 / 36.9 | 20.0 / 35.8 | 20.0 / 34.3 | 20.0 / 48.0 | 20.0 / 50.9 | 20.0 / 49.6 |
| Regret per member, group / separate (LLM) | .013 / .007 | .011 / .007 | .009 / .003 | .033 / .009 | .018 / .017 | .014 / .011 |

(n) = failed criterion. Full tables with 95% intervals are in PR #50.

**Failure analysis**
- **Cafeteria, criterion 1:** LLM members end their own sessions after about 7 questions, while the group always asks 4 rounds. So the group uses 54–58% of the separate questions; regret stays within criterion 2.
- **General `similar`, criterion 2:** the group loses to separate sessions, more so in larger groups (8 members: .040 against .001). In this model one member's answers say nothing about the others' tastes.
- **Against `separate_matched`:** with the same number of questions the group is not significantly better; every LLM interval contains 0.
- **`no_one_unhappy`** (reported, not judged) did not raise the least satisfied member in any situation.
- Two benchmark bugs were fixed after review and the cafeteria reports replayed from cached answers (no new calls); no verdict changed.

**Changed settings:** these results use the 33-feature v2 data of 2026-11-10. Since PR #60 (2026-11-18), the group engine runs on the 53-feature v3 schema; the benchmark has not been rerun on it.

### 3.3 Personal RL policy (i4-P19)

The deployed `personal.53.1` export is PPO checkpoint **64,643** from the `posterior-v10` run, verified on 2026-11-20. [[Personal RL Training]] owns the dataset and optimization method; [[Personal RL Data and Prompts]] supplies the prompts and formats. The [configuration record](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/training-config.json) contains exact values and source fingerprints.

#### Supervised predictor diagnostics

The predictor was compared on 1,024 fixed contexts drawn from 40,000 validation profiles. These are conditional soft-label contexts rather than 40,000 completed conversations. The best eligible predictor was saved at supervised update 5,000 and frozen before PPO.

| Check | Recorded result |
|---|---:|
| Initial composite validation loss | 0.67504 |
| Selected composite validation loss | 0.26301 |
| Cold-noodle ordering check | 비빔냉면 above 냉면 |
| Two Chinese-noodle ordering checks | 짬뽕 above 쌀국수 |

The loss combines acceptance BCE, food-ranking KL and response KL with context-reliability weighting; it is not a percentage accuracy. The three ordering checks were training promotion guards, not an independent benchmark suite.

[[images/personal-rl-predictor-loss.png]]

#### PPO monitoring and checkpoint selection

The selected checkpoint was recorded at 2026-11-18 **00:57:59 KST**. The associated monitoring window ended at collector iteration 64,644, whose last rollout used policy 64,643 before its next update. Multiple successive policies contribute to the window. These are synthetic training-window statistics, not a fixed-policy test or human satisfaction result.

| Metric | Selected window |
|---|---:|
| Collected episodes in window | 274,432 |
| Accepted | 250,400 (91.24%) |
| Mean attribute questions, accepted episodes | 9.407 |
| Mean attribute questions, failed episodes | 14.698 |
| Mean proposals, all episodes | 2.181 |
| Mean episode score | −10.4838 |
| Foods proposed / catalogue | 267 / 267 |
| Top five foods' share of proposals | 9.65% |

Score is `100×accepted − 5×questions − 20×proposals − 100×cap_failure`, averaged over the window. It can be negative even with many accepted episodes. Checkpoint selection used improved training-window score, alongside periodic saves. The run completed 67,231 PPO iterations; the deployed checkpoint is an earlier selected state. The cumulative 132,390,912 episodes recorded at its save are repeated samples from the training population, not that many distinct users.

[[images/personal-rl-training-score.png]]

The run monitored response frequencies, first-question counts and proposal concentration, including conditional statistics by clarity, target/discovery type and number of appetite peaks. Persistent proposal avoidance, a first-question monopoly or severe proposal concentration triggered collapse guards. These aggregate checks do not establish that every dialogue is useful.

#### Recorded interactions and remaining evaluation

The [example attachment](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/examples.json) includes the first accepted and first failed rows of rank 0 in rollout 64,644, using the selected policy. They are retained synthetic traces, selected by row order:

| Outcome | Questions | Proposals | Total requests | Reward |
|---|---:|---:|---:|---:|
| Accepted (양장피) | 15 | 4 | 19 | −55 |
| Failed at cap | 17 | 3 | 20 | −245 |

The full traces show why acceptance alone is insufficient: the accepted example still carries substantial interaction cost. The failed example is a cap failure, not a measured user dropout.

The 40,000-profile test partition was reserved and not used in these results. The partitions share the same simulator family and food catalogue; the popularity priors and response model are construction assumptions. The Iteration 3 engine benchmark used 33-feature engines, and the 2026-11-16 UAT predates this model's migration. Neither result is evidence for this exported checkpoint. A separately frozen 53-feature policy benchmark and a current-model user evaluation remain pending; cases and pass thresholds must be committed before reporting those results (maintainer: Mingyu Lee).

### 3.4 Iteration 5: five-answer policy `personal.53.3`

Since PR #76 (2026-11-29) the RL engine runs `personal.53.3`; it was the solo default through the beta. Since PR #89 the final build uses the decision tree by default and offers RL as "Quick picks", after the v3 benchmark (#88). The tables of 3.3 stay as the record of `personal.53.1`.

| | `personal.53.1` (Iteration 4) | `personal.53.3` (Iteration 5) |
|---|---|---|
| Answers the policy reads | Six, including "I'm not sure" | Five: Very much, A little, Doesn't matter, Not really, Not at all. "I'm not sure" from older apps is read as "Doesn't matter" (RL only) |
| Training | Predictor first, then PPO with the predictor frozen | Predictor and policy trained jointly (`posterior-v13-joint`) |
| Synthetic population | `coherent-400k-v5` | `coherent-400k-v6-five` |
| Checkpoint | PPO 64,643 (deployed) | PPO 37,733 |
| Parameters | 562,123 | 561,813 |

**Recorded results** (PR #76; `backend/question_engines/rl/assets/manifest.json`):

| Measure | Value |
|---|---:|
| Score on the fixed 1,024-profile synthetic validation panel | 30.91 |
| Acceptance on that panel | 99.12% |
| Questions on average | 7.19 |
| Ordering checks (3) | All passed |
| CPU time per step, median: campus lunch, 103 candidates | 116–137 ms |
| CPU time per step, median: all 384 candidates | 251–280 ms |

- **Not an independent test.** The panel was also used to select the checkpoint, and it comes from the same simulator family as training.
- **Still pending:** the frozen 53-feature policy benchmark, with cases and thresholds committed before it runs (maintainer: Mingyu Lee).
- **The beta is the first measurement with real users.** Its AI quality thresholds are fixed in the [Beta Testing Plan, Section 4](Beta-Testing-Plan#4-app-specific-ai-quality-evaluation).

### 3.5 Iteration 5 status of the declared evaluations

No frozen evaluation set or threshold was changed in Iteration 5.

| Evaluation | Declared in | Iteration 5 |
|---|---|---|
| Feature extraction review (3.1.1) | Iteration 3 | Not rerun. Its result describes the 33-feature v2 data and was not repeated on the 53-feature v3 data. |
| Recommendation user study (3.1.2) | Iteration 3 | No result reported yet. |
| Group Mode benchmark (3.2) | Iteration 4 | Not rerun on the v3 schema (same as Iteration 4). |
| Personal RL policy (3.3, 3.4) | Iteration 4 | New policy `personal.53.3`; only its synthetic selection-panel numbers exist. The frozen benchmark is still pending. |
| Beta AI quality ([Beta Testing Plan, 4.1](Beta-Testing-Plan#41-quality-dimensions-and-thresholds)) | Iteration 5, before the beta | Measured during the beta (12/07–12/11). |

## 4. Acceptance Testing

In-class UAT, cycle 1 on 2026-11-16 (4.3) and cycle 2 on 2026-11-23 (4.4): testers from other teams run key stories 1–6 on that day's live menu. The stories and their pass criteria are fixed in [Requirements & Specifications, Section 5.1](Requirements-&-Specifications#51-key-user-stories-for-uat).

### 4.1 Plan

- **Who:** testers from other teams, on their own phone or an emulator.
- **What:** key stories 1–6, one session each, no coaching.
- **Engine:** decision tree / RL by default, LLM optional.
- **Data:** the server logs questions, latency and proposals; a rating form after each story.

### 4.2 Measured per session

- Pass / fail per story
- Questions asked, time to decision
- Proposals until accepted
- Ratings 1–5: would eat this, reason helpful, ease of use

**Primary metric:** accepted within 3 proposals + time to decision (first pick reported beside it, since the simulated first pick is under 50%).

### 4.3 Results

**Setup.** In-class UAT on 2026-11-16. Two testers from other teams, each on a Samsung Galaxy S23 (Android 14) with the team's APK against the live server, English. Each tester ran the 61 steps of the [UAT sheet](https://docs.google.com/spreadsheets/d/1X1faVUMTI-MBkX6xTzCeby5ASsU8jzMUUW7mTJUl24c/edit?usp=sharing) top to bottom: positive and negative steps per story, Given-When-Then, with a 1–5 satisfaction rating and a severity for each failure. Comments in the sheet are in Korean; they are paraphrased below, not quoted.

**Results per key story**

| Key story | Steps | Tester 1 | Tester 2 | Verdict | Notes |
|---|:---:|---|---|:---:|---|
| 1. Solo decision | 18 | 17 accepted, 1 not tested | 17 accepted, 1 rejected (minor) | ✅ both | Accepted within 3 proposals and 2 minutes. The step "Recommend now does nothing with 0 answers" could not be run as written: the button is hidden until the first answer. Tester 2 found hiding it the better design. |
| 2. Another menu | 6 | 6 accepted | 6 accepted | ✅ both | Find another, ban and undo, editing an earlier answer and Resume all worked. Low ratings for the design, not the behavior (below). |
| 3. Constraints (allergies) | 11 | 10 accepted, 1 rejected (severe) | 11 accepted | ✅ both | With peanuts and shellfish, no proposed dish or listed menu contained them. Failed boundary: with **all 19** allergens chosen, tester 1 was still offered a raw-fish (회) menu instead of the "no dish" screen. |
| 4. Nearby restaurants | 5 | 5 accepted | 5 accepted | ✅ both | "Nearby" listed only places within a 10-minute walk; "Anywhere" reached restaurants near the stations; location off was handled. |
| 5. Group Mode | 21 | 17 accepted, 1 rejected (severe), 3 not tested | 21 accepted | ✅ both | Both phones showed the same restaurants, one safe dish per member, the timeout, and "Meet at …". Tester 1 did not run three guest-room steps (name length, host label, starting alone). Their failure is the same all-19-allergens case as in story 3. |
| 6. Personalization | – | not tested | not tested | – | Not implemented yet. |

Totals: tester 1 55 accepted, 2 rejected, 4 not tested; tester 2 60 accepted, 1 rejected.

**Deviations from the acceptance criteria**
- Story 4's criterion ("within 7 questions; within 600 m of 서울대입구역 or 500 m of 낙성대역") was checked only as "at least one listed place is near the stations". The question count and the distances were not recorded.
- Story 2's "Start over" was covered by Home and Resume, not by a separate Start over step.
- Story 2 was run with the ban links that Iteration 4 later removed (PR #55).
- The per-session measures planned in 4.2 (questions asked, time to decision, proposals until accepted, three 1–5 ratings) were not collected. The sheet recorded pass/fail and one optional satisfaction rating per step instead.

**Feedback and follow-up**

| Feedback (paraphrased) | Rating / severity | Follow-up |
|---|---|---|
| With all 19 allergens, a raw-fish menu was still proposed (story 3 and the group case) | Severe | **Expected behavior.** The 19 labelled allergens include no fish except mackerel, so a raw-fish menu carries no tag; avoiding it is a preference, not an allergy. The step is rewritten for cycle 2. |
| Near-identical menus are listed as different dishes (e.g. 초계국수 variants; the same platter for 2 or 3 people), so similar menus keep coming back | 2 / 5 (tester 1, twice) | Addressed by PR #60 (11/18): restaurant menus are now grouped into 267 dish types. Not retested. |
| "Don't suggest this dish" felt no different from "Find another" | 3 / 5 | Fixed: ban links removed (PR #55). |
| Only the host takes part in the final choice; suggests more candidates and a vote | 2 / 5 | Fixed: voting (PR #58) and the host's "Find another" (PR #56). |
| Changing an earlier answer discards the answers after it | 2 / 5 | **Won't change:** each question is chosen from the answers before it, so the later ones may no longer apply. |
| The room disappears when the host leaves the lobby alone | 3 / 5 | **Under consideration:** hand the host role to the next member. |
| The 15-second round is tight | 4 / 5 | **Kept** so rounds do not drag; an adjustable limit is under consideration. |
| Choosing "Nearby" should ask for location permission | 3 / 5 | **Planned for Iteration 5:** ask again when "Nearby" is chosen without the permission; today the app asks only on first launch. |
| Settings could use an explicit Save for allergies | 4 / 5 | **Won't change:** each choice is saved when tapped. |

The full analysis, with each rejected step and the plan for cycle 2, is in [[UAT Analysis – Iteration 4]].

### 4.4 Results, cycle 2 (2026-11-23)

**Setup.**
- **Testers:** two students from other teams and the TA.
- **Build:** the end-of-Iteration 4 app (`main` `af9a46e`), English.
- **Script:** 34 steps over the same requirements in the [cycle 2 sheet](https://docs.google.com/spreadsheets/d/1bcuT_5MhlKgTW9-uNhhpIbGSmEc8BomxjBnImNJ0fMo/edit?usp=sharing).

**Changes since cycle 1:**
- The script went from 61 steps to 34.
- The two all-19-allergen boundary steps were rewritten.
- "Recommend now" with 0 answers was dropped.
- Group steps were added for voting, the host's "Find another", "Go here", leaving a started room and guest names.

| Key story | Tester 1 | Tester 2 | TA | Verdict |
|---|---|---|---|:---:|
| 1. Solo decision (8 steps) | 8 A | 8 A | 8 A | ✅ all; each accepted a dish within 3 proposals and 2 minutes |
| 2. Another menu (4) | 4 A | 4 A | 3 A, 1 R | ✅ testers 1–2; TA got a variant (돼지고기구이 → 소금삼겹) |
| 3. Constraints (6) | 6 A | 5 A, 1 R | 1 A, 5 NT | ⚠️ tester 1 passed; tester 2 rejected the all-19 boundary (생선구이 proposed with mackerel chosen) |
| 4. Nearby restaurants (3) | 3 A | 3 A | 2 A, 1 NT | ✅ |
| 5. Group Mode (13) | 9 A, 4 NT | 12 A, 1 R | 3 A, 10 NT | ⚠️ tester 1 passed the steps run; tester 2 rejected the all-19 boundary (꽃게탕 shown with crab chosen; whose dish is not recorded) |
| 6. Personalization | – | – | – | Not in the script; not implemented |

A = accepted, R = rejected, NT = not tested. Totals: 79 accepted, 3 rejected, 20 not tested of 102. Mean satisfaction: tester 1 4.13, tester 2 4.50, TA 4.88. Each step's scenario and acceptance criterion is in the sheet; the criteria per requirement are summarized in [[UAT Analysis – Iteration 5]].

- **Key findings:**
  - The core solo flow passed for everyone.
  - Voting and the host's "Find another" (Iteration 4) passed in their first UAT.
  - The two allergy rejections are not yet explained. Both are to be reproduced before the beta build freeze (12/06). Wrong allergy handling is critical in the [[Beta Testing Plan]].
- **Changed in Iteration 5 after this session:**
  - The host role passes on when the host leaves (PR #66).
  - The round time is adjustable (PR #67).
  - Places are chosen by area instead of distance (PRs #70, #72).
  - Places have labelled menu and map buttons, and the agree heart shows the user's own vote (PR #77).

Each rejected step, the feedback and the deviations: [[UAT Analysis – Iteration 5]].

## 5. Heuristic Evaluation

**Method.** In the Week 10 class, members of other teams and the TA used the Android app and rated it against Nielsen's ten usability heuristics on the course sheet. Each rating uses a 0–4 severity scale (0 no problem, 1 cosmetic, 2 minor, 3 major, 4 usability catastrophe) and comes with a reason and a suggestion. The ratings, reasons and suggestions are in the [HE sheet](https://docs.google.com/spreadsheets/d/1TZ7SDX9BUymTDk4k9GQtNhZznhc00WdUJvgUUCNTkpc/edit?usp=sharing). Most comments there are in Korean. Below they are paraphrased in English, not quoted.

**Evaluators.** Five sheets are filled in. Round 1: a Team 6 member and the TA. Round 2: members of Team 16, Team 1 and Team 5. The third Round 1 tab and the "Additional Evaluators" tab are empty.

### 5.1 Severity ratings

| Heuristic | Team 6 | TA | Team 16 | Team 1 | Team 5 | Mean | Max |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Visibility of system status | 1 | 0 | 0 | 0 | 1 | 0.4 | 1 |
| Match between system and the real world | 1 | 0 | 0 | 0 | 0 | 0.2 | 1 |
| User control and freedom | 2 | 1 | 0 | 1 | 0 | 0.8 | 2 |
| Consistency and standards | 0 | 0 | 0 | 3 | 0 | 0.6 | 3 |
| Error prevention | 1 | 1 | 0 | 0 | 0 | 0.4 | 1 |
| Recognition rather than recall | 2 | 0 | 0 | 0 | 0 | 0.4 | 2 |
| Flexibility and efficiency of use | 1 | 0 | 0 | 2 | – | 0.75 | 2 |
| Aesthetic and minimalist design | 1 | 0 | 1 | 0 | 0 | 0.4 | 1 |
| Help users recognize, diagnose and recover from errors | 1 | 0 | 0 | 0 | 0 | 0.2 | 1 |
| Help and documentation | 2 | 0 | 0 | 0 | 0 | 0.4 | 2 |

– = not rated.

- Of 49 ratings, 33 are 0, 11 are 1, 4 are 2 and 1 is 3. No heuristic was rated a catastrophe.
- The only major rating (3) is Team 1's, under consistency and standards: there are no food photos and no directions.
- The Team 6 evaluator gave 9 of the 16 non-zero ratings, so the means mostly reflect one person. The TA's two cosmetic ratings have no written reason.
- In the additional comments, Team 1 also rated a concern 2: whether the app is worth using repeatedly (issue 2 below).

### 5.2 Major issues

Issues raised under several heuristics are merged into one issue. They are ordered by the highest severity given.

| # | Issue | Severity (max) | Raised by | Suggested improvement |
|:---:|---|:---:|---|---|
| 1 | **No photos and no directions.** Restaurant apps usually show photos of the food or the place, but the results show only text. The map shows where the restaurant is but gives no route. | 3 | Team 1 (3), Team 16 (1, their only issue) | Show dish or restaurant photos. Add a directions link that opens a map app. |
| 2 | **Nothing carries over between sessions.** Fixed preferences, such as disliking spicy food, have to be given again every session. There are no favorites, no history and no step that confirms the final choice. Team 1 doubts the app is worth using repeatedly, or that it beats recommending a few dishes at random. | 2 | Team 6 (1), Team 1 (2, and 2 in additional comments), Team 5 (comment, no rating) | Save fixed preferences in a profile and skip those questions. Confirm the final pick and keep it in a history. Add favorites. |
| 3 | **Back, undo and resume are confusing.** The back button at the top undoes the last answer, which surprised the evaluator. After a recommendation, it is hard to find which answer led to an unwanted dish and to change it. Resuming the questions feels awkward. The app returns to the main screen without asking first. | 2 | Team 6 (2 and 1), Team 1 (1), TA (1, no reason) | Use a separate, labeled undo control instead of the back icon. Allow any earlier answer to be edited from the result. Ask before leaving a session. Try a question panel that collapses and expands. |
| 4 | **Users lose track of the current state.** On the main screen, the user cannot recall which settings are active. During the questions, the user cannot tell how many questions there are or which one they are on. The main screen is not clearly marked as such. | 2 | Team 6 (2 and 1), Team 5 (1) | Show the active settings (engine, meal, distance) at the top. Show question progress. Add the logo to the main screen. |
| 5 | **The engine choice is not explained.** Users cannot tell what choosing the decision tree, RL or the LLM means for them. | 2 | Team 6 | Describe each engine's strengths and weaknesses in Settings. |

### 5.3 Other issues (cosmetic)

All of the following were raised by one evaluator, with severity 1 or with no rating.

- Breakfast is offered after breakfast time has passed. Label it as tomorrow's breakfast instead (Team 6).
- With "Nearby", only a few restaurants come up and the list ends without explanation. Suggest widening the range (Team 6).
- Opening a recommended restaurant's menu does not put the recommended dish first (Team 6).
- The allergy setup has no "None" option (Team 6).
- Requested filters: a distance slider (Team 6); a chosen target location with a radius, a price range, and opening hours (Team 5; the team had already mentioned opening hours).
- Group the questions into predictable categories, and show images with them (Team 5).

### 5.4 Strengths

- The app follows mobile conventions (Team 6). Team 5 named the 5-point answer scale and the map UI built on Google Maps.
- Earlier questions and answers stay on screen, so users recognize them instead of recalling them (Team 5). Team 1 found nothing to remember because the app is simple.
- Error recovery, error prevention, real-world match and minimalist design received no rating above 1.
- Team 16 found everything very good apart from the photos.

### 5.5 Areas for improvement

These are candidates for Iteration 4. The team decides which to schedule.

1. **Make the result actionable** (issue 1): photos, a directions link, and the recommended dish first in the menu.
2. **Remember the user** (issue 2): a profile of fixed preferences, a confirmed-pick history, and favorites. Team 1's question about random recommendations is what the engine benchmark's goal tests (first-pick acceptance at least 15% above the random baseline, Section 3.1.2). The Iteration 4 user study should report it.
3. **Clarify navigation** (issue 3): a separate undo control, editable earlier answers, and a confirmation before leaving a session.
4. **Show state and explain choices** (issues 4 and 5): active settings, question progress, and engine descriptions in Settings.
5. **Small fixes** (Section 5.3): the breakfast label, a hint to widen the range, the "None" allergy option, and a distance slider.

### 5.6 Iteration 4 follow-up

What changed in Iteration 4 for each major issue of Section 5.2, and what is still open and why.

| # | Issue (max severity) | Change in Iteration 4 | Result | Still open, and why |
|:---:|---|---|---|---|
| 1 | No photos and no directions (3) | The result screen and the group result open walking directions in a map app (i4-A25, PR #61). | Directions resolved; not yet rechecked with users. | **Photos:** the team is still running design experiments on the whole flow (a card-game style UI and a mascot, shown at the Iteration 4 TA meeting). Photos come with the chosen design in Iteration 5. |
| 2 | Nothing carries over between sessions (2) | Accounts with a password or Google sign-in (i4-P6); the server stores only the account. A group session ends in a confirmed choice: members vote and the host taps "Go here" (i4-A19). | Partly resolved: accounts to build on, and a confirmed choice in Group Mode. | **Saved preferences, history and favorites:** postponed. Iteration 4 went to the engine first: restaurant menus grouped into 267 dish types and the RL policy retrained on them (i4-P19). |
| 2a | Team 1: is the app worth using repeatedly, and better than random? | Group Mode gives a reason to come back with friends; at the Iteration 4 TA meeting the app was found more fun with it. | Qualitative only. | The blind user study against the random baseline (Section 3.1.2) was not run. Recommendation quality with real users is still to be shown with UAT cycle 2 ratings and session logs. |
| 3 | Back, undo and resume are confusing (2) | Group rooms ask "Leave this room?" before leaving (i4-P9). Solo mode is unchanged. | – | **Kept by decision:** the team judged both the undo control and the Home button necessary in solo mode. |
| 4 | Users lose track of the current state (2) | The start sentence also reads the price range (i4-A23). Group questions show "Question n · up to N" (i4-P9). Meal and distance in the start sentence and the solo progress bar predate the evaluation. | Partly resolved. | **A logo marking the main screen:** left to the design experiments of issue 1. |
| 5 | The engine choice is not explained (2) | None. | – | **Won't fix:** the team judged the choice unnecessary for users. Once development ends, one engine remains and the choice is removed. |

Other issues (Section 5.3):
- **Price range** (Team 5): done (i4-A23, PR #59).
- **"Nearby" lists only a few restaurants:** new sessions default to "Anywhere" (i4-A27, PR #63). The note "None within a 10-minute walk, so all are listed." predates the evaluation.
- **Still open**, each rated 1 or unrated by one evaluator, so ranked below Group Mode and the engine: the breakfast label after breakfast time; the recommended dish is highlighted in the restaurant's menu but not moved to the top; an explicit "None" allergy option; a distance slider, a target location with a radius, and opening hours; question categories and images.

### 5.7 Iteration 5 follow-up

| # | Issue | Change in Iteration 5 | Still open |
|:---:|---|---|---|
| 1 | No photos and no directions | The redesigned result labels "Directions" and "Open in maps" on every place (PR #77). The map is NAVER's (PR #78). | **Photos:** not added. The redesign went to the mascot and the flow instead. |
| 2 | Nothing carries over between sessions | Bookmarks per restaurant and a history of recommendations, kept per account (i5-P25, i5-A4; PRs #69, #71) | Saved preferences that skip questions; personalization (key story 6) |
| 4 | Users lose track of the current state | The home screen carries the "metchu!" wordmark and the mascot (PR #77), the logo the evaluation asked for | How many questions remain: asked again in the alpha (Section 6.2) |
| 5.3 | A target location with a radius | Several areas (campus, 서울대입구역, 낙성대역) and several price ranges can be picked (PRs #70, #72) | Opening hours; a distance slider (dropped with distances) |

## 6. Alpha & Beta Testing

The beta plan, with objectives, metrics, thresholds and bug handling, is [[Beta Testing Plan]] (2026-11-29). This section adds the alpha test and the telemetry.

### 6.1 Alpha plan

- **Participants and setting:**
  - In class on 2026-11-30, with four students from other teams assigned by the course.
  - In person, with the team present.
  - The app was installed before the session from an APK built from `main` on 2026-11-29. The exact commit was not recorded.
  - For Group Mode a team member, or test bots added by the host, was the second member.
- **Scenarios** ([alpha sheet](https://docs.google.com/spreadsheets/d/1Z1ie7K7Ef-V5Viy2Gb4F4xbif_1nnc_LelCt7Odh4XQ/edit?usp=sharing), "Team Info"):
  - They follow the UAT key stories, each with a goal, steps, a completion criterion and a target time:

    | ID | Scenario | Target |
    |---|---|:---:|
    | S1 | Decide what to eat alone | 3 min |
    | S2 | Avoid my allergens | 3 min |
    | S3 | Eat near me or near the station | 3 min |
    | S4 | Change my mind without starting over | 3 min |
    | S5 | Decide together in Group Mode | 5 min |

  - The scenario texts were written for the Iteration 4 app. A notes column told testers what had changed: "Place" instead of "Nearby", no walking times, the heart instead of the "Popular" tag, and the yellow "+" for "Find another".
- **Recorded per tester:**
  - completion per scenario (unaided / with difficulty / failed), where they got stuck, and comments;
  - the System Usability Scale (SUS);
  - five questions: errors, would you eat the first dish (1–5), unclear questions, group timing, would you use it again;
  - free comments.
- **Telemetry rehearsal:** before the beta, confirm that Firebase and the server interaction log receive data from the alpha build ([Beta Testing Plan, 3.2](Beta-Testing-Plan#32-metrics)).
- **Feedback and bugs:** the same channels and severity rules as the beta ([Beta Testing Plan, Section 5](Beta-Testing-Plan#5-feedback-survey-and-bug-handling)).

### 6.2 Alpha results

**2026-11-30, 4 testers.** Two worksheets have a wrong date in the date field; all four tested on 11/30.
- **Prior experience:** "a little" for two testers, "none" for two.
- **Match with the target user (1–5):** 4, 4, 1, 3. The tester who rated 1 always eats at the cafeteria and eats everything.

| Scenario | Unaided | With difficulty | Failed |
|---|:---:|:---:|:---:|
| S1 Solo decision | 4 | – | – |
| S2 Allergens | 4 | – | – |
| S3 Area and directions | 2 | 1 | 1 |
| S4 Change my mind | 2 | 2 | – |
| S5 Group Mode | 3 | 1 | – |

| Measure | Result |
|---|---|
| Crashes, freezes or errors (Q1) | None reported |
| SUS | 82.5, 67.5, 90.0, 85.0; **mean 81.3** |
| Would eat the first dish (Q2, 1–5) | 4, 4, 3, 4; mean 3.75 |
| Enough time in group rounds (Q4) | Yes (3 answers) |
| Telemetry rehearsal | Firebase (Analytics, Crashlytics, Performance) and the server interaction log both received the alpha's data |

**Issues found.**
- Nothing was critical: no crash, and no allergen in any proposal (S2 passed for all four).
- Severities are proposed on the [beta scale](Beta-Testing-Plan#53-severity-and-priority).
- All issues are open on 2026-12-04. The PM triages them before the beta build freeze (2026-12-06), and owners and target builds are set then.

| # | Issue (testers) | Severity | Analysis |
|:---:|---|:---:|---|
| 1 | No "Nearby" and no recommendation from the current location; one tester gave up on S3 (T1, T2) | minor | **By design:** since i5-A1 the server gets no location; places are chosen by area. The S3 text still said "Nearby". The beta instructions must describe areas. |
| 2 | The map's location button did not move to the tester's position (T2) | minor | Not reproduced yet. The location is used only on the phone (PR #78). |
| 3 | The yellow "+" was not recognized as "Find another" (T2, T3) | minor | The button is an icon with no label. |
| 4 | The progress bar did not match the answers given; no sign of how many questions remain (T2) | minor | The TA asked for a count of the remaining menus in UAT cycle 2 too. |
| 5 | In Group Mode, "Go here" was hard to find and agreeing was unclear (T2) | minor | "Go here" sits behind the host's "+". The scenario still named the removed "Popular" tag. |
| 6 | Near-identical menus count as different dishes: (따로국밥)순대국 vs 순대국 (T1) | minor | Campus menus are not grouped into dish types. Same as UAT cycle 2. |
| 7 | Setup does not make clear that an account is needed for bookmarks (T1) | cosmetic | |
| 8 | Bookmarked restaurants are not shown together on a map (T1) | cosmetic | Each bookmark opens alone on a map. |
| 9 | The reason reads the same whatever the answers; wants to know why the dish was chosen (T1, T2) | minor | AI quality; the beta survey rates it ([Beta Testing Plan, 4.1](Beta-Testing-Plan#41-quality-dimensions-and-thresholds)) |
| 10 | Some questions feel repetitive (T2) | minor | AI quality; the beta reports drop-off per question |
| 11 | Feature requests: more than one question round in a room (T1); specialty restaurants first, e.g. a 돈까스 restaurant for 돈까스 (T4); "hot now" menus (T4); a mini-game (T3) | – | Not planned for the beta |

**What testers liked.** The UI was easy to follow, and the mascot was liked (T3, T4). Allergens were avoided. "Recommend now" suits people who decide on a whim (T1). The app finds unexpected dishes (T4).

**Fixed before the beta:** none yet. The beta plan's thresholds and objectives are unchanged.

### 6.3 Telemetry

What the app and server record, how each metric is calculated, and the privacy rules are defined in the [Beta Testing Plan, Section 3](Beta-Testing-Plan#3-telemetry-and-instrumentation-plan). In short:

| Source | Data | Implemented in |
|---|---|---|
| Firebase Analytics | One event per user action (26 `Feature` events, e.g. `solo_start`, `solo_find_another`, `directions_open`, `room_decide`), `request_failed`, active users | i5-A22, PR #79 |
| Firebase Crashlytics | Crashes, ANRs, non-fatal reports with exception types only | i5-A22 |
| Firebase Performance | Response time and status per endpoint; IDs and room codes replaced by `:id` / `:code` | i5-A22 |
| Server interaction log | Each solo step and the app events (home, resume, directions, bookmark, background); room events (create … decide, leave, end). Daily JSONL, kept 30 days; summarised by `manage.py interaction_report` | i5-A10, i5-A13, PRs #73, #74 |

- **Which builds report:** only release builds, and debug builds made with `-Pmetchu.telemetry=on`. Developers' runs and UI tests never report.
- **Excluded from the numbers:** rooms with test bots are left out by `interaction_report`, and the app stops counting room actions once a bot joins.

**Metrics and the user stories they measure**

| Key story ([Requirements, 5.1](Requirements-&-Specifications#51-key-user-stories-for-uat)) | Metric | Beta threshold |
|---|---|---|
| 1. Solo decision | Completion (directions, map or bookmark opened) among sessions that reached a proposal; median questions and seconds to the first proposal; drop-off per question | ≥ 50%; ≤ 8 questions; ≤ 60 s; drop(k) ≤ 15% |
| 2. Another menu | "Find another" presses before completion | Median ≤ 2 |
| 3. Constraints | Not measured by telemetry: allergy choices are logged only at session start, and correctness is checked by tests and the UAT | – |
| 4. Nearby restaurants | Areas and price ranges chosen at start (in the server log) | No threshold |
| 5. Group Mode | Room completion; timed-out answers per round; minutes from start to decision | ≥ 60%; ≤ 20%; ≤ 5 min |
| Non-functional: reliability, latency | Crash-free users, ANR rate, request error rate, p90 response time per endpoint | ≥ 99%; < 1%; < 2%; ≤ 3 s |

### 6.4 Beta

- **Build under test:** the ONE Store build, version 1.1 (versionCode 2), from PR #82 (`c36c72b`), with the same APK on Google Drive.
- **Testing period:** 2026-12-07 – 12-11, on testers' own phones, without help from the team.
- **Testers:** four testers reported in the team's testing channel (B1–B4 below).
- **Telemetry:** the numbers are in the [[Release Readiness Report]], Section 2.

**Feedback and triage**

The final build is `main` at `e1844f1`. Issues 1, 2, 7 and 12 were addressed after the beta (PRs #84, #83, #85 and #87).

| # | Feedback (tester) | Severity | Status in the final build |
|---|---|---|---|
| 1 | An invite shared to KakaoTalk should open the app (B1) | minor | **Fixed (#84):** the invite's KakaoTalk button opens the join screen with the code filled in |
| 2 | A friend who left a started room could not get back in; asks for "resume" (B1) | major | **Partly fixed (#83):** a room kept on the phone is resumed after the app is closed. A member who pressed Leave cannot rejoin a started room, by design (`room_started`) |
| 3 | The questions feel similar every time (B1) | minor | AI quality; same as alpha issue 10. The v3 benchmark (#88) compared the engines; since #89 the decision tree is the default and RL is "Quick picks" |
| 4 | Two questions look like duplicates: "국물 있는 음식이 당겨요?" and "국물과 함께 끓인 음식이 당겨요?" (B2) | minor | **By design, but confusing:** two features, the amount of broth and a dish boiled in its broth (`feature_schema.json`). The wording does not show the difference |
| 5 | With dinner selected, a restaurant showed a lunch-special menu (B2) | minor | Open, not investigated |
| 6 | For 양념치킨, chicken restaurants should rank above an 오뎅바 (B3) | minor | Open; same as the alpha's request for specialty restaurants first |
| 7 | A typo in the dish's reason: "한식이고 쫄깃한 식나라서 골랐어요" (B3) | minor | **Fixed (#85):** the LLM got English trait keys and translated them itself. Korean reasons now get the Korean trait words. The team found the same reason on 12/9 |
| 8 | Recommend only restaurants open at the chosen meal time (B4) | – | Feature request; opening hours are not in the data |
| 9 | Searching near "me" rather than the whole campus (B1) | – | **By design:** the ONE Store build sends no location. Listing an app that sends location needs a business registration (answered in the channel) |
| 10 | History shows one restaurant per dish; wants its menu and prices (B2) | – | Feature request |
| 11 | Pressing Continue after every answer is slow; move on at once (B2) | – | Feature request |
| 12 | The restaurant name in a group result's top bar sat left of the middle (B1's S25 screenshot) | cosmetic | **Fixed (#87):** on every phone, the group result's title was 20 dp left of centre. A layout test covers it |

**What testers liked.** The idea and the UI's small details; one tester would use the app once it is released (B2). Another is using it regularly (B3).

