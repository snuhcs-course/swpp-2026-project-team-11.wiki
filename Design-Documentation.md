# Design Documentation

## 1. Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-28 | Initial draft |
| 1.1 | 2026-10-06 | Updated system architecture and added design details for the Iteration 1 demo |
| 1.2 | 2026-10-07 | Added the MVP 2 LLM question engine (implemented, not yet connected to the REST API) |
| 1.3 | 2026-10-07 | Simplified the diagrams and condensed the design details |
| 1.4 | 2026-10-17 | Menu preprocessing, the shared Supabase database and the daily pipeline run |
| 1.5 | 2026-10-23 | Iteration 2: v2 dish features (mean and std), the preference policy of the decision tree, the LLM engine on OpenRouter, the menu model setting, the Cloudflare Tunnel and the benchmarks; rewrote section 3 |

## 2. System Design

### 2.1 System Architecture

Metchu is a client-server system. The Android app shows the current step of a session and sends the user's taps. The Django server owns the session and runs the question engine the user chose over the day's cafeteria menu, which a daily pipeline fetches, preprocesses and tags in advance into a shared database.

```mermaid
flowchart LR
    App["Android app<br/>(Kotlin, MVVM)"] <-- "REST / JSON<br/>(LAN, or HTTPS via<br/>Cloudflare Tunnel)" --> API["Django server<br/>REST API + sessions"]
    API --> E1["MVP 1 engine<br/>decision tree"]
    API --> E2["MVP 2 engine<br/>LLM"]
    API --> DB[("Supabase Postgres<br/>menu + features")]
    Cron["GitHub Actions<br/>daily 07:00 KST"] --> Pipe["Menu pipeline<br/>run_daily_pipeline"]
    Pipe --> DB
    Pipe --> Siksha["Siksha API"]
    Pipe --> MenuLLM["Gemini or OpenAI<br/>(METCHU_MENU_MODEL)"]
    E2 --> OR["OpenRouter<br/>(Gemini Flash-Lite)"]
    Bench["Benchmarks<br/>(offline, CLI)"] -.-> E1
    Bench -.-> E2
```

| Component | Responsibility |
|---|---|
| `MainActivity` | Draws the panel for the current step and forwards taps. |
| `RecommendViewModel` | Holds the session state, loading flag and error; sends one request at a time. |
| `RecommendRepository`, `ApiService` | The only network layer (Retrofit); checks each reply before the screen uses it. |
| `recommend` | REST endpoints, the in-memory session store, and `serve_public` (server behind a Cloudflare Tunnel). |
| `question_engines.decision_tree` | MVP 1 engine. Plain Python + NumPy, no Django or LLM dependency. |
| `question_engines.llm` | MVP 2 engine. Same session methods as MVP 1; asks an LLM through OpenRouter for every step. |
| `menus` | Database models, the read API for engines (`menus.services`), the daily menu pipeline (fetch, preprocess, tag), and the choice of menu LLM (`menus.llm`). |

**External libraries**

| Area | Libraries |
|---|---|
| Server | Django 5.2, NumPy 2, pydantic 2 + langchain-google-genai 4.4 (Gemini) and langchain-openai 1 (OpenAI, OpenRouter) for structured output, requests, python-dotenv, dj-database-url + psycopg 3 (Postgres), matplotlib (benchmark plots) |
| Server tools | pytest 9 + pytest-django 4, `cloudflared` (tunnel, installed separately) |
| Android | Kotlin 2.0.21, AGP 8.12, AndroidX Lifecycle 2.6 (ViewModel, LiveData), coroutines, Retrofit 2.9 + Gson + OkHttp, Material Components |
| Android tests | JUnit 4, kotlinx-coroutines-test, OkHttp MockWebServer, Espresso |

**Architectural decisions**

- **Client-server.** The menu changes daily, both engines share the same data, and API keys stay on the server.
- **REST, not WebSocket.** Each answer is one request and one reply.
- **MVVM on Android.** State survives rotation, and each layer can be replaced by a fake in tests.
- **Menu prepared offline.** A daily job fetches, splits and tags the menu before any session, so a session only reads ready data and the decision tree needs no model call.
- **LLMs behind one setting each.** The LLM engine reaches models through OpenRouter and the menu pipeline through Gemini or OpenAI, so a model can be swapped without code changes.
- **One shared database.** Every developer's server and the daily job use the same Supabase Postgres.

**One turn**

```mermaid
sequenceDiagram
    actor U as User
    participant A as Android app
    participant S as Django server
    participant E as Question engine
    U->>A: tap an answer
    A->>S: POST /api/sessions/{id}/answer/
    S->>E: answer(question_id, answer_id)
    E-->>S: next step (question or guess)
    S-->>A: session state (JSON)
    A->>U: show the next panel
```

### 2.2 Design Details

#### 2.2.1 REST API

| Endpoint | Purpose |
|---|---|
| `POST /api/sessions/` | Start a session for a date, meal and engine |
| `GET /api/sessions/{id}/` | Current state |
| `POST /api/sessions/{id}/answer/`, `feedback/`, `recommend-now/`, `undo/` | Answer a question, accept or turn down a guess, ask for a dish now, go back |

Every call returns the whole session state. Its `step` is a `question`, a `guess`, a `recommendation` or `unavailable`, and the app draws one panel for it. An error returns a code the app maps to a message (for example `session_not_found` or `engine_unavailable`).

#### 2.2.2 Database schema

```mermaid
erDiagram
    RESTAURANT ||--o{ MENU_ITEM : serves
    FOOD ||--o{ MENU_ITEM : "served as"
    RESTAURANT {
        string code UK
        string name
    }
    FOOD {
        string name "unique with is_set"
        bool is_set
        string display_name
        bool is_food
        string food_group
        json features "means"
        json feature_std "v2 only"
        string feature_version
        string extraction_model
    }
    MENU_ITEM {
        date date
        string meal
        int price
    }
    MENU_LINE {
        string key UK
        bool is_meal
        json dishes
    }
```

- `Food` is the unit that gets recommended: one row per distinct dish, tagged once and reused across days and cafeterias. Since v2 a dish served alone and the same dish from a combo line are two rows (`is_set`); the set row's name ends in "(세트)". Both share the same measured features.
- `MenuItem` is one dish at one cafeteria for one meal on one day. A combo line ("돈가스 카레우동") has one row per dish, so each dish lists that cafeteria and the combo price.
- `MenuLine` caches which dishes a distinct menu line stands for, so a line is resolved only once.
- Engines read through `menus.services.get_catalog(date, meal)`, which returns the candidates and the feature schema of one version together: v2 when every candidate has v2, otherwise v1.
- Sessions are kept in server memory, not in the database.

#### 2.2.3 Class structure

```mermaid
classDiagram
    direction LR
    class RecommendSession {
        session_id
        public_state()
    }
    class QuestionEngine {
        <<interface>>
        start()
        answer()
        feedback()
        recommend_now()
        undo()
        snapshot()
    }
    class DecisionTreeEngine
    class LLMEngine
    class MenuServices {
        <<module>>
        get_catalog(date, meal)
    }
    RecommendSession --> QuestionEngine
    RecommendSession --> MenuServices
    QuestionEngine <|.. DecisionTreeEngine
    QuestionEngine <|.. LLMEngine
```

```mermaid
classDiagram
    direction LR
    class MainActivity
    class RecommendViewModel {
        session
        loading
        error
    }
    class RecommendRepository
    class ApiService {
        <<interface>>
    }
    MainActivity --> RecommendViewModel : observes
    RecommendViewModel --> RecommendRepository
    RecommendRepository --> ApiService
```

- `QuestionEngine` is the shared method set both engines implement; there is no common base class in code.
- `MenuServices` is the `menus.services` module.

#### 2.2.4 Session state machine

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Question : Start
    Question --> Question : answer
    Question --> Guess : engine is ready
    Guess --> Question : No
    Guess --> Recommendation : Yes
    Recommendation --> [*]
```

A session is `unavailable` when the menu is empty or every dish was turned down. "Back" undoes the last step.

## 3. Menu Data and Question Engines

The power of adoptive questioning algorithm is easy to check: [Akinator](https://kr.akinator.com/). Akinator internally uses self-developed algorithm named **Limule**, an information-theoretic **ai algorithm**. It uses big data to calculate the best question to effectively branching the remaining possibilities. But the main algorithms is secured.

Both engines work on the same candidates: the dishes served at the chosen meal, prepared by the daily pipeline. They differ in what they read. The decision tree reads tagged features; the LLM engine reads dish names only.

```mermaid
flowchart LR
    S["Siksha menu lines"] --> P["1. Preprocess<br/>lines → dishes"]
    P --> F["2. Tag features<br/>33 per dish (v2)"]
    F --> DB[("Food, MenuItem")]
    DB --> DT["Decision tree<br/>reads features"]
    DB --> LLM["LLM engine<br/>reads names"]
```

### 3.1 Daily menu pipeline

`run_daily_pipeline` runs every day at 07:00 KST on GitHub Actions. The LLM for steps 1 and 2 is `METCHU_MENU_MODEL` (default `google:gemini-3.5-flash`).

1. **Preprocess** (`fetch_menus`). Each menu line is resolved into dishes: combos are split (돈가스 카레우동 → 돈까스, 카레우동), duplicates merged (즉석 마라탕 → 마라탕), non-meals dropped. The first source that knows a line wins: human overrides → the reviewed fixed-menu catalog → the `MenuLine` cache → the LLM, for new lines only.
2. **Tag** (`extract_features`). Each distinct dish name is measured once and the result is shared by its plain and set rows, and by later days.
3. **Check.** The run fails when lines or dishes stay unresolved, and writes a review CSV for a person.

### 3.2 Dish features (v2)

Iteration 2 replaced the 23 single-value features (v1) with 33 features, each a **mean and a standard deviation**.

| | v1 (Iteration 1) | v2 (Iteration 2) |
|---|---|---|
| Features | 23 | 32 measured from the name + `meal_variety` (1 for a set, 0 otherwise) |
| Value | One number in [0, 1] | `mean` in [0, 1]: how strongly the dish has the feature over ordinary recipes; `std`: how much recipes differ |
| Groups | taste, temperature, preparation, starch, protein, weight, cuisine | taste (spicy, sweet, …), temperature, cooking (fried, grilled, …), starch (rice, noodle, …), protein (beef, pork, …, cephalopod), portion, cuisine (korean, …, indian) |
| Rubric | Prompt text | `menus/features/rubric.json`, version `food-name-32-v2-mean-std-draft7` |

- `std` is recipe variation, not model confidence: a dish made in many ways gets a high std on the features those ways differ in.
- Every reply is validated: all keys present, two decimals, `std² ≤ mean(1 − mean)`. An invalid reply is retried, never clipped or filled in.
- v1 and v2 rows coexist. A session reads one version only (`get_catalog`), v2 when every candidate has it.

### 3.3 Decision tree engine (MVP 1)

`question_engines.decision_tree`. In Iteration 1 the engine asked the question with the highest information gain until one dish reached 65% predicted acceptance. That asked too many low-value questions (a recorded session needed 15). The default is now the **`preference` policy**.

One step:
1. **Update.** Each answer is a signed preference for that feature: Yes +1, Probably yes +0.5, Doesn't matter 0, Probably not −0.5, No −1, Not sure 0. A dish's fit is the sum over the answered features of preference × its feature score.
2. **Use std.** A feature score is `mean + (0.5 − mean) · 4 · std²`. A dish whose recipes vary a lot gets a score closer to 0.5, so one answer moves it less.
3. **Decide whether to ask.** For each unused question, the engine considers all six answers, weighted by how likely each is, and asks whether the best dish would change. It asks the question with the largest expected improvement if that is more than the question's cost (0.06); otherwise it proposes the dish with the best fit. Before proposing, it also checks whether two more questions would be worth it.
4. **Feedback.** A turned-down dish, and its plain or set variant, is never proposed again. Undo replays the recorded events.

Notes:
- There is no default question limit. A server can set one with `METCHU_MAX_QUESTIONS`.
- The default proposes single dishes. The older `greedy` and `lookahead` policies, which can propose a kind of dish, stay available through `METCHU_DT_POLICY` for comparison.
- The answer strengths, the std formula and the question cost are assumptions, to be calibrated with user data.

### 3.4 LLM engine (MVP 2)

`question_engines.llm`. Each step sends the remaining dish names, the questions and answers so far and the turned-down dishes to the LLM, which returns `ask` (a question) or `recommend` (a dish) as structured output.

- **Provider.** OpenRouter since Iteration 2, model `google/gemini-3.5-flash-lite` (`METCHU_LLM_MODEL`). The proposed dish is an enum of the remaining names, so it cannot leave the menu. A call takes about 1.2 s and costs about $0.0012.
- **No reworded repeats** (new in Iteration 2), in three layers:
  1. The prompt asks for one topic per question, built on the earlier answers.
  2. Before writing a question, the LLM fills a `known` field with what the answers settled (`broth: yes, noodles: no`).
  3. `check_turn` strips the framing ("Do you feel like …") and refuses a question whose words match an earlier one, or contain an earlier one that was not answered "Yes". A refused question is retried, and the retry is told which question it repeated.
- **Failures.** A call times out after 10 s and is tried at most twice. Then the session continues with a fixed question, or a random remaining dish.
- **Stateless calls.** Each call carries the whole session, so undo and snapshots need no LLM call. `diagnostics()` records the latency, tokens and cost of every call.

## 4. Implementation-level Decisions

| Decision | Choice | Why |
|---|---|---|
| Sessions | In server memory, at most 500 (oldest dropped); lost on restart | Simplest for the demo. Engines can already snapshot and replay a session for later persistence. |
| Concurrency | One lock per session | Engines are not safe to change from two requests at once. |
| Stale requests | Each request names the step it answers; a mismatch returns 409 with the current state | A double tap cannot answer the next question by accident. |
| Menu changes | Candidates are read once when a session starts | A menu refresh does not disturb running sessions. |
| Database | Supabase Postgres through the Session pooler (IPv4, SSL); local SQLite without `DATABASE_URL`; tests always on SQLite | One menu for every server and the daily job; tests never touch shared data. |
| Menu preprocessing | Rules and a reviewed fixed-menu catalog first; the LLM only for unseen lines; answers cached | The same line gets the same answer everywhere, and a day costs about 2 LLM calls. |
| Feature versions | Each `Food` row stores its version; a session never mixes versions; changing the schema bumps `FEATURE_VERSION` | A partial re-tag cannot give one session two meanings for a feature. |
| Saved sessions | `POLICY_VERSION` (`decision-tree.3.0`) and `ENGINE_VERSION` (`llm-v2`) are part of every snapshot | A snapshot from an older policy is refused instead of replayed wrongly. |
| Requests from the app | One at a time; replies are checked before use; "Try again" repeats the failed request | Keeps the screen and the server in step. |
| Configuration | Server `.env`: `OPENROUTER_API_KEY` (LLM engine), `GOOGLE_API_KEY` or `OPENAI_API_KEY` (menu pipeline), `DATABASE_URL`, `METCHU_MENU_MODEL`, `METCHU_LLM_MODEL`, `METCHU_ENGINE`, `METCHU_DT_POLICY`, `METCHU_MAX_QUESTIONS` (unset: no limit), `METCHU_MENU_DATE`. App: server address in `local.properties` | The demo snapshot has one fixed date, and each developer's server address differs. The same names are GitHub Actions secrets. |
| Transport | Plain HTTP on the local network, or HTTPS through a Cloudflare quick tunnel (`serve_public`) | Enough for the course demo and team testing. The tunnel address changes on every start and is shared only within the team. |

## 5. Design Patterns

*(To be added in Iteration 5)*
