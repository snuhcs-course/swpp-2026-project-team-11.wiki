# AI Collaboration Report – Iteration 2 (2026-10-09 ~ 2026-10-23)

- **Contributors:** Bonjae Ku, Shinseo Kim, Mingyu Lee, Seungho Lee
- **Tools:** Claude Code (Opus 5.5) for Bonjae, Shinseo and Seungho; OpenAI Codex for Mingyu. Inside the product: Gemini 3.5 Flash-Lite through OpenRouter (LLM engine), Gemini 3.5 Flash or `gpt-6-luna` (menu pipeline), `gpt-6-luna` and Claude Haiku 5.5 (simulated users in the benchmarks).

## 1. 🤖 Where AI Was Used

| Member | Task | Evidence | Tool |
|---|---|---|---|
| Shinseo Kim | P7/P8 menu preprocessing, Supabase, daily workflow; PR reviews | [PR #5](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/5); reviews of #6, #10–#12 | Claude Code |
| Mingyu Lee | P11 v2 features (mean/std), preference policy | [PR #10](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/10), [#11](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/11) | Codex |
| Seungho Lee | P3 OpenRouter, P4 fewer repeated questions | [PR #6](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/6) | Claude Code |
| Bonjae Ku | A1 pytest, A2 tunnel, A3 `AGENTS.md`, A4 menu model, P12 feature benchmark, P16/P17 engine benchmark | PRs [#7](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/7), [#8](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/8), [#9](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/9), [#12](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/12), [#13](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/13), [#14](https://github.com/snuhcs-course/swpp-2026-project-team-11/pull/14) | Claude Code |

New files carry the `# AI-generated: written with <tool> (<company>) and reviewed by the team.` marker, now required by `AGENTS.md` (PR #8).

**Done without AI:**
- Reviewing the fixed-menu catalog line by line (6 of 211 lines corrected, PR #5)
- Choosing the models and the budget for paid runs
- Deciding when and in what order to merge PRs (#5 → #10 → #11)

## 2. 💬 Prompt History

All prompts, quoted verbatim, are on [[AI Collaboration Report – Iteration 2 – Prompt Log]].

## 3. ✅ What AI Did Well

- **Team setup (Bonjae):** `AGENTS.md` (PR #8) put the team's contracts, test rules and "ask before" list in one file read by both Claude Code and Codex. Later PRs (#10–#14), from both tools, use the commit format and separate test commits.
- **Shinseo:** Built a fixed-menu catalog that a person accepted for 205 of 211 lines. In review, caught a rule in #11 that emptied a new day's menu after one failed extraction (fixed in `5737505`).
- **Mingyu:** Reproduced a recorded 15-question session as a regression test before changing the policy; the new policy proposes the same dish after 7 answers (PR #11).
- **Seungho:** Built a simulated-user benchmark first, so the repeat fix was measured: repeated questions went from 8/194 to 3/185 (PR #6). The whole investigation cost $1.90.
- **Bonjae:** The engine benchmark (PR #14) ran 600 sessions with 0 errors; the tunnel (PR #9) was checked end to end on an emulator over campus Wi-Fi.

## 4. ⚠️ Hallucinations / Errors

- **Shinseo:** The first real run merged flavor variants (양념치킨 → 치킨) and split toppings into dishes; prompt fixed in `d253cb8`.
- **Mingyu:** A Windows-only test sent `SIGTERM` to the test process itself and killed pytest; changed to `signal.raise_signal` (PR #10).
- **Seungho:** LLM judges disagreed on borderline repeats, so the agent counted them from the transcripts; it first counted an "A or B" follow-up ("stew or soup?" → "a stew?") as a repeat, then corrected it.
- **Bonjae:**
  - `serve_public` claimed to stop both processes, but a closed terminal (SIGHUP) left the server and `cloudflared` running. Caught by a manual check; fixed in `81f4ca5`.
  - The engine benchmark passed its own tests but had bugs found in two reviews: retries were not counted, a session kept asking after the last dish was rejected, and a resumed run did not check the scenario set (`7062977`, `fdbf5d2`, `563defb`).
  - The app still tells users the LLM engine "needs GOOGLE_API_KEY", although P3 moved it to `OPENROUTER_API_KEY` (`client/.../strings.xml` L62). No test checks message text; found while writing this wiki.

## 5. 🔁 Prompt Revisions (full text in the log)

- **Bonjae:** The first benchmark report averaged over all situations. The revised prompt asked for every number per situation, because "find the served dish" and "find a substitute" measure different things. The report and every table were rebuilt that way (PR #14).
- **Shinseo:** Asking for fixed rules for menus that never change, instead of sending every line to Gemini, cut a day's Gemini lines to 39 of 206 (PR #5).
- **Seungho:** The first comparison plan was 40 sessions × 4 runs (about $2.5). The revised prompt asked for a smaller run without a paid judge, so the final comparison of 20 sessions cost about $0.33 (PR #6).
- **Mingyu:** Scoring straight from a recipe gave 비빔국수 0.3 for both hot and cold. The revised prompt asked to walk through the cooking stages and infer the finished dish first; 비빔국수 became hot 0.0 / cold 0.95 (3 test dishes, research only, not yet in the pipeline).

## 6. ✋ Manual Fixes and Why

- The fixed-menu catalog is corrected by people only, never regenerated (`AGENTS.md`): a model cannot be trusted with lines a person already reviewed.
- **Shinseo:** No code edited by hand; Supabase and `.env` were set up by hand (account and password).
- **Mingyu:** No code edited by hand in the exported session (10/19–10/23).
- **Seungho:** No code edited by hand; he chose the branch name and the PR target.
- **Bonjae:** No code edited by hand in the sessions; he pushed and opened the PRs himself after checking them, and tested the tunnel on an emulator by hand, which found the SIGHUP bug.

## 📌 Takeaway for Iteration 3

- Write the evaluation thresholds before running a benchmark, and commit them first.
- Check user-facing text when a setting is renamed; add a test that names the right key.
- The session exporter missed a Gemini key and our student IDs; add them with `--redact-term`.
