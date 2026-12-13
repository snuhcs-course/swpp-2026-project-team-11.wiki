# UAT Analysis – Iteration 5

| | |
|---|---|
| **Session** | In-class UAT cycle 2, 2026-11-23 |
| **Testers** | Two students from other teams (tester 1, tester 2) and the TA, no coaching |
| **Device and build** | Samsung Galaxy S23 (Android 14), as recorded in the sheet. The app as of the end of Iteration 4: `main` was at `af9a46e`, and no Iteration 5 PR had merged yet (the first merged on 11/25). English, live server. |
| **Script** | The 34 steps of the [cycle 2 UAT sheet](https://docs.google.com/spreadsheets/d/1bcuT_5MhlKgTW9-uNhhpIbGSmEc8BomxjBnImNJ0fMo/edit?usp=sharing) over the same five requirements, Given-When-Then, positive and negative |
| **Evidence** | The sheet's three tester tabs: pass/fail, an optional 1–5 satisfaction rating per step, and comments. Two tabs carry the template's earlier dates (11/16, 11/18); all three were run on 11/23. |

The key stories and their pass criteria are unchanged since Iteration 3 ([Requirements & Specifications, Section 5.1](Requirements-&-Specifications#51-key-user-stories-for-uat)). Cycle 1 is in [[UAT Analysis – Iteration 4]].

## 1. Summary

- **102 step results** (34 steps × 3 testers): **79 accepted, 3 rejected, 20 not tested.** The TA ran 18 of the 34 steps.
- **Primary criterion met by all three testers:** each accepted a dish within 3 proposals and 2 minutes of tapping Start.
- **Two rejections are allergy cases** (Section 3). Rechecked after the beta, both came from the tester's allergy settings, not from the app.
- **Mean satisfaction:** tester 1 4.13 (30 rated steps), tester 2 4.50 (22), TA 4.88 (17). Two steps got 2 or lower: going back to an earlier question is slow (2), and the group allergy case (1).

## 2. Changes since cycle 1

| Change | Why |
|---|---|
| 61 steps → 34. Steps that passed in cycle 1 became quick checks | Planned at the Iteration 4 TA meeting |
| The all-19-allergen steps now expect "no proposed dish carries any of the 19 tags, or the no-dish screen" | Cycle 1 expected only the no-dish screen ([[UAT Analysis – Iteration 4]], Section 3) |
| "Recommend now with 0 answers" removed | The button is hidden until the first answer, by design |
| New group steps: voting ("Agree", "Popular"), the host's "Find another", "Go here" → "Meet at", leaving a started room, joining as a named guest, accounts | Iteration 4 features (PRs #56, #58) |
| One "Find another" instead of the ban links | PR #55 |

## 3. Results by requirement

A = accepted, R = rejected, NT = not tested.

| Requirement | Steps | Acceptance criteria (summary of the script) | Tester 1 | Tester 2 | TA | Met |
|---|:---:|---|:---:|:---:|:---:|---|
| Solo menu decision | 8 | First question within about 2 s; one menu with a short reason and places with dish, price, pin and walking time; a menu accepted within 3 proposals and 2 minutes; "Recommend now" proposes at once; airplane mode shows a retry banner, no crash | 8 A | 8 A | 8 A | ✅ all three |
| Find another / undo | 4 | "Find another" gives a different menu, not a variant; proposed menus do not come back and are listed; tapping an earlier question asks it again; Resume keeps the answers | 4 A | 4 A | 3 A · 1 R | ✅ testers 1, 2; ❌ TA (a variant came back) |
| Nearby restaurants | 3 | "Nearby" lists places within a 10-minute walk or says none are; "Anywhere" reaches a restaurant near a station; location off shows a note, no crash | 3 A | 3 A | 2 A · 1 NT | ✅ all who ran it |
| Allergy filter | 6 | Chosen allergens persist; no proposed dish or listed menu contains them; with all 19, no dish carries any of them or the no-dish screen appears | 6 A | 5 A · 1 R | 1 A · 5 NT | ✅ tester 1; ❌ tester 2 (all-19 boundary); TA not run |
| Group Mode | 13 | Wrong codes rejected; both phones show the same question, then the same 1–2 restaurants within 4 questions, each member's own safe dish first; a silent member times out as "I'm not sure"; only the host recommends, finds other places and decides; agreement shows on both phones within 5 s; nobody rejoins a started room; guests join by name | 9 A · 4 NT | 12 A · 1 R | 3 A · 10 NT | ✅ tester 1 on the steps run; ❌ tester 2 (all-19 boundary); TA partial |
| **Total** | **34** | | **30 A · 4 NT** | **32 A · 2 R** | **17 A · 1 R · 16 NT** | |

No reason was recorded for the steps not tested.

### Rejected steps

| Step and expected result | Outcome | Analysis | Follow-up |
|---|---|---|---|
| Allergy filter 6: all 19 allergens → no proposed dish carries any of them, or the no-dish screen | Tester 2: rejected, 3 / 5. Mackerel was chosen, but 생선구이 (grilled fish) was proposed. | **Possible real miss.** Mackerel is one of the 19. Allergen tags are LLM estimates from the dish name, and a name that does not say which fish (생선) may be tagged without mackerel. The shared snapshot has no 생선구이 (its 고등어구이 is tagged mackerel), so the tag used on 11/23 cannot be checked from it. | **Resolved, not a defect.** Rechecked after the beta: neither case reproduced; both came from the tester's allergy settings, not from the app. |
| Group Mode 6: member B with all 19 → "no restaurant has a dish for everyone", or B's dish carries none of them | Tester 2: rejected, 1 / 5. Crab was among the chosen allergies, and 꽃게탕 (crab stew) was recommended. | **Not determined.** A member's allergies remove dishes only from that member's choice, so 꽃게탕 is correct as member A's dish (A had none) and wrong as B's. The sheet does not say whose row it was. | **Resolved, not a defect.** Rechecked after the beta: neither case reproduced; both came from the tester's allergy settings, not from the app. |
| Find another / undo 1: "Find another" → a different menu, not a variant | TA: rejected, 4 / 5. 돼지고기구이 → 소금삼겹. | Restaurant menus are grouped into 267 dish types (PR #60), but near-duplicates remain between campus menus, which are tagged one by one, and dish types. The alpha test found the same (순대국, [Testing Documentation, Section 6](Testing-Documentation#6-alpha--beta-testing)). | **Open.** |

## 4. Feedback

Comments in the sheet are in Korean and paraphrased here.

| # | Feedback | Step · rating | Status |
|:---:|---|---|---|
| 1 | The menu icon on a place is unclear | Tester 1: Solo 5 · 3 | **Fixed in Iteration 5:** each place has labelled "All menus", "Directions" and "Open in maps" buttons (PR #77) |
| 2 | Going back to an earlier question is slow | Tester 1: Find another 3 · 2 | **Open.** The beta measures the response time per endpoint (Firebase Performance). |
| 3 | In Korean, the questions did not appear | Tester 2: Solo 2 · 3 | **Open;** not reproduced yet |
| 4 | A place lists too many dishes | Tester 2: Solo 3 · 4 | **Open** |
| 5 | The location prompt did not come back until the app was restarted | Tester 2: Nearby 3 · 4 | **Superseded.** The re-ask (PR #68) was followed by area choice (PRs #70, #72): the location no longer filters anything. It is asked for the map only, from the map's location button or Settings (PR #78). |
| 6 | Show how many menus remain as the questions narrow them | TA: Solo 2 · 5 | **Open;** an alpha tester asked the same |
| 7 | A "finding your menu" style message would help | TA: Solo 3 · 5 | **Open** |
| 8 | "Find another" feels slow | TA: Find another 2 · 5 | **Open;** measured in the beta as above |
| 9 | Cannot tell which restaurant I agreed with | TA: Group 10 · 4 | **Fixed:** the heart fills once this phone agrees (PR #77) |

### Cycle 1 feedback addressed in Iteration 5

| Cycle 1 feedback | Iteration 5 |
|---|---|
| The room disappears when the host leaves | The next member in join order becomes host (i5-P8, PR #66) |
| The 15-second round is tight | The host picks 10, 15, 30 or 60 s; 15 s by default (i5-P11, PR #67) |
| "Nearby" should ask for location | See item 5 above |
| Near-identical menus come back (retest) | Partly: one variant rejection by the TA |
| Members should vote; the host should get other restaurants (retest) | Accepted by testers 1 and 2 and by the TA |

## 5. Deviations and limits

- **Uneven coverage:** the TA ran 18 steps, and tester 1 skipped four group steps. Most allergy and group steps have one or two results.
- **Not in the script:** the price range filter and directions, both planned for cycle 2 in the Iteration 4 analysis.
- **Ratings stay per step and optional.** The per-session measures of Testing Documentation 4.2 were not collected.
- **No session logs:** the server interaction log was added on 11/29 (PR #73), after this session.
- **No screenshots** of the rejected steps, although the cycle 2 plan asked for them. This is why the two allergy cases cannot be settled from the evidence.
- **The build predates Iteration 5.** Items marked fixed above have not been retested in a UAT; the alpha test (11/30) ran the Iteration 5 build.

## 6. Next

- Reproduce the two allergy cases before the beta build freeze (2026-12-06); severity per the [[Beta Testing Plan]]: wrong allergy handling is `sev:critical`.
- Triage the open items together with the alpha findings ([Testing Documentation, Section 6.2](Testing-Documentation#62-alpha-results)).
