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

---

## 2. System Design

### 2.1 System Architecture

Metchu follows a **client-server architecture**. The Android client renders the current step of a recommendation session and forwards user interactions to the backend. The Django server manages session state and runs the selected question engine (Decision Tree or LLM) over the day's cafeteria menu. To keep live sessions fast, a daily background pipeline fetches, cleans, and tags the cafeteria menus in advance, storing the results in a shared database.

```mermaid
flowchart LR
    App["Android App<br/>(Kotlin, MVVM)"] <-- "REST / JSON<br/>(LAN or HTTPS Tunnel)" --> API["Django Server<br/>REST API + Sessions"]
    API --> E1["MVP 1 Engine<br/>(Decision Tree)"]
    API --> E2["MVP 2 Engine<br/>(LLM)"]
    API --> DB[("Supabase Postgres<br/>Menus & Features")]
    Cron["GitHub Actions<br/>(Daily 07:00 KST)"] --> Pipe["Menu Pipeline<br/>(run_daily_pipeline)"]
    Pipe --> DB
    Pipe --> Siksha["Siksha API"]
    Pipe --> MenuLLM["Gemini / OpenAI<br/>(Feature Extraction)"]
    E2 --> OR["OpenRouter API<br/>(Gemini Flash-Lite)"]
```

#### Component Responsibilities

| Component | Responsibility |
|---|---|
| `MainActivity` (Android) | Renders the UI screen corresponding to the current session step and captures user inputs. |
| `RecommendViewModel` (Android) | Holds UI state (session data, loading flags, error states) and serializes outgoing network requests. |
| `RecommendRepository` & `ApiService` (Android) | Manages HTTP communication with the backend via Retrofit and validates responses before updating the ViewModel. |
| `recommend` (Django app) | Exposes REST API endpoints and maintains active user sessions in memory. |
| `question_engines.decision_tree` | **MVP 1 Engine.** Selects questions and dishes mathematically using pre-computed feature scores (pure Python + NumPy). |
| `question_engines.llm` | **MVP 2 Engine.** Dynamically generates questions and dish recommendations by querying an LLM via OpenRouter. |
| `menus` (Django app) | Defines database models, exposes the read API (`menus.services`) for the engines, and executes the daily menu scraping and feature-tagging pipeline. |

#### External Libraries

| Area | Libraries Used |
|---|---|
| **Backend Server** | Django 5.2, NumPy 2, Pydantic 2, `langchain-google-genai` 4.4 (Gemini), `langchain-openai` 1.0 (OpenAI & OpenRouter), Requests, `python-dotenv`, `dj-database-url`, `psycopg` 3 (PostgreSQL driver) |
| **Android Client** | Kotlin 2.0.21, Android Gradle Plugin 8.12, AndroidX Lifecycle 2.6 (`ViewModel`, `LiveData`), Kotlin Coroutines, Retrofit 2.9 + Gson + OkHttp, Material Components |

#### Architectural Decisions & Rationale

- **Client-Server over On-Device Execution:** Cafeteria menus change daily and require LLM-based preprocessing. Keeping the engines and data pipeline on a central server ensures all users see consistent menu data and keeps API keys (`OPENROUTER_API_KEY`, `GOOGLE_API_KEY`) off client devices.
- **REST over WebSockets:** Metchu's gameplay is strictly turn-based—each user tap triggers a single state transition. Standard HTTP REST calls are simpler to implement, debug, and recover from on mobile networks than persistent WebSocket connections.
- **MVVM Pattern on Android:** Separating UI rendering (`MainActivity`) from state management (`RecommendViewModel`) ensures that session progress survives configuration changes like screen rotation and keeps networking logic cleanly isolated in `RecommendRepository`.
- **Offline Menu Pipeline vs. Live Parsing:** Scraping raw menu strings, splitting combo meals, and extracting 33 numerical features per dish are computationally slow. Running this once a day at 07:00 KST via GitHub Actions means live user sessions only perform fast database reads, and the Decision Tree engine requires zero live LLM calls.
- **Shared Cloud Database:** Connecting all development servers and the daily pipeline to a shared Supabase PostgreSQL instance guarantees that every team member tests against the exact same menu catalog and feature vectors.

#### Data Flow: Single Question Turn

```mermaid
sequenceDiagram
    actor U as User
    participant A as Android App
    participant S as Django Server
    participant E as Question Engine
    U->>A: Taps an answer choice
    A->>S: POST /api/sessions/{id}/answer/
    S->>E: answer(question_id, answer_id)
    E-->>S: Updated step (next question or dish guess)
    S-->>A: Full session state (JSON)
    A->>U: Renders the updated panel
```

---

### 2.2 Design Details

#### 2.2.1 REST API

| Endpoint | Method | Purpose |
|---|:---:|---|
| `/api/sessions/` | `POST` | Initializes a new session for a specified date, meal time, and engine (`decision_tree` or `llm`). |
| `/api/sessions/{id}/` | `GET` | Retrieves the current state of an active session. |
| `/api/sessions/{id}/answer/` | `POST` | Submits the user's answer to the current question and advances the session. |
| `/api/sessions/{id}/feedback/` | `POST` | Accepts or rejects the engine's guessed dish. |
| `/api/sessions/{id}/recommend-now/` | `POST` | Skips any remaining questions and forces an immediate recommendation. |
| `/api/sessions/{id}/undo/` | `POST` | Reverts the session state by one turn. |

Every endpoint returns the complete session state as a JSON payload. The `step` field (`question`, `guess`, `recommendation`, or `unavailable`) dictates which panel the Android app displays. On failure, the API returns structured error codes (e.g., `session_not_found`, `engine_unavailable`) that the client maps to user-friendly messages.

#### 2.2.2 Database Schema (ER Diagram)

```mermaid
erDiagram
    RESTAURANT ||--o{ MENU_ITEM : serves
    FOOD ||--o{ MENU_ITEM : "served as"
    RESTAURANT {
        string code UK
        string name
    }
    FOOD {
        string name "Unique with is_set"
        bool is_set
        string display_name
        bool is_food
        string food_group
        json features "Feature means"
        json feature_std "Feature stds (v2)"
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

- **`Food`:** Represents a unique recommendable dish. Once a dish is tagged with features, its row is reused across future dates and cafeterias. In Iteration 2 (v2), a dish served alone and the same dish served as part of a set menu are stored as separate rows (distinguished by `is_set`, with `" (세트)"` appended to the set item's display name) while sharing the same underlying taste and cooking features.
- **`MenuItem`:** Links a `Food` record to a specific `Restaurant`, date, meal time, and price. If a cafeteria serves a combo line (e.g., *"돈가스 카레우동"*), individual `MenuItem` rows are created for each component dish pointing to that cafeteria and combo price.
- **`MenuLine`:** Caches how raw menu strings from the Siksha API are parsed into individual dish names, ensuring each unique string is processed by the LLM only once.

#### 2.2.3 Key Data Structures & Class Diagrams

**Backend Class Structure**
```mermaid
classDiagram
    direction LR
    class RecommendSession {
        +string session_id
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
    class DecisionTreeEngine
    class LLMEngine
    class MenuServices {
        <<module>>
        +get_catalog(date, meal)
    }
    RecommendSession --> QuestionEngine
    RecommendSession --> MenuServices
    QuestionEngine <|.. DecisionTreeEngine
    QuestionEngine <|.. LLMEngine
```

**Android Class Structure**
```mermaid
classDiagram
    direction LR
    class MainActivity
    class RecommendViewModel {
        +LiveData session
        +LiveData loading
        +LiveData error
    }
    class RecommendRepository
    class ApiService {
        <<interface>>
    }
    MainActivity --> RecommendViewModel : observes
    RecommendViewModel --> RecommendRepository
    RecommendRepository --> ApiService
```

- **`QuestionEngine` Interface:** Both `DecisionTreeEngine` and `LLMEngine` implement the exact same method signatures (`start`, `answer`, `feedback`, `recommend_now`, `undo`, `snapshot`), allowing `RecommendSession` to interact with either engine interchangeably.
- **Session State Machine:** A session starts in the `Question` state, transitions to `Guess` when the engine is ready to propose a dish, and moves to `Recommendation` if the user accepts (`Yes`) or loops back to `Question` if rejected (`No`). If no dishes exist for the meal or all candidates are rejected, the session enters `unavailable`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Question : Start
    Question --> Question : answer()
    Question --> Guess : Engine proposes dish
    Guess --> Question : feedback(No)
    Guess --> Recommendation : feedback(Yes)
    Recommendation --> [*]
```

---

#### 2.2.4 App-Specific Components: Algorithms & AI Models

Metchu takes inspiration from adaptive questioning games like [Akinator](https://kr.akinator.com/). Both of our engines operate on the same candidate pool fetched via `menus.services.get_catalog(date, meal)`, but differ in how they evaluate candidates: the Decision Tree engine computes over numerical feature vectors, whereas the LLM engine reasons directly over dish names.

```mermaid
flowchart LR
    S["Siksha Raw Menu Lines"] --> P["1. Preprocess<br/>(Split combos & clean)"]
    P --> F["2. Feature Tagging<br/>(33 features/dish)"]
    F --> DB[("Supabase DB")]
    DB --> DT["Decision Tree Engine<br/>(Reads numerical features)"]
    DB --> LLM["LLM Engine<br/>(Reads dish names)"]
```

##### 1. Daily Menu Pipeline & v2 Dish Features (`menus`)
`run_daily_pipeline` executes daily at 07:00 KST via GitHub Actions using `METCHU_MENU_MODEL` (defaults to `google:gemini-3.5-flash`):
1. **Preprocessing (`fetch_menus`):** Raw menu strings are normalized into clean dishes—combo items are split (e.g., *"돈가스 카레우동"* → *"돈까스"*, *"카레우동"*), prefixes like *"즉석"* are stripped to merge duplicates, and non-meal side notes are dropped. To minimize LLM calls, the pipeline resolves lines in order of priority: manual human overrides → reviewed fixed-menu catalog → `MenuLine` DB cache → LLM call (for unseen lines only).
2. **Feature Extraction (`extract_features`):** In Iteration 2, we upgraded from 23 single-value features (v1) to **33 features (v2)**: 32 evaluated by the LLM across 7 categories (*taste, temperature, cooking, starch, protein, portion, cuisine*) plus `meal_variety` ($1$ for set menus, $0$ for single dishes).
3. **Mean & Standard Deviation (`std`):** Each v2 feature consists of a `mean` $\in [0, 1]$ (how strongly a typical recipe exhibits the trait) and a `std` (recipe variance across different kitchens, not model uncertainty). Every LLM output is strictly validated (all keys present, rounded to two decimals, satisfying $\text{std}^2 \le \text{mean}(1 - \text{mean})$), retrying automatically on invalid formatting.

##### 2. MVP 1: Decision Tree Engine (`question_engines.decision_tree`)
In Iteration 1, the engine selected questions purely by information gain until a dish exceeded a 65% acceptance threshold, which often resulted in overly long sessions (up to 15 questions). In Iteration 2, we replaced this with a **`preference` policy**:
1. **Preference Scoring:** Each user answer maps to a signed preference weight: *Yes* ($+1.0$), *Probably yes* ($+0.5$), *Doesn't matter / Not sure* ($0.0$), *Probably not* ($-0.5$), and *No* ($-1.0$). A candidate dish's fit is the dot product of the user's answer weights and the dish's effective feature scores.
2. **Incorporating Recipe Variance (`std`):** Each feature's effective score is dampened toward neutral ($0.5$) proportionally to its variance:
   $$\text{score} = \text{mean} + (0.5 - \text{mean}) \cdot 4 \cdot \text{std}^2$$
   Dishes with highly variable recipes receive scores closer to $0.5$, preventing a single answer from unfairly eliminating or boosting them.
3. **Stopping Criterion (Expected Value of Information):** For each unasked question, the engine simulates all six possible answers weighted by their likelihood and calculates whether the top-ranked dish would change. It asks the question with the highest expected improvement only if that gain exceeds a fixed question cost ($0.06$), with a two-step lookahead check before stopping. Otherwise, it immediately guesses the highest-scoring dish.
4. **Feedback & Undo:** Rejecting a guess eliminates both that dish and its set/single counterpart from the session. Undo operations replay the recorded event log deterministically.

##### 3. MVP 2: LLM Engine (`question_engines.llm`)
At each turn, the LLM engine sends the remaining candidate dish names, conversation history, and rejected dishes to `google/gemini-3.5-flash-lite` via OpenRouter (`METCHU_LLM_MODEL`). Using structured outputs, the model returns either an `ask` action (with a newly generated question) or a `recommend` action (constrained via enum to the remaining valid dish names).
- **Three-Layer Repeat Prevention:** To stop the LLM from asking repetitive questions phrased differently:
  1. The system prompt instructs the model to ask single-topic questions building on prior context.
  2. The schema requires the LLM to populate a `known` summary field (e.g., `broth: yes, noodles: no`) before formulating its next question.
  3. A post-validation function (`check_turn`) strips conversational filler (*"Do you feel like..."*) and rejects any question that shares keywords with earlier turns, triggering a retry that explicitly informs the model which question it repeated.
- **Fault Tolerance:** API calls time out after 10 seconds and retry up to twice. If the provider still fails, the engine falls back to a pre-defined question or selects a random remaining candidate so the user session never crashes.

---

#### 2.2.5 Implementation-Level Decisions

| Area | Decision | Rationale |
|---|---|---|
| **Session Storage & Persistence** | In-memory store on the Django server (LRU-capped at 500 sessions). | Avoids external Redis overhead for the course project while supporting full state serialization (`snapshot()`) with version tags (`POLICY_VERSION`, `ENGINE_VERSION`) if DB persistence is needed later. |
| **Concurrency Handling** | One thread lock per session ID, plus step-index validation on incoming requests. | Question engines mutate internal state per turn; locking prevents race conditions, and returning `409 Conflict` on stale step indices prevents accidental double-taps from answering two questions at once. |
| **Caching Strategy** | Three-tier resolution in the menu pipeline (Overrides → Fixed Catalog → `MenuLine` DB Cache → LLM) and session-start catalog snapshots. | Caching parsed menu lines reduces daily LLM usage to ~2 calls for new dishes. Snapshotting the catalog at session start ensures background DB updates never corrupt an active game. |
| **Feature Version Isolation** | `Food` rows track `feature_version` (v1 vs. v2); `get_catalog` serves v2 only when all candidates for that meal have v2 tags. | Prevents a session from mixing incompatible feature schemas during partial database migrations. |
| **Third-Party SDKs vs. In-House** | Used LangChain + Pydantic for LLM structured outputs via OpenRouter, while building the Decision Tree engine in-house with NumPy. | LangChain handles schema enforcement and provider swapping (`METCHU_LLM_MODEL`, `METCHU_MENU_MODEL`) out of the box, whereas our preference-based decision tree required custom math over `mean` and `std` vectors. |
| **Network Transport & Demo Setup** | Local HTTP for development, and `cloudflared` quick tunnels (`serve_public`) for HTTPS sharing. | Enables teammates to test the Android app on physical devices over cellular networks without deploying the backend to a paid cloud host during iterations. |

---

## 3. Design Patterns

*(To be documented in detail in Iteration 5)*