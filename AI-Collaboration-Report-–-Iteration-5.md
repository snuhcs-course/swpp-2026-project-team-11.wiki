# AI Collaboration Report – Iteration 5 (2026-11-21 ~ 2026-12-04)

- **Contributors:** Bonjae Ku, Shinseo Kim, Mingyu Lee. Seungho Lee's session export had not arrived, so his work is not covered.
- **Tools:** Claude Code (Opus 5.5) for Bonjae and Shinseo; OpenAI Codex for Mingyu (GPT-6.2 Sol) and for Shinseo (GPT-6.1 Sol) once Claude Code's limits stopped him. In the product, an LLM writes each recommendation's reason.
- **Coverage:** 258 prompts, including answers to the agents' question forms (Bonjae 73, Shinseo 129, Mingyu 56), from the course session exporter.

## 1. 🤖 Where AI Was Used

| Member | Task | Evidence | Tool |
|---|---|---|---|
| Bonjae Ku | P8, P11, P14, P25 group and account features; A1 areas; A25 test bots; reviews; UAT and alpha sheets; wiki and wireframe; demo video | PRs #66–#70, #80 | Claude Code |
| Shinseo Kim | P2, P17 group result; A10, A13, A22 telemetry; ONE Store 1.0 and 1.1; Beta Testing Plan; TA slides; reviews | PRs #64, #65, #73, #74, #79, #82 | Claude Code, Codex |
| Mingyu Lee | Five-answer RL: new data, joint training, serving; reviews and merges; alpha sheet | PR #76 | Codex |

**Done without AI:**
- The in-class UAT and alpha sessions.
- The ONE Store and Firebase console steps, and the keys.
- The schedule's human hours.
- Merges, except #73 and #75–#78, which Mingyu's agent merged when told (log Mingyu 24, 28, 33).

## 2. 💬 Prompt History

All prompts, quoted verbatim, are on [[AI Collaboration Report – Iteration 5 – Prompt Log]].

## 3. ✅ What AI Did Well

- **Bonjae:** Four sub-agents built P8, P11, P14 and P25 in 17 minutes (log 23). Asked to verify (log 24), the agent reran each branch's tests and tried each feature on the emulator before opening #66–#69, all merged that day.
- **Bonjae:** The Testing Documentation reports fresh runs (815 backend, 286 unit and 107 on-device tests; View coverage 83.6%), and the wireframe was rebuilt from 29 emulator screens (log 58, 60).
- **Shinseo:**
  - Within 20 minutes of receiving the Firebase config, the agent confirmed a test crash upload, DebugView events and per-endpoint response times (log 79–81, #79).
  - His location survey (log 61) showed what survives when the location stays on the phone, which shaped #70 and #78.
- **Mingyu:** The five-answer policy was retrained and served in #76. On the same inputs, its CPU outputs matched the training runtime.

## 4. ⚠️ Hallucinations / Errors

- **Bonjae:**
  - **UAT APK (log 6–17):** the agent blamed a biometric permission and the Google sign-in library for a failed install. A byte comparison then showed the failing and the working file were identical ("제 분석이 틀렸습니다"). Google Drive had flagged the `.apk`; a zip worked. Cost: about 20 minutes.
  - **Documents written from code:** they described a list of past questions and an engine choice in Settings. The wireframe captures showed neither exists any more.
  - **#80 test bots:** showed the bot button only in debug builds. Shinseo noticed that testers get release builds (log Shinseo 84–87).
  - **Demo video:** the first recording ran two emulators at once and came out at 2–5 frames per second (log 72).
- **Mingyu (log 12–21):** asked why the predictor's loss stopped at 5,000 steps.
  - The agent had silently kept the old design: predictor first, then frozen. PPO had been given a checkpoint that failed an ordering check.
  - The dashboard still showed the previous run.
- **Shinseo:**
  - Claude Code's weekly and monthly limits stopped him mid-task (log 31–32, 103–104).
  - Replies came in English despite four requests for Korean (log 66, 68, 79, 85).

## 5. 🔁 Prompt Revisions (full text in the log)

- **Bonjae, verify first (log 23 → 24 → 33):** "완료되면 보고하고" returned the sub-agents' own test counts. After "테스트 확실히 했어? 에뮬레이터 돌려서 직접…", he put the emulator check into later requests.
- **Bonjae, wording (log 58 → 68):** "wordy하지 않게… ai slop 없도록" left some tables too terse. Adding "너무 concise하게… 압축된 것" got them rewritten.
- **Mingyu, answer mix (log 8 → 10):** merging "I'm not sure" into "Doesn't matter" made it dominate. "절반쯤 되게… 명확도 높음 중간 낮음 각각" set its share for each clarity level.
- **Mingyu, structure (log 14 → 21):** "함께 학습되는 구조로 가자… 초기 파라미터 값은 너가 세심히 초기화해두고" gave the jointly trained model in #76.
- **Shinseo (log 16):** "직접 텍스트를 줘" turned a list of source files into text he could paste into the ONE Store console.

## 6. ✋ Manual Fixes and Why

- **Shinseo** did the steps that need his accounts: the ONE Store forms (log 9–28), the Firebase project (log 79–80) and the alpha APK's Drive link (log 112).
- **Mingyu** could not reach the mini PC from his session, so he typed the agent's deploy instructions into a remote Codex session there (log 35).
- **Bonjae** gave the map key through the agent's question form, keeping it out of the repository and the wiki.
- No session shows code edited by hand.

## 📌 Takeaway for the Final Iteration

- Have agents check the running app before they report: two errors this iteration came from reasoning about code instead of looking at it.
- In reviews, check what each build type shows, because testers get release builds.
