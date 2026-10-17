# Design Documentation

## 1. Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-28 | Initial draft |
| 1.1 | 2026-10-06 | Updated system architecture and added design details for the Iteration 1 demo |
| 1.2 | 2026-10-07 | Added the MVP 2 LLM question engine (implemented, not yet connected to the REST API) |
| 1.3 | 2026-10-07 | Simplified the diagrams and condensed the design details |
| 1.4 | 2026-10-17 | Menu preprocessing, the shared Supabase database and the daily pipeline run |

## 2. System Design

### 2.1 System Architecture

Metchu is a client-server system. The Android app shows the current step of a session and sends the user's taps. The Django server owns the session and runs the question engine over the day's cafeteria menu, which a daily pipeline fetches, preprocesses and tags in advance into a shared database.

```mermaid
flowchart LR
    App["Android app<br/>(Kotlin, MVVM)"] <-- "REST / JSON" --> API["Django server<br/>REST API + sessions"]
    API --> E1["MVP 1 engine<br/>feature-based"]
    API --> E2["MVP 2 engine<br/>LLM"]
    API --> DB[("Supabase Postgres<br/>menu + features")]
    Cron["GitHub Actions<br/>daily 07:00 KST"] --> Pipe["Menu pipeline<br/>run_daily_pipeline"]
    Pipe --> DB
    Pipe --> Siksha["Siksha API"]
    Pipe --> Gemini["Gemini API"]
    E2 --> Gemini
```

| Component | Responsibility |
|---|---|
| `MainActivity` | Draws the panel for the current step and forwards taps. |
| `RecommendViewModel` | Holds the session state, loading flag and error; sends one request at a time. |
| `RecommendRepository`, `ApiService` | The only network layer (Retrofit); checks each reply before the screen uses it. |
| `recommend` | REST endpoints and the in-memory session store. |
| `question_engines.decision_tree` | MVP 1 engine. Plain Python, no Django or LLM dependency. |
| `question_engines.llm` | MVP 2 engine. Same session methods as MVP 1; asks Gemini for every step. |
| `menus` | Database models, the read API for engines (`menus.services`), and the daily menu pipeline: fetch, preprocess, tag. |

**External libraries**

| Area | Libraries |
|---|---|
| Server | Django 5.2, NumPy 2, langchain-google-genai 4.4 + pydantic 2 (Gemini structured output), requests, python-dotenv, dj-database-url + psycopg 3 (Postgres) |
| Android | Kotlin 2.0.21, AGP 8.12, AndroidX Lifecycle 2.6 (ViewModel, LiveData), coroutines, Retrofit 2.9 + Gson + OkHttp, Material Components |
| Android tests | JUnit 4, kotlinx-coroutines-test, OkHttp MockWebServer, Espresso |

**Architectural decisions**

- **Client-server.** The menu changes daily, both engines share the same data and logs, and the LLM key stays on the server.
- **REST, not WebSocket.** Each answer is one request and one reply.
- **The server owns the session; the app only renders it.** Every endpoint returns the full session state, so the app holds no engine logic and engines can be swapped without changing the screens.
- **MVVM on Android.** State survives rotation, and each layer can be replaced by a fake in tests.
- **Engines are plain Python packages.** They can be benchmarked from the command line and wrapped by any server layer.
- **Offline feature tagging.** Dishes are tagged once when the menu is fetched, so an MVP 1 session needs no model call.
- **One shared database.** Every developer's server and the daily job use one Supabase Postgres (`DATABASE_URL`); without it the server falls back to local SQLite, and tests always use SQLite.
- **The server provides the wording and the limit.** Question text, answer labels and the question limit (10) come from the server, so they change without an app release.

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

Base path `/api/`, JSON bodies.

| Method and path | Body | Effect |
|---|---|---|
| `POST /sessions/` | `{"date"?, "meal"?}` | Start a session (201). `meal` is `BR`, `LU` or `DN`, or omitted for the whole day; `date` defaults to the server's menu date. |
| `GET /sessions/{id}/` | | Current state. |
| `POST /sessions/{id}/answer/` | `{"question_id", "answer_id"}` | Answer the current question. |
| `POST /sessions/{id}/feedback/` | `{"guess_id", "accepted"}` | Accept or turn down the current guess. |
| `POST /sessions/{id}/recommend-now/` | | Propose a dish immediately. |
| `POST /sessions/{id}/undo/` | | Go back one step. |

Every successful call returns the session state:

```json
{
  "session_id": "b3e73addc47a4a54b6cb08e1d575f770",
  "engine": "decision_tree",
  "date": "2026-09-29",
  "meal": "LU",
  "candidate_count": 193,
  "max_questions": 10,
  "can_undo": false,
  "step": { "type": "question", "question_count": 0, "...": "..." }
}
```

| `step.type` | Main fields |
|---|---|
| `question` | `question_id`, `text`, `options[{id, label}]`. Options: `yes`, `probably_yes`, `any`, `probably_no`, `no`, `unknown`. |
| `guess` | `guess_id`, `text`, `target_kind` (`food` or `group`), `food` (dish with `offers[{restaurant, meal, price}]`), `group`? |
| `recommendation` | The accepted `food`. Ends the session. |
| `unavailable` | `reason`: `empty_candidates` or `candidates_exhausted`. |

Errors are `{"error": {"code", "message"}}`:

| Status | `code` | App behavior |
|:---:|---|---|
| 400 | `invalid_request` | Error banner with "Try again" |
| 404 | `session_not_found` | Back to Start with a message |
| 409 | `stale_step` (body also carries `state`) | Redraw from `state`, no error shown |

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
        string name UK
        string display_name
        bool is_food
        json features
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

- `Food` is the unit that gets recommended: one row per distinct dish, tagged once and reused across days and cafeterias.
- `MenuItem` is one dish at one cafeteria for one meal on one day. A combo line ("돈가스 카레우동") has one row per dish, so each dish lists that cafeteria and the combo price.
- `MenuLine` caches which dishes a distinct menu line stands for, so a line is resolved only once.
- Engines read through `menus.services.get_candidates(date, meal)` and `get_feature_schema()`.
- Sessions are kept in server memory, not in the database.

#### 2.2.3 Class structure

```mermaid
classDiagram
    class views {
        <<module>>
    }
    class RecommendSession {
        session_id
        public_state()
    }
    class DecisionTreeEngine
    class LLMEngine
    class menus_services {
        <<module>>
        get_candidates(date, meal)
        get_feature_schema()
    }
    views --> RecommendSession
    RecommendSession --> DecisionTreeEngine
    RecommendSession ..> LLMEngine : planned
    RecommendSession --> menus_services
    note for DecisionTreeEngine "Both engines expose the same methods:\nstart, answer, feedback, recommend_now, undo, snapshot"
```

```mermaid
classDiagram
    class MainActivity
    class RecommendViewModel {
        session LiveData
        loading LiveData
        error LiveData
    }
    class RecommendRepository
    class ApiService {
        <<interface>>
    }
    MainActivity --> RecommendViewModel : observes
    RecommendViewModel --> RecommendRepository
    RecommendRepository --> ApiService
```

- Inside the engines, `DecisionTreeEngine` uses `CandidateCatalog`, `IntentModel` and `Planner`, and `LLMEngine` uses `GeminiSettings`.
- On Android, `AppContainer` provides the repository, and `SessionState` mirrors the server's JSON field for field.

#### 2.2.4 Session state machine

The step type is the state; the app shows one panel per state.

```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> Question : Start, menu has dishes
    Start --> Unavailable : Start, no menu
    Question --> Question : answer
    Question --> Guess : engine ready, 10 answers, or "Just recommend"
    Guess --> Recommendation : Yes
    Guess --> Question : No, more to ask
    Guess --> Guess : No, next proposal
    Guess --> Unavailable : No, nothing left
    Recommendation --> Start : Start over
    Unavailable --> Start : Start over
```

"Back" returns to the previous state from Question and Guess.

## 3 Recomendation Engines

The power of adoptive questioning algorithm is easy to check: [Akinator](https://kr.akinator.com/). Akinator internally uses self-developed algorithm named **Limule**, an information-theoretic **ai algorithm**. It uses big data to calculate the best question to effectively branching the remaining possibilities. But the main algorithms is secured.

Our main goal is to recommend a dish from the menu. We have two ways to implement the recommendation engine.

### 3.1 Decision tree engine.

It's similar to Akinator's Limule algorithm. It keeps a probability distribution over the remaining dishes and asks the question with the highest expected information gain. It is implemented in `question_engines.decision_tree` and has no external dependencies. This documentations is about the MV1 engine, and there's more to come in the next iteration.

#### 3.1.1 MVP 1 Decision tree engine.

**Dish features (LLM, offline).** Each dish has 23 likely features (0:no ~ 1:yes). A value is the probability that someone who wants the dish answers "yes" to that feature's question. So, each represents **a conditional probability** of a user liking the dish given that they like the feature. Defined as

$$
\text{DB}(\text{dish}, \text{feature}) = P(\text{user likes dish} \mid \text{user likes feature})
$$

This 23 features coverings taste, temperature, preparation, starch, protein, weight and cuisine.

**Menu pipeline** (`run_daily_pipeline`, run daily by GitHub Actions).
1. `fetch_menus` gets one day's menu from Siksha and resolves each line into dishes: combos are split (돈가스 카레우동 → 돈까스, 카레우동), duplicates merged (즉석 마라탕 → 마라탕), non-meals dropped. The first source that knows a line wins: human overrides → a reviewed catalog of fixed menus (about half of a weekday's lines) → the `MenuLine` cache → Gemini, for new lines only.
2. `extract_features` tags new dishes with `gemini-3.5-flash`, 25 per call, using structured output: whether it is a meal, a short display name, a food group and the 23 values. The feature list is versioned (`v1`).
3. A run fails visibly when Gemini leaves lines or dishes unresolved, and writes a review CSV for a person to check.
4. A snapshot of 2026-09-29 (238 dishes) is checked in, so development needs no API key.

- Keeps a probability distribution over "this exact dish" and "anything in this food group" intents, and updates it with Bayes' rule after each answer, treating the answer as a noisy reading of the feature value.
- Asks the unused question with the highest expected information gain (`greedy` policy).
- Proposes when the best proposal's predicted acceptance reaches 0.65, when no question gains more than 0.001 bits, or at the 10-answer limit.
- A dish that is turned down is not proposed again. Undo replays the recorded events.
- The answer and acceptance probabilities are modeling assumptions, to be calibrated with user data.

### 3.2 LLM engine.

#### 3.2.1 MVP 1 LLM engine.

The key concepts is to exploit the LLM's ability to understand user's intent. The engine is implemented in `question_engines.llm` and uses the Gemini API.

Heres' how it works:
- We uses `gemini-3.5-flash-lite` models for MVP2, but it can change eisily. The model only sees remaining dish names and the questions and answers so far, and returns `ask` or `recommend` with structured output. The proposed dish is an enum of the remaining names, so it can never leave the menu.
- Each call carries the whole session (about 1,900 tokens for lunch), so undo and snapshots need no model call.
- Calls time out after 10 s and are tried at most twice. On failure the session continues with a fixed question, or a random remaining dish.
- Known limitation: the model can still ask a question close in meaning to an earlier one.

#### 4 Implementation-level decisions

| Decision | Choice | Why |
|---|---|---|
| Sessions | In server memory, at most 500 (oldest dropped); lost on restart | Simplest for the demo. Engines can already snapshot and replay a session for later persistence. |
| Concurrency | One lock per session | Engines are not safe to change from two requests at once. |
| Stale requests | Each request names the step it answers; a mismatch returns 409 with the current state | A double tap cannot answer the next question by accident. |
| Menu changes | Candidates are read once when a session starts | A menu refresh does not disturb running sessions. |
| Database | Supabase Postgres through the Session pooler (IPv4, SSL); local SQLite without `DATABASE_URL`; tests always on SQLite | One menu for every server and the daily job; tests never touch shared data. |
| Menu preprocessing | Rules and a reviewed fixed-menu catalog first; Gemini only for unseen lines; answers cached | The same line gets the same answer everywhere, and a day costs about 2 Gemini calls. |
| Requests from the app | One at a time; replies are checked before use; "Try again" repeats the failed request | Keeps the screen and the server in step. |
| Configuration | Server `.env`: `GOOGLE_API_KEY`, `DATABASE_URL`, `METCHU_MAX_QUESTIONS` (10), `METCHU_MENU_DATE`, `METCHU_LLM_MODEL`, `METCHU_LLM_TIMEOUT`. App: server address in `local.properties` | The demo snapshot has one fixed date, and each developer's server address differs. |
| Transport | Plain HTTP on the local network | Enough for the course demo. HTTPS is required before any public release. |

### 5 Design Patterns

*(To be added in Iteration 5)*
