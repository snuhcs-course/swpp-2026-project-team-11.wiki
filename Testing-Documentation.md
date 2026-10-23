# Testing Documentation

## Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-10-23 | Iteration 2: test responsibility and schedule; unit and integration testing plan and first results |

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

*To be completed in Iteration 3.* The tools are ready: the feature extraction benchmark (PR #13) and the engine benchmark with simulated users (PR #14, first run on the 2026-10-20 lunch menu). The frozen evaluation set and thresholds will be committed before the Iteration 3 results.

## 4. Acceptance Testing

*Plan to be completed in Iteration 3; results in Iteration 4.*

## 5. Alpha & Beta Testing

*To be completed in Iteration 5.*
