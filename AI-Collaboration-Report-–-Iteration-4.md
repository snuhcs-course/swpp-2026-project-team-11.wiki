# AI Collaboration Report – Iteration 4 (2026-11-07 ~ 2026-11-20)

- **Contributors:** Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee
- **Tools:** Claude Code (Opus 5.5) for Bonjae, Shinseo and Seungho; Seungho also used Claude's design canvas. OpenAI Codex (GPT-6 Astra, GPT-6.1 Terra) for Mingyu. Copilot reviewed #50. In the product: an LLM tagged the 267 dishes, and GPT-6 Luna played the members in the group benchmark.
- **Coverage:** 721 prompts (Bonjae 94, Shinseo 132, Mingyu 400, Seungho 95). Mingyu's export starts on 11-13. The dish list (11-10) and the popularity grades were done in ChatGPT on the web and are not exported.

## 1. 🤖 Where AI Was Used

| Member | Task | Evidence | Tool |
|---|---|---|---|
| Bonjae Ku | P3 group engine and benchmark, A23 price filter, A25 directions, A27 distance default, reviews, wiki | PRs #48, #50, #59, #61, #63 | Claude Code |
| Shinseo Kim | P6 login, A10/A22 one "Find another", A13 group "Find another", A16 fixes, A26 UTF-8 reads, reviews, UAT sheet and analysis, schedule, wiki | PRs #49, #55–#57, #62 | Claude Code |
| Mingyu Lee | P19 menu-category engine: 267 dish types, 53 features, simulated users, RL training, mini PC deploy; reviews | PR #60 | Codex |
| Seungho Lee | P9 group rooms (design canvas, then Compose), A1 slider, A4 faster start, A7 loading, A19 votes, UAT sheet review | PRs #51–#54, #58 | Claude Code |

**Done without AI:**
- **Merging:** people merged every PR except #48 and #54, which Bonjae's agent merged when told to (log 38, 44).
- **Testing and demo:** the in-class UAT, and both demo videos, which Seungho recorded himself (log 93).
- **Accounts and decisions:** the OAuth consent screen (Shinseo, log 55–60), the server keys, the dish-list rules and the meeting decisions.

## 2. 💬 Prompt History

All prompts, quoted verbatim, are on [[AI Collaboration Report – Iteration 4 – Prompt Log]].

## 3. ✅ What AI Did Well

- **Bonjae:** The group engine came with a frozen benchmark. With LLM members, a group asked 20 questions against 34–51 in separate sessions, with extra regret within .02 in 5 of 6 situations (Testing Documentation 3.2).
- **Seungho:** Votes went from the first canvas mock-up to PR #58 in about half an hour (log 67, 16:43 → 17:14).
- **Mingyu:** The final training data needs no LLM call: 400,000 rule-based simulated meal profiles (log 229, 284), watched on a live dashboard (log 171). The catalogue maps 7,475 of 7,698 sales menus to the 267 dish types.
- **Shinseo:** Merging #56 after #58 and #60, the agent carried over #60's allergy filter and fixed a regression where each vote reset the result view. Each #57 fix was checked by reverting it: three tests then failed for the right reason.

## 4. ⚠️ Hallucinations / Errors

- **Mingyu:**
  - The first RL runs used up his weekly Codex limit and extra credits without a usable model (log 67). The untrained model scored higher than the trained one (log 70).
  - Later runs proposed with almost no questions (log 302, 303), accepted nothing (log 326), or always led to ramen (log 331). The cause, found on 11-18: the decision tree normalised acceptance probabilities to sum to 1, losing absolute confidence (log 388).
- **Bonjae:** The agent reported "Find another" as tested, but had used a made-up two-item menu. When asked (log 66), it admitted this and retested on real data.
- **Seungho:** The agent said the demo server lacked votes, judging from a local branch name, although #58 was merged (log 89).
- **Shinseo:**
  - The agent named commits `i4-A19`, an ID the schedule already used; they were reworded to A22.
  - It reported #61 and #63 as open after Shinseo had merged them (log 122).

## 5. 🔁 Prompt Revisions (full text in the log)

- **Bonjae, reviews (log 39 → 68):** "concise하게" still gave reviews of 1,727–2,714 characters on #52–#54. After "지금도 말이 너무 길어" and a saved note on length, the reviews of #55–#57 were 410–611.
- **Mingyu, evaluation first (log 28 → 49):** After dozens of unusable runs, he had the agent rebuild the evaluation before any training ("제대로된 검증부터").
- **Mingyu, reward (log 309 → 323 → 327):**
  - The costs were revised several times (a proposal at 3× a question, then −30). The shipped run uses accept +100, question −5, proposal −20, and −100 for failing at the 20-request cap (Testing Documentation 3.3).
  - Together with a new structure (log 347–349), this gave the checkpoint shipped in #60.
- **Shinseo, asking first (log 108):** He had the agent ask before writing the UAT analysis. Its questions brought out the team's decisions, for example that raw fish passing all 19 allergen chips is expected.

## 6. ✋ Manual Fixes and Why

- **Mingyu** corrected dish data by hand, because judging real dishes needed a person:
  - feature values, such as 냉면's broth at 0.8 ± 0.15 (log 154);
  - popularity grades, dropping 덮밥, 국 and 두부요리 (log 236);
  - the agent's feature-extraction prompt (log 128).
- **Seungho** tested on his own phone (log 42) and recorded the demo videos.
- No session shows code edited by hand; keys were entered outside chat.

## 📌 Takeaway for Iteration 5

- Fix the evaluation before training, and keep held-out cases. The shipped RL policy was picked by its training score (Testing Documentation 3.3).
- Ask how and on what data a claim was tested, and re-read PRs, branches and servers before acting on an agent's report.
