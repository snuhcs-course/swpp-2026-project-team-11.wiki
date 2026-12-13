# Requirements and Specifications

## 1. Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-26 | Initial draft |
| 1.1 | 2026-10-06 | User stories, non-functional requirements and the first wireframe for the Iteration 1 demo |
| 1.2 | 2026-10-07 | MVP 2 LLM question engine: scope, user story US-11 and LLM failure handling |
| 1.3 | 2026-10-23 | Iteration 2: engine choice, no fixed question limit, set menus, daily menu updates, engine comparison, access from other networks |
| 1.4 | 2026-11-04 | Iteration 3: abstract, scope and user stories rewritten around the current app (RL engine, restaurants near the stations, allergies, Korean, map, reasons, bans); redesigned wireframe |
| 1.5 | 2026-11-04 | Wireframe rebuilt from emulator captures; screen and failure tables renumbered to match |
| 1.6 | 2026-11-04 | Competitive landscape: named competitors, added Siksha |
| 1.7 | 2026-11-06 | The six key UAT stories presented at the Iteration 3 TA meeting (final), linked to US-1 to US-13 |
| 1.8 | 2026-11-20 | Iteration 4: Group Mode (US-13), optional accounts (US-14), price range (US-15); restaurant menus grouped into dish types; bans removed (US-10); new screens, failure cases and non-functional requirements |
| 1.9 | 2026-12-04 | Iteration 5: places chosen by area, with the location kept on the phone; several price ranges; bookmarks and history (US-16); Group Mode changes; five-step answers; redesigned screens; telemetry and privacy requirements; Iteration 5 wireframe |
| 1.10 | 2026-12-13 | Final release: Settings → Recommendation style, with the decision tree as Default and RL as Quick picks (PR #89); KakaoTalk invites (PR #84); resuming a room (PR #83) |
| 1.11 | 2026-12-13 | Final edit: scope condensed; the key stories' dated status notes replaced by one final-status column (story texts and criteria unchanged); US-17 for the recommendation style |

## 2. Project Abstract

Metchu! is a mobile app that helps people around SNU decide what to eat. Instead of scrolling through long lists in delivery or map apps, the user answers a few questions such as "Do you feel like something spicy?" on a five-step scale. Each answer narrows down the menus actually on sale for that meal, in the areas the user picked (the SNU cafeterias, around 서울대입구역 or 낙성대역) and within the price ranges they chose. The app stops asking once another question is unlikely to change its choice. It then proposes one menu, says in a sentence why it fits, and shows where it is served and at what price on a map, with walking directions. "Find another" moves to the next-best menu without starting over. A menu that may contain one of the user's allergens is never proposed. In Group Mode, friends join one room on their own phones, answer the same questions, vote, and settle on a restaurant where everyone can eat. By default a decision tree chooses the questions; "Quick picks" uses a reinforcement-learning policy that asks fewer. The app runs in English and Korean, and an optional account keeps bookmarks and a history.

### 2.1 Scope

| Feature | Since |
|---|---|
| Adaptive questions and one proposed menu from the day's menus; "Find another", "Recommend now", Back, Start over | Iteration 1 |
| Daily cafeteria menu update, with combo lines split into dishes | Iteration 2 |
| Allergy filter (19 allergens), English and Korean, first-launch setup | Iteration 3 |
| Result with a reason, a map and each place's full menu | Iteration 3; walking directions in Iteration 4 |
| Restaurants near 서울대입구역 and 낙성대역, grouped into 267 dish types | Iterations 3–4 |
| Group Mode: room code, shared questions, a restaurant for everyone, voting, "Find other places" | Iteration 4; time limit, host handoff and a confirm step in Iteration 5 |
| Optional accounts (username and password, or Google) | Iteration 4 |
| Price ranges (₩ / ₩₩ / ₩₩₩), several at once | Iterations 4–5 |
| Places chosen by area instead of distance; the location stays on the phone; NAVER map | Iteration 5 |
| Bookmarks and a history of recommendations, kept with the account | Iteration 5 |
| Redesigned screens around the mascot 메추리 (Churi); five-step answers | Iteration 5 |
| Usage, crash and response-time telemetry; release on ONE Store | Iteration 5 |
| Settings → Recommendation style: Default (decision tree) or Quick picks (RL) | Final release (PR #89) |
| KakaoTalk room invites that open the join screen; a room resumed after the app closes | Final release (PRs #84, #83) |

**Removed:** "Don't suggest" bans (added in Iteration 3, removed in Iteration 4: "Find another" covers them) and walking distances (removed in Iteration 5 with the phone's location). The LLM engine still works through the API for campus-only sessions, but the app no longer offers it.
**Not implemented:** food photos (on hold) and personalization from recent picks (key story 6).

## 3. Customer

- **General audience:** people who eat around the SNU campus, at the cafeterias or nearby restaurants, and spend 5–10 minutes scrolling through familiar options before a meal.
- **Specific customers:**
  - **Indecisive solo eaters** who want a quick decision between classes.
  - **Constrained eaters** with food allergies or a tight budget.
  - **Groups** (friends, labs, clubs) who need to agree on one meal.

## 4. Competitive Landscape

People around SNU decide today with cafeteria menu apps (Siksha), map apps (Naver Map, Kakao Map), delivery apps (Baemin, Coupang Eats) or LLM chatbots (ChatGPT, Gemini). The first three list options and leave the choice to the user; a chatbot gives one answer but does not know what is on sale today. Metchu! asks a few questions and proposes one menu that is really being served nearby, never one with the user's allergens.

| Feature | Siksha | Map apps | Delivery apps | LLM chatbots | **Metchu!** |
|---|:---:|:---:|:---:|:---:|:---:|
| Recommends one menu, not a list | X | X | X | O | **O** |
| Adaptive questions | X | X | X | O | **O** |
| Only menus actually on sale today (no hallucination) | O | O | O | X | **O** |
| Never proposes a menu with the user's allergens | X | X | X | X | **O** |
| Group decision on individual phones | X | X | X | X | **O** |

## 5. Functional Requirements

The six key stories in 5.1 are the **user acceptance test (UAT) stories**, fixed at the end of Iteration 3 (version 1.7, 2026-11-06), after the TA meeting of 2026-11-04, and unchanged since. Section 5.2 details every requirement as US-1 to US-17 with acceptance criteria.

### 5.1 Key user stories for UAT

| Key story | User story | UAT scenario and pass criterion | Status (final build `e1844f1`) | Stories in 5.2 |
|---|---|---|---|---|
| **1. Solo decision** | As a hungry SNU student who cannot decide,<br>I want to answer a few simple questions and get one dish from today's menu,<br>so that I decide quickly without scrolling. | Start → answer the questions → one dish with cafeteria, price, distance and a reason.<br>**Pass:** accepted within 3 proposals and 2 minutes. | Implemented. Distances were replaced by areas in Iteration 5 (see story 4). | US-1, US-2, US-3 |
| **2. Another menu** | As a user who dislikes the proposed dish,<br>I want another suggestion, a skip, an undo and a restart,<br>so that I never lose the answers I already gave. | "Find another" → a different dish; the rejected one never returns.<br>"Just recommend" → proposes at once.<br>"Back" → previous step. "Start over" → Start screen.<br>**Pass:** all four work within one session. | Implemented. The ban links were removed in Iteration 4; "Find another" covers them. | US-4, US-6, US-7 |
| **3. Constraints** | As a user with food allergies,<br>I want to pick my allergens before a session,<br>so that no dish containing them is recommended. | Pick 2 allergens → run a session to the result.<br>**Pass:** no proposed dish contains either allergen. | Implemented: 19 allergens tagged by an LLM, unknown tags excluded. Vegetarian filter not implemented. | US-5 |
| **4. Nearby restaurants** | As a student off campus,<br>I want the same questions over restaurant menus near 서울대입구역 and 낙성대역,<br>so that I can decide outside the cafeterias too. | Choose "Nearby restaurants", allow location → result shows the restaurant, price and walking distance on the map.<br>**Pass:** result within 7 questions; restaurant within 600 m of 서울대입구역 or 500 m of 낙성대역. | Implemented with areas: the user picks "SNU Stn" and/or "Nakseongdae", which are exactly the circles of the pass criterion. The location is no longer sent, so no walking distance is shown; "Directions" opens a walking route. | US-1, US-3 |
| **5. Group Mode** | As a member of a group eating together,<br>I want everyone to join one session on their own phones,<br>so that we agree on the restaurant. | Two testers join one group session, each with a different preferences → both answer.<br>**Pass:** the same restaurant on both phones. | Implemented in Iteration 4; voting, host handoff and a confirm step in Iteration 5. | US-13 |
| **6. Personalization** | As a returning user,<br>I want the app to use my recent picks,<br>so that it starts from what I feel like and asks fewer questions. | After 3 sessions on the same phone, start a new one.<br>**Pass:** yesterday's dish is not proposed first; fewer questions than the first session; "fits today" rated ≥ 4 of 5. | Not implemented. Iterations 4–5 went to the dish-type catalogue, Group Mode and the beta instead. | US-12 |

The TA meeting slides use the story numbers of version 1.3; the last column maps them to this version. The UAT results of both cycles are in [Testing Documentation, Section 4](Testing-Documentation#4-acceptance-testing).

### 5.2 User stories

**US-1. Start a recommendation in one tap** (implemented)
As a hungry student, I want to start a recommendation with one tap, so that I can decide without any setup.
- **Given** it is 12:00 and today's menu has lunch, **when** I tap "Start" on the filter screen, **then** the first question appears, and only menus served at lunch are considered.
- **Given** I picked the places "SNU Stn" and "Nakseongdae" but not "Campus", **when** I start, **then** only menus sold within 600 m of 서울대입구역 or 500 m of 낙성대역 are considered, and no cafeteria menu.
- **Given** a row of the filter (place or price) has nothing picked, **when** I look at Start, **then** it is greyed out and says "Pick a place" or "Pick a price range".
- **Given** there is no menu for the chosen meal today, **when** I start, **then** the app says there is no menu for that meal yet and suggests another meal.

**US-2. Answer a few adaptive questions** (implemented)
As an undecided user, I want to answer simple questions one at a time, so that the app narrows down the options for me.
- **Given** a question is shown, **when** I pick one of "Not at all", "Not really", "Doesn't matter", "A little" or "Very much", **then** the app shows either a new question or a proposal.
- **Given** I answered "Doesn't matter", **when** the next step is chosen, **then** no menu is ruled out because of that answer.
- **Given** I am in a session, **when** a new question is shown, **then** it is never one I already answered in this session.

**US-3. Get one menu and where to get it** (implemented)
As a user, I want one clear proposal with where to get it, so that I can go and eat right away.
- **Given** the app proposes a menu, **when** the result is shown, **then** I see the menu (a cafeteria menu, or a dish type such as 돈까스 for restaurants), every place that serves it at that meal with the name and price it is sold under, and a map of those places.
- **Given** the result is shown, **when** I look at a place, **then** I see its dish and price, its address when known, and "All menus", "Directions" (a walking route in a map app) and "Open in maps".
- **Given** I allowed location, **when** the result map is shown, **then** my position is drawn on it, and the location is not sent anywhere.
- **Given** a proposal is shown, **when** its reason is ready, **then** one or two sentences explain how it fits my answers, in the app's language.

**US-4. Find another without starting over** (implemented)
As a user who dislikes the proposal, I want another suggestion, so that my earlier answers are still used.
- **Given** a menu is proposed, **when** I tap "Find another", **then** that menu is not proposed again in this session (unless I undo past that tap) and the app shows another proposal or one more question.
- **Given** I have turned down every menu that is left, **when** I tap "Find another" on the last one, **then** the app says I have seen every menu and offers to start over.

**US-5. Never be offered something I am allergic to** (implemented)
As a user with a food allergy, I want to register it once, so that the app never proposes a menu I cannot eat.
- **Given** I chose "Peanuts" in Settings, **when** I finish any session, **then** no proposed menu has a dish tagged with peanuts, or a dish whose allergens are not known.
- **Given** no menu for the chosen meal is known to be free of my allergens, **when** I start, **then** the app says so and points me to Settings or another meal.
- **Given** I open Settings, **when** I look at the allergies, **then** a note says the tags are AI guesses from dish names and that I should double-check with the restaurant.

**US-6. Correct a mistake** (implemented)
As a user who tapped the wrong answer, I want to undo it, so that I can correct it without starting over.
- **Given** I have answered at least one question, **when** I tap Back, **then** the app returns to the previous question and I can answer it again.

**US-7. Get a proposal right away** (implemented)
As a user in a hurry, I want to skip the remaining questions, so that I get a proposal from what I have answered so far.
- **Given** I have answered at least one question, **when** I tap "Recommend now", **then** the app proposes the most likely menu.

**US-8. Use the app in my language** (implemented)
As an international or Korean student, I want the app in English or Korean, so that I understand every question.
- **Given** I chose 한국어 on first launch or in Settings, **when** I start a session, **then** the screens, the questions and the reason are in Korean. Menu and restaurant names stay in Korean in both languages.

**US-9. See what else a cafeteria serves** (implemented)
As a user who wants to compare, I want to see the rest of a cafeteria's menu, so that I can pick something else there.
- **Given** a proposal lists a cafeteria, **when** I tap its "All menus", **then** a sheet lists what that cafeteria serves at that meal with prices, with the proposed menu highlighted and menus withheld for my allergies left out.

**US-10. Leave out a kind of food** (removed in Iteration 4)
Restaurant menus are proposed as dish types (all 버거 variants are one candidate), so "Find another" already moves past a whole kind of food. The UAT found the "Don't suggest" links hard to tell apart from "Find another".

**US-11. Recover from a failed request** (implemented)
As a user on an unreliable network, I want to be told when something went wrong, so that I do not lose my progress.
- **Given** the server cannot be reached, **when** I tap a button that needs it, **then** a message explains the problem, the screen underneath is kept, and I can try again.
- **Given** a request is still running, **when** I tap again, **then** the tap is ignored and my answer is applied only once.

**US-12. Personalization** (not implemented)
As a returning user, I want the app to learn from my recent picks, so that I need fewer questions.
- **Given** I had noodles for lunch, **when** I start a dinner session, **then** noodle menus start with a lower score.

**US-13. Group Mode** (implemented, Iteration 4; changed in Iteration 5 and the final release)
As a member of a group, I want to join a shared session on my phone, so that we agree on one restaurant that is acceptable to everyone.
- **Given** I tap "Create a room", **when** I pick a time limit (10, 15, 30 or 60 s; 15 by default), **then** I get a 4-digit code and am the host; guests give a name first, signed-in users appear by username.
- **Given** I am in the lobby, **when** I tap "Send invite", **then** a KakaoTalk message goes out whose button opens the app's join screen with the code filled in (without KakaoTalk, Android's share sheet sends the code as text).
- **Given** a room is open with 2–8 members, **when** the host taps "Start · 3" (the member count), **then** every phone shows the same question and "Answer within 15 s" (the room's limit); a member who does not answer counts as "I'm not sure".
- **Given** all rounds are over (at most 4), **when** the result is shown, **then** every phone shows the same one or two restaurants, each with one dish per member that the member can eat, the member's own row first.
- **Given** the result is shown, **when** a member taps the heart on a restaurant, **then** every phone shows "Agree n", and the heart stays filled on that member's phone.
- **Given** the result is shown, **when** the host picks "Find other places", **then** new restaurants are added after the earlier ones, which keep their votes and can still be chosen.
- **Given** the host picks "Go here", **when** they confirm "Shall we go with <restaurant>?", **then** every phone shows "It's <restaurant>! See you there!".
- **Given** the host leaves, **when** others are still in the room, **then** the next member who joined becomes host and sees "You're the host now".
- **Given** I closed the app during a room without pressing Leave, **when** I open it again, **then** I am back in the room. After Leave, a started room cannot be rejoined.
- **Given** no restaurant has a dish every member can eat, **when** the host starts, **then** the app says so and no question appears.

**US-14. Optional account** (implemented, Iteration 4)
As a user who joins groups, I want an account, so that my friends see my name in a room.
- **Given** I open Log in / Sign up from Settings, **when** I sign up with a free username and a valid password, or continue with Google, **then** Settings shows my username.
- **Given** a username is taken, **when** I sign up with it, **then** "That username is taken." appears and I stay signed out.
- **Given** I never sign in, **when** I use the app, **then** every solo feature and Group Mode work without an account.

**US-15. Stay within my budget** (implemented, Iteration 4; several ranges since Iteration 5)
As a student on a budget, I want to pick the price ranges I can afford, so that I am only offered menus within them.
- **Given** I picked ₩ (under 8,000원) and ₩₩ (8,000–15,000원), **when** a menu is proposed, **then** every place listed sells it for under 15,000원; menus without a known price are left out unless all three ranges are picked.
- **Given** nothing is on sale in my ranges, **when** I start, **then** the app says there is no dish in the price range I picked instead of asking questions.

**US-16. Keep the places I liked** (implemented, Iteration 5)
As a returning user, I want to bookmark restaurants and see what I was recommended before, so that I can go back to a place without searching again.
- **Given** I am signed in, **when** I tap the star on a place in a result, **then** the restaurant is added to Bookmarks (once per restaurant).
- **Given** I am signed in, **when** a solo session proposes a dish, **then** it appears in History in Settings with its place, newest first (the last 100 are kept).
- **Given** I open a bookmark or a history entry, **when** it opens, **then** that restaurant is shown alone on a map with "Directions" and "Open in maps".
- **Given** I am signed out, **when** I open Bookmarks or History, **then** the login screen opens instead, and results show no star.

**US-17. Choose how the app asks** (implemented, final release)
As a user who wants an answer fast, I want to choose between more careful and quicker questioning, so that the app fits how much time I have.
- **Given** I never changed the setting, **when** I start a session, **then** the Default style (decision tree) asks the questions.
- **Given** I pick "Quick picks" in Settings → Recommendation style, **when** I start a session, **then** the RL policy asks, which usually proposes after fewer questions.

## 6. Non-functional Requirements

- **Efficiency:** fewer questions on average than the baseline engine on the same menus. There is no fixed limit; the engine stops when another question is unlikely to change its proposal.
- **Quality:** first-pick acceptance rate ≥ 50%, and ≥ 15 percentage points above the no-question and random baselines.
- **Latency:** the first question appears within 5 s of Start. The next question or proposal appears within 0.5 s with the decision tree and RL (3 s with the LLM). The reason may arrive later and never blocks the user.
- **Group rounds:** every phone in a room shows the same question; a round ends when everyone has answered or after the room's time limit, and the next state reaches every phone within about a second.
- **Menu freshness:** the day's cafeteria menus are fetched, split into dishes and tagged each morning from 07:00 KST, with re-runs during the day. A failed run is reported, never silently skipped.
- **Correctness:** a proposal is always on sale for the chosen meal and never has the user's allergens or unknown allergens. A menu the user turned down is not proposed again in the session.
- **Reliability:** a network failure or unexpected reply never crashes the app or loses the screen. A failed LLM call falls back to a fixed question or a template reason.
- **Consistency:** a repeated or simultaneous tap is applied at most once, and the screen always shows the step the server is on.
- **Compatibility:** Android 8.0 (API 26) and later, portrait only.
- **Language:** screens, questions and reasons in English and Korean; menu and restaurant names in Korean.
- **Privacy:** an account is optional. Allergies and settings stay on the phone and are sent with each session only to filter its menus. The phone's location never leaves the phone. Bookmarks and history are stored on the server with the account. In a room, members see each other's names and allergies, never each other's answers, and votes are anonymous counts. See the [[Privacy Policy]].
- **Telemetry:** only release builds report usage, crashes and response times. Reports carry no names, typed text, positions, tokens or advertising ID. The server's interaction log is private and kept 30 days.
- **Security:** API keys stay on the server and in GitHub Actions secrets. Only menu names, the questions and the user's answers are sent to an LLM. Passwords are stored as hashes and device tokens as SHA-256 hashes. Guessing room codes is limited to 10 tries a minute.
- **Availability:** the team server runs on an always-on mini PC behind a fixed HTTPS address, so an installed app works on any network.

## 7. User Interface Requirements

The wireframe is built from emulator captures of `main` at `c36c72b` (the beta build, when RL was the default; English, the 2026-11-02 lunch menu, test bots in the room). Black arrows are user input, grey arrows go back, and the red row shows the failure cases. The final build adds only the Recommendation style setting (screen 13) and the KakaoTalk invite (G2). The Iteration 3 wireframe is kept as [wireframe-i3.png](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/images/wireframe-i3.png).

[[images/wireframe-i5.png]]

### 7.1 Screens

Numbers match the wireframe.

| # | Screen | Purpose | What the user can do | What is not allowed |
|---|---|---|---|---|
| 1–4 | Hello, Language, Location, Allergies (first launch) | Set the language, explain location, set allergies | Start; pick 한국어 or English; "Allow location" or "Not now"; pick any allergens or none; Back | Skipping the language |
| 5 | Home | Start, or go to a room | "Find my meal"; "Create a room"; "Join by code"; "Back to your last session"; Settings | — |
| 6 | Filter | Choose what to search | Meal (one of Breakfast, Lunch, Dinner); Place (any of Campus, SNU Stn, Nakseongdae); Price (any of ₩, ₩₩, ₩₩₩); Start | Starting with no place or no price range |
| 7 | Question | Answer one question | Pick one of five steps, then Continue; "Recommend now" after one answer; Back undoes the last answer; Home | Free text; "Recommend now" before the first answer |
| 8–9 | Proposal, Reason | Reveal the dish, then why it fits | Continue; Back | — |
| 10 | Result | The dish and where to get it | Tap a pin or a place; per place "All menus", "Directions", "Open in maps", the star (signed in); "+" → "Find another"; tap the dish name for the dishes so far; Home | An "accept" button: there is none; the user simply goes to eat |
| 11 | All menus | Everything that place serves at that meal, the found dish highlighted | Scroll; close | Picking a dish from the list |
| 12 | Dishes so far | Switch between the dishes proposed in this session | Pick one | — |
| 13 | Settings | Account, saved lists, allergies, recommendation style, location, language | Bookmarks; History; Allergies; Recommendation style (Default or Quick picks); Location permission; Language; licences; Developer menu | — |
| 14 | Log in / Sign up | Sign in to keep bookmarks and history | Switch between log in and sign up; "Continue with Google" | An empty or taken username; a rejected password (error under the form) |
| 15, 17 | Bookmarks, History | Places saved or recommended before | Open one | Opening either while signed out (14 opens instead) |
| 16 | Saved place | One restaurant on a map | "Directions"; "Open in maps"; remove the bookmark | — |
| G0 | Guest name | A name for a signed-out member | Type a name; Next | Next with no name |
| G1 | Room choices | The room's meal, places, price ranges and time limit | As in 6, plus 10, 15, 30 or 60 s; "Create a room" | As in 6 |
| G2 | Lobby | Wait for friends | "Send invite" (KakaoTalk); see members and their allergies; host: "Start · N", "+ Add a test bot"; Back leaves the room | Starting alone |
| G3 | Group question | Answer the shared question | Answer within the time limit; see who has answered (a check on each member's chip); "Leave room" asks first | Seeing others' answers; changing an answer; rejoining after Leave |
| G4–G5 | Group result, host menu | Restaurants with each member's dish | Switch restaurants; the heart ("Agree n"); host "+": "Go here", "Find other places" | Voting after the host has decided |
| G6–G7 | Confirm, Decided | Settle the place | Host: "Shall we go with A?" → "Decide" or "Go back"; then every phone shows "It's A! See you there!" | Deciding twice |
| G8 | Join by code | Enter a room code | Type 4 digits; Join | Joining with fewer than 4 digits |
| F1 | Nothing to recommend | Explain why no dish can be proposed | Go back | Anything else |
| F2 | Request failed | Explain a failed request; the screen underneath is kept | Try again | — |
| F3 | Session lost | The server no longer has the session | "Go back" to Home | — |

While a request is running, the tapped control stays highlighted and further taps are ignored.

### 7.2 Failure cases

| Situation | What the user sees | What the user can do |
|---|---|---|
| No menu for the chosen meal | F1: "Today's lunch menu isn't up yet. Shall we look at another meal?" | Choose another meal |
| No menu free of the user's allergens | F1: "I couldn't find a lunch dish that's safe for your allergies. Shall we check your allergy settings?" | Check Settings or try another meal |
| Nothing in the chosen price ranges | F1: "There's no lunch dish in the price range you picked. Want to try another range?" | Choose other ranges |
| Every menu turned down | F1: "We've been through every dish today. Shall we start again?" | Start again |
| Location not allowed | The maps show no position; nothing else changes | Allow it in Settings or from the map's location button |
| Server unreachable | F2: "I can't reach the server. Please check your internet connection." | Try again |
| Server error | F2: "Oops, something went wrong on the server. Shall we try again in a moment?" | Try again |
| Selected engine unavailable | "This way of asking isn't available right now. Pick another one in Settings." | Choose another style |
| Session lost on the server (e.g. restart) | F3: "The recommendation got cut off. Shall we start over?" | Go back to Home and start again |
| The reason cannot be written | The reason line is left out; the rest of the result is unchanged | Nothing needed |
| Wrong room code, or a room everyone has left | "No room is open with this code. Please check it again." | Type another code |
| Room started or full | "That room has already started. Ask for a new room code." / "That room is full. A room holds up to 8 people." | Ask for a new room |
| Too many wrong codes | "Too many wrong codes. Please try again in a minute." | Try again after a minute |
| No restaurant has a dish for every member | "There's no restaurant everyone can eat at. Shall we try another meal, place or price range?" | Change the choices and start again |
| The room closed | "The room has closed. Let's pick together again next time!" | Back to Home |
| Bookmarks or history while signed out | "Sign in to keep your bookmarks and history" | Log in or go back |
| Username taken or wrong password | The error under the form | Change the input and try again |
| Saved account no longer valid | "You were signed out. Log in again." | Log in again |
