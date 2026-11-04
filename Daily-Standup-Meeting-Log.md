# Iteration 3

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

Heuristic evaluation in class. We also ran Claude on the app with the HE criteria and picked what to fix first: loading feedback, the allergy chip that shifts when picked, zero results whenever an allergy is chosen, the top-right button that changes meaning, and the meal choice that resets.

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