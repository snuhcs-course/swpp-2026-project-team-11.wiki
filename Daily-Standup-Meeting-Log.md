# Iteration 3

## 2026-11-06 (Iteration 3 review)

Iteration 3 review meeting.

- Done: harness for coding agents and the feature-only RL engine over sales menus (Mingyu); UI/UX prototype, the Compose app and a UI refresh (Seungho); general menu mode, the switch of the integration branch to `main`, and the shared DB with nearby restaurant menus and allergen tags (Shinseo); Google map with distances and a distance cutoff, allergy filter, menus outside campus, language selection and recommendation reasons (Bonjae).
- On hold: the decision tree upgrade (P12–P14) and the question wording polish. Human evaluation (P21): the feature review is complete and the user study moves to Iteration 4.
- Feature review ([Testing Documentation, Section 3.1.1](Testing-Documentation#311-feature-extraction-review)): general menus pass; the cafeteria fails on one feature, `large_portion` (82.7% against the 85% bar), and the LLM gives 89% of cafeteria dishes nearly the same value for it.
- Heuristic evaluation feedback ([Testing Documentation, Section 5](Testing-Documentation#5-heuristic-evaluation)):
  - Five evaluators, 49 ratings: 33 are 0 and none is a catastrophe. Most non-zero ratings come from one evaluator (Team 6).
  - The only major rating (3): results have no food photos and no directions.
  - Severity 2: nothing carries over between sessions (fixed preferences, history, favorites), and Team 1 asks whether the app is worth using repeatedly or beats recommending a few dishes at random; back and undo are confusing; users lose track of the active settings and question progress; the engine choice is not explained.
  - Strengths: mobile conventions, the 5-point answer scale, the Google map, and earlier answers kept on screen.
  - Candidates for Iteration 4: photos and a directions link, remembering the user, clearer navigation, visible state and engine descriptions, and the small fixes in Section 5.3.
- Direction discussion:
  - Proposal: focus on UX, for example a card-based flow, so that answering the questions is more fun.
  - Seungho: Does the question flow have an advantage over recommending three random restaurants around the current location? For usefulness, he would rather use the latter. He suggested going that way and focusing the user experience on giving useful information.
  - Shinseo and Bonjae: keep answering questions, since that is the app's identity. They agreed the question flow is not fun. Instead, ask fewer questions to recommend a broad menu, recommend restaurants within it, and implement group mode well.
- The six key stories for the in-class UAT on 11/16 are fixed in [Requirements & Specifications, Section 5.1](Requirements-&-Specifications#51-key-user-stories-for-uat).
- Updated the requirements (v1.7), design (v1.7) and testing (v1.3) documents and the AI Collaboration Report for Iteration 3.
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