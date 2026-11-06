# AI Collaboration Report – Iteration 3 (2026-10-24 ~ 2026-11-06)

- **Contributors:** Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee
- **Tools:** Claude Code (Opus 5.5) for Bonjae, Shinseo and Seungho; OpenAI Codex (mostly GPT-6.1 Terra) for Mingyu. In the product: Gemini for menus, features and allergens.
- **Coverage:** Mingyu's export starts on 11-02; #15, #25–#27, #31 and #43 have no sessions to review.

## 1. 🤖 Where AI Was Used

| Member | Task | Evidence | Tool |
|---|---|---|---|
| Bonjae Ku | P15 map, A1 allergies, A2 Naver crawl, A4–A7, A10–A14 result screen and bans, A20 icon, P21 human evaluation | PRs #16–#18, #20–#22, #25, #26, #28, #29, #33–#37, #46–#48 | Claude Code |
| Shinseo Kim | P9 general-menu DB, A3 `main` integration, A8 구시아푸드마켓, shared-DB import, 18 reviews | PRs #23, #24, #30 | Claude Code |
| Mingyu Lee | A16 server URL, A17 restaurants by distance, A19 interaction log, mini PC deploys, RL retraining (unmerged) | PRs #41, #42, #45 | Codex |
| Seungho Lee | P4 prototype in a Claude design canvas, then the Compose client; A15 redesign; A18 RL default | PRs #19, #40, #44 | Claude Code |

**Done without AI:**
- Merging: people merged every PR except #16 and #19, which agents merged when told to.
- Real-phone testing and design decisions (Seungho, Mingyu).
- Accounts, billing, keys and the APK submission (Shinseo, Mingyu).
- P21 ratings, except Bonjae's (§6).

## 2. 💬 Prompt History

All prompts, quoted verbatim, are on [[AI Collaboration Report – Iteration 3 – Prompt Log]].

## 3. ✅ What AI Did Well

- **Bonjae:** The A2 crawl matched 809 of 1,132 shops with 0 failures, giving 11,464 menu items (`backend/README.md` L748).
- **Shinseo:** The agent priced runs before paying. A 30-store trial made exactly 38 calls; a dry run predicted about 387.
- **Mingyu:** It reused 7,687 feature profiles on the mini PC without re-extraction, raising the candidates from 95 to 6,226. #42 came 6 minutes after the bug report, with tests (`0cab05c`).
- **Seungho:** It turned the prototype into a 12-commit Compose app in about 17 minutes (#19, +3,214/−2,013).

## 4. ⚠️ Hallucinations / Errors

- **Seungho:**
  - Without an emulator, the agent said the screens "match closely"; Seungho found 10 defects on the emulator.
  - It reported no reviews on #40 by reading only `reviewDecision`. Two P2 bugs posted before the merge are still open.
- **Mingyu:**
  - The retrained RL "raised acceptance" from 25% to 31%, but its reward favoured speed, so it recommended at once 99.97% of the time (log 98–103). It was not deployed; about 6.5 hours were lost.
  - From one synthetic replay, the agent denied a 버거운버거 bias that phone logs then confirmed.
- **Shinseo:** The agent "corrected" the heuristic-evaluation date to the wrong day and saved it to memory (log 105).
- **Bonjae:**
  - "APK에는 문제가 없습니다" was wrong: the icon cause came from outside, and #46 is unverified on a Galaxy phone.
  - Agent reviews missed three bugs that people found: `a47e96b` (Mingyu), and `ff6bf77` and `15e7488` (Shinseo).

## 5. 🔁 Prompt Revisions (full text in the log)

- **Bonjae, reviews (log 38 → 40):** Adding "해당 PR 변경점에 대한 부분만 리뷰해" and dropping corner cases cut a review from 7,553 to 1,880 characters. Later prompts set these limits up front.
- **Mingyu, simulated user (log 81 → 83):** "사용자를 꼭 llm으로 모델링할 필요가 없잖아" removed the LLM cost. The next revision ("그냥 최대한 빠르게 수락시키면 좋은거잖아", log 88) set no minimum number of questions, which caused the instant recommendations above.
- **Seungho, jumping question (log 135, 137 → 138):** Two prompts that only described the symptom failed. Naming a likely cause ("그 영역 자체가 사라지는 판정이 되는지") fixed it.
- **Shinseo, import (log 34):** "이름만 하고" cut a 3–4-hour estimate to about 387 calls.

## 6. ✋ Manual Fixes and Why

- No session shows code edited by hand. Keys went into settings by hand, to keep them out of chat.
- At Bonjae's request, Claude pre-filled Bonjae's two feature-review workbooks (5 X marks, log 220–222). Bonjae reported checking every row and kept all five marks. They count as Bonjae's ratings, with an anchoring caveat (`1425380`, [review README](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/91e328d/feature_benchmark_results/2026-11-02-review/README.md)).
- Mingyu rated by hand but overwrote the values instead of marking X; the collector converted the differences to X marks.

## 📌 Takeaway for Iteration 4

- Ask for a screenshot, a test run or the denominator, not the agent's word that something works or improved.
- Before merging, read the review comments, not only the review status. (Iteration 2's advice to fix pass bars first was kept for P21.)
