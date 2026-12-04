# Beta Testing Plan

Team 11 · Metchu! · written 2026-11-29 (Iteration 5)

This is a **prospective plan**. Its objectives, metrics and thresholds were fixed before the beta. Any later change goes into the [change log](#7-change-log) with its reason; the original values stay.

Metchu! asks a few questions and recommends one dish, and the restaurant that serves it, on or near the SNU campus. It works for one person, and for a group whose members answer on their own phones.

**What the beta tests**
- **Build:** the Iteration 5 release build, on testers' own Android phones, without help from the team.
- **Server:** the team server at the course's ngrok address.
- **In-class alpha:** on 2026-11-30, used as a rehearsal for the beta's telemetry (see section 3).

**Related pages:** [[Testing Documentation]] (unit, AI module and acceptance testing), [[Privacy Policy]], [[Design Documentation]].

---

## 1. Beta objectives

Each objective has the evidence to collect and a pass threshold. "Session" means one solo recommendation, from Start until the user leaves. "Room" means one group-mode room.

### O1. A solo user reaches a dish they act on, within a short conversation

**Why it matters.** This is the app's core promise: fewer questions than browsing every menu. The engines were tuned on simulated users (personal RL `personal.53.3`; [[Testing Documentation]] §3.3), so real behaviour is still unmeasured.

**Evidence**

| Measure | Source |
|---|---|
| Completion rate: sessions that open directions, open the place in a map app, or bookmark the restaurant | Firebase events `directions_open` / `map_open` / `bookmark_add`; the server's app events |
| Questions answered before the first proposal | Server interaction log |
| Seconds to the first proposal | Server interaction log |
| "Find another" presses before completion | Server interaction log |

**Success criteria**

| Criterion | Threshold |
|---|---|
| Completion rate, among sessions that reached a proposal | ≥ 50% |
| Median questions to the first proposal | ≤ 8 |
| Median seconds to the first proposal | ≤ 60 s |

### O2. Users do not leave in the middle of the questions

**Why it matters.** The TA meeting asked how many users quit partway, for example after the sixth question. A question that makes people leave is a design defect, even when the recommendations themselves are good.

**Evidence**
- `drop(k)`: of the sessions that showed question k+1 after k answers, the share that ended there without completing.
- The questions with the highest drop rate, by question ID.
- Both come from the server interaction log (`manage.py interaction_report`).

**Success criteria**

| Criterion | Threshold |
|---|---|
| `drop(k)` for every k | ≤ 15%, counting only the k where at least 10 sessions showed question k+1 |
| Sessions that end before any proposal | ≤ 25% |

### O3. A real group finishes a decision together

**Why it matters.** Group mode is the main difference from other food apps. It was only benchmarked with simulated members ([[Testing Documentation]] §3.2) and tried in class.

**Evidence**
- Room completion: the host decides a restaurant.
- Where undecided rooms ended: the lobby, a round, or the result.
- The share of timed-out answers per round, among members still in the room.
- Minutes from start to result, and from result to decision.
- All from the server interaction log's room records.

**Success criteria**

| Criterion | Threshold |
|---|---|
| Room completion, among started rooms | ≥ 60% |
| Timed-out answers per round | ≤ 20% |
| Median minutes from start to decision | ≤ 5 |

Rooms that contain test bots are excluded.

### O4. The app is stable and responsive on testers' own phones

**Why it matters.** Testers use their own devices and networks, and the server is reached through a tunnel. Crashes, ANRs and slow replies would hide everything else. The ANR goal is the course's.

**Evidence:** Firebase Crashlytics (crashes, ANRs), Firebase Performance (network response time per endpoint) and Analytics (`request_failed`, active users).

**Success criteria**

| Criterion | Threshold |
|---|---|
| Crash-free users | ≥ 99% |
| ANR rate (users with an ANR / users) | < 1% |
| Request error rate: requests with no reply or a 5xx / all requests | < 2% |
| p90 response time, `POST /api/sessions/` (start) | ≤ 3 s |
| p90 response time, `POST /api/sessions/:id/answer/` (each step) | ≤ 3 s |

---

## 2. Participants and distribution

| | In-class testers | Out-of-class testers |
|---|---|---|
| **Who** | About 3 students assigned by the course. The alpha assignment carries over to the beta | **Target 5**, at least 3. SNU students who eat on or near campus and are not on the team or in the course's assignment for Team 11 |
| **Recruitment** | Assigned by the TAs | Invitation-based (closed beta). Each team member invites 1–2 acquaintances. At least one group of 2–3 invitees is asked to try group mode together |
| **Contact** | Slack `#testing-team11` (team, assigned testers, TA) | KakaoTalk message from the inviting team member |
| **Device** | Their own Android phone (Android 8.0+, API 26) | Same |

- **Dates:**
  - In-class alpha 2026-11-30, as a rehearsal.
  - Build freeze 2026-12-06.
  - **Beta 2026-12-07 (Mon) – 12-11 (Fri).**
  - Survey 12-11 to 12-12.
- **Installation:**
  - **ONE Store:** the release build (versionCode 2), as an update to the listing registered in Iteration 5.
  - **Fallback:** a Google Drive link to the same release APK, signed with the same upload key, for testers who cannot use ONE Store. The same file is posted in the Slack channel.
  - iOS is not supported.
- **Instructions to testers:** what the app does, the two tasks below, the bug-report channel and the privacy notice (section 3.3). They use the app as they normally would at mealtimes, with no team member present.
  1. Get a solo recommendation at least on 3 different days.
  2. Decide a place once with friends in group mode.
- **Why closed:** an unrestricted open beta is not feasible. The data covers only SNU cafeterias and restaurants near 서울대입구역 and 낙성대역, and the server is a team-run machine behind a tunnel. So the beta is invitation-based, even though the ONE Store listing itself is public.

---

## 3. Telemetry and instrumentation plan

### 3.1 Sources

| Source | What it records | Where |
|---|---|---|
| **Firebase Crashlytics** | Crashes and ANRs (Android 11+), automatically. Non-fatal reports for replies the app cannot use. A breadcrumb log of the user's last actions | Firebase project `metchu-f1e03` |
| **Firebase Analytics** | One event per user action (`Feature` names in `client/.../data/telemetry/Telemetry.kt`). Automatic `session_start` and active users. `request_failed` for requests with no reply | Same |
| **Firebase Performance** | One network trace per request: response time, status code, payload sizes. Session IDs, room codes and bookmark IDs are replaced by `:id`, `:code` and `:n` | Same |
| **Server interaction log** | Each session step (question shown, answer ID, proposal), app events (home, resume, directions, bookmark, background) and room state changes. Stored as private daily JSONL files, kept 30 days | Team server (`METCHU_INTERACTION_LOG_DIR`), summarised by `manage.py interaction_report` |

**Which builds report**
- Only the release build sends telemetry, plus debug builds made with `-Pmetchu.telemetry=on`.
- Developers' builds and UI tests do not report, so they never mix into the beta's numbers (`client/README.md`, "Telemetry").

### 3.2 Metrics

| Metric | Definition and calculation | Source | Supports |
|---|---|---|---|
| Unique users | Active users over the beta window | Analytics | Denominators |
| Sessions started | Count of `solo_start` | Analytics, server `start` | O1, O2 |
| Core-task completion (solo) | Sessions with `directions_open`, `map_open` or `bookmark_add` ÷ sessions started by an app version that sends app events; also ÷ sessions that reached a proposal | Server app events (`interaction_report`), Analytics | O1 |
| Questions / time to first proposal | Median `question_count` and seconds at the first `guess` | Server log | O1 |
| Drop-off `drop(k)` | Sessions ended while showing question k+1 after k answers ÷ sessions that showed question k+1. "Ended" means no further event for 30 minutes | Server log | O2 |
| Highest-drop questions | Per question ID: sessions ended there ÷ times shown (shown ≥ 3) | Server log | O2, AI |
| Room completion | Rooms with `decide` ÷ rooms with a successful `start` (bot rooms excluded) | Server room records | O3 |
| Timed-out answers | Σ timeouts ÷ Σ (answered + timeouts), per round | Server room records | O3 |
| Room durations | Median start→result and result→decide | Server room records | O3 |
| Feature usage | Count per `Feature` event: solo actions, room actions, menu / directions / map opens with the screen they came from, bookmarks, sign-in | Analytics | All |
| Crash-free users, ANR rate | As shown by Crashlytics, filtered to the beta app version | Crashlytics | O4 |
| Request error rate | (`request_failed` + Performance traces with 5xx) ÷ all traced requests | Analytics, Performance | O4 |
| Latency | p50 / p90 response time per endpoint pattern | Performance | O4 |

**Alpha rehearsal (2026-11-30)**
- Before the alpha, check that each source receives data from the alpha build:
  - DebugView events
  - a Crashlytics test issue
  - Performance traces
  - server log lines on the team server
- After the alpha, run `interaction_report` once.
- A missing source is fixed before the beta build freeze.

### 3.3 Privacy and consent

**Never collected**
- names or typed text;
- positions (the phone's location stays on the phone; requests carry only the picked areas);
- tokens, IP addresses or the advertising ID. The advertising permissions that Analytics would add are removed.

**Collected**

| Data | Notes |
|---|---|
| The choices the app offers | Meal, areas, price ranges, engine |
| Answer IDs | yes / no and similar, never question text |
| Dish and restaurant names the server proposed | |
| Allergy choices, once at session start | Server log only. Sensitive, so the log directory is private and pruned after 30 days |

Firebase itself collects:
- an installation ID;
- the device model and OS;
- an approximate region from the IP address.

**Consent**
- Testers get the [[Privacy Policy]] link and a short notice of the above before installing.
- Taking part is voluntary, and a tester can stop at any time.
- A tester can ask the team to delete their data; it is removed from Firebase and the server log as far as their installation or session can be identified.

**Access and retention**
- Only the team can read the data.
- Firebase Analytics data retention is set to 2 months.
- Nothing is shared outside the team except aggregate numbers in reports and the final poster.

---

## 4. App-specific AI quality evaluation

**AI features in the beta build**

| Feature | What it is | Offline evaluation so far |
|---|---|---|
| **Personal question policy** | RL, the solo default, `personal.53.3`. A neural policy chooses the next question or a proposal | Training-window and synthetic-panel metrics ([[Testing Documentation]] §3.3, [[Personal RL Training]]). Validation panel: 99.12% acceptance, 7.19 questions on average |
| **Decision-tree engine** | Selectable in settings | Engine benchmark with simulated users |
| **Group engine** | One shared question per round, then restaurants that fit every member | Group benchmark (§3.2) |
| **Recommendation reason** | An LLM writes one or two sentences on why the dish fits the answers. It falls back to a template without a key or on failure | |
| **Menu feature extraction** | LLM, offline in the data pipeline | Human review (§3.1.1): 98.2% mean accuracy |

### 4.1 Quality dimensions and thresholds

Beta thresholds are predefined here. They are checked on beta data separately from the offline benchmarks, which used simulated users.

| AI feature | Quality dimension | Measure in the beta | Threshold |
|---|---|---|---|
| Personal policy / DT | Proposal quality | Completion among sessions that reached a proposal (O1) | ≥ 50% |
| Personal policy / DT | Efficiency | Median questions to the first proposal (O1) | ≤ 8 |
| Personal policy / DT | Question quality | No question with a drop rate above 15% (O2) | Pass / fail per question |
| Personal policy / DT | Proposal ranking | Median "find another" presses before completion | ≤ 2 |
| Group engine | Decision quality | Room completion (O3) | ≥ 60% |
| Group engine | Decision quality | Agreeing members at the decided place ÷ members | Median ≥ 50% |
| Recommendation reason | Perceived relevance | Survey: "The reason matched my answers" (1–5) | Mean ≥ 3.5 |
| Recommendation reason | Availability | Reason requests whose LLM attempts all failed (the server's `Reason attempt … failed` warnings) ÷ reason requests (server access log). The beta server runs with its LLM key | ≤ 10% |

Per-engine results are reported separately and never averaged across engines. Most testers will use the default RL policy; DT results are reported only if it has at least 10 sessions.

### 4.2 Failure analysis

- **A question above the drop threshold.** Read its text and the answers given before it, then decide whether it is unclear, irrelevant to the menus that remain, or asked too early. A fix is a question-bank or engine change, re-checked with the offline benchmark before release.
- **Sessions with 3 or more "find another".** Group them by proposed dish and meal, to find dishes the policy over-proposes or candidate data problems (wrong features, missing menus).
- **Undecided rooms.** Split by the stage where they ended. Timeouts point at round length or question clarity; leaving at the result points at the restaurant choice.
- **Non-fatal "unusable reply" reports and 5xx.** Treated as bugs (section 5).

### 4.3 How beta usage informs evaluation

- The beta logs only answer IDs, question IDs, proposed dishes and outcomes, never free text. Their distributions (answer mix per question, accepted dishes per meal) are compared with the simulator's assumptions.
- A large mismatch is recorded as a finding for the simulator. It is also used when freezing the pending 53-feature policy benchmark: cases and thresholds are committed before that benchmark runs (owner: Mingyu Lee).
- No beta data is used to train a model during the beta.

---

## 5. Feedback, survey and bug handling

### 5.1 Survey

**Timing and form**
- A short Google Form on the last day of the beta (12-11), open until 12-12.
- It collects no name or contact details; the inviting team member shares the link.

**Questions**
1. Overall satisfaction (1–5).
2. "The recommended dish suited what I wanted" (1–5).
3. "The number of questions was right" (too few / right / too many).
4. "The reason matched my answers" (1–5).
5. Used group mode? If yes, "the group reached a decision easily" (1–5).
6. One thing to improve (free text, optional).

**Analysis**
- Means and distributions per question, reported next to the telemetry.
- Free-text answers grouped into themes by two team members.

### 5.2 Bug reporting channels

| Tester group | Channel |
|---|---|
| In-class testers | Slack `#testing-team11` |
| Out-of-class testers | A KakaoTalk message to their inviting team member, or the bug question of the Google Form |
| Automatic | Crashlytics issues (crashes, ANRs, non-fatal reports) |

The team copies every report into **GitHub Issues** with the labels `beta` and a severity label. A Crashlytics issue is linked from its GitHub issue.

### 5.3 Severity and priority

| Severity | Definition | Response |
|---|---|---|
| `sev:critical` | Crash or ANR on a core path, data loss, wrong allergy handling, or no recommendation possible for anyone | Fix and ship an update within 24 h; notify testers |
| `sev:major` | A core task fails for some users or settings (group room cannot finish, wrong restaurant data), or a workaround is needed | Fix within the beta week |
| `sev:minor` | Wrong or confusing behaviour with an easy workaround | Fix if time allows, else Iteration 6 / final |
| `sev:cosmetic` | Layout, wording or visual issues | Batched after the beta |

**Triage**
- The PM (Shinseo Kim) triages every day of the beta. Each new issue gets a severity, an owner and a target build.
- Duplicates are closed with a link.

### 5.4 Fix verification

1. A fix PR names its issue and adds a regression test (backend `pytest` or Android JVM / UI test) when the bug can be reproduced in a test.
2. The owner reproduces the bug before the fix, and checks the fix on an emulator or device against a local server. A second team member reviews the PR.
3. **Shipping:** server fixes are deployed to the team server. App fixes ship as a ONE Store update and the same APK link.
4. **Closing:** the issue closes after the reporter, or the triager on the same scenario, confirms the fix in the shipped build. For crashes, Crashlytics shows no new events of that issue in the fixed version.

---

## 6. Roles

| Area | Owner |
|---|---|
| Plan, telemetry, triage (PM) | Shinseo Kim |
| Group mode and test bots | Bonjae Ku |
| Personal RL policy and AI evaluation | Mingyu Lee |
| App UI and maps | Seungho Lee |

Everyone invites out-of-class testers and handles reports from their own invitees.

## 7. Change log

| Date | Change | Reason |
|---|---|---|
| 2026-11-29 | First version | |
| 2026-12-04 | No change to the objectives, metrics or thresholds after the alpha (2026-11-30). Firebase and the server log both received the alpha's data. | Alpha results: [[Testing Documentation]], Section 6.2 |
