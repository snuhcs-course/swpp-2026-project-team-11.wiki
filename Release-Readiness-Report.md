# Release Readiness Report

Team 11 · Metchu!

This report evaluates the beta build against the [[Beta Testing Plan]] and the earlier test evidence in [[Testing Documentation]].

## 1. Executive Summary and Release Decision

_To be written._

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

_To be written._

## 4. Defects, Regression Evidence, and Test Readiness

_To be written._

## 5. Final Readiness Assessment and Hypothetical Action Plan

_To be written._
