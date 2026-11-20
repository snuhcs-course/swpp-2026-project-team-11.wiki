# UAT Analysis – Iteration 4

| | |
|---|---|
| **Session** | In-class UAT cycle 1, 2026-11-16 |
| **Testers** | Two students from other teams (tester 1 and tester 2), no coaching |
| **Device and build** | Samsung Galaxy S23 (Android 14) each; the team's debug APK built from `main` at `94edee7`, against the live server, in English |
| **Script** | The 61 steps of the [UAT sheet](https://docs.google.com/spreadsheets/d/1X1faVUMTI-MBkX6xTzCeby5ASsU8jzMUUW7mTJUl24c/edit?usp=sharing) over five requirements, Given-When-Then, positive and negative |
| **Evidence** | The sheet's two tester tabs: pass/fail, a 1–5 satisfaction rating and a severity for each step, plus the testers' comments. No screenshots, recordings or server logs were kept. |

The plan, key stories and pass criteria are in [Testing Documentation, Section 4](Testing-Documentation#4-acceptance-testing) and [Requirements & Specifications, Section 5.1](Requirements-&-Specifications#51-key-user-stories-for-uat).

## 1. Summary

- **122 step results** (61 steps × 2 testers): **115 accepted, 3 rejected, 4 not tested.**
- **Primary criterion met by both testers:** each accepted a dish within 3 proposals and 2 minutes of tapping Start.
- **Every requirement met its acceptance criteria with both testers.** The three rejections come from two steps whose expected results were wrong, not from defects: the all-19-allergen boundary (two rejections, tester 1) and "Recommend now" before any answer (one, tester 2). Both steps are rewritten for cycle 2 (Section 3).
- **The lowest ratings (2 / 5):**
  - near-duplicate dishes, and the host alone making the final group choice: both addressed in Iteration 4 after the UAT (PRs #60, #58, #56);
  - editing an earlier answer discards the later ones: kept by design (Section 4).

## 2. Results by requirement

A = accepted, R = rejected, NT = not tested.

| Requirement | Steps | Tester 1 | Tester 2 | Acceptance criteria | Met |
|---|:---:|:---:|:---:|---|:---:|
| Solo menu decision | 18 | 17 A · 1 NT | 17 A · 1 R | First question within 5 s; a reason within 10 s; a dish accepted within 3 proposals and 2 minutes; errors such as airplane mode recovered | ✅ both |
| Find another / undo | 6 | 6 A | 6 A | Another dish on request; a left-out dish stays out; an earlier answer can be changed; Resume keeps the answers | ✅ both |
| Nearby restaurants | 5 | 5 A | 5 A | "Nearby" lists only places within a 10-minute walk, or says none are; "Anywhere" reaches restaurants near 서울대입구역 and 낙성대역; location off is handled | ✅ both |
| Allergy filter | 11 | 10 A · 1 R | 11 A | No proposed dish or listed menu contains the chosen allergens (peanuts and shellfish); choices persist; one allergen still leaves dishes | ✅ both |
| Group Mode | 21 | 17 A · 1 R · 3 NT | 21 A | Both phones show the same 1–2 restaurants within 4 questions; one allergy-safe dish per member; a silent member times out after 15 s; the host's choice reaches everyone | ✅ both |
| **Total** | **61** | **55 A · 2 R · 4 NT** | **60 A · 1 R** | | |

Key story 6 (personalization) of Requirements & Specifications 5.1 is not in the sheet; it is not implemented yet.

## 3. Rejected and untested steps

| Step and expected result | Tester and outcome | Analysis | Follow-up |
|---|---|---|---|
| Allergy filter, boundary: all 19 allergens selected → "No lunch dish today is confirmed to be free of the allergies you chose" | Tester 1: rejected, severe. A raw-fish (회) menu was proposed. | **Expected behavior; the step was wrong.** The 19 chips are Korea's labelled allergens, and the only fish among them is mackerel. A dish such as 광어 or 도미 carries none of the 19 tags, so it is free of everything chosen. Avoiding raw fish is closer to a preference than an allergy, so filtering it here as suggested would be wrong. Tester 2 saw the expected screen; why the two runs differ was not investigated. | Rewrite the step for cycle 2: no proposed dish carries any of the 19 tags. |
| Group Mode: member B with all 19 allergens → "No restaurant has a dish for everyone" | Tester 1: rejected, severe, with the same comment | Same cause as above. | Rewrite with the step above. |
| Solo menu decision, boundary: "Recommend now" with 0 answers → nothing happens | Tester 2: rejected, minor. Tester 1: not tested (marked moderate). | **The step could not be run as written.** The button is hidden until the first answer. Tester 2 found hiding it the better design. | Keep the behavior; the step checks that the button is hidden before the first answer. |
| Group Mode, guest room steps 2–4: a 21-character name, the host label, starting alone | Tester 1: not tested | Tester 1 did not run them and noted on step 1 that the room disappears when the host leaves. Tester 2 accepted all three. | Covered by one tester; keep in cycle 2's quick check. |

## 4. Satisfaction and feedback

- **Tester 1** rated 55 steps: mean **4.84**. 51 steps got 5; one got 4, one 3 and two 2.
- **Tester 2** rated only the 5 steps they commented on: mean 2.8. The two means are therefore not comparable.

| # | Feedback (paraphrased) | Step · rating | Decision | Status |
|:---:|---|---|---|---|
| 1 | Near-identical menus are listed as different dishes (초계국수 ×4; the same platter for 2 or 3 people), so similar menus keep coming back | Tester 1: Solo 8 · 2; Find another 4 · 2 | Group restaurant menus into dish types | **Fixed 11/18:** 7,698 restaurant menus grouped into 267 dish types (i4-P19, PR #60). Retest in cycle 2. |
| 2 | Only the host takes part in the final choice; show more candidates and let members vote | Tester 2: Group 15 · 2 | Members vote; the host can ask for other restaurants | **Fixed 11/18:** voting (i4-A19, PR #58) and the host's "Find another" (i4-A13, PR #56). Retest in cycle 2. |
| 3 | Changing an earlier answer discards the answers after it | Tester 2: Find another 5 · 2 | Keep. Each question is chosen from the answers before it, so once one changes, the later questions may no longer be the ones to ask. | **Won't change** (by design of the engines) |
| 4 | "Don't suggest this dish" felt no different from "Find another" | Tester 2: Find another 4 · 3 | One "Find another" button | **Fixed 11/18** (i4-A10, i4-A22, PR #55) |
| 5 | The room disappears when the host leaves it | Tester 1: Group 1 · 3 | Hand the host role to the next member | **Under consideration** |
| 6 | Choosing "Nearby" should ask for location permission | Tester 2: Nearby 5 · 3 | Ask again when "Nearby" is chosen without the permission, and point to the app settings if it was denied for good. Today the app asks only on first launch. | **Planned for Iteration 5** |
| 7 | The 15-second round is tight | Tester 2: Group 7 · 4 | Keep a limit so rounds do not drag; consider making it adjustable | **Kept;** an adjustable limit is under consideration |
| 8 | Settings could use an explicit Save button for allergies | Tester 1: Allergy filter 4 · 4 | Keep. Each chip is saved when tapped, as step 4 confirmed, and the team finds this clear enough. | **Won't change** |
| 9 | With all 19 allergens selected, raw fish is still proposed | Tester 1: severe, twice | Expected behavior (Section 3) | **Closed;** the step is rewritten |

## 5. Deviations and limits

- **Two testers.** Each step has at most two results, and tester 2 rated only the steps they commented on.
- **The per-session measures planned in Testing Documentation 4.2 were not collected:** questions asked, time to decision, proposals until accepted, and the three 1–5 ratings. The sheet recorded pass/fail and one optional rating per step instead.
- **Nearby restaurants:** the key story's criterion ("within 7 questions; within 600 m of 서울대입구역 or 500 m of 낙성대역") was checked only as "at least one listed place is near the stations". The question count and the distances were not recorded.
- **Find another / undo** was run with the ban links that Iteration 4 later removed (PR #55), and "Start over" was covered by Home and Resume.
- **Results describe the 11/16 build.** The fixes in Section 4 have not been retested.
- **Evidence is the sheet only.** No screenshots, recordings or server logs were kept.

## 6. Plan for cycle 2 (2026-11-23)

As planned at the Iteration 4 TA meeting, with the decisions above:

- **A shorter script:** only a quick check of the steps that passed.
- **New Iteration 4 features first:**
  - group voting and the host's "Find another";
  - menu-category results;
  - the single "Find another";
  - the price range filter;
  - directions, once PR #61 is merged.
- **Rewrite the two boundary steps of Section 3.**
- **Show recommendation quality with real users:** collect ratings and session logs.
- **Keep a screenshot of each rejected step** as evidence.
