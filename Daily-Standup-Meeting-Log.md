# Iteration 5

## 2026-12-04 (Iteration 5 review)

Iteration 5 review meeting.

- Done: Group Mode UX (going back to earlier restaurants, agree list, final result popup, host handover, adjustable round time, test bots), bookmarks and history per account, areas and price ranges instead of the phone's location, NAVER Maps, the mascot redesign and app icon, the five-answer RL policy, and telemetry (session exits, group rooms, Firebase). ONE Store listing registered on 12/2. All Iteration 5 PRs are merged.
- On hold: moving the server to the course's CPU server.
- UAT cycle 2 (11/23): 79 of 102 step results accepted, 3 rejected; see the [UAT analysis](UAT-Analysis-–-Iteration-5).
- Alpha (11/30, 4 testers): no crash, no allergen in any proposal, mean SUS 81.3. Minor issues: testers looked for "Nearby", which areas replaced; the "+" for "Find another" has no label; progress does not show how many questions remain. The beta plan stays unchanged.
- Metrics: 53 tasks done of 35 planned (TM 1.51), mostly added work; PHM 0.48.
- Updated the requirements, design and testing documents.
- Next: beta testing 12/7–12/11, then the final release and presentation (12/14).

## 2026-11-29

The team reviewed and merged the remaining Iteration 5 PRs before the alpha.

- Merged: mascot UI and app icon, Group Mode UX, several areas and price ranges, bookmarks per restaurant, NAVER Maps with the location kept on the phone, result map polish, test bots for group rooms, telemetry, and the five-answer RL policy.
- Shinseo wrote the [Beta Testing Plan](Beta-Testing-Plan); its metrics and thresholds are fixed before the alpha.
- Next: in-class alpha on 11/30, also a rehearsal for the beta's telemetry.

## 2026-11-25 (TA meeting)

Iteration 5 TA meeting.

- TA asked how many users quit partway, for example after the sixth question. **Decision:** log session exits and group rooms on the server and report app use to Firebase before the alpha (Shinseo).
- Merged and reviewed today: host handover, adjustable round time, asking for location again, bookmarks and history per account (Bonjae); going back to earlier restaurants, agree list and the final result popup (Shinseo).
- Next: Seungho finishes the mascot and app icon by 11/29; Shinseo continues the ONE Store registration.

## 2026-11-23 (Iteration 5 kickoff)

Iteration 5 kickoff meeting, after UAT cycle 2 in class.

- UAT cycle 2: all three testers accepted a dish within 3 proposals and 2 minutes; two allergy rejections to check.
- Plan, from the Iteration 4 TA feedback:
  - Group Mode: going back to earlier restaurants, agree list and final result popup (Shinseo); host handover and adjustable round time (Bonjae); result popup design (Seungho).
  - Design: mascot character, app icon and logo (Seungho).
  - Personalization (key story 6): bookmarks and history per account (Bonjae).
  - Mingyu considers moving the server to the course's CPU server. His RL explanation is on the wiki (11/21).
  - Release: ONE Store registration (Shinseo); alpha pre-survey done (11/22).
- Deadlines: features 11/25, design 11/29, documents and review 12/4.

# Iteration 4

## 2026-11-20 (Iteration 4 review)

Iteration 4 review meeting. All four members attended.

- Done: Group Mode (algorithm, rooms, login, result votes, the host's "Find another"), the menu-category engine (restaurant menus grouped into 267 dish types, with a new 53-feature RL policy), and UX fixes (faster start, price range filter, one "Find another", walking directions, "anywhere" as the default distance). All Iteration 4 PRs are merged.
- UAT cycle 1 (11/16, two testers from other teams): 115 of 122 step results accepted. The follow-up decisions are in the [UAT analysis](UAT-Analysis-–-Iteration-4).
- TA feedback from the Iteration 4 TA meeting (11/18), reviewed together:
  - Consider moving the server to the CPU server the course provides.
  - A "ping" in Group Mode could make it more fun.
  - Explain the RL engine in more detail: the problem, how we solved it, and the method.
  - Show the members' progress larger during a group round.
  - After the decision, the group result only says where to meet.
  - Design work is still open.
- The schedule sheet was filled in and corrected, and Iteration 5 was listed briefly from the feedback above; details come at the kickoff.
- Key story 6 (personalization) will change to features such as favorites, added later together with the design changes.
- Assignments:
  - Mingyu: add the RL explanation to the wiki (tonight, 22:00).
  - Bonjae: write the UAT cycle 2 sheet (Saturday 11/21).
  - Shinseo: the alpha testing pre-survey and the ONE Store registration request (Saturday 11/21; both due Sunday 11/22).
- Next: UAT cycle 2 on 11/23, then the Iteration 5 kickoff.

## 2026-11-15 (check before the UAT)

The team ran Group Mode together on their phones the night before the in-class UAT.

- Group Mode and login worked end to end. Shinseo: using it felt better than expected, and Group Mode makes it fun; the reasons could give more grounds.
- Found:
  - Starting a room takes a while with no sign of progress; the start button needs a loading indicator.
  - A long restaurant name (당나발포차 샤로수길점) is cut in its chip while the chip stretches.
  - The group result lacks two things the solo result has: dragging the sheet up for the whole list or down for a larger map, and asking for more recommendations. Whether "more" should also ask more questions, as in solo mode, is open; Shinseo would keep that option (a room asks 4 questions by default).
  - Bonjae asked whether re-recommending in a room is needed before the UAT. It is not in the UAT sheet, so it can wait.
- Menu-category engine (Mingyu): mapping the restaurant menus to the dish list works well. Training the RL policy is the hard part: a person can tell at a glance what is good or bad, but that is hard to score, and trained policies looked wrong when inspected. Mingyu is building that score first, so training can be checked as it runs. The app does not change: the dish list is a layer between the restaurant menus and their features, and the result already lists several restaurants per dish.
- **Decision:** the UAT sheet assumes the category engine. Mingyu keeps trying tonight and reports. If it is not ready, Shinseo changes the UAT sheet to the current engine before class. Changing the submitted draft is fine, since it was for the TA's feedback.
- The fixes found tonight come after the UAT. Shinseo checks the allergy and Group Mode steps of the UAT sheet with Claude.

## 2026-11-10 (Iteration 4 kickoff)

Iteration 4 kickoff meeting. Seungho was absent.

- Schedule: fill in the planned dates of the Iteration 4 tasks. The UAT sheet draft is due before Friday (11/13).
- Login (Shinseo, today or tomorrow): an own ID and password, plus Google account linking. Google sign-in needs a Google Cloud project (Mingyu).
- Group Mode is split into the algorithm and the UI/UX. Interaction options:
  - Each member answers their own questions, and the results are merged.
  - **Shared quiz rounds** (Bonjae): everyone answers the same question, the answers narrow the food pool, and the next question goes to everyone.
    - Concerns: members who answer early wait for the slowest, so each round gets a 10–20 s limit. One shared answer averages opinions: two "love it" and two "hate it" become "don't care". A member who cannot eat something, such as raw fish, is outvoted.
    - For that, each member's must-avoid foods are collected before the room starts, as with allergies. Mingyu suggested an "absolutely not" answer that excludes a dish; showing live that someone vetoed is optional.
  - **A board** (Mingyu): members post likes and dislikes anonymously as free text (chicken, burgers; oily, spicy), and an LLM decides. Bonjae: that makes it a menu decision tool rather than a recommender.
  - **Decision:** try the shared quiz rounds first, since they need only small changes to the current engine; switch if they do not work.
- Dish list (Mingyu and Shinseo, today): reduce the about 6,000 restaurant menus near 서울대입구역 and 낙성대역 to about 200–300 standard dishes with an LLM, keeping each menu's mapping to its dish. Rules agreed on samples:
  - Drop sizes and gram counts. A set maps to its main dish (김치찌개 도시락 → 김치찌개). Items that cannot be identified are removed.
  - Merge variants whose features barely differ: 갈비탕, 김밥, 닭강정, 닭발, 떡볶이 and 우동 variants each become one dish (cold 우동 apart). Grilled fish becomes 생선구이, since the AI cannot tell 갈치 from 고등어; mixed sashimi becomes 모둠회; 똠양꿍 쌀국수 becomes 쌀국수.
  - Split where features differ: 곱창 and 막창 apart from grilled beef (oiliness); 초밥 apart from 회; pasta by sauce (tomato, oil, cream, rosé); 라멘 by broth (소유, 미소, 돈코츠, 시오, plus plain 라멘) and apart from 라면; 군만두, 왕만두, 물만두, 딤섬 and other 만두; burgers by main ingredient (chicken, shrimp).
  - Input and output in Markdown.
- Engine on the dish list (Mingyu): it depends on the dish list and on Group Mode, which it is also trained for; planned by 11/13.
- Group Mode: Bonjae takes the algorithm; the team works on Group Mode together tomorrow (11/11). Reviews: the other members.

# Iteration 3

## 2026-11-06 (Iteration 3 review)

Iteration 3 review meeting.

- Done: RL engine, UI refresh, general menu mode, map and distance, allergy filter and nearby restaurant menus. On hold: decision tree upgrade; the human evaluation user study moves to Iteration 4.
- HE feedback ([Testing Documentation, Section 5](Testing-Documentation#5-heuristic-evaluation)): no catastrophic issue. Main requests: food photos and directions, remembering the user between sessions, and clearer undo and progress. Team 1 asked whether the app beats a few random picks.
- Direction:
  - Seungho: recommending three random restaurants near the user may be more useful; focus on UX and useful information instead.
  - Shinseo, Bonjae: keep the question flow as the app's identity, but make it less tedious.
  - **Conclusion:** keep the questions, ask fewer of them to recommend a broad menu and then restaurants within it, and implement group mode well.
- Next: iteration 4 kickoff on 11/9.

## 2026-11-03

* Bonjae Ku
    * ✅ Yesterday: allergy filter, menus from restaurants outside campus, session language, recommendation reasons
    * 🔧 Today: fix the issues from the heuristic evaluation (loading spinners, reason placeholder, fixed allergy chip width, fixed corner buttons, kept meal choice, grey text contrast); first-launch language and allergy setup; list a cafeteria's other menus; ban a menu for the session; fit the result map to the user
    * ⚠️ Blockers:
* Mingyu Lee
    * ✅ Yesterday:
    * 🔧 Today: feature-only RL engine; recommend over the original sales menus; scale the decision tree for those menus; include all restaurants by distance and short menu labels; default the app to the team server
    * ⚠️ Blockers: decision tree question wording polish (with Shinseo) is still in progress
* Seungho Lee
    * ✅ Yesterday: UI/UX implementation merged
    * 🔧 Today: UI refresh (slider answers, floating actions, foldable result sheet, app name and icon); make RL the default engine and disable the LLM engine
    * ⚠️ Blockers:
* Shinseo Kim
    * ✅ Yesterday: general menu mode; shared DB migration with allergen tags
    * 🔧 Today: add 300동 구시아푸드마켓 as a cafeteria with a fixed menu board
    * ⚠️ Blockers:

## 2026-11-02

* Bonjae Ku
    * ✅ Yesterday: map API and distance cutoff PRs merged
    * 🔧 Today: allergy filter; fetch menus from restaurants outside campus; start language selection and recommendation reasons
    * ⚠️ Blockers: shared fixture has no allergen tags, so any allergy gives zero results
* Seungho Lee
    * ✅ Yesterday: UI/UX prototype
    * 🔧 Today: implement the UI/UX and open the PR
    * ⚠️ Blockers:
* Shinseo Kim
    * ✅ Yesterday:
    * 🔧 Today: general menu mode PR; switch the integration branch from `MVP` to `main`; run the daily menu pipeline from `main`; migrate the shared DB and load nearby restaurant menus with allergen tags
    * ⚠️ Blockers:

## 2026-10-28

* Bonjae Ku
    * ✅ Yesterday: show the recommended cafeteria on a Google map
    * 🔧 Today: cafeteria distances and an optional distance cutoff
    * ⚠️ Blockers: map service API key still on hold
* Mingyu Lee
    * ✅ Yesterday: shared task and reporting harness for coding agents
    * 🔧 Today:
    * ⚠️ Blockers:
* Seungho Lee
    * ✅ Yesterday:
    * 🔧 Today: UI/UX prototype
    * ⚠️ Blockers:

## 2026-10-26 (Iteration 3 kickoff)

Iteration 3 kickoff meeting.

- Midterm feedback: question quality matters more than the number of questions. The app should persuade the user while they answer, so we add a visualization that updates per question and an explanation of why a menu was recommended.
- Menu scope: keep the campus cafeterias and add a general menu mode over a predefined set of dishes. Keep the two modes separate for now and try to merge them in a later iteration.
- Add a map service now: show restaurants for the recommended menu and filter cafeterias by distance.
- Engine (LLM or decision tree): decide in this iteration, after human evaluation of both engines.
- UI: one start screen with meal, menu mode and distance remembered between sessions; a result screen with a map and a list of restaurants.
- Assignments: UI/UX before the heuristic evaluation (Seungho), harness for coding agents and the decision tree upgrade (Mingyu), general menu mode (Shinseo), map service and distance feature (Bonjae), human evaluation (everyone).

# Iteration 2

## 2026-10-23 (Iteration 2 review)

Iteration 2 review meeting.

- Done: switched the LLM API to OpenRouter and tuned the prompt to stop duplicate questions (Seungho); daily school menu preprocessing and DB migration from local to the server (Shinseo); refined the feature extractor and documented it (Mingyu, Bonjae); unit tests for `DecisionTreeEngine` and the LLM engine (Bonjae).
- All planned PRs (LLM engine prompt & API, DB migration, feature extractor, QuestionEngine tests) are reviewed and merged.
- Unplanned work: backend tests with pytest, serving the API through a Cloudflare Tunnel, `AGENTS.md` for coding agents, choosing the menu LLM (Bonjae).
- On hold: human evaluation of the feature extractor. Move it to the next iteration with the human evaluation of both engines.
- Midterm presentation done on 10/19.
- Metrics: 24 tasks done of 22 planned (TM 1.09), PHM 1.15, load factor 1.21. Remaining work is 87.3 hrs against 64.5 planned, so the next iteration needs a smaller scope.
- Updated the requirements, design and testing documents.
- Next: iteration 3 kickoff on 10/26.

## 2026-10-16

- Bonjae Ku
  - ✅ Yesterday: reviewed the DB migration PR
  - 🔧 Today: run the backend tests with pytest; serve the API through a Cloudflare Tunnel; add `AGENTS.md` for coding agents
  - ⚠️ Blockers:
- Mingyu Lee
  - ✅ Yesterday: decision tree algorithm design document
  - 🔧 Today: refine the feature extractor
  - ⚠️ Blockers:
- Seungho Lee
  - ✅ Yesterday:
  - 🔧 Today: switch the LLM API to OpenRouter; prompt engineering to prevent duplicate questions; open the LLM question engine PR
  - ⚠️ Blockers:
- Shinseo Kim
  - ✅ Yesterday: DB migration PR merged
  - 🔧 Today: help refine the feature extractor
  - ⚠️ Blockers:

## 2026-10-13

- Bonjae Ku
  - ✅ Yesterday: Iteration 2 kickoff meeting
  - 🔧 Today: review the DB migration PR
  - ⚠️ Blockers:
- Mingyu Lee
  - ✅ Yesterday: Iteration 2 kickoff meeting
  - 🔧 Today: update the design document on the decision tree algorithm
  - ⚠️ Blockers:
- Seungho Lee
  - ✅ Yesterday: Iteration 2 kickoff meeting
  - 🔧 Today: look into moving the LLM API to OpenRouter
  - ⚠️ Blockers:
- Shinseo Kim
  - ✅ Yesterday: Iteration 2 kickoff meeting
  - 🔧 Today: daily school menu preprocessing; migrate the DB from local to the server; open the DB migration PR
  - ⚠️ Blockers:

## 2026-10-12 (Iteration 2 kickoff)

Iteration 2 kickoff meeting.

- Iteration 1 leftover: the local DB PR is on hold. Replace it with a migration of the DB from local to the server.
- LLM engine: move the API to OpenRouter and fix duplicate questions with prompt engineering.
- Decision tree engine: refine the feature extractor and update the design document on the decision tree algorithm.
- Testing: evaluate the feature extractor and unit-test both question engines.
- Midterm presentation on either 10/21 or 10/26.
- Assignments: OpenRouter API and prompt engineering, PM (Seungho); daily menu preprocessing and DB migration (Shinseo); decision tree design document and feature extractor (Mingyu); feature extractor evaluation, engine tests and feature extractor documentation (Bonjae).


# Iteration 1

## 2026-10-08
Iteration 1 final wrap-up meetup.

- Create AI Collaboration Report together and review wikis. 

- Check the schedule for the second iteration.

- We should create `iterate1` branch rather than `MVP` branch. Changing branch name is sufficient.

- Let's schedule iteration 2 next Monday.

## 2026-10-06

* Bonjae Ku
    * ✅ Yesterday:
    * 🔧 Today: QuestionEngine UI wiring 및 working demo 구현 완료
    * ⚠️ Blockers:
* Mingyu Lee
    * ✅ Yesterday:
    * 🔧 Today: QuestionEngine 백엔드 구현 완료
    * ⚠️ Blockers:

## 2026-10-02

* Mingyu Lee
    * ✅ Yesterday:
    * 🔧 Today: QuestionEngine 알고리즘 확정
    * ⚠️ Blockers:
* Seungho Lee
    * ✅ Yesterday:
    * 🔧 Today: QuestionEngine 알고리즘 확정
    * ⚠️ Blockers:

## 2026-10-01

* Bonjae Ku
    * ✅ Yesterday: 
    * 🔧 Today: UI wireframe 초안 작성 완료
    * ⚠️ Blockers:
* Shinseo Kim
    * ✅ Yesterday: 초기 백엔드 코드 (django) 셋업
    * 🔧 Today: Menu preprocessing 및 db 구성
    * ⚠️ Blockers:


## 2026-09-28

* Bonjae Ku
    * ✅ Yesterday: 
    * 🔧 Today: Iteration 1 kickoff meeting; Initial documentation for Requirements & Specification
    * ⚠️ Blockers:
* Mingyu Lee
    * ✅ Yesterday:
    * 🔧 Today: Iteration 1 kickoff meeting; Initial documentation for Requirements & Specification
    * ⚠️ Blockers:
* Seungho Lee
    * ✅ Yesterday:
    * 🔧 Today: Iteration 1 kickoff meeting; Initial documentation for Requirements & Specification
    * ⚠️ Blockers:
* Shinseo Kim
    * ✅ Yesterday:
    * 🔧 Today: Iteration 1 kickoff meeting; Initial documentation for Requirements & Specification
    * ⚠️ Blockers: