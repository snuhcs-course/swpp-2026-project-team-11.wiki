# Design Documentation

## 1. Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-28 | Initial draft |
| 1.1 | 2026-10-06 | Updated system architecture and added design details for the Iteration 1 demo |
| 1.2 | 2026-10-07 | Added the MVP 2 LLM question engine (standalone implementation prior to REST API integration) |
| 1.3 | 2026-10-07 | Simplified architecture diagrams and condensed design details |
| 1.4 | 2026-10-17 | Added menu preprocessing, shared Supabase database, and daily pipeline automation |
| 1.5 | 2026-10-23 | Iteration 2 updates: v2 dish features (mean and std), decision tree preference policy, OpenRouter integration for the LLM engine, and implementation-level decisions |
| 1.6 | 2026-11-04 | Iteration 3 updates: RL engine (default), sales-menu candidates from cafeterias and nearby restaurants, allergy and distance filtering, recommendation reasons, session bans, Compose client, mini PC deployment; condensed the rest |

---

## 2. System Design

### 2.1 System Architecture

Metchu follows a **client-server architecture**. The Android client draws the current step of a recommendation session and sends the user's taps to the server. The Django server builds the candidate menus for the session, keeps the session state, and runs the selected question engine (RL by default, the decision tree, or the LLM). A daily job fetches, cleans and tags the cafeteria menus in advance, so a live session only reads the database.

```mermaid
flowchart LR
    App["Android App<br/>(Kotlin, Compose, MVVM)"] <-- "REST / JSON over HTTPS<br/>(fixed ngrok address)" --> API["Django Server<br/>REST API + Sessions"]
    subgraph Host["Team mini PC (Windows)"]
        API --> Cat["Candidate builder<br/>(menus.services)"]
        API --> E0["RL Engine<br/>(default)"]
        API --> E1["Decision Tree Engine"]
        API --> E2["LLM Engine"]
        API --> Rsn["Reason writer"]
        Cat --> DB[("SQLite<br/>Menus & Features")]
        Job["Daily menu task<br/>(Windows scheduler)"] --> DB
    end
    Job --> Siksha["Siksha API<br/>(cafeteria menus)"]
    Job --> MenuLLM["Gemini<br/>(preprocessing, features, allergens)"]
    Stores["Naver Place snapshot<br/>(restaurants near the stations)"] -. "imported on demand" .-> DB
    E2 --> OR["OpenRouter<br/>(Gemini Flash-Lite)"]
    Rsn --> OR
```

#### Component Responsibilities

| Component | Responsibility |
|---|---|
| Android `ui/*` screens (Compose) | Draw the Start, Settings, Question and Result screens for the session's current step and capture user input. |
| `RecommendViewModel` (Android) | Holds the session, the question history, loading and error state, and sends one request at a time. |
| `RecommendRepository`, `ApiService` (Android) | The only classes that call the server (Retrofit); validate replies before they reach the ViewModel. |
| `SettingsStore`, `AllergyStore`, `LocationSource` (Android) | Keep the engine, distance and allergies on the phone, and read the location when a session starts. |
| `recommend` (Django app) | REST endpoints; in-memory sessions; bans; reasons; the per-restaurant menu list. |
| `menus` (Django app) | Database models, the daily menu pipeline, the restaurant import, and `menus.services`, which builds candidates for a session. |
| `question_engines.rl` | **Default engine.** A frozen policy, learned offline, that scores menus from their features and the answers and decides when to propose. NumPy only. |
| `question_engines.decision_tree` | **MVP 1 engine.** Chooses questions by expected decision value over feature scores. Pure Python + NumPy. |
| `question_engines.llm` | **MVP 2 engine.** An LLM writes questions and proposes from the menu names. |

#### External Libraries

| Area | Libraries Used |
|---|---|
| **Backend** | Django 5.2, NumPy 2, Pydantic 2, `langchain-google-genai` (Gemini), `langchain-openai` (OpenAI and OpenRouter), Requests, `python-dotenv`, `dj-database-url`, `psycopg` 3 |
| **Android** | Kotlin 2.0.21, Jetpack Compose (BOM 2024.12) with Material 3, AndroidX Lifecycle 2.8 (`ViewModel`, `LiveData`), Kotlin Coroutines, Retrofit 2.9 + Gson + OkHttp, Google Maps Compose 6.4, Play Services Location 21.3, Pretendard font (OFL) |

#### Architectural Decisions & Rationale

- **Client-server over on-device:** Menus change daily and need LLM preprocessing. One server gives every user the same tagged menus and keeps API keys off phones.
- **REST over WebSocket:** A session is turn-based: one tap, one state change. Every reply carries the whole session state, so a client that missed a reply recovers by reading it again.
- **One engine interface:** The RL, decision-tree and LLM engines expose the same methods and step types, so the API and the client do not change when an engine is swapped or added. This is what made adding RL in Iteration 3 a server-only change.
- **Filter before the engine:** Allergies, distance and the meal are applied when candidates are built, so no engine can propose a menu the user must not get, and the engines stay free of database and HTTP code.
- **Offline menu pipeline:** Splitting menu lines and tagging 33 features per dish is slow and costs LLM calls. Doing it once a day means a session makes no LLM call with the RL or decision-tree engine.
- **Always-on mini PC with SQLite:** In Iteration 3 the live server moved from developer laptops with temporary tunnels and the shared Supabase database to a team mini PC with a fixed HTTPS address and a local SQLite file. Installed apps reach it from any network without being rebuilt. Supabase remains a recovery reference.
- **MVVM with Compose:** Screens are functions of the ViewModel's state, so the session survives rotation and the networking code stays out of the UI.

#### Data Flow: One Question Turn

```mermaid
sequenceDiagram
    actor U as User
    participant A as Android App
    participant S as Django Server
    participant E as Question Engine
    U->>A: Picks an answer
    A->>S: POST /api/sessions/{id}/answer/
    S->>E: answer(question_id, answer_id)
    E-->>S: Next step (question or guess)
    S-->>A: Full session state (JSON)
    A->>U: Draws the next question or the result
    opt Result shown
        A->>S: GET /api/sessions/{id}/reason/
        S-->>A: One or two sentences on why it fits
    end
```

---

### 2.2 Design Details

#### 2.2.1 REST API

| Endpoint | Method | Purpose |
|---|:---:|---|
| `/api/sessions/` | `POST` | Start a session: `meal`, `engine` (`rl`, `decision_tree`, `llm`), `language` (`en`, `ko`), `source` (`cafeteria`, `general`, `all`), `distance_scope` (`near`, `any`), `location`, `allergies`. |
| `/api/sessions/{id}/` | `GET` | Current state. |
| `/api/sessions/{id}/answer/` | `POST` | Answer the current question. |
| `/api/sessions/{id}/feedback/` | `POST` | Accept or turn down the proposed menu ("Find another"). |
| `/api/sessions/{id}/recommend-now/` | `POST` | Propose immediately. |
| `/api/sessions/{id}/undo/` | `POST` | Go back one step. |
| `/api/sessions/{id}/ban/` | `POST` | Keep a menu or a food group out of the rest of the session. |
| `/api/sessions/{id}/reason/` | `GET` | Why the menu on screen fits the user's answers. |
| `/api/sessions/{id}/menu/?restaurant=` | `GET` | Everything that restaurant serves in this session. |

Every state-changing endpoint returns the complete session state. Its `step.type` (`question`, `guess`, `recommendation`, `unavailable`) decides which screen the app draws. Errors are `{"error": {"code", "message"}}`: `invalid_request` (400), `session_not_found` (404), `stale_step` (409, with the current state so the app redraws) and `engine_unavailable` (503).

#### 2.2.2 Database Schema (ER Diagram)

```mermaid
erDiagram
    RESTAURANT ||--o{ MENU_ITEM : "serves (daily)"
    RESTAURANT ||--o{ STORE_MENU : "lists (board)"
    FOOD ||--o{ MENU_ITEM : "main dish of"
    FOOD ||--o{ STORE_MENU : "main dish of"
    RESTAURANT {
        string code UK
        string name
        string source "siksha or naver"
        float lat
        float lng
    }
    FOOD {
        string name "unique with is_set"
        bool is_set
        string food_group
        json features "33 means"
        json feature_std "33 stds"
        json allergens
    }
    MENU_ITEM {
        date date
        string meal "BR LU DN"
        string raw_name "sales menu as listed"
        int price
    }
    STORE_MENU {
        string raw_name
        string description
        int price
        json allergens
    }
    SALES_MENU {
        string key UK
        string source
        string name
        json features "whole-menu profile"
    }
    MENU_LINE {
        string key UK
        bool is_meal
        json dishes
    }
```

- **`Food`** is one dish with its features and allergen tags. Tags are made once and reused on every date and at every restaurant.
- **`MenuItem`** (cafeterias, per day and meal) and **`StoreMenu`** (restaurant menu boards, no date) link a sales menu line to its dishes. A combo line such as *"돈가스 카레우동"* has one row per dish, all with the line's name and price.
- **`SalesMenu`** gives each sales menu a durable ID (`food_id` in the API) and can hold an imported whole-menu feature profile.
- **`MenuLine`** caches how a raw menu line splits into dishes, so each new line is sent to the LLM only once.

#### 2.2.3 Key Classes

**Backend**
```mermaid
classDiagram
    direction LR
    class RecommendSession {
        +session_id
        +bans
        +public_state() dict
    }
    class QuestionEngine {
        <<interface>>
        +start()
        +answer(question_id, answer_id)
        +feedback(accepted)
        +recommend_now()
        +undo()
        +snapshot()
    }
    class RLEngine
    class DecisionTreeEngine
    class LLMEngine
    class MenuServices {
        <<module>>
        +get_catalog(date, meal, allergies)
        +get_store_catalog(meal, allergies)
    }
    class Reasons {
        <<module>>
        +explain(facts, llm)
    }
    RecommendSession --> QuestionEngine
    RecommendSession --> MenuServices
    RecommendSession --> Reasons
    QuestionEngine <|.. RLEngine
    QuestionEngine <|.. DecisionTreeEngine
    QuestionEngine <|.. LLMEngine
```

**Android**
```mermaid
classDiagram
    direction LR
    class MetchuApp {
        StartScreen
        SettingsScreen
        QuestionScreen
        ResultScreen
    }
    class RecommendViewModel {
        +LiveData session
        +LiveData loading
        +LiveData error
        +reasons
    }
    class RecommendRepository
    class ApiService {
        <<interface>>
    }
    class SettingsStore
    class AllergyStore
    class LocationSource
    MetchuApp --> RecommendViewModel : observes
    MetchuApp --> SettingsStore
    MetchuApp --> AllergyStore
    MetchuApp --> LocationSource
    RecommendViewModel --> RecommendRepository
    RecommendRepository --> ApiService
```

**Session state machine.** A session asks questions until the engine proposes a menu (`guess`). Turning it down returns to questions or another proposal; undo goes back one step from any state. When no candidate is left, the session is `unavailable`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Question : start (candidates)
    [*] --> Unavailable : start (none)
    Question --> Question : answer
    Question --> Guess : engine proposes / recommend_now
    Guess --> Question : feedback(no)
    Guess --> Guess : feedback(no)
    Guess --> Unavailable : every menu turned down
    Guess --> Recommendation : feedback(yes)
    Recommendation --> [*]
```

---

#### 2.2.4 Algorithms & AI Models

Metchu is inspired by adaptive guessing games like [Akinator](https://kr.akinator.com/). All engines work on the same candidates; they differ in how they choose the next question and when they stop.

```mermaid
flowchart LR
    S["Raw menu lines<br/>(Siksha, fixed boards, Naver)"] --> P["1. Preprocess<br/>split combos, clean names"]
    P --> F["2. Tag each dish<br/>33 features, allergens"]
    F --> DB[("Database")]
    DB --> C["3. Build candidates<br/>sales menus, meal, allergies, distance"]
    C --> RL["RL engine"]
    C --> DT["Decision tree"]
    C --> LLM["LLM engine<br/>(names only)"]
```

##### 1. Menu pipeline and dish features (`menus`)
- **Preprocessing.** Each raw line is resolved into dishes: combos are split (*"돈가스 카레우동"* → 돈까스, 카레우동), prefixes like *"즉석"* are dropped, and non-meal notes are removed. Human overrides and a reviewed catalog come first, then the `MenuLine` cache, and only unseen lines go to the LLM. 구시아푸드마켓, which Siksha does not list, comes from a fixed board in the repository. Restaurants near 서울대입구역 and 낙성대역 come from a Naver Place snapshot and go through the same rules.
- **Features (v2).** An LLM tags each dish with 32 features in 7 families (taste, temperature, cooking, starch, protein, portion, cuisine), plus `meal_variety`. Each feature has a `mean` in [0, 1] (how strongly a typical recipe shows it) and a `std` (how much recipes vary between kitchens).
- **Allergens.** An LLM lists which of the 19 allergens Korean labels must declare each dish may contain. The tags are estimates, and the app says so.

##### 2. Candidates (`menus.services`)
A candidate is a **sales menu**: what a restaurant actually sells, with its original name and whole price, and every place that serves it. A menu with several main dishes takes, per feature, the root mean square of its mains, unless an imported whole-menu profile exists. Before any engine sees them, candidates are filtered by meal, by allergies (a menu with a matching or **unknown** allergen tag is left out) and, for "nearby", by an 800 m straight-line distance. A menu with an incomplete or outdated feature set is withheld.

##### 3. RL engine (`question_engines.rl`, default)
A small policy (a few hundred parameters, version `feature-set.20.0`) trained offline with reinforcement learning and exported as NumPy weights. At each step it:
1. **Scores menus.** A prior over the features plus, for each answer, how likely that answer is for each menu's feature mean and std. "Doesn't matter" and "I'm not sure" add no evidence. Menus turned down are removed, and menus similar to them are pushed down.
2. **Values each unasked question** by how much it would sharpen the belief over menus (information gain blended with a concentration term).
3. **Stops or asks.** If the best question's value is below a threshold that falls as the top menu becomes more likely, it proposes the top menu; otherwise it asks.

The policy only sees numbers, so it needs no menu names or API keys and runs on any menu set. Sessions on the same menu set share the prepared arrays; answers and refusals are per session.

##### 4. Decision tree engine (`question_engines.decision_tree`)
The `preference` policy maps answers to weights (*Very much* +1, *A little* +0.5, *Doesn't matter / I'm not sure* 0, *Not really* −0.5, *Not at all* −1) and scores each menu by the dot product with its features, pulling uncertain features toward neutral: score = mean + (0.5 − mean) · 4 · std². It asks the question with the highest expected improvement in the top choice only while that exceeds a fixed question cost, then proposes the top menu. For large restaurant catalogs it uses a compact representation whose memory grows linearly with the number of menus.

##### 5. LLM engine (`question_engines.llm`)
Each turn sends the remaining menu names, the conversation and the rejected menus to `gemini-3.5-flash-lite` via OpenRouter. Structured output returns either a question or a proposal restricted to the remaining names. A `known` summary field and a keyword check prevent reworded repeats. A call times out after 10 s and is tried twice; then the engine falls back to a fixed question or a remaining menu. It works on cafeteria sessions only, so the app currently disables it.

##### 6. Recommendation reason (`recommend/reasons.py`)
When a result is shown, the server gives the LLM the menu, its strongest features and the user's numbered answers with the menu's value for each. The LLM returns the reason and the answers it relies on. A draft is rejected and retried if it is longer than two sentences, names another menu, is in the wrong language, or cites an answer that does not point to this menu. If every draft fails or there is no key, a template sentence is built from the same facts. Reasons are cached per menu and answer history and are written outside the session lock, so the user never waits for them.

---

#### 2.2.5 Implementation-Level Decisions

| Area | Decision | Rationale |
|---|---|---|
| **Session storage** | In memory on the server, LRU-capped at 500 sessions, with versioned `snapshot()` | No extra infrastructure for a course project; snapshots carry `POLICY_VERSION` / `ENGINE_VERSION` so persistence can be added later. |
| **Concurrency** | One lock per session, and a step index on every answer | Engines mutate state per turn. A stale or repeated tap gets `409 stale_step` with the current state instead of answering twice. |
| **Caching** | `MenuLine` cache for preprocessing; tags reused per dish; catalog snapshot at session start; reasons cached per answer history | Daily LLM use stays at a few calls for new dishes, and a background menu update never changes a running session. |
| **Bans** | Kept in the session, not the engines: a banned menu is turned down as soon as an engine proposes it, and undo skips past it | All three engines get bans without any change to the engine interface. |
| **Versioned tags** | `FEATURE_VERSION`, `ALLERGEN_VERSION`, `PREPROCESS_VERSION`; a change re-tags or re-resolves | A session never mixes old and new feature meanings, and an outdated allergen tag counts as unknown. |
| **Third-party vs in-house** | LangChain + Pydantic for LLM structured output; RL inference and the decision tree in NumPy | LangChain handles schemas and switching providers; the engines need custom math and must run without keys. |
| **Deployment** | Mini PC with a fixed ngrok HTTPS address and a scheduled daily menu task; immutable release folders with rollback | Always on, reachable from any network, and an update can be rolled back without a cloud host. |

---

## 3. Design Patterns

*(To be documented in detail in Iteration 5)*
