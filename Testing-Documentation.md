# Testing Documentation

## Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-10-23 | Iteration 2: test responsibility and schedule; unit and integration testing plan and first results |
| 1.1 | 2026-11-06 | Iteration 3: human evaluation (i3-P21) plan, revisions, collection and feature review results; user study moved to Iteration 4 |
| 1.2 | 2026-11-06 | Iteration 3: heuristic evaluation (Week 10) results |
| 1.3 | 2026-11-06 | Iteration 3: acceptance testing plan for the in-class UAT on 2026-11-16 |
| 1.4 | 2026-11-20 | Iteration 4: owners and CI for new components; unit and integration results; Group Mode benchmark; RL evaluation status; UAT results |
| 1.5 | 2026-11-20 | Iteration 4: follow-up of the heuristic evaluation issues |
| 1.6 | 2026-11-20 | Iteration 4: decisions on the UAT feedback and the [[UAT Analysis – Iteration 4]] page |
| 1.7 | 2026-11-20 | Deployed personal-RL training diagnostics, checkpoint provenance and synthetic dialogue examples |
| 1.8 | 2026-11-29 | Iteration 5: link to the [[Beta Testing Plan]] |
| 1.9 | 2026-12-04 | Iteration 5: owners of new components; unit and integration results; the five-answer RL policy; status of each declared AI evaluation; UAT cycle 2; alpha plan and results; telemetry |
| 1.10 | 2026-12-13 | Beta results and triage (6.4); the final build's default engine (3.4) |
| 1.11 | 2026-12-13 | Final edit: test results on the final build (2.2); the v3 engine benchmark (3.5); one overview of the AI evaluations; earlier coverage, heuristic evaluation and UAT feedback condensed. No plan, case or threshold changed |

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
| Android, on device | Espresso, Compose UI test, AndroidX JUnit | The same fake `ApiService` | JaCoCo (Android Gradle Plugin) |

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

#### Final build (2026-12-13)

Run on `main` at `e1844f1` (PR #89), the evaluated build of the [[Release Readiness Report]]. Coverage was not measured again; the changes since Iteration 5 (PRs #83–#89) each came with tests. PRs #83 and #84 were merged without an on-device run, and #89 ran 8 focused on-device tests.

| Suite | Environment | Tests | Passed | Failed | Skipped |
|---|---|:---:|:---:|:---:|:---:|
| Backend (`python -m pytest backend`) | macOS, Python 3.13.17, PyTorch 2.14 CPU, `backend/requirements.txt` | 843 (+175 subtests) | 843 | 0 | 0 |
| Android JVM (`./gradlew testDebugUnitTest`) | JDK 21 | 295 | 295 | 0 | 0 |
| Android on device (`connectedDebugAndroidTest`) | Last full run on `82cdde3` (PR #87, 2026-12-09); not rerun on `e1844f1` | 110 | 110 | 0 | 0 |

#### Iteration 5 (2026-12-04): latest coverage

Measured on `main` at `c36c72b`, the beta build. Server: Python 3.13 with `backend/requirements.txt` (PyTorch CPU). Android: JDK 21; on-device tests on the Medium Phone emulator (Android 16), with the coverage flags of 2.1 added locally. ViewModels are measured per source file; View is the `ui.*` packages without the ViewModels, measured on device.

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

Server total: 95% of 9,146 statements. Tests: backend 815 (+175 subtests), Android JVM 286, on device 107; all passed.

Short of target:
- **RL engine, 88.2%:** only `rl/benchmark.py` (32 statements) is untested; without it the engine is at 95.9%. To be tested or removed (maintainer: Mingyu Lee).
- **New Android data packages, 50.0% of 86 lines:** `FirebaseTelemetry` (28 lines) needs the Firebase SDK and the project's configuration, which tests do not have, and `GoogleSignIn.kt` (12 lines) wraps Credential Manager. Both are left to on-device checks; tests use `FakeTelemetry`, and `Telemetry` and `TimingInterceptor` are at 100%. No target is lowered.
- **CI gap, still open:** `backend/question_engines/group` is in neither CI job, so its tests run only in local `pytest backend`.

Server, `main` `c36c72b`:

[[images/coverage-i5-backend.png]]

Android, JVM unit tests:

[[images/coverage-i5-client-unit.png]]

Android, on-device UI tests:

[[images/coverage-i5-client-device.png]]

#### Earlier iterations

| Component (target) | Iteration 2 (10/23, `MVP` `cf060b4`) | Iteration 4 (11/20, `main` `23e1e92`) |
|---|:---:|:---:|
| Decision tree engine (90%) | 93.3% | 94.9% |
| LLM engine (90%) | 97.3% | 97.3% |
| RL engine (90%) | – | 87.0% ❌ |
| Group engine (90%) | – | 98.4% |
| REST API (90%) | 99.4% | 94.9% |
| Accounts (90%) | – | 93.6% |
| Menu pipeline (80%) | 90.5% | 93.6% |
| Benchmarks (80%) | 96.6% (PR #14, `af16345`) | 98.1% |
| Android Model (80%) | 92.7% | 84.1% |
| Android ViewModels (80%) | 90.7% | 89.5% / 82.2% / 78.0% ❌ (Recommend / Group / Account) |
| Android View (60%) | 100% | not measured |
| Tests: backend · Android JVM · on device | 308 · 59 · 34, all passed | 744 · 173 · 46 of 48 |

- Iteration 4's two on-device failures depended on test order: one (`aSavedLlmChoiceRunsRlAfterRelaunch`) passed in the full Iteration 5 run; the other was removed from the suite. `AccountViewModel` reached 87.7% in Iteration 5 after the error-code cases were added.
- Coverage reports: Iteration 2 [server](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/coverage-i2-backend.png) · [Android unit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/coverage-i2-client-unit.png) · [Android device](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/coverage-i2-client-device.png); Iteration 4 [server](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/coverage-i4-backend.png) · [Android unit](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/coverage-i4-client-unit.png).

## 3. AI Module Testing

| § | Evaluation | Frozen set | Thresholds committed | Latest result |
|---|---|---|---|---|
| 3.1 | Feature extraction review (people, v2 data) | `feature_benchmark_results/2026-11-02-review/` | 2026-11-05, before any rating | Cafeteria ❌ (one feature 82.7% < 85%); general ✅ |
| 3.1.2 | Recommendation user study | `engine_benchmark_results/2026-11-02/scenarios.json` | Iteration 3 | Not completed |
| 3.2 | Group Mode benchmark (v2 data) | `group-2026-11-10-{cafeteria,general}-shared/cases.json` (`f3c7e07`) | `1789bd2`, `eb70d4c`, `960368c` | LLM members 2 of 6 situations; oracle 5 of 6 |
| 3.3–3.4 | Personal RL policy, training-time checks | Synthetic validation panel | Not a frozen benchmark | `personal.53.3`: 99.12% acceptance, 7.19 questions on the panel |
| **3.5** | **v3 benchmark: RL vs decision tree, and group mode** | `engine_benchmark_results/v3-2026-12-08/scenarios.json`, `group-v3-2026-12-08/cases.json` (`9542fd2`) | `PLAN.md`, `9542fd2`, before any session was played | Personal: no judged situation passes for either engine; the decision tree became the default. Group: LLM members (the verdict) 2 of 3 situations; oracle 2 of 3 |
| 3.6 | AI quality with beta users | Real sessions | [Beta Testing Plan, 4.1](Beta-Testing-Plan#41-quality-dimensions-and-thresholds), before the beta | 4 of 5 measured criteria pass; completion fails |

No frozen case or threshold was changed after its results. Results are reported per situation, never averaged across situations.

### 3.1 Human evaluation (i3-P21)

Owner: Bonjae Ku. Code and data: PR #48. Testers: Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee.

#### 3.1.1 Feature extraction review

**Plan.** People judge the LLM's extracted features value by value: for each dish, each of the 32 means and 32 stds is marked X (wrong) or left blank. A mean is wrong when it is 0.3 or more off the extraction rubric; a std when it plainly contradicts how much the dish's recipes vary.
- **Frozen samples:** 80 of 127 cafeteria dishes (2026-11-02 snapshot) and 66 of 1,598 general dishes (restaurants near the stations, export of 2026-11-04). Half of each sample is "hard" dishes (two or more ambiguity signals); accuracy reweights them by their share of the pool. Each tester rated different dishes (16–20 per source), so rater agreement is not measured.
- **Pass bar**, per source, for means and stds each, fixed before any rating: overall accuracy ≥ 95% and every feature ≥ 85%.
- **Revision.** The original plan (`a8050c9`) judged whole dishes, all 127 cafeteria and 100 general, with the bar "reasonable ≥ 80% and unreasonable ≤ 5%". On 2026-11-05, before any workbook was handed out, it was replaced by the value-by-value review (`ab6cd1f`), because a dish verdict hid which values were wrong, and the sample was cut to the one above (`64e1890`) to lower the workload. The [results README](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/main/feature_benchmark_results/2026-11-02-review/README.md) lists each version.
- **Collection (2026-11-06):** all 8 workbooks. Mingyu Lee overwrote values instead of marking them; every changed value was counted as X. Bonjae Ku's workbooks were pre-filled by Claude Code and then checked by Bonjae Ku, who kept all 5 marks, so anchoring on the AI's marks is possible.

**Results** ([`report.md`](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/main/feature_benchmark_results/2026-11-02-review/report.md), `python manage.py report_feature_review --reviews …/*.xlsx`):

| Source | Testers | Dishes | Mean accuracy | Std accuracy | Lowest feature (mean) | Pass |
|---|:---:|:---:|:---:|:---:|---|:---:|
| Cafeteria | 4 | 80 | 98.2% | 99.4% | large_portion 82.7% | ❌ |
| General | 4 | 66 | 98.2% | 98.9% | large_portion 90.5% | ✅ |

**Failure analysis.** The cafeteria fails on one feature, `large_portion` (82.7% against 85%); every other feature and both overall accuracies pass.
- All 14 `large_portion` marks come from one rater, who judged portions larger than the LLM did. 8 of the 14 are below the 0.3 gap that defines a wrong mean; they count only because that workbook's changed values were converted to X. Counting only the 6 real misses, the cafeteria passes (lowest feature: greasy, 91.7%).
- The LLM barely varies `large_portion` (113 of 127 dishes at 0.3–0.4), so the feature carries little information. Its reference portion should be revisited before the next extraction.
- Other weak features: rice (rice cakes scored as cooked rice), greasy, korean. Hard dishes scored the same as the others.
- **Not rerun on the 53-feature v3 data**, which the app uses since PR #60.

#### 3.1.2 Recommendation user study

**Plan.** Each tester plays four rounds, one per situation (`in_menu`, `multiple`, `not_in_menu`, `close_alternative`) on the frozen 2026-11-02 menus. In each round the same real wish is played blind on the decision tree, the RL policy and the LLM engine; proposals are judged as the simulated user judges them, and each session is rated 1–5. Goal: first-pick acceptance ≥ 50% and 15% above the no-question and random baselines, as points and as a ratio.

**Status: not completed.** The tooling is in PR #48. One tester's 4 rounds (12 sessions) were recorded; no result is reported from them. Real-user evidence comes from the beta instead (3.6).

### 3.2 Group Mode benchmark (i4-P3)

Owner: Bonjae Ku. Code: PR #50 (`question_engines/group/evaluation.py`, `benchmark_group`). Run on 2026-11-12 (results `2ddb37d`); cafeteria reports replayed on 2026-11-13 (`41b1867`).

**Plan**
- **Question:** does one shared question per round find a restaurant as good as separate solo sessions, with fewer questions?
- **Frozen cases:** `engine_benchmark_results/group-2026-11-10-{cafeteria,general}-shared/cases.json`, committed in `f3c7e07` before the run (seed 20261116): 3 situations (`similar`, `conflict`, `restricted`: one member with an allergy) × group sizes 2/4/6/8 × 12 groups = 144 groups per source. Each member wants one target menu.
- **Menus:** 2026-11-10 lunch from a read-only copy of the live database (cafeteria: 244 menus at 22 restaurants; general: 6,227 menus at 584 restaurants).
- **Ground truth:** a member's satisfaction at a restaurant is the best similarity to their target among the menus there they can eat. Regret per member is the gap between the best restaurant's group score and the chosen one's.
- **Arms**, all on the same answers: `group` (this engine); `separate` (each member's own decision-tree session, ≤ 20 questions, combined by the same picks); `separate_matched` (separate sessions capped at the group's rounds); `most_menus` (the restaurant with the most menus).
- **Members:** oracle (deterministic) and LLM (the engine benchmark's simulated user, told only the target's name; `openai:gpt-6-luna`, prompt `45d1d4125724`, default temperature).
- **Pass criteria** (first pick, per situation): (1) group questions ≤ 50% of `separate`; (2) group regret − `separate` ≤ .02 per member; (3) group regret < `separate_matched`; (4) group regret < `most_menus`; (5) told-menu similarity > `most_menus`. Criteria 1–3 were committed before the first run (`1789bd2`, 11/10). Criterion 4 was added after that run, before the second case freeze (`eb70d4c`, 11/11), and criterion 5 before the third (`960368c`, 11/11), after earlier engine versions had been judged on earlier case sets. All five predate the final cases (`f3c7e07`) and run.
- **Command** (from `backend/`, `DATABASE_URL` set to the database copy):
  ```bash
  python manage.py benchmark_group --date 2026-11-10 --dir ../engine_benchmark_results/group-2026-11-10-cafeteria-shared   # oracle
  METCHU_SIMULATOR_MODEL=openai:gpt-6-luna python manage.py benchmark_group … --simulator llm                              # LLM members
  ```

**Results** (48 groups per cell): **LLM members pass 2 of 6 situations; oracle members pass 5 of 6.**

| | Cafeteria similar | Cafeteria conflict | Cafeteria restricted | General similar | General conflict | General restricted |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| LLM members | ❌ (1, 3) | ❌ (1) | ❌ (1) | ❌ (2) | ✅ | ✅ |
| Oracle members | ✅ | ✅ | ❌ (3) | ✅ | ✅ | ✅ |
| Questions per group, group / separate (LLM) | 20.0 / 36.9 | 20.0 / 35.8 | 20.0 / 34.3 | 20.0 / 48.0 | 20.0 / 50.9 | 20.0 / 49.6 |
| Regret per member, group / separate (LLM) | .013 / .007 | .011 / .007 | .009 / .003 | .033 / .009 | .018 / .017 | .014 / .011 |

(n) = failed criterion. Full tables with 95% intervals are in PR #50.

**Failure analysis**
- **Cafeteria, criterion 1:** LLM members end their own sessions after about 7 questions while the group always asks 4 rounds, so the group uses 54–58% of the separate questions.
- **General `similar`, criterion 2:** the group loses to separate sessions, more so in larger groups; one member's answers say nothing about the others' tastes.
- With the same number of questions, the group is not significantly better than `separate_matched`.
- Two PR reviews found five benchmark faults; all were fixed and the reports replayed (cafeteria from cached answers, general with 8 new LLM questions); no verdict changed.
- These results use the 33-feature v2 data. The rerun on v3 is in 3.5.

### 3.3 Personal RL policy `personal.53.1` (i4-P19)

These are training-time records, not a frozen benchmark. [[Personal RL Training]] owns the dataset and method; the [configuration record](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/training-config.json) holds exact values and source fingerprints. The deployed Iteration 4 export was PPO checkpoint **64,643** of the `posterior-v10` run, verified on 2026-11-20.

**Supervised predictor** (1,024 fixed contexts from 40,000 validation profiles; saved at update 5,000 and frozen before PPO). The loss combines acceptance BCE, food-ranking KL and response KL; it is not an accuracy.

| Check | Recorded result |
|---|---:|
| Initial composite validation loss | 0.67504 |
| Selected composite validation loss | 0.26301 |
| Cold-noodle ordering check | 비빔냉면 above 냉면 |
| Two Chinese-noodle ordering checks | 짬뽕 above 쌀국수 |

**PPO training window of the selected checkpoint** (synthetic episodes, several successive policies; not a fixed-policy test):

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

Score is `100×accepted − 5×questions − 20×proposals − 100×cap_failure`. Training curves: [predictor loss](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/personal-rl-predictor-loss.png), [training score](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/personal-rl-training-score.png); [example traces](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/examples.json).

**Limits.** The validation panel comes from the same simulator family as training, and the 40,000-profile test partition was not used. Neither the Iteration 3 benchmark nor the 2026-11-16 UAT tested this model.

### 3.4 Five-answer policy `personal.53.3` (Iteration 5)

Since PR #76 (2026-11-29) the RL engine runs `personal.53.3`. It was the solo default through the beta; since PR #89 it is "Quick picks" and the decision tree is the default, after the v3 benchmark (3.5).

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

The panel was also used to select the checkpoint, so these numbers are not an independent test. The independent test is 3.5.

### 3.5 v3 engine benchmark (post-iteration, PR #88)

Owner: Bonjae Ku. It measures the shipped personal and group modes on one real day of the 53-feature v3 data, and replaces the earlier simulated runs of the same tool (`engine_benchmark_results/2026-10-20/`, v2 data), where every first pick was below 50% (decision tree 40.0 / 31.7 / 26.7% and LLM 26.7 / 38.3 / 15.0% in `in_menu` / `multiple` / `close_alternative`).

**Plan** ([`PLAN.md`](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/main/engine_benchmark_results/v3-2026-12-08/PLAN.md), committed with the scenarios and cases in `9542fd2` on 2026-12-10, before any session was played)
- **Data:** the live server's database captured for 2026-12-08 lunch and dinner, every area and price level (lunch 513 candidates, dinner 499). Checksums are in the plan; the snapshot stays outside Git.
- **Frozen personal set:** `engine_benchmark_results/v3-2026-12-08/scenarios.json` (seed 20261210): 50 scenarios per situation (`in_menu`, `multiple`, `not_in_menu`, `close_alternative`), each played 3 times per engine: 1,200 sessions.
- **Frozen group set:** `engine_benchmark_results/group-v3-2026-12-08/cases.json`: lunch, every area, 3 situations × sizes 2/4/6/8 × 12 groups = 144 cases.
- **Ground truth:** a simulated user (`openai:gpt-6-luna`, prompt `92061c13844e`) who knows only the name of the dish it wants and answers with the app's five answers. Its certainty rotates through high, medium and low, which blur 0%, 15% and 30% of its answers. A proposal counts as accepted when it is the wanted menu or a kind of it, or the simulated user takes it.
- **Engines:** RL `personal.53.3` (checkpoint 37,733) and the decision tree (`preference` policy), one CPU thread, one session at a time.
- **Criteria**, per engine and situation, judged in `in_menu`, `multiple` and `close_alternative` (`not_in_menu` is reported only):

  | # | Criterion | Threshold |
  |---|---|---|
  | P1 | First pick accepted | ≥ 50% |
  | P2 | Exact first pick above the no-question and random baselines | ≥ 15 points above each, paired 95% interval's lower bound > 0 |
  | P3 | Questions before the first proposal | median ≤ 8 |
  | P4 | Session ends on a wanted menu (at most 5 rejections) | ≥ 70% |
  | P5 | Engine time per step | p95 ≤ 1,000 ms (every situation) |

- **Default-engine rule:** switch the default to the decision tree if RL's first pick is significantly below it (paired 95% interval below 0) in 2 or more judged situations.
- **Group:** Iteration 4's criteria 1–5 of 3.2, unchanged; LLM members give the verdict. Changed from 3.2: v3 data, every area as one pool, the five answers and blur, prompt `92061c13844e` (was `45d1d4125724`).
- **Validity gate:** every planned session played, 0 engine errors, ≤ 1% simulated-user errors.
- **Runs before the freeze:** one oracle trial on other cases (seed 20261208) tested the new group code, and its results were seen. Review notes were appended to the plan after the run; no threshold, scenario or case changed.
- **Command** (from `backend/`, `DATABASE_URL` set to a local copy of the snapshot, `METCHU_SIMULATOR_MODEL=openai:gpt-6-luna`):
  ```bash
  python manage.py run_engine_benchmark --name v3-2026-12-08 --date 2026-12-08 --meal LU --meal DN \
    --area campus --area snu_station --area nakseongdae \
    --counts in_menu:50,multiple:50,not_in_menu:50,close_alternative:50 --seed 20261210 --repeats 3
  python manage.py benchmark_group --date 2026-12-08 --meal LU --area campus --area snu_station \
    --area nakseongdae --dir ../engine_benchmark_results/group-v3-2026-12-08 --simulator oracle --timeouts
  python manage.py benchmark_group …  --simulator llm                                          # LLM members
  ```

**Personal results** (run 2026-12-10; [`report.md`](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/main/engine_benchmark_results/v3-2026-12-08/report.md)). The run is valid: 1,200 of 1,200 sessions, 0 engine and 0 simulated-user errors.

| Situation | Engine | P1 first pick | P2 over no question / random | P3 median questions | P4 success | P5 step p95 | Verdict |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `in_menu` | Decision tree | 36.0% ❌ | +14.7 / +14.5 ❌ | 11 ❌ | 28.7% ❌ | 35 ms ✅ | ❌ |
| `in_menu` | RL | 17.3% ❌ | +8.0 / +7.8 ❌ | 7 ✅ | 20.7% ❌ | 227 ms ✅ | ❌ |
| `multiple` | Decision tree | 14.7% ❌ | +0.7 / +2.2 ❌ | 9 ❌ | 18.7% ❌ | 35 ms ✅ | ❌ |
| `multiple` | RL | 10.0% ❌ | +2.0 / +1.5 ❌ | 6 ✅ | 8.7% ❌ | 227 ms ✅ | ❌ |
| `close_alternative` | Decision tree | 12.0% ❌ | +12.0 / +11.8 ❌ | 10 ❌ | 53.3% ❌ | 34 ms ✅ | ❌ |
| `close_alternative` | RL | 2.7% ❌ | +2.7 / +2.5 ❌ | 7 ✅ | 30.0% ❌ | 242 ms ✅ | ❌ |

- **Default engine:** RL's first pick was significantly below the decision tree's in `in_menu` (−18.7 points) and `close_alternative` (−9.3), so the rule chose the decision tree. PR #89 shipped it as the default and kept RL as "Quick picks", since RL asks about 30% fewer questions.
- **Failure analysis:** most rejected first proposals come from a wrong belief about the user (the wanted menu was not in the engine's top 5), and most of those follow a blurred answer. With fully certain users, the decision tree's first pick in `in_menu` is 70.6%. Proposing too early and near-identical menus account for the rest.
- **Limits:** RL's question sampling was not seeded in this run, so its paths cannot be replayed (the report regenerates from the saved traces). The live server had uncommitted edits to the decision tree on 12/08; the benchmark ran the committed code.

**Group results** (LLM members made 4,686 calls; [group README](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/main/backend/question_engines/group/README.md#v3-data-2026-12-08-lunch-every-area)):

| | similar | conflict | restricted |
|---|:---:|:---:|:---:|
| LLM members | ❌ (2, 3) | ✅ | ✅ |
| Oracle members | ✅ | ❌ (4) | ✅ |
| Questions per group, group / separate (LLM) | 20.0 / 54.1 | 20.0 / 53.3 | 20.0 / 50.1 |
| Regret per member, group / separate (LLM) | .042 / .022 | .035 / .024 | .023 / .012 |

- Criterion 1 passes everywhere: the group asks 37–40% of the separate questions.
- `similar` misses narrowly: regret .0201 above `separate` (limit .02) and .001 above `separate_matched`.
- In `conflict` the shared question beats `separate_matched` significantly, which no Iteration 4 run did.
- In all but one of the groups with regret above .02 (32, 26 and 21 of 48), a member's wanted menu was not among their 5 likeliest: the shared questions did not learn that member's taste.

### 3.6 AI quality with beta users

Measured against the thresholds of the [Beta Testing Plan, 4.1](Beta-Testing-Plan#41-quality-dimensions-and-thresholds), fixed before the beta. In 19 solo sessions with the RL default: median 5 questions to a proposal ✅, no question with drop-off above 15% ✅, median 0 "find another" ✅, reason generation failed for at most 6% of requests ✅, completion 12% against 50% ❌. Group decision quality and reason relevance could not be measured (no room was started; no survey results). Details: [[Release Readiness Report]], Section 3.

## 4. Acceptance Testing

In-class UAT, cycle 1 on 2026-11-16 and cycle 2 on 2026-11-23: testers from other teams run key stories 1–6 on that day's live menu. The stories and pass criteria are fixed in [Requirements & Specifications, Section 5.1](Requirements-&-Specifications#51-key-user-stories-for-uat).

### 4.1 Plan

- **Who:** testers from other teams, on their own phone or an emulator.
- **What:** key stories 1–6, one session each, no coaching.
- **Engine:** decision tree / RL by default, LLM optional.
- **Data:** the server logs questions, latency and proposals; a rating form after each story.
- **Measured per session:** pass / fail per story; questions asked and time to decision; proposals until accepted; ratings 1–5 (would eat this, reason helpful, ease of use).
- **Primary metric:** accepted within 3 proposals + time to decision (first pick reported beside it, since the simulated first pick is under 50%).

### 4.2 Results, cycle 1 (2026-11-16)

Two testers from other teams, each on a Samsung Galaxy S23 (Android 14) with the team's APK against the live server, in English. Each ran the 61 steps of the [UAT sheet](https://docs.google.com/spreadsheets/d/1X1faVUMTI-MBkX6xTzCeby5ASsU8jzMUUW7mTJUl24c/edit?usp=sharing): positive and negative steps per story, Given-When-Then, with a 1–5 rating and a severity for each failure.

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
- Story 4 was checked only as "at least one listed place is near the stations"; the question count and distances were not recorded.
- Story 2's "Start over" was covered by Home and Resume, and the story was run with the ban links that Iteration 4 then removed.
- The per-session measures of 4.1 (questions, time, proposals, three ratings) were not collected; the sheet recorded pass/fail and one optional rating per step.

**Main decisions on the feedback** (full analysis: [[UAT Analysis – Iteration 4]]):
- The all-19-allergens failure was expected behavior: no fish except mackerel is a labelled allergen, so a raw-fish menu carries no tag. The step was rewritten for cycle 2.
- Near-identical restaurant menus were grouped into 267 dish types (PR #60). "Don't suggest" felt like "Find another" and was removed (PR #55). Only the host chose the restaurant, so voting and "Find other places" were added (PRs #56, #58).
- The host leaving closed the room, so Iteration 5 added host handoff (PR #66); the 15-second round became adjustable (PR #67).

### 4.3 Results, cycle 2 (2026-11-23)

Two students from other teams and the TA, on the end-of-Iteration 4 app (`main` `af9a46e`), in English, with 34 steps in the [cycle 2 sheet](https://docs.google.com/spreadsheets/d/1bcuT_5MhlKgTW9-uNhhpIbGSmEc8BomxjBnImNJ0fMo/edit?usp=sharing). Since cycle 1, the all-19-allergen steps were rewritten, "Recommend now" with 0 answers was dropped, and group steps were added for voting, "Find other places", "Go here", leaving and guest names.

| Key story | Tester 1 | Tester 2 | TA | Verdict |
|---|---|---|---|:---:|
| 1. Solo decision (8 steps) | 8 A | 8 A | 8 A | ✅ all; each accepted a dish within 3 proposals and 2 minutes |
| 2. Another menu (4) | 4 A | 4 A | 3 A, 1 R | ✅ testers 1–2; TA got a variant (돼지고기구이 → 소금삼겹) |
| 3. Constraints (6) | 6 A | 5 A, 1 R | 1 A, 5 NT | ⚠️ tester 1 passed; tester 2 rejected the all-19 boundary (생선구이 proposed with mackerel chosen) |
| 4. Nearby restaurants (3) | 3 A | 3 A | 2 A, 1 NT | ✅ |
| 5. Group Mode (13) | 9 A, 4 NT | 12 A, 1 R | 3 A, 10 NT | ⚠️ tester 1 passed the steps run; tester 2 rejected the all-19 boundary (꽃게탕 shown with crab chosen; whose dish is not recorded) |
| 6. Personalization | – | – | – | Not in the script; not implemented |

A = accepted, R = rejected, NT = not tested. Totals: 79 accepted, 3 rejected, 20 not tested of 102. Mean satisfaction: tester 1 4.13, tester 2 4.50, TA 4.88. Each step's scenario and acceptance criterion is in the sheet; the criteria per requirement are summarized in [[UAT Analysis – Iteration 5]].

- The core solo flow passed for everyone; voting and "Find other places" passed in their first UAT.
- **The two allergy rejections were not app defects.** Rechecked after the beta, neither reproduced; both came from the tester's allergy settings ([[UAT Analysis – Iteration 5]], Section 3).
- Each rejected step, the feedback and the deviations: [[UAT Analysis – Iteration 5]].
- Changed in Iteration 5 after this session: host handoff (PR #66), adjustable round time (PR #67), places by area (PRs #70, #72), labelled place buttons and the user's own vote shown (PR #77).

## 5. Heuristic Evaluation

In the Week 10 class, a Team 6 member, the TA, and members of Teams 16, 1 and 5 rated the app against Nielsen's ten heuristics on a 0–4 severity scale ([HE sheet](https://docs.google.com/spreadsheets/d/1TZ7SDX9BUymTDk4k9GQtNhZznhc00WdUJvgUUCNTkpc/edit?usp=sharing)). Of 49 ratings, 33 were 0, 11 were 1, 4 were 2 and 1 was 3; none was a catastrophe. The Team 6 evaluator gave 9 of the 16 non-zero ratings.

| # | Issue (max severity) | Raised by | What changed | Still open |
|:---:|---|---|---|---|
| 1 | No food photos and no directions (3) | Teams 1, 16 | Walking directions (PR #61); labelled "Directions" and "Open in maps" on every place (PR #77) | Photos: the redesign went to the mascot and the flow instead |
| 2 | Nothing carries over between sessions; is the app better than random? (2) | Teams 6, 1, 5 | Accounts (i4-P6); bookmarks and history (PRs #69, #71); a confirmed choice in Group Mode | Saved preferences that skip questions; personalization (key story 6). The comparison with random picks is the v3 benchmark's P2 (3.5) |
| 3 | Back, undo and resume are confusing (2) | Team 6, Team 1, TA | Rooms ask before leaving | Solo undo and Home kept by decision |
| 4 | Users lose track of the current state (2) | Teams 6, 5 | The start sentence also reads the price range (i4-A23); group questions show "Question n · up to N"; the home screen has the wordmark (PR #77) | How many questions remain |
| 5 | The engine choice is not explained (2) | Team 6 | Settings offers two styles explained in one line each instead of engine names: Default ("We ask a few more questions…") and Quick picks ("We show a suggestion after fewer questions") (PR #89) | — |

Cosmetic issues from one evaluator each: price range (done, PR #59), a target location with a radius (now several areas, PRs #70, #72); the breakfast label after breakfast time, the recommended dish first in the menu, a "None" allergy option, opening hours and question images remain open.

## 6. Alpha & Beta Testing

The beta plan, with objectives, metrics, thresholds and bug handling, is [[Beta Testing Plan]] (2026-11-29). This section adds the alpha test, the telemetry and the beta results.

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

**Issues found.** Nothing was critical: no crash, and no allergen in any proposal (S2 passed for all four). Severities follow the [beta scale](Beta-Testing-Plan#53-severity-and-priority).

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

**Fixed before the beta: none.** The beta build (`c36c72b`) was merged the evening of the alpha, and the beta plan's thresholds stayed unchanged. Of these issues, only issue 9 was addressed after the beta: #85 fixed the reason's Korean wording, though not its sameness. Issues 1, 10 and 11 (specialty restaurants first) came up again in the beta (6.4, items 9, 3 and 6); the rest remain open as minor or cosmetic.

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
- **Participants:** four testers reported in the team's testing channel (B1–B4); 11 users, team members included, had an app session in Firebase Analytics. The number of out-of-class testers was not recorded (plan: 5).
- **Quantitative summary** (details in the [[Release Readiness Report]], Section 2): 0 crashes and 0 ANRs; p90 response time 392 ms; ≈ 8% of requests got no reply, about 160 of 213 on 12/8 and the rest on 12/12 (against < 2% ❌); 17 of 19 solo sessions reached a proposal, after a median of 5 questions and 19 s; completion 12% (against ≥ 50% ❌); 4 rooms created, none started.

**Feedback and triage.** Reports were triaged in the testing channel rather than in GitHub Issues; no survey results (ratings) were collected. The final build is `main` at `e1844f1`. Items 1, 2, 7 and 12 were addressed after the beta ([#84](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/84), [#83](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/83), [#85](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/85), [#87](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/87)); the engines were compared in [#88](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/88) and the default changed in [#89](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/89).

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
