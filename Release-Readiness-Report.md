# Release Readiness Report

Team 11 · Metchu!

This report evaluates the beta build against the [[Beta Testing Plan]] and the earlier test evidence in [[Testing Documentation]].

## 1. Executive Summary and Release Decision

**Evaluated build**

| Build | Details |
|---|---|
| Final build | `main` at **`e1844f1dffa95b68eb1bba5a9d3b51bb4e9bdc06`** (PR #89 merged, 2026-12-13); `team11-final.apk`, version 1.1 (versionCode 2), signed with the team's upload key |
| Beta build | The ONE Store build, version 1.1, from PR #82 (`c36c72b`), used by testers 2026-12-07 – 12-11 |
| Changes since the beta | Rejoining a room after the app closes (#83), KakaoTalk invites (#84), Korean reason wording (#85), no joining a room everyone left (#86), group result title (#87), v3 engine benchmark (#88), Settings → Recommendation style with the decision tree as Default (#89) |

The telemetry and beta feedback below come from the beta build. Section 4 gives the regression evidence that carries them to the final build.

**Results against the Beta Testing Plan**

| Area | Result |
|---|---|
| Stability (O4) | **Pass.** 0 crashes, 0 ANRs, crash-free users 100% |
| Response time | **Pass.** p50 124 ms, p90 392 ms over all requests (course: < 500 ms) |
| Request errors (O4) | **Fail.** ≈ 8% of requests got no reply, against < 2%. Almost all fell on one day (12/8) |
| Short conversation (O1, O2) | **Pass.** 89% of solo sessions reached a proposal; median 5 questions and 19 s; no question lost more than 11% of sessions |
| Acting on the proposal (O1) | **Fail.** 12% of sessions that reached a proposal opened directions or saved the restaurant, against ≥ 50% |
| Group mode (O3) | **Not measured.** 4 rooms were created and none was started |
| AI quality (plan 4.1) | Mixed: efficiency and drop-off pass; completion fails; LLM-written reasons in ≥ 94% of requests; the reason survey has no results |

**Release decision: a limited release, not a general release.**
- **Ready:** the final build is stable and fast. The solo conversation works for real users. All app defects found in the beta that broke a task are fixed and covered by tests.
- **Not ready:** two beta criteria failed, and group mode has no beta evidence at all.
  - The request failures point to the team server and its tunnel, not to the app.
  - The low completion may partly reflect the metric: most sessions ended with the app going to the background, which can mean the user simply went to eat.
- **Decision:** ship `e1844f1` as the course's final build and keep it available to the current closed audience (ONE Store listing and APK link). Do not promote it as a general release until the conditions in Section 5 are met.

**Main risks:**
- **Server availability:** a single team machine behind a free tunnel.
- **New default engine:** the final build asks with the decision tree, which real users have not tried. In simulation it needs a median of 9–11 questions, above the plan's 8.
- **Group mode:** not validated with real users.

## 2. Quantitative Telemetry Analysis

### 2.1 Sources and window

| Source | What it gives | Window used |
|---|---|---|
| Firebase Crashlytics | Crashes, ANRs, non-fatal reports | Last 7 days (2026-12-07 – 12-13); the last 30 days for context |
| Firebase Performance | Network response time and success rate per URL pattern; app start time | 2026-12-07 – 12-13 |
| Firebase Analytics | One event per feature use, `request_failed`, active users | 2026-12-07 – 12-12 |
| Server interaction log (`manage.py interaction_report`) | Solo steps, how sessions ended, room records | **2026-12-07 00:00 – 12-12 00:00 KST**, the official beta |

- The beta ran 2026-12-07 – 12-11 on the ONE Store build, version 1.1 (versionCode 2).
- **Engine during the beta:** the beta build asked with the RL engine by default. The final build (PR #89) uses the decision tree by default and offers RL as "Quick picks", so the solo figures below describe RL-default behaviour.
- The server log is cut exactly to the beta. The Firebase console only offers fixed ranges, so its windows run one or two days longer.
- `interaction_report` filters by UTC date and has no end date. The beta figures were produced by passing only events inside the KST window to the same report functions on the team server. The unfiltered run is kept with the evidence.
- Only release builds report to Firebase (see the [Beta Testing Plan, 3.1](Beta-Testing-Plan#31-sources)). Team members who use the store build are counted with the testers; neither source can tell them apart.
- **Sample size.**
  - 19 solo sessions on the server.
  - In Analytics, 11 users had an app session, 6 started a solo recommendation and 2 created a room.
  - Every rate below rests on a handful of people, so it is a signal, not a measurement.

**Evidence.** Console exports and captures are attached as recorded:
- Crashlytics: [crashes, 7 days](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/crashlytics-crashes-7d.png) · [ANRs, 7 days](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/crashlytics-anr-7d.png) · [30 days](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/crashlytics-30d.png) · [all issues, 30 days, no filter](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/crashlytics-30d-all-issues.png)
- Performance: [network p90](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/performance-network-p90.png) · [network detail p50](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/performance-network-detail-p50.png) · [app start p90](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/performance-app-start-p90.png) · [app start p50](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/performance-app-start-p50.png)
- Analytics: [events, 12/7 – 12/12](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/analytics-events-1207-1212.csv) · [overview, 11/15 – 12/12](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/firebase-overview-1115-1212.csv) · [`request_failed` per day](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/analytics-request-failed-1207-1212.png) · [`app_exception` per day](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/analytics-app-exception-1207-1212.png)
- Server: [`interaction_report` output, unfiltered and beta window](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/beta-telemetry/server-interaction-report-20261213.txt) (in Korean, as produced on the team server)

### 2.2 Results against the thresholds

**Course-required metrics**

| Metric | Threshold (course / Beta Testing Plan) | Measured in the beta | Result |
|---|---|---|---|
| ANR rate | < 1% / < 1% | **0 ANRs** (0%) | Pass |
| Crash reports | – / crash-free users ≥ 99% | **0 crashes, 0 non-fatal reports**; crash-free users **100%** | Pass |
| Response time | < 500 ms / p90 ≤ 3 s per endpoint | **p50 124 ms, p90 392 ms** over all requests (≈ 2,500 traced) | Pass (aggregate only, see 2.4) |
| Usage per feature | – | 26 feature events (Figure 1) | Reported |
| App-specific | at least one | Solo conversation length, drop-off, completion, room completion, reason failures (2.6) | Reported |

**Beta Testing Plan objectives**

| Objective | Criterion | Threshold | Measured | Result |
|---|---|---|---|---|
| O1 Solo decision | Sessions that reached a proposal | – | **17 of 19 (89%)** | – |
| | Median questions to the first proposal | ≤ 8 | **5** | Pass |
| | Median seconds to the first proposal | ≤ 60 s | **19.1 s** | Pass |
| | Completion: directions or bookmark, of sessions that reached a proposal | ≥ 50% | **2 of 17 (12%)** | **Fail** |
| O2 Drop-off | `drop(k)` wherever at least 10 sessions saw question k+1 | ≤ 15% | **max 11%** (k = 0) | Pass |
| | Sessions that ended before any proposal | ≤ 25% | **2 of 19 (11%)** | Pass |
| O3 Group mode | Room completion, timed-out answers, minutes to decision | ≥ 60%; ≤ 20%; ≤ 5 min | **No room was started** (4 created) | Not measurable |
| O4 Stability | Crash-free users; ANR rate | ≥ 99%; < 1% | 100%; 0% | Pass |
| | Request error rate | < 2% | **≈ 8%** | **Fail** |
| | p90, `POST /api/sessions/` and `/answer/` | ≤ 3 s each | 392 ms for all requests together | Not measured per endpoint |
| AI 4.1 | Median "find another" before leaving a proposal | ≤ 2 | **0** | Pass |
| | Reason generation failures | ≤ 10% | **1 final failure; at most 1 of 17 (≤ 6%)** | Pass (bound) |

### 2.3 Stability: crashes and ANRs

- **Beta window.** Crashlytics recorded no crash, no ANR and no non-fatal report for 12/7 – 12/13. Crash-free users and crash-free sessions are both 100%.
- **30-day view.** Crash-free users are 96.55% and crash-free sessions 98.81%.
  - Both figures come from a single event on version 1.0, in the week before the alpha: `RemoteServiceException$CrashedByAdbException – shell-induced crash`.
  - That exception is raised when a crash is forced from `adb shell`, not by app code. This is consistent with the Crashlytics check planned for the alpha rehearsal.
- **Unexplained `app_exception` events.** Analytics recorded 2 `app_exception` events from one user, both on 12/7.
  - Crashlytics has no crash, non-fatal report or ANR on that day. Its issue list, with every filter removed, holds only the November `adb` crash.
  - The reports therefore never reached Crashlytics, and we cannot tell whether they were crashes.
  - If they were, crash-free users would be 10 of 11 (91%) and would fail the 99% threshold. We report the Crashlytics figure as measured and list this event as a risk.

### 2.4 Responsiveness

**Response time**
- **No per-endpoint figures.** Custom URL patterns were not set up before the beta, so Firebase Performance grouped every request into one pattern, `<server host>/**`. Per-endpoint p90 for `POST /api/sessions/` and `POST /api/sessions/:id/answer/` (the O4 criteria) is therefore not available.
- **Aggregate.** Over ≈ 2,500 requests (the console rounds the count), **p50 is 124 ms and p90 is 392 ms**, and 99.89% of responses succeeded. This meets the course's 500 ms and the plan's 3 s.
  - Response times ranged from 90 ms to 1.10 s. Version 1.1 sent 98.1% of the samples.
  - The aggregate mixes cheap room polls with engine steps, so the engine endpoints alone may be slower.
  - **One slow period:** the daily p50 rose to about 0.85 s between 12/8 and 12/9 and was about 120 ms on the other days. This is the same day the requests with no reply peaked (below).
  - p90 is 74% lower and p50 13% lower than in the previous 7 days, which included the alpha.
- **User side.** The server log agrees that the conversation felt fast. The median time a tester took to answer a question was 1–4 s, and the first proposal came after a median of 19.1 s.
- **App start time:** p50 60 ms, p90 81 ms for version 1.1.

**Requests with no reply**
- **What is counted.** The app logs `request_failed` when a request gets no reply at all (a timeout or no network). Requests the app cancels itself are not counted.
- **Count.** There were **213** in 12/7 – 12/12, from 4 users (about 71 per active user).
- **Error rate.** (213 + 3) ÷ (≈ 2,500 + 213) ≈ **8%**, four times the plan's 2%.
  - The console rounds the traced count, and its window is one day longer, so the rate lies between 7.7% and 8.1%.
- **When they happened.** The failures fell on two days. On every other day there were none.
  - **12/8: about 160.** This is the same day as the slow period above.
  - **12/12: about 50,** after the beta ended.
  - These per-day figures are read from the Analytics chart; together they make 213.
- **Likely cause.** The failures came from a few phones on two days, and the server answered 99.89% of the requests that reached it. This points to an outage or slowdown of the tunnel or the team server on 12/8, not to a steady error rate. The server's own logs were not checked for that day.
- **Effect of 12/8 on the rate.** The other four beta days had no failures. The threshold is applied to the whole beta, so the criterion still fails: availability of the team server is the release risk.

### 2.5 Feature usage

[[images/beta-feature-usage.png]]

*Figure 1. Count of each feature event, and distinct users, 12/7 – 12/12.*

- **Solo mode carried the beta.** 32 solo starts and 222 answers came from 6 users.
  - "Start over" (`solo_home`, 24) is common.
  - Resuming a saved session (3) and revisiting a past question (0) are rare.
- **The result screen.** Menus were opened 8 times, directions and bookmarks twice each, and the map 0 times.
- **Group mode was barely used.**
  - Analytics: 3 rooms created, 8 joins, 1 vote, and no `room_start` or `room_decide`.
  - Server: 4 rooms were created in the beta and none was started. All 4 ended in the lobby, after 6 members left there.
- **Accounts.** 1 sign-up, 1 log-in, 2 Google sign-ins.
- **Counts differ slightly between sources.** Analytics counts 32 `solo_start` events and the server 19 sessions. Most of the gap is 12/12, which the Analytics window includes and the server's beta window leaves out (the unfiltered server run, to 12/13, has 34 sessions).

[[images/beta-daily-active-users.png]]

*Figure 2. Daily active users of release builds. The beta (blue) peaked at 6 on its first day.*

### 2.6 App-specific metrics

**Solo conversation (O1, O2)**

[[images/beta-solo-session-length.png]]

*Figure 3. Number of solo sessions still on a question after k answers. Sessions continue past the first proposal when the user asks for another dish.*

- **Short conversations.** 17 of 19 sessions (89%) reached a proposal. The median was 5 questions and 19.1 s, well inside the plan's 8 questions and 60 s.
- **Drop-off is low early on.**
  - 2 sessions ended on the first question and 1 on the second. No other question with at least 10 views lost anyone.
  - The questions with the highest end rates, `q:nutty` and `q:rice`, ended 1 of 4 sessions each. That is too few to single them out.
- **Answer speed.** The median time per answer is 1–4 s and falls as the conversation goes on. Two long sessions paused for 26–32 s at the 16th and 17th questions.
- **"Recommend now"** was used in 4 sessions, after a median of 3.5 answers.
- **Completion is the weak point.**
  - Only 2 of the 17 sessions that reached a proposal (12%) went on to directions or a bookmark.
  - 11 of 17 (65%) ended on a proposal without asking for another dish (median "find another" = 0).
  - How sessions ended: the app went to the **background** 10 times, **home** 6, accepted 2, no signal 1.
  - The log cannot say whether these users were satisfied and simply walked to a cafeteria they already knew, or gave up. The completion criterion assumes an in-app action that campus users may not need.

**Group mode (O3).** No room was started during the beta, so room completion, timed-out answers and room duration have no beta data.
- After the beta (12/12 – 12/13), 3 rooms were started and 1 was decided. These are outside the window and are not used for the verdict.

**AI reason generation (AI 4.1).**
- The server logged 3 failed reason attempts, all on 12/9. Two requests failed on the first attempt; one of them also failed on the retry and fell back to the template reason. So **1 request ended in a template**, and the user still saw a reason.
- The server keeps no HTTP access log, so the exact number of reason requests is unknown.
- The app requests a reason each time it shows a new proposal, so the 17 sessions that reached a proposal sent at least 17 requests. The final failure rate is therefore at most 1 in 17 (≤ 6%), within the plan's 10%.
- The server made 23 model calls in the beta window. Retries and caching mean this is not the app's request count.

### 2.7 Limitations

- **Few users:** 19 solo sessions and no started room. One person's habits can move any rate by tens of points.
- **No per-endpoint latency:** URL patterns were not configured before the beta.
- **No reason-request count:** no HTTP access log on the team server, so the reason failure rate is a bound.
- **Two unclassified `app_exception` events** on 12/7 (2.3).
- **Windows differ:** Firebase windows run one or two days longer than the server's exact beta window; figures are not adjusted for it.

## 3. App-Specific AI Quality Evaluation

### 3.1 AI features and what was measured

| AI feature | In the beta build | In the final build | Evidence |
|---|---|---|---|
| Personal question policy | RL `personal.53.3`, the default | "Quick picks" | Beta server log; v3 benchmark (#88) |
| Decision-tree engine | Selectable in the Developer menu | **Default** (#89) | v3 benchmark (#88) |
| Group engine | One shared question per round | Same | Group v3 benchmark (#88); no beta rooms |
| Recommendation reason (LLM, template fallback) | English trait keys in the Korean prompt | Korean trait words (#85) | Server warnings; tester report |
| Menu feature extraction (LLM, offline) | 53-feature v3 data | Same | Human review on the earlier v2 data only ([[Testing Documentation]] §3.5) |

The thresholds below were fixed before the beta ([Beta Testing Plan, 4.1](Beta-Testing-Plan#41-quality-dimensions-and-thresholds)) and before the benchmark run (`PLAN.md`, committed in `9542fd2`). None was changed after the results.

### 3.2 Beta results (real users)

| Feature | Dimension | Measure | Threshold | Result |
|---|---|---|---|---|
| Personal policy | Efficiency | Median questions to the first proposal | ≤ 8 | **5** ✅ |
| Personal policy | Question quality | No question with drop > 15% (≥ 10 views) | Pass / fail | **Pass** (max 11%) ✅ |
| Personal policy | Proposal ranking | Median "find another" before leaving a proposal | ≤ 2 | **0** ✅ |
| Personal policy | Proposal quality | Completion among sessions that reached a proposal | ≥ 50% | **12%** (2 of 17) ❌ |
| Group engine | Decision quality | Room completion; agreeing members | ≥ 60%; median ≥ 50% | No room was started: not measured |
| Reason | Availability | Requests whose LLM attempts all failed | ≤ 10% | **≤ 6%** (1 of at least 17) ✅ |
| Reason | Perceived relevance | Survey, "The reason matched my answers" | Mean ≥ 3.5 | No survey results were available: not measured |

- **Engine split.** The plan reports engines separately and the decision tree only with at least 10 sessions. The server report does not split sessions by engine, and the decision tree could only be picked in the Developer menu. So the figures above are treated as RL results; no decision-tree result is reported.
- **What the low completion means.**
  - 11 of the 17 sessions that reached a proposal ended there without asking for another dish.
  - 10 sessions ended with the app going to the background.
  - The log cannot tell a satisfied user who walked to a known cafeteria from one who gave up. Completion counts only in-app actions (directions, bookmark), which campus regulars may not need.
- **Question quality.** No question passed the drop threshold, but the testers named two weaknesses:
  - "The questions feel similar every time" (B1).
  - Two broth questions that read like duplicates (B2). They are distinct features, the amount of broth and a dish boiled in its broth, but the wording does not show it.

### 3.3 Offline benchmark (simulated users, v3, 2026-12-08, #88)

200 scenarios × 2 engines × 3 repeats = 1,200 sessions on the live 12/08 menus; 0 engine and 0 simulated-user errors. Criteria P1–P5 were frozen before the run.

| Situation | Engine | P1 first pick ≥ 50% | P3 median questions ≤ 8 | P4 success ≥ 70% | P5 step p95 ≤ 1 s |
|---|---|---|---|---|---|
| `in_menu` | Decision tree | 36.0% ❌ | 11 ❌ | 28.7% ❌ | 35 ms ✅ |
| `in_menu` | RL | 17.3% ❌ | 7 ✅ | 20.7% ❌ | 227 ms ✅ |
| `multiple` | Decision tree | 14.7% ❌ | 9 ❌ | 18.7% ❌ | 35 ms ✅ |
| `multiple` | RL | 10.0% ❌ | 6 ✅ | 8.7% ❌ | 227 ms ✅ |
| `close_alternative` | Decision tree | 12.0% ❌ | 10 ❌ | 53.3% ❌ | 34 ms ✅ |
| `close_alternative` | RL | 2.7% ❌ | 7 ✅ | 30.0% ❌ | 242 ms ✅ |

- **Neither engine meets the acceptance criteria (P1, P2, P4) in any judged situation.**
- **RL is shorter:** it reaches a proposal with about 30% fewer questions and is the only engine within 8.
- **The decision tree picks better:** its first pick is significantly better in `in_menu` (+18.7 points) and `close_alternative` (+9.3). The default-engine rule fixed before the run therefore chose the decision tree, which #89 shipped. RL stays available as "Quick picks".
- **Why proposals fail:** most failures follow uncertain answers. With no blurred answers, the decision tree's first pick in `in_menu` is 70.6%.
- **Group engine:** 144 cases on 12/08 lunch.
  - It asks 20 questions per group, against 50–54 when members answer separately.
  - It meets the Iteration 4 criteria in 4 of 6 member-type × situation cells. `similar` misses with LLM members by .0001 and .001; `conflict` misses with oracle members.

### 3.4 How beta and benchmark relate

- **Agreement on length.** In the beta, RL reached a proposal after a median of 5 questions; in simulation, 6–7. The beta's short conversations are consistent with the simulation.
- **Agreement on acceptance.** Real completion was low (12%), and so was simulated success. Both suggest that proposal quality, not the conversation's length, is the weak point.
- **Risk for the final build.** Its default, the decision tree, asked a median of 9–11 questions in simulation, above the beta's 8-question threshold, and real users have not tried it. Shorter conversations were a strength of the beta; a follow-up beta must check that the new default keeps them (Section 5).

### 3.5 Reasons and data

- **Reason availability.** Three LLM attempts failed, all on 12/9. One request fell back to the template reason, so the user still saw a reason.
- **Reason wording.** A tester's reason read "한식이고 쫄깃한 식나라서 골랐어요": the model had been given English trait keys and translated them itself. #85 gives it the Korean trait words. Live reasons were not regenerated after the fix, since that is a paid call.
- **Menu data.** Two beta reports point to the candidate data rather than the engines:
  - A lunch-special menu shown for dinner.
  - An oden bar ranked above chicken restaurants for 양념치킨.
- **Feature extraction.** It was last reviewed by people on the v2 data (98.2%) and not re-reviewed on v3.

## 4. Defects, Regression Evidence, and Test Readiness

### 4.1 Defects found during the beta

Severity follows the [Beta Testing Plan, 5.3](Beta-Testing-Plan#53-severity-and-priority). Tester feedback is listed in full in [[Testing Documentation]] §6.4; this table keeps the defects and adds those the team and telemetry found.

| Defect | Found by | Severity | Status in `e1844f1` | Regression evidence |
|---|---|---|---|---|
| A member who closed the app during a room could not get back in | Tester B1 | major | **Fixed (#83).** An explicit Leave stays final, by design | 6 new `GroupViewModelTest` cases. A review follow-up keeps a decided or stale room from being entered, with 2 tests that fail without it |
| An invite could not open the app | Tester B1 | minor | **Fixed (#84)** | `EntryTest` case. On a phone (12/9), a real KakaoTalk invite sent from an upload-key build opened the join screen with the code |
| Garbled trait words in Korean reasons | Tester B3; the team | minor | **Fixed (#85)** | Tests check the Korean prompt's trait words and questions. Live wording not re-checked (paid call) |
| A room everyone had left could still be joined | The team (12/9) | major | **Fixed (#86)** | `test_nobody_joins_a_room_everyone_has_left` fails without the fix |
| The group result's title sat 20 dp left of centre | Tester B1 (screenshot) | cosmetic | **Fixed (#87)** | `MapBarLayoutTest` fails without the fix; 110 instrumented tests passed on the PR |
| Requests with no reply, ≈ 160 on 12/8 | Telemetry | major | **Open.** The app is unchanged; the cause is on the server or tunnel side and was not traced | – |
| 2 `app_exception` events on 12/7 with no Crashlytics report | Telemetry | unknown | **Open.** Cannot be classified | – |
| A lunch-special menu shown for dinner | Tester B2 | minor | Open, not investigated | – |
| An oden bar ranked above chicken restaurants for 양념치킨 | Tester B3 | minor | Open | – |
| Two broth questions read as duplicates | Tester B2 | minor | Open (wording) | – |

- **No critical defect** was found: no crash, no ANR, no allergen in a proposal.
- **Open defects:** every defect that blocked a task is fixed. Of the 5 still open, one is major (the server outage) and one cannot be classified yet (the `app_exception` events).
- **Process gap.** The plan said every report would be copied into GitHub Issues with a severity label. That was not done. Reports were triaged in the testing channel and recorded in Testing Documentation §6.4 instead. Each fix PR names the report it fixes.

### 4.2 Regression evidence on the final build

| Suite | Commit | Result |
|---|---|---|
| Backend (`pytest backend`, sqlite) | `e1844f1` | 842 passed, 1 failed, 174 subtests passed (Windows 11, Python 3.13, PyTorch 2.14 CPU). The failure is a test that leaves a CSV open, which Windows cannot delete (`test_feature_benchmark.py`, WinError 32); it is not an app defect. The #89 author's run of the same suite passed 843 of 843 |
| Android JVM (`testDebugUnitTest`) | `e1844f1` | 295 passed, 0 failed |
| Android on device (`connectedDebugAndroidTest`) | `82cdde3` (#87), 12/9 | 110 passed, 0 failed |
| Android on device, focused | `44a458c` (#89) | 8 recommendation-style tests passed (author's run) |
| Release build | `e1844f1` | Built, signed with the upload key and checked: package, version, Firebase configuration and the KakaoTalk scheme are present |

- **Fixes carry their own tests.** Each beta fix that could be reproduced in a test has one that fails without the fix (#83 follow-up, #86, #87).
- **Coverage.** It was last measured on `c36c72b`, the beta build: server 95% of 9,146 statements; Android View 83.6%, Model 85.8%, ViewModels 84.8–89.7% ([[Testing Documentation]] §2.2). The changes since then are small and each added tests; coverage was not re-measured on `e1844f1`.

### 4.3 Test readiness

- **Not run on the final commit:** the full on-device suite. Its last full run was on #87's branch, before #84 and #89 changed the main activity and the settings.
- **Known coverage gaps:**
  - The RL engine is at 88.2%: `rl/benchmark.py` has no test.
  - `FirebaseTelemetry` and `GoogleSignIn` are checked only on devices.
- **Missing measurements:**
  - Per-endpoint latency: Firebase URL patterns were not set up.
  - The number of reason requests: the team server keeps no access log.
- **Never used by testers:**
  - The final build's default engine (the decision tree).
  - Group mode beyond the lobby.

## 5. Final Readiness Assessment and Hypothetical Action Plan

### 5.1 Readiness by area

| Area | Readiness | Basis |
|---|---|---|
| Stability | Ready | 0 crashes and 0 ANRs in the beta; fixes tested |
| App performance | Ready | p90 392 ms, app start p90 81 ms |
| Solo recommendation flow | Ready, with a caveat | Short conversations and low drop-off with RL. The decision tree, now the default, is untested with real users |
| Proposal quality | Not ready | 12% completion in the beta; acceptance criteria failed in the benchmark |
| Group mode | Not validated | No room started in the beta; the benchmark meets 4 of 6 cells |
| Server operations | Not ready | ≈ 8% of requests got no reply, almost all on one day; one machine behind a free tunnel |
| Store release | Partly ready | ONE Store has 1.1 without KakaoTalk invites; recipients need a store update (versionCode 3 with the Kakao key) to open an invite |

**Assessment:** the app is ready as the course's final build and for continued use by a small closed audience. It is not ready for a general release. The blockers are operational availability, proposal quality, and validation of the new default engine and of group mode, not crashes or app performance.

### 5.2 Hypothetical action plan

If the project continued, the next three weeks would be:

| # | Action | Addresses | Done when |
|---|---|---|---|
| 1 | Host the server on a managed instance with uptime alerts. Keep an HTTP access log. Set Firebase custom URL patterns for each endpoint | Request errors; missing per-endpoint latency and reason counts | Error rate < 2% over a week; p90 per endpoint ≤ 3 s |
| 2 | Run a one-week follow-up beta on `e1844f1`, with the engine logged per session and at least 10 sessions per style | The untested decision-tree default | Median questions ≤ 8 with the decision tree, or switch the default back to "Quick picks" |
| 3 | Add an explicit "I'll eat this" action on the result, and count it with directions and bookmarks | Completion that cannot be read from the log | Completion is measurable; ≥ 50% of sessions that reach a proposal |
| 4 | Hold two supervised group sessions of 3–4 people each | Group mode with no beta evidence | Room completion ≥ 60%; timeouts ≤ 20%; ≤ 5 min to decide |
| 5 | Fix candidate data: limit menu items to their meal time, rank specialty restaurants first, reword the two broth questions | Open minor defects; tester requests | The beta reports no longer reproduce; benchmark rerun with frozen criteria |
| 6 | Ship versionCode 3 to ONE Store with the Kakao key | Invites that do not open the store build | Invites open the store build on a recipient's phone |
| 7 | Run the planned end-of-beta survey | Reason relevance not measured | Mean ≥ 3.5 for "The reason matched my answers" |
| 8 | Run the full on-device suite and coverage on the release commit, as a release gate | Test readiness gaps | All suites pass on the exact release commit |

**Conditions for a general release:** actions 1–4 meet their targets, and no open defect is major or critical.
