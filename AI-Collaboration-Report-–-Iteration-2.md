# AI Collaboration Report – Iteration 2 (2026-10-09 ~ 2026-10-23)

- **Contributors:** Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee
- **Tools:** Claude Code (Opus 5.5) for Bonjae, Shinseo and Seungho; OpenAI Codex for Mingyu. In the product: Gemini 3.5 Flash-Lite via OpenRouter (LLM engine), Gemini 3.5 Flash or `gpt-6-luna` (menu pipeline), `gpt-6-luna` and Claude Haiku 5.5 (benchmark users).

## 1. 🤖 Where AI Was Used

| Member | Task | Evidence | Tool |
|---|---|---|---|
| Shinseo Kim | P7/P8 menu preprocessing, Supabase, daily workflow; PR reviews | [PR #5](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/5); reviews of #6, #10–#12 | Claude Code |
| Mingyu Lee | P11 v2 features (mean/std), preference policy | [PR #10](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/10), [#11](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/11) | Codex |
| Seungho Lee | P3 OpenRouter, P4 fewer repeated questions | [PR #6](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/6) | Claude Code |
| Bonjae Ku | A1 pytest, A2 tunnel, A3 `AGENTS.md`, A4 menu model, P12 feature benchmark, P16/P17 engine benchmark | PRs [#7](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/7), [#8](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/8), [#9](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/9), [#12](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/12), [#13](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/13), [#14](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/14) | Claude Code |

New files carry the `# AI-generated: written with <tool> (<company>) and reviewed by the team.` marker, now required by `AGENTS.md` (PR #8).

**Done without AI:**
- Choosing the models and the budget for paid runs
- Deciding the merge order (#5 → #10 → #11)

## 2. 💬 Prompt History

All prompts, quoted verbatim, are on [[AI Collaboration Report – Iteration 2 – Prompt Log]].

## 3. ✅ What AI Did Well

- **Team setup (Bonjae):** `AGENTS.md` (PR #8) put the contracts, test rules and "ask before" list in one file for Claude Code and Codex; later PRs (#10–#14) from both tools follow its commit format.
- **Shinseo:** A person accepted 205 of 211 lines of its fixed-menu catalog; in review it caught a #11 rule that emptied a new day's menu after one failed extraction (`5737505`).
- **Mingyu:** Reproduced a recorded 15-question session as a regression test before changing the policy; the new policy proposes the same dish after 7 answers (PR #11).
- **Seungho:** Built a simulated-user benchmark first, so the fix was measured: repeated questions fell from 8/194 to 3/185, for $1.90 in total (PR #6).
- **Bonjae:** The engine benchmark (PR #14) ran 600 sessions with 0 errors; the tunnel (PR #9) was checked end to end on an emulator over campus Wi-Fi.

## 4. ⚠️ Hallucinations / Errors

- **Shinseo:** The first real run merged flavor variants (양념치킨 → 치킨) and split toppings into dishes; prompt fixed in `d253cb8`.
- **Mingyu:** A Windows-only test sent `SIGTERM` to the test process itself and killed pytest; changed to `signal.raise_signal` (PR #10).
- **Seungho:** Counting repeats from the transcripts, the agent first took an "A or B" follow-up ("stew or soup?" → "a stew?") for a repeat, then corrected it.
- **Bonjae:**
  - `serve_public` claimed to stop both processes, but a closed terminal (SIGHUP) left them running; caught by a manual check, fixed in `81f4ca5`.
  - The engine benchmark passed its own tests, but two reviews found uncounted retries, questions after the last rejection and unchecked scenarios on resume (`7062977`, `fdbf5d2`, `563defb`).
  - The app still says the LLM engine "needs GOOGLE_API_KEY" after P3 moved it to `OPENROUTER_API_KEY` (`strings.xml` L62); no test checks message text.

## 5. 🔁 Prompt Revisions (full text in the log)

- **Bonjae:** The first benchmark report averaged over all situations; the revised prompt asked for every number per situation, since finding the served dish and finding a substitute measure different things (PR #14).
- **Shinseo:** Asking for fixed rules for menus that never change, instead of sending every line to Gemini, cut a day's Gemini lines to 39 of 206 (PR #5).
- **Seungho:** Instead of 40 sessions × 4 runs (about $2.5), the revised prompt asked for a smaller run without a paid judge: 20 sessions for about $0.33 (PR #6).
- **Mingyu:** Scoring straight from a recipe gave 비빔국수 hot 0.3 / cold 0.3; asking to walk through the cooking stages to the finished dish first gave hot 0.0 / cold 0.95 (3 test dishes, research only).

## 6. ✋ Manual Fixes and Why

- No member's sessions show code edited by hand.
- The fixed-menu catalog is corrected by people only, never regenerated (`AGENTS.md`), as people already reviewed it.
- Done by hand instead: Supabase and `.env` (Shinseo, account and password), branch names and PR targets (Seungho), pushing and opening PRs (Bonjae).

## 📌 Takeaway for Iteration 3

- Commit the evaluation thresholds before running a benchmark.
- Check user-facing text when a setting is renamed; add a test that names the right key.
- The session exporter missed a Gemini key and our student IDs; add them with `--redact-term`.
