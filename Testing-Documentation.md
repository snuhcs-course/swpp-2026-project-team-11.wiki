# Testing Documentation

## Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-10-23 | Iteration 2: test responsibility and schedule; unit and integration testing plan and first results |
| 1.1 | 2026-11-06 | Iteration 3: human evaluation (i3-P21) plan, revisions, collection and final feature review results; user study moved to Iteration 4 |
| 1.2 | 2026-11-06 | Iteration 3: heuristic evaluation (Week 10) results and areas for improvement |
| 1.3 | 2026-11-06 | Iteration 3: acceptance testing plan for the in-class UAT on 2026-11-16, from the key stories presented at the TA meeting |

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

## 4. Acceptance Testing

In-class UAT on 2026-11-16: testers from other teams run key stories 1–6 on that day's live menu. The stories and their pass criteria are fixed in [Requirements & Specifications, Section 5.1](Requirements-&-Specifications#51-key-user-stories-for-uat).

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

*To be added after the UAT on 2026-11-16.*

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

## 6. Alpha & Beta Testing

*To be completed in Iteration 5.*
