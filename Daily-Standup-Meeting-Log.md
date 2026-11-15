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