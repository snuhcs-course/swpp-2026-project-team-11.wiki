# Release Readiness Report

Team 11 · Metchu!

This report evaluates the beta build against the [[Beta Testing Plan]] and the earlier test evidence in [[Testing Documentation]].

## 1. Executive Summary and Release Decision

| Build | Details |
|---|---|
| Final build | `main` at **`e1844f1dffa95b68eb1bba5a9d3b51bb4e9bdc06`** (PR #89 merged, 2026-12-13); `team11-final.apk`, version 1.1 (versionCode 2), signed with the team's upload key |
| Beta build | The ONE Store build, version 1.1, from PR #82 (`c36c72b`), used by testers 2026-12-07 – 12-11 |
| Changes since the beta | Rejoining a room after the app closes (#83), KakaoTalk invites (#84), Korean reason wording (#85), no joining a room everyone left (#86), group result title (#87), v3 engine benchmark (#88), Settings → Recommendation style with the decision tree as Default (#89) |

- **Beta period:** 2026-12-07 – 12-11, on testers' own phones.
- **Testers:** 4 in-class testers left feedback in the course's `#testing-team11` channel (B1–B4). The number of external (out-of-class) testers was not recorded; the plan targeted 5. Firebase saw 11 users with an app session in release builds, team members included.
- Telemetry and feedback come from the beta build (`c36c72b`); Section 4 lists what changed since and how the final build was tested.

| Area | Result |
|---|---|
| Stability (O4) | **Pass.** 0 crashes, 0 ANRs, crash-free users 100% |
| Response time | **Pass.** p50 124 ms, p90 392 ms over all requests (course: < 500 ms) |
| Request errors (O4) | **Fail.** ≈ 8% of requests got no reply, against < 2%: about 160 on 12/8 and 50 on 12/12 |
| Short conversation (O1, O2) | **Pass.** 89% of solo sessions reached a proposal; median 5 questions and 19 s; drop-off at most 11% at any step |
| Acting on the proposal (O1) | **Fail.** 12% of sessions that reached a proposal opened directions or saved the restaurant, against ≥ 50% |
| Group mode (O3) | **Not measured.** 4 rooms were created and none was started |
| AI quality (plan 4.1) | Mixed: efficiency and drop-off pass; completion fails; LLM-written reasons in ≥ 94% of requests; the reason survey has no results |

**Release decision: Conditional Go, as a limited release.** Ship `e1844f1` as the course's final build through the APK link, for the current closed audience. The ONE Store listing keeps the beta build until versionCode 3 is uploaded (action 6). Do not promote it as a general release until the conditions in Section 5 are met.
- **Ready:** the build is stable and fast, the solo conversation works for real users, and every tester-reported defect that broke a task is fixed and covered by tests.
- **Not ready:** two beta criteria failed and group mode has no beta evidence. The request failures point to the team server and its tunnel, not the app. The low completion may partly reflect the metric: most sessions ended with the app going to the background, which can mean the user simply went to eat.

**Main risks**
- **Server availability:** one team machine behind a free tunnel.
- **New default engine:** the final build uses the decision tree by default, which beta users did not use. In simulation it needs a median of 9–11 questions, above the plan's 8.
- **Group mode:** not validated with real users.

## 2. Quantitative Telemetry Analysis

### 2.1 Sources and window

| Source | What it gives | Window used |
|---|---|---|
| Firebase Crashlytics | Crashes, ANRs, non-fatal reports | Last 7 days (2026-12-07 – 12-13); the last 30 days for context |
| Firebase Performance | Network response time and success rate per URL pattern; app start time | 2026-12-07 – 12-13 |
| Firebase Analytics | One event per feature use, `request_failed`, active users | 2026-12-07 – 12-12 |
| Server interaction log (`manage.py interaction_report`) | Solo steps, how sessions ended, room records | **2026-12-07 00:00 – 12-12 00:00 KST**, the official beta |

- **Engine during the beta:** RL was the default. The final build uses the decision tree by default (PR #89), so the solo figures describe RL.
- **Windows:** the server log is cut exactly to the beta (KST). The Firebase console only offers fixed ranges, so its windows run one or two days longer; figures are not adjusted.
- **Definitions** are those of the [Beta Testing Plan, 3.2](Beta-Testing-Plan#32-metrics). Deviations: latency is over all requests, not per endpoint (2.4); the error rate also counts failed requests in its denominator (2.4); "find another" is counted on sessions that left a proposal (3.2).
- **Who is counted:** only release builds report to Firebase ([Beta Testing Plan, 3.1](Beta-Testing-Plan#31-sources)). Team members using the store build are counted with the testers.
- **Sample size:** 19 solo sessions on the server; in Analytics, 11 users with an app session, 6 who started a solo recommendation and 2 who created a room. With samples this small the rates are indicative only: one session moves a solo rate by about 5 points.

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
| Usage per feature | – | Counts for all 26 feature events; 18 were used (Figure 1) | Reported |
| App-specific | at least one | Solo conversation length, drop-off, completion, room completion, reason failures (2.6) | Reported |

**Beta Testing Plan objectives** (the AI quality criteria are in 3.2)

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

### 2.3 Stability

- **Beta window:** Crashlytics recorded no crash, ANR or non-fatal report for 12/7 – 12/13; crash-free users and sessions are 100%.
- **30 days:** crash-free users 96.55%, from a single event on version 1.0 before the alpha: a crash forced from `adb shell` (consistent with the planned Crashlytics check), not app code.
- **Unexplained events:** Analytics recorded 2 `app_exception` events from one user on 12/7 that never reached Crashlytics. If they were crashes, crash-free users would be 10 of 11 (91%), below 99%. We report the Crashlytics figure and list this as an open risk.

### 2.4 Responsiveness

- **Response time:** over ≈ 2,500 traced requests, **p50 124 ms and p90 392 ms**, with 99.89% of responses successful, inside the course's 500 ms and the plan's 3 s. The daily p50 rose to about 0.85 s on 12/8–12/9 and stayed near 120 ms otherwise. App start: p50 60 ms, p90 81 ms.
- **No per-endpoint figures:** custom URL patterns were not set up before the beta, so Firebase grouped every request into one pattern. The aggregate mixes cheap room polls with engine steps, so engine steps alone may be slower.
- **Requests with no reply:** the app logs `request_failed` when a request times out or has no network. There were **213** in 12/7 – 12/12, from 4 users, which gives an error rate of (213 + 3 failed traces) ÷ (≈ 2,500 + 213) ≈ **8%** (7.8–8.1% with the console's rounding), against < 2%. The plan divides by traced requests only (≈ 8.6%); failed requests have no trace, so we add them to the denominator. The criterion fails either way.
  - About 160 fell on 12/8, the day of the slow period, and about 50 on 12/12, after the beta; no other day had any.
  - The server answered 99.89% of the requests that reached it, which points to an outage of the tunnel or the team server on 12/8 rather than a steady error rate. The server's logs for that day were not checked.

### 2.5 Feature usage

[[images/beta-feature-usage.png]]

*Figure 1. Count of each feature event, and distinct users, 12/7 – 12/12.*

- **Solo mode carried the beta:** 32 solo starts and 222 answers from 6 users. Leaving for Home (`solo_home`, 24) is common; resuming a session (3) and revisiting a question (0) are rare.
- **Result screen:** menus opened 8 times, directions and bookmarks twice each, the map 0 times.
- **Group mode was barely used:** 4 rooms were created in the beta window (3 in Analytics) and none was started; all ended in the lobby. The 8 `room_answer` events and 1 vote in Figure 1 come from rooms started on 12/12, after the server's window.
- **Accounts:** 1 sign-up, 1 log-in, 2 Google sign-ins.
- Analytics counts 32 `solo_start` events against the server's 19 sessions; most of the gap is 12/12, inside the Analytics window but outside the server's.

[[images/beta-daily-active-users.png]]

*Figure 2. Daily active users of release builds. The beta (blue) peaked at 6 on its first day.*

### 2.6 App-specific metrics

[[images/beta-solo-session-length.png]]

*Figure 3. Number of solo sessions still on a question after k answers. Sessions continue past the first proposal when the user asks for another dish.*

- **Short conversations:** 17 of 19 sessions reached a proposal, after a median of 5 questions and 19.1 s. Testers took a median of 1–4 s per answer.
- **Low drop-off:** 2 sessions ended on the first question and 1 on the second; no later step seen by at least 10 sessions lost anyone. By question, the most-shown were q:korean (1 of 17 ended, 6%) and q:chewy (1 of 14, 7%).
- **"Recommend now"** was used in 4 sessions, after a median of 3.5 answers.
- **Completion is the weak point:** only 2 of 17 sessions with a proposal (2 of all 19 started) went on to directions or a bookmark. 11 ended on a proposal without accepting it, after a median of 0 "find another" presses. How sessions ended: app sent to the background 10, back to Home 6, accepted 2, no signal 1. The log cannot tell a satisfied user who walked to a cafeteria they knew from one who gave up.
- **Group mode (O3):** no room was started in the beta window, so it has no data. After the beta (12/12 – 12/13) 3 rooms were started and 1 decided; they are not used for the verdict.

### 2.7 Limitations

- **Few users:** 19 solo sessions and no started room; one person can move any rate by tens of points.
- **Missing measurements:** no per-endpoint latency (no URL patterns), no count of reason requests (no HTTP access log on the server), no survey results.
- **Two unclassified `app_exception` events** (2.3).
- **Windows differ** by one or two days between Firebase and the server log.
- **Short window:** five days, one of them (12/8) dominated by an outage.
- **Not done:** the plan's comparison of real answer distributions with the simulator's assumptions (plan 4.3).

### 2.8 Unplanned findings

These were not among the planned measurements:
- request failures concentrated on two days (12/8 and 12/12), and the missing per-endpoint URL patterns (2.4);
- 2 `app_exception` events that never reached Crashlytics (2.3);
- "app sent to the background" as the most common way a session ended (2.6);
- 4 rooms created and none started (2.5);
- a room everyone had left could still be joined, found by the team ([#86](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/86));
- candidate-data problems reported by testers B2 and B3 (3.2).

## 3. App-Specific AI Quality Evaluation

### 3.1 AI features and evidence

| AI feature | In the beta build | In the final build | Evidence |
|---|---|---|---|
| Personal question policy | RL `personal.53.3`, the default | "Quick picks" | Beta server log; v3 benchmark (#88) |
| Decision-tree engine | Selectable in the Developer menu | **Default** (#89) | v3 benchmark (#88) |
| Group engine | One shared question per round | Same | Group v3 benchmark (#88); no beta rooms |
| Recommendation reason (LLM, template fallback) | English trait keys in the Korean prompt | Korean trait words (#85) | Server warnings; tester report |
| Menu feature extraction (LLM, offline) | 53-feature v3 data | Same | Human review on the earlier v2 data only ([[Testing Documentation]] §3.1) |

The thresholds below were fixed before the beta ([Beta Testing Plan, 4.1](Beta-Testing-Plan#41-quality-dimensions-and-thresholds)) and before the benchmark run (`PLAN.md`, `9542fd2`). None was changed after the results.

### 3.2 Beta results (real users)

| Feature | Dimension | Measure | Threshold | Result |
|---|---|---|---|---|
| Personal policy | Efficiency | Median questions to the first proposal | ≤ 8 | **5** ✅ |
| Personal policy | Question quality | No question with drop > 15% (≥ 10 views) | Pass / fail | **Pass**: q:korean 6% (17 shown), q:chewy 7% (14); q:nutty and q:rice 25%, but shown only 4 times each ✅ |
| Personal policy | Proposal ranking | Median "find another" presses before completion | ≤ 2 | **0** over the 11 sessions that left a proposal (substitute: only 2 sessions completed) ✅ |
| Personal policy | Proposal quality | Completion among sessions that reached a proposal | ≥ 50% | **12%** (2 of 17) ❌ |
| Group engine | Decision quality | Room completion; agreeing members | ≥ 60%; median ≥ 50% | No room was started: not measured |
| Reason | Availability | Requests whose LLM attempts all failed | ≤ 10% | **≤ 6%** (1 of at least 17) ✅ |
| Reason | Perceived relevance | Survey, "The reason matched my answers" | Mean ≥ 3.5 | No survey results were available: not measured |

- **Engine split:** all figures are RL's (2.1); the decision tree could only be picked in the Developer menu, short of the plan's 10 sessions.
- **Reasons:** 3 LLM attempts failed, all on 12/9; one request fell back to the template, so the user still saw a reason. The bound of 6% assumes at least one reason request per session that reached a proposal.
- **Failure modes reported by testers:** questions that "feel similar every time" (B1); two broth questions that read as duplicates though they are distinct features (B2); a garbled Korean reason, because the model got English trait keys (B3, fixed in #85).
- **Successes:** testers liked the idea and the small UI details; B3 used the app regularly and B2 would use it once released ([[Testing Documentation]] §6.4). In the alpha, testers liked "Recommend now" and the unexpected dishes it found (§6.2).
- **Candidate data, not the engines:** a lunch-special menu shown for dinner (B2), and an oden bar ranked above chicken restaurants for 양념치킨 (B3).

### 3.3 Offline benchmark (simulated users, v3, 2026-12-08, #88)

200 scenarios × 2 engines × 3 repeats = 1,200 sessions on the live 12/08 menus; 0 engine and 0 simulated-user errors. Criteria P1–P5 were frozen before the run. P2 (exact first pick ≥ 15 points above the baselines) failed in every row and is left out of the table; `not_in_menu` is reported, not judged. Full plan and results: [[Testing Documentation]] §3.5.

| Situation | Engine | P1 first pick ≥ 50% | P3 median questions ≤ 8 | P4 success ≥ 70% | P5 step p95 ≤ 1 s |
|---|---|---|---|---|---|
| `in_menu` | Decision tree | 36.0% ❌ | 11 ❌ | 28.7% ❌ | 35 ms ✅ |
| `in_menu` | RL | 17.3% ❌ | 7 ✅ | 20.7% ❌ | 227 ms ✅ |
| `multiple` | Decision tree | 14.7% ❌ | 9 ❌ | 18.7% ❌ | 35 ms ✅ |
| `multiple` | RL | 10.0% ❌ | 6 ✅ | 8.7% ❌ | 227 ms ✅ |
| `close_alternative` | Decision tree | 12.0% ❌ | 10 ❌ | 53.3% ❌ | 34 ms ✅ |
| `close_alternative` | RL | 2.7% ❌ | 7 ✅ | 30.0% ❌ | 242 ms ✅ |

- **Neither engine meets the acceptance criteria in any judged situation.** RL reaches a proposal with about 30% fewer questions and is the only engine within 8; the decision tree's first pick is significantly better in `in_menu` (+18.7 points) and `close_alternative` (+9.3). The default-engine rule fixed before the run therefore chose the decision tree, which #89 shipped; RL stays as "Quick picks".
- **Why proposals fail:** mostly a wrong belief after an uncertain answer. With fully certain users, the decision tree's first pick in `in_menu` is 70.6%.
- **Group engine:** asks 20 questions per group against 50–54 for separate sessions, and meets the Iteration 4 criteria in 4 of 6 member-type × situation cells. With LLM members, `similar` misses criterion 2 by .0001 and criterion 3 by .001 (regret per member); with oracle members, `conflict` misses criterion 4.

### 3.4 Assessment

- **Beta and benchmark agree:** RL's conversations were short in both (median 5 questions in the beta, 6–7 in simulation), and acceptance was low in both (12% completion; simulated first picks under 50%). Proposal quality, not length, is the weak point.
- **Reliable enough for a limited release:** the AI features never block the user (a failed reason falls back to a template, every proposal passes the allergy filter first), and the conversation is short. They are not yet reliable enough to promise a good first pick.
- **Risk for the final build:** its default, the decision tree, asked a median of 9–11 questions in simulation and was not used in the beta. A follow-up beta must check that it keeps conversations short (Section 5).

## 4. Defects, Regression Evidence, and Test Readiness

### 4.1 Defects

Severity follows the [Beta Testing Plan, 5.3](Beta-Testing-Plan#53-severity-and-priority). All tester feedback is in [[Testing Documentation]] §6.4; this table keeps the defects and adds those found by the team, telemetry and the UAT.

| Defect | Found by | Severity | Status in `e1844f1` | Regression evidence |
|---|---|---|---|---|
| A member who closed the app during a room could not get back in | Tester B1 | major | **Fixed ([#83](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/83))** for a member who closed the app. A member who pressed Leave still cannot rejoin, by design | 6 new `GroupViewModelTest` cases, and 2 more for a decided or stale room after review |
| An invite could not open the app | Tester B1 | minor | **Fixed ([#84](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/84))** | `EntryTest` case. On a phone (12/9), a real KakaoTalk invite sent from an upload-key build opened the join screen with the code |
| Garbled trait words in Korean reasons | Tester B3; the team | minor | **Fixed ([#85](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/85))** | Tests check the Korean prompt's trait words and questions. Live wording not re-checked (paid call) |
| A room everyone had left could still be joined | The team (12/9) | major | **Fixed ([#86](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/86))** | `test_nobody_joins_a_room_everyone_has_left` fails without the fix |
| The group result's title sat 20 dp left of centre | Tester B1 (screenshot) | cosmetic | **Fixed ([#87](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/87))** | `MapBarLayoutTest` fails without the fix; 110 instrumented tests passed on the PR |
| Requests with no reply, ≈ 160 on 12/8 | Telemetry | major | **Open.** The app is unchanged; the cause is on the server or tunnel side and was not traced | – |
| 2 `app_exception` events on 12/7 with no Crashlytics report | Telemetry | unknown | **Open.** Cannot be classified | – |
| A lunch-special menu shown for dinner | Tester B2 | minor: one menu row, with the correct menus shown beside it | Open, not investigated | – |
| Alpha (11/30): 10 issues, 8 minor and 2 cosmetic (an unlabelled "+", progress, near-identical menus, …) | Testers T1–T4 | minor, cosmetic | Open or by design; none fixed before the beta ([[Testing Documentation]] §6.2) | – |
| An oden bar ranked above chicken restaurants for 양념치킨 | Tester B3 | minor | Open | – |
| Two broth questions read as duplicates | Tester B2 | minor | Open (wording) | – |
| All-19-allergen boundary: 생선구이 with mackerel chosen; 꽃게탕 in a room with crab chosen (member not recorded) | UAT cycle 2 (11/23) | – | **Not a defect.** Rechecked after the beta: neither case reproduced; both came from the tester's allergy settings | Recheck by the team |

- **No critical defect was confirmed:** no crash, no ANR, and no allergen reported in an alpha or beta proposal. The two UAT cycle 2 allergy rejections turned out to be a tester's settings error.
- **Every tester-reported defect that blocked a task is fixed.** Of the open items, one is major (the 12/8 outage) and one cannot be classified yet (the `app_exception` events).
- **Release blockers:** none for the limited release. For a general release, the open major defect (request failures) blocks.
- **Process gap:** the plan said every report would be copied into GitHub Issues with a severity label. Instead, reports were triaged in the testing channel and recorded in Testing Documentation §6.4, and each fix PR names the report it fixes. Every fix PR was approved by a second member; no reporter confirmed a fix in a shipped build, because the store build was not updated.

### 4.2 Regression evidence on the final build

| Suite | Commit | Result |
|---|---|---|
| Backend (`pytest backend`) | `e1844f1` | **843 passed, 0 failed** (+175 subtests); macOS, Python 3.13.17, PyTorch 2.14 CPU, 2026-12-13. An earlier Windows run hit a file-lock error in one test (WinError 32), not a code defect |
| Android JVM (`testDebugUnitTest`) | `e1844f1` | **295 passed, 0 failed** (JDK 21, 2026-12-13) |
| Android on device (`connectedDebugAndroidTest`) | `82cdde3` (#87), 12/9 | 110 passed, 0 failed |
| Android on device, focused | `44a458c` (#89) | 8 recommendation-style tests passed (author's run) |
| Release build | `e1844f1` | Built, signed with the upload key and checked: package, version, Firebase configuration and the KakaoTalk scheme are present |

- **Fixes carry their own tests:** #86 and #87 add a test shown to fail without the fix; #83, #84 (`EntryTest`) and #85 add tests for the new behaviour. #84 was also checked on a phone: a real KakaoTalk invite opened the join screen with the code.
- **Coverage** was last measured on `c36c72b`, the beta build: server 95%; Android View 83.6%, Model 85.8%, ViewModels 84.8–89.7% ([[Testing Documentation]] §2.2). It was not re-measured on `e1844f1`.
- **AI module tests:** [[Testing Documentation]] §3 (summary table at its top).

### 4.3 Test readiness

- **Not run on the final commit:** the full on-device suite. Its last full run was before #83, #84 and #89 changed room resume, the main activity and Settings.
- **Known coverage gaps:** `rl/benchmark.py` has no test (RL engine 88.2%); `FirebaseTelemetry` and `GoogleSignIn` are checked only on devices.
- **Never used by testers:** the final default engine (the decision tree) and Group Mode beyond the lobby.

## 5. Final Readiness Assessment and Hypothetical Action Plan

### 5.1 Readiness by area

| Area | Readiness | Basis |
|---|---|---|
| Stability | Ready | 0 crashes and 0 ANRs in the beta; fixes tested |
| App performance | Ready | p90 392 ms, app start p90 81 ms |
| Solo recommendation flow | Ready, with a caveat | Short conversations and low drop-off with RL. The decision tree, now the default, is untested with real users |
| Proposal quality | Not ready | 12% completion in the beta; acceptance criteria failed in the benchmark |
| Group mode | Not validated | No room started in the beta; the benchmark meets 4 of 6 cells |
| Server operations | Not ready | ≈ 8% of requests got no reply, most on 12/8; one machine behind a free tunnel |
| Store release | Partly ready | ONE Store has 1.1 without KakaoTalk invites; recipients need a store update (versionCode 3 with the Kakao key) to open an invite. The final APK has the same version (1.1, versionCode 2) as the beta store build, so the two cannot be told apart by version |
| Core functionality | Ready, with a gap | Key stories 1–5 are implemented and passed the UAT; key story 6 (personalization) was not implemented |
| Usability | Ready | Alpha SUS mean 81.3 ([[Testing Documentation]] §6.2) |
| Privacy and security | Partly ready | Telemetry collects no names, typed text or location ([Beta Testing Plan, 3.3](Beta-Testing-Plan#33-privacy-and-consent)). The session API needs no account, so anyone with the server address can use it, including the LLM quota for reasons |
| Allergen safety | Ready | No allergen reported in the alpha or beta; unknown tags are excluded. The two UAT cycle 2 rejections were a tester's settings error |

**Assessment:** the app is ready as the course's final build and for a small closed audience, not for a general release. The blockers are operational availability, proposal quality, and validation of the new default engine and of group mode, not crashes or app performance.

### 5.2 Hypothetical action plan

If the project continued, the next three weeks would be, in order of priority:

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

**Why this order:** actions 1–4 decide whether the release is usable at all: the server answers, the default engine keeps conversations short, completion can be measured, and group mode works. Actions 5–8 improve quality and close test gaps.

**Conditions for a general release:** actions 1–4 meet their targets, and no open defect is major or critical.
