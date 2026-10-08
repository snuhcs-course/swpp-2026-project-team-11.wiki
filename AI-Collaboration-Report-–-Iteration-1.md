# AI Collaboration Report – Iteration 1 (2026-09-28 ~ 2026-10-08)

- **Written by:** Shinseo Kim
- **Contributors:** Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee
- **Tools:** Claude Code (Opus 5.5) for Shinseo, Seungho and Bonjae; OpenAI Codex for Mingyu. Gemini 3.5 Flash and Flash-Lite run inside the product.

## 1. 🤖 Where AI Was Used

| Member | Task | Evidence | Tool |
|---|---|---|---|
| Shinseo Kim | P5–P8 menu DB, feature extraction | `backend/menus/` + 37 tests (ce9ac6b, ad659a8, d8e955c, a63e7ed), README 4c55cea, Design Doc v1.3 | Claude Code |
| Mingyu Lee | P10/P11 decision-tree engine | `backend/question_engines/decision_tree/`, [PR #1](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/1) | Codex |
| Seungho Lee | P13/P14 LLM engine | `backend/question_engines/llm/`, [PR #3](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/3) | Claude Code |
| Bonjae Ku | P17/P19 engine–UI wiring | REST engine choice and app selector, [PR #2](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/2) | Claude Code |

**Done without AI:**
- API keys in `.env`, kept out of AI chats
- Scope and integration decisions
- Real-API runs and the phone check
- PR review

## 2. 💬 Prompt History

All prompts are quoted verbatim on [[AI Collaboration Report – Iteration 1 – Prompt Log]].

## 3. ✅ What AI Did Well

- **Shinseo**
  - Derived menu-cleaning rules from real data (`normalize.py` L17–49).
  - Tagged 238 dishes with 0 failures.
  - About 2.8 h saved against the plan.
- **Mingyu**
  - Adapted the prototype to the team schema, with rejection, undo and restore. 78 tests passed.
  - A paired benchmark of 24 targets kept `greedy`: lookahead had the same first-guess match (11/24) and saved only 0.67 questions.
- **Seungho**
  - Matched the p10/p19 contracts; a full REST session passed `check_state`.
  - Measured the latency and switched the model (`config.py:14`): 2–12 s became 1–2 s.
  - 119 tests pass in CI.
- **Bonjae**
  - Wired the LLM engine in one session (183 backend, 58 client and 34 on-device tests).
  - Eight deliberate breakages each failed a test.
  - Raised the timeout to 30 s (`RetrofitInstance.kt` L30) before a real 18.8 s step.

## 4. ⚠️ Hallucinations / Errors

- **Shinseo**
  - The plan set `temperature=0` against the Gemini 3 default (`extractor.py` L49).
  - Sorted dinner before lunch (`services.py` L55); caught in self-review.
  - Gemini tagged `고기든든` inconsistently.
- **Mingyu**
  - Snapshot identity omitted the feature schema, and rejected-menu handling was wrong; both fixed in a7cc103.
  - Group guesses still listed a rejected dish; fixed in f445778.
- **Seungho**
  - Set an 8 s timeout, but Gemini rejects deadlines under 10 s, so every call fell back (fixed in b9bdad3).
  - Built the first version on a stale base, then rewrote it.
  - Gemini asked near-duplicate questions.
- **Bonjae**
  - The README claimed retries "never answer twice", but Try again after a failed Back undid two steps (`RecommendViewModel.kt` L74–80); caught in review.
  - `git filter-branch` rewrote signed merge 16f2aaf; caught before push.

## 5. 🔁 Prompt Revisions (full text in the log)

- **Shinseo:** adding the MVP need ("오늘 뭐 먹을 수 있는지") to the planning prompt removed multi-day fetching.
- **Mingyu:** naming the specific earlier implementation made the target explicit.
- **Seungho:** "based on the P9 version" became "feat/p10 … feat/p19 두 브랜치 참고해서". Naming the integration branches made the agent reuse p10's answer IDs and step shapes.
- **Bonjae:** "기존 PR 참고해서" became "keep it concise". Copying the PR style had produced long commit bodies.

## 6. ✋ Manual Fixes and Why

- Nobody hand-edited generated code. Humans found the problems in tests, real runs and review, and the fixes went back through the tools.
- Other hand work:
  - Shinseo pushed to GitHub because the agent's shell could not authenticate.
  - Seungho chose the free-tier model and declined a per-step time budget.
  - Bonjae wrote the README and docs.
- File-level AI attribution comments are still missing.

## 📌 Takeaway for Iteration 2

- Put the integration contract, real-API limits and the git identity in the first prompt.
- Add AI attribution comments as code is generated.
