# Testing Documentation

## Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-10-23 | Iteration 2: test responsibility and schedule; unit and integration testing plan and first results |
| 1.1 | 2026-11-06 | Iteration 3: human evaluation (i3-P21) plan, revisions, collection and interim feature review results; user study moved to Iteration 4 |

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

### When

| When | What runs | Where |
|---|---|---|
| Every PR to `MVP` or `feat/i2-*` that touches `backend/` | All backend tests, in two jobs: "Decision-tree engine tests" (menus, decision tree, API) and "LLM engine tests" | GitHub Actions, Python 3.11 |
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

**Scope and exclusions**
- Server: test files, migrations, `__init__.py`. Entry points (`manage.py`, `env.py`, `asgi.py`, `wsgi.py`) and settings are measured but have no target.
- Android: generated view-binding classes.
- External services are never called: LLMs are fakes (`question_engines/llm/tests/helpers.py`, `FakeLLM` in `menus/tests/`), `menus.sources.siksha.fetch_raw` is patched, the database is SQLite.

**Commands**

Server (Python 3.11 as in CI; 3.14 also works), from the repository root:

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

The tools are the feature extraction benchmark (PR #13) and the engine benchmark with simulated users (PR #14, first run on the 2026-10-20 lunch menu). The simulated benchmarks' Iteration 3 results are still to be added here. Section 3.1 is the human evaluation, which checks the same two parts with people.

### 3.1 Human evaluation (i3-P21)

Owner: Bonjae Ku. Code and data: PR #48 (branch `feat/i3-p21-human-eval`, not merged yet). Testers: Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee. Deadline 2026-11-06. **Status: interim** (2026-11-06); the results below change when the remaining files arrive.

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

**Collection** (2026-11-06; 7 of 8 workbooks):

| Tester | Cafeteria | General | Notes |
|---|---|---|---|
| Shinseo Kim | 20 | 17 | As filled |
| Seungho Lee | 20 | 16 | As filled |
| Mingyu Lee | 20 (converted) | not received | Overwrote values instead of marking. Every changed value was counted as X (34), and the tester's values were kept in the comment column. |
| Bonjae Ku | 20 | 17 | Pre-filled by Claude Code, then checked by Bonjae Ku, who kept all 5 marks. Counted as Bonjae Ku's ratings; anchoring on the AI's marks is possible. |

**Interim results**:

| Source | Testers | Dishes | Mean accuracy | Std accuracy | Lowest feature (mean) | Pass |
|---|:---:|:---:|:---:|:---:|---|:---:|
| Cafeteria | 4 | 80 | 98.2% | 99.4% | large_portion 82.7% | ❌ |
| General | 3 | 50 | 98.1% | 98.6% | rice 90.3% | ✅ |

**Why the cafeteria fails: one feature, `large_portion`, at 82.7% against the 85% bar.** Every other feature and both overall accuracies pass.

- **One rater:** all 14 large_portion marks come from one rater, on 14 of their 20 dishes. The three other raters marked none.
- **Generous portions:** that rater judged portions larger than the LLM did, mostly fried chicken, tonkatsu, fried rice and noodle soups: 0.3–0.4 → 0.5–0.7.
- **Small gaps:** 8 of the 14 marks are below the 0.3 gap that defines a wrong mean (0.05–0.25). That rater's workbook was converted by counting every changed value as X. Counting only the 6 marks of 0.3 or more, large_portion is 93.5% and the cafeteria passes; the lowest feature is then greasy at 91.7%.
- **Underneath, the LLM barely varies `large_portion`:** 113 of the 127 cafeteria dishes (89%) get 0.3–0.4. So the feature says little, and its errors depend on how big a rater thinks a usual portion is. The rubric's reference portion is worth revisiting before the next extraction.
- **Weakest features:**
  - cafeteria: large_portion, rice 90.9%, greasy 91.7%;
  - general: rice 90.3%, korean 93.2%, oily, pork and large_portion 94.3%.
  - rice errors include rice cakes (떡) scored as cooked rice.
- **Hard dishes score like the others** (cafeteria 98.2% vs 98.2%; general 98.8% vs 97.9%). The signals pick out ambiguous values, not the values people call wrong.
- **Testers differ a lot.** X on means per 20 cafeteria dishes ranged from 2 to 27. With no shared dishes, this cannot be separated from differences between their dishes.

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

## 4. Acceptance Testing

*Plan to be completed in Iteration 3; results in Iteration 4.*

## 5. Alpha & Beta Testing

*To be completed in Iteration 5.*
