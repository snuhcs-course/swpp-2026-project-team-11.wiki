# Requirements and Specifications

## 1. Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-26 | Initial draft |
| 1.1 | 2026-10-06 | Updated user stories, non-functional requirements and UI requirements (wireframe) for the Iteration 1 demo |
| 1.2 | 2026-10-07 | Added the MVP 2 LLM question engine: scope, user story US-11 and LLM failure handling |
| 1.3 | 2026-10-23 | Iteration 2: engine choice on the Start screen, no fixed question limit, set menus, daily menu updates, engine comparison, access from other networks |
| 1.4 | 2026-11-04 | Iteration 3: rewrote the abstract, scope and user stories around the current app (RL engine as default, restaurants near the stations, allergies, Korean, map, reasons, bans); fixed the five UAT user stories; replaced the Iteration 1 wireframe with the redesigned screens |
| 1.5 | 2026-11-04 | Replaced the screen-flow diagram with a wireframe built from emulator captures; renumbered the screen and failure tables to match it |
| 1.6 | 2026-11-04 | Competitive landscape: named the competitors, added Siksha, and stated how Metchu! differs |
| 1.7 | 2026-11-06 | Replaced the five UAT stories with the six key stories presented at the Iteration 3 TA meeting (final) and linked them to US-1 to US-13 |

## 2. Project Abstract

Metchu! is a mobile app that helps people around SNU decide what to eat. Instead of scrolling through long lists on delivery or map apps, the user answers a few simple questions such as "Do you feel like something spicy?" on a five-step scale from "Not at all" to "Very much", with "I'm not sure" always available. Each answer narrows down the menus that are actually on sale for that meal, at the SNU cafeterias and at restaurants near 서울대입구역 and 낙성대역, and the app asks another question only while it is likely to change the recommendation. It then proposes one menu, explains in a sentence or two why it fits the answers, and shows where it is served, at what price and how far away on a map. If the user does not like the proposal, "Find another" suggests the next-best menu without starting over, and every step can be undone. Menus that may contain one of the user's allergens are never proposed. The questions are chosen by a reinforcement-learning policy over tagged food features; a decision tree and an LLM engine are kept for comparison. The app runs in English and Korean. Later iterations will add a context-based starting point and Group Mode.

### 2.1 Scope

| Feature | Status |
|---|---|
| Adaptive questions and one proposed menu, from the day's SNU cafeteria menus | Iteration 1 |
| "Find another", "Recommend now", Back and Start over | Iteration 1 |
| Decision-tree engine (MVP 1) and LLM engine (MVP 2), compared on the same menus | Iterations 1–2 |
| Daily menu update; combo lines split into dishes | Iteration 2 |
| Reinforcement-learning (RL) engine, used by default | Iteration 3 |
| Restaurants near 서울대입구역 and 낙성대역, "nearby" or "anywhere" | Iteration 3 |
| Allergy filter, English and Korean, first-launch setup | Iteration 3 |
| Result with a reason, a map and distances, each cafeteria's full menu, "Don't suggest" for the rest of a session | Iteration 3 |
| Context-based starting point (recent meals, weather, budget), Group Mode | Planned |

The LLM engine works through the API for cafeteria sessions only. Since the app moved to cafeterias and restaurants together, Settings shows it as "Unavailable for now".

## 3. Customer

- **General audience:** People who eat around the SNU campus, at the cafeterias or nearby restaurants, and who spend 5–10 minutes scrolling through familiar options before every meal.
- **Specific customers:**
  - **Indecisive solo eaters** who want a quick decision between classes.
  - **Constrained eaters** with food allergies or a tight budget.
  - **Groups** (friends, labs, clubs) who need to agree on one meal.

## 4. Competitive Landscape

People around SNU decide today with cafeteria menu apps (Siksha), map apps (Naver Map, Kakao Map), delivery apps (Baemin, Coupang Eats) or LLM chatbots (ChatGPT, Gemini). The first three list options and leave the choice to the user; a chatbot gives one answer but does not know what is actually on sale today. Metchu! asks a few questions and proposes one menu that is really being served, at the cafeterias and nearby restaurants, and never one with the user's allergens.

| Feature | Siksha | Map apps | Delivery apps | LLM chatbots | **Metchu!** |
|---|:---:|:---:|:---:|:---:|:---:|
| Recommends one menu, not a list | X | X | X | O | **O** |
| Adaptive questions | X | X | X | O | **O** |
| Only menus actually on sale today (no hallucination) | O | O | O | X | **O** |
| Never proposes a menu with the user's allergens | X | X | X | X | **O** |
| Group decision on individual phones | X | X | X | X | **O** (planned) |

## 5. Functional Requirements

The six key stories in Section 5.1 are the **user acceptance test (UAT) stories**. They were presented at the Iteration 3 TA meeting (2026-11-04) and are final; they will not change. Section 5.2 details each requirement as US-1 to US-13 with acceptance criteria. US-1 to US-11 are implemented; US-12 and US-13 are planned.

### 5.1 Key user stories for UAT

| Key story | User story | UAT scenario and pass criterion | Implementation status (2026-11-04) | Stories in 5.2 |
|---|---|---|---|---|
| **1. Solo decision** | As a hungry SNU student who cannot decide,<br>I want to answer a few simple questions and get one dish from today's menu,<br>so that I decide quickly without scrolling. | Start → answer the questions → one dish with cafeteria, price, distance and a reason.<br>**Pass:** accepted within 3 proposals and 2 minutes. | Implemented. | US-1, US-2, US-3 |
| **2. Another menu** | As a user who dislikes the proposed dish,<br>I want another suggestion, a skip, an undo and a restart,<br>so that I never lose the answers I already gave. | "Find another" → a different dish; the rejected one never returns.<br>"Just recommend" → proposes at once.<br>"Back" → previous step. "Start over" → Start screen.<br>**Pass:** all four work within one session. | Implemented (Iter 1).<br>Iter 3: "Find another", "Start over" | US-4, US-6, US-7 |
| **3. Constraints** | As a user with food allergies,<br>I want to pick my allergens before a session,<br>so that no dish containing them is recommended. | Pick 2 allergens → run a session to the result.<br>**Pass:** no proposed dish contains either allergen. | Implemented (Iter 3): 19 allergens tagged by the LLM.<br>Not done: check of tags.<br>Planned: vegetarian. | US-5 |
| **4. Nearby restaurants** | As a student off campus,<br>I want the same questions over restaurant menus near 서울대입구역 and 낙성대역,<br>so that I can decide outside the cafeterias too. | Choose "Nearby restaurants", allow location → result shows the restaurant, price and walking distance on the map.<br>**Pass:** result within 7 questions; restaurant within 600 m of 서울대입구역 or 500 m of 낙성대역. | Implemented (Iter 3): Naver Place menus, general-menu mode, map + distance. | US-1, US-3 |
| **5. Group Mode** | As a member of a group eating together,<br>I want everyone to join one session on their own phones,<br>so that we agree on one dish everyone can eat. | Two testers join one group session, each with a different allergen → both answer.<br>**Pass:** the same dish on both phones, containing neither allergen. | Not started.<br>Planned: Iteration 4. | US-13 |
| **6. Personalization + context** | As a returning user,<br>I want the app to use my recent picks,<br>so that it starts from what I feel like and asks fewer questions. | After 3 sessions on the same phone, start a new one.<br>**Pass:** yesterday's dish is not proposed first; fewer questions than the first session; "fits today" rated ≥ 4 of 5. | Not started.<br>Planned: Iteration 4 (time + recent picks); weather later. | US-12 |

The slides cite the story numbers of version 1.3 (US-1,2,3 · US-4,7,8,9 · US-5 · US-12 · US-6 · US-13). The last column gives the matching stories in this version. How the UAT is run is in [Testing Documentation, Section 4](Testing-Documentation#4-acceptance-testing).

### 5.2 User stories

**US-1. Start a recommendation in one tap** (implemented)
As a hungry student, I want to start a recommendation with one tap, so that I can decide without any setup.
- **Given** it is 12:00 and today's menu has lunch, **when** I tap "Start" on the Start screen, **then** the first question appears, and only menus served at lunch are considered.
- **Given** I picked "nearby" and the app may use my location, **when** I start, **then** only menus sold within an 800 m straight-line distance (about a 10-minute walk) are considered.
- **Given** there is no menu for the chosen meal today, **when** I start, **then** the app says there is no menu for that meal yet and suggests another meal.

**US-2. Answer a few adaptive questions** (implemented)
As an undecided user, I want to answer simple questions one at a time, so that the app narrows down the options for me.
- **Given** a question is shown, **when** I pick one of "Not at all", "Not really", "Doesn't matter", "A little", "Very much" or "I'm not sure", **then** the app shows either a new question or a proposal.
- **Given** I answered "I'm not sure", **when** the next step is chosen, **then** no menu is ruled out because of that answer.
- **Given** I am in a session, **when** a new question is shown, **then** it is never one I already answered in this session.

**US-3. Get one menu and where to get it** (implemented)
As a user, I want one clear proposal with where to get it, so that I can go and eat right away.
- **Given** the app proposes a menu, **when** the result is shown, **then** I see the menu's name as the restaurant sells it, every place that serves it at that meal with its price, and a map of those places.
- **Given** the app may use my location, **when** the result is shown, **then** the places are sorted nearest first with their walking distance.
- **Given** a proposal is shown, **when** its reason is ready, **then** one or two sentences explain how it fits my answers, in the app's language.

**US-4. Find another without starting over** (implemented)
As a user who dislikes the proposal, I want another suggestion, so that my earlier answers are still used.
- **Given** a menu is proposed, **when** I tap "Find another", **then** that menu is not proposed again in this session and the app shows another proposal or one more question.
- **Given** I have turned down every menu that is left, **when** I tap "Find another" on the last one, **then** the app says I have seen every menu and offers to start over.

**US-5. Never be offered something I am allergic to** (implemented)
As a user with a food allergy, I want to register it once, so that the app never proposes a menu I cannot eat.
- **Given** I chose "Peanuts" in Settings, **when** I finish any session, **then** no proposed menu has a dish tagged with peanuts, or a dish whose allergens are not known.
- **Given** no menu for the chosen meal is known to be free of my allergens, **when** I start, **then** the app says so and points me to Settings or another meal.
- **Given** I open Settings, **when** I look at the allergies, **then** a note says the tags are AI estimates from dish names and that I should confirm a severe allergy with the restaurant.

**US-6. Correct a mistake** (implemented)
As a user who tapped the wrong answer, I want to undo it, so that I can correct it without starting over.
- **Given** I have answered at least one question, **when** I tap ‹ or tap an earlier question in the list, **then** the app returns to that question and I can answer it again.

**US-7. Get a proposal right away** (implemented)
As a user in a hurry, I want to skip the remaining questions, so that I get a proposal from what I have answered so far.
- **Given** I have answered at least one question, **when** I tap "Recommend now", **then** the app proposes the most likely menu.

**US-8. Use the app in my language** (implemented)
As an international or Korean student, I want the app in English or Korean, so that I understand every question.
- **Given** I chose 한국어 on first launch or with the globe, **when** I start a session, **then** the screens, the questions and the reason are in Korean. Menu and restaurant names stay in Korean in both languages.

**US-9. See what else a cafeteria serves** (implemented)
As a user who wants to compare, I want to see the rest of a cafeteria's menu, so that I can pick something else there.
- **Given** a proposal lists a cafeteria, **when** I tap its menu icon, **then** a sheet lists what that cafeteria serves at that meal with prices, with the proposed menu highlighted and menus withheld for my allergies left out.

**US-10. Leave out a kind of food** (implemented)
As a user who keeps getting the same kind of food, I want to rule it out, so that the app stops proposing it.
- **Given** two of the last three proposals were burgers, **when** I tap "Don't suggest any 버거", **then** no burger is proposed for the rest of this session, even after Back. A new session starts without this ban.

**US-11. Recover from a failed request** (implemented)
As a user on an unreliable network, I want to be told when something went wrong, so that I do not lose my progress.
- **Given** the server cannot be reached, **when** I tap a button that needs it, **then** the screen stays as it was, a banner explains the problem, and I can try again.
- **Given** a request is still running, **when** I tap again, **then** the tap is ignored and my answer is applied only once.

**US-12. Start from my context** (planned)
As a returning user, I want the app to take my recent meals, the time and the weather into account, so that I need fewer questions.
- **Given** I had noodles for lunch, **when** I start a dinner session, **then** noodle menus start with a lower score.

**US-13. Group Mode** (planned)
As a member of a group, I want to join a shared session on my phone, so that we agree on one menu that suits everyone.
- **Given** all members have answered, **when** the result is computed, **then** every member sees the same menu, and it contains none of any member's allergens.

## 6. Non-functional Requirements

- **Efficiency:** Fewer questions on average than the baseline engine on the same menus. There is no fixed limit; the engine stops when another question is unlikely to change its proposal.
- **Quality:** First-pick acceptance rate ≥ 50%, and ≥ 15%p above the baseline.
- **Latency:** The next question or proposal appears within 0.5 s with the RL and decision-tree engines (3 s with the LLM). The reason may arrive later but never blocks the user.
- **Menu freshness:** The day's cafeteria menus are fetched, split into dishes and tagged by 07:00 KST. A failed run is reported, never silently skipped.
- **Correctness:** A proposal is always a menu on sale for the chosen meal, and never one with the user's allergens or with unknown allergens. A menu the user turned down or banned is not proposed again in the same session.
- **Reliability:** A network failure or an unexpected reply never crashes the app or loses the screen the user was on. A failed LLM call falls back to a fixed question or a template reason.
- **Consistency:** A repeated or simultaneous tap is applied at most once, and the screen always shows the step the server is on.
- **Compatibility:** Android 8.0 (API 26) and later; the session survives screen rotation.
- **Language:** Screens, questions and reasons in English and Korean. Menu and restaurant names in Korean.
- **Privacy:** No account. Allergies and settings stay on the phone; the location is sent only when a session starts, to filter and sort by distance, and is not saved after the session.
- **Security:** API keys stay on the server and in GitHub Actions secrets, never in the app or the repository. Only menu names, the questions and the user's answers are sent to an LLM.
- **Availability:** The team server runs on an always-on mini PC behind a fixed HTTPS address, so an installed app works on any network.

## 7. User Interface Requirements

The screens were redesigned in Iteration 3. The wireframe below is built from captures of the app on an Android emulator (English, the 2026-11-02 lunch menu, RL engine). Black arrows are user input, grey arrows go back, and the red row shows the failure cases. The tables below say what each screen allows.

[[images/wireframe-i3.png]]

### 7.1 Screens

| # | Screen | Purpose | What the user can do | What is not allowed |
|---|---|---|---|---|
| 1–4 | Language, Allergies, Tip, Location | First launch only: set the language and allergies, show where both change later, and explain location before the system prompt | Pick a language; pick any allergens and tap Next (Back returns); close the tip; Continue or Not now | Skipping the language |
| 5 | Meal / distance | Pick one option | Breakfast, Lunch, Dinner; Nearby (10-minute walk) or Anywhere | Picking more than one |
| 6 | Start | Choose the meal and the distance, and begin | Tap the meal or distance word; tap Start; the globe changes the language, the gear opens Settings | Starting with no meal or distance: one of each is always set. The meal defaults to the next one by the clock |
| 7 | Settings | Allergies and the question engine | Toggle allergen chips; pick RL or Decision tree; Back keeps the choices | Picking LLM (shown, disabled) |
| 8 | Resume | Return to a session left with home | Resume, or Start for a new session | — |
| 9 | Question | Answer one question | Tap one of five circles or drag the slider, or "I'm not sure"; Back undoes; tap a past question to go back to it; Recommend now (after one answer); home | Free-text answers; Recommend now before the first answer |
| 10 | Result | Show the proposal and where to get it | Find another; Back; tap a place to move the map; open a place's menu; "Don't suggest"; switch between the menus shown so far | Accepting explicitly: the user simply goes to eat |
| 11 | Cafeteria menu | Everything that place serves at that meal | Scroll; tap or drag the handle to close | Picking a menu from the list |
| 12 | Don't suggest | Leave a menu or its food group out of the rest of the session | Undo | Keeping the ban into a new session |
| F1 | Nothing to recommend | Explain why no menu can be proposed | Back to Start | Anything else |
| F2 | Request failed | Explain a failed request without losing the screen underneath | Try again; keep using the screen | Nothing extra is blocked |
| F3 | Session lost | The server no longer has the session | Start again | — |

While a request is running, the tapped control stays highlighted and further taps are ignored. A request longer than 0.3 s shows a spinner.

### 7.2 Failure cases

| Situation | What the user sees | What the user can do |
|---|---|---|
| No menu for the chosen meal | F1: "There is no lunch menu for today yet. Try another meal." | Back and choose another meal |
| No menu free of the user's allergens | F1: "No lunch dish today is confirmed to be free of the allergies you chose." | Check Settings or try another meal |
| Every menu turned down | F1: "You've seen every dish on today's menu. Start over to see them again." | Back to Start |
| Location not allowed | Maps center on campus; "Nearby" cannot filter, so every restaurant is listed with a note | Allow location from the prompt later |
| Server unreachable | F2: "You can try again once the server is reachable." | Try again |
| Server error | F2: "The server couldn't handle that. You can try again." | Try again |
| Selected engine unavailable | Banner on Start, no Try again | Choose another engine in Settings |
| Session lost on the server (e.g. restart) | F3: Start with "The session ended on the server. You can start again." | Start |
| The reason cannot be written | The reason line is left out; the rest of the result is unchanged | Nothing needed |
