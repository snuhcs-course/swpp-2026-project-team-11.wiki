# Design Documentation

## 1. Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-28 | Initial draft |
| 1.1 | 2026-10-06 | Updated system architecture and added design details for the Iteration 1 demo |
| 1.2 | 2026-10-07 | Added the MVP 2 LLM question engine (implemented, not yet connected to the REST API) |

## 2. System Design

### 2.1 System Architecture

Metchu is a client-server system. The Android app draws the current step of a session and sends the user's taps. The Django server holds the session and runs the question engine over the day's cafeteria menu, which a separate pipeline fetches and tags ahead of time.

```mermaid
flowchart LR
    subgraph Phone["Android app (Kotlin, MVVM)"]
        V["View<br/>MainActivity"]
        VM["ViewModel<br/>RecommendViewModel"]
        R["Repository<br/>RecommendRepository"]
        N["Network<br/>ApiService (Retrofit + Gson)"]
        V -- "taps" --> VM
        VM -- "LiveData: session, loading, error" --> V
        VM --> R --> N
    end

    subgraph Server["Django server (Python)"]
        API["recommend<br/>REST views + session store"]
        ENG["question_engines.decision_tree<br/>feature-based engine (MVP 1)"]
        LLM["question_engines.llm<br/>LLM engine (MVP 2)"]
        SVC["menus.services<br/>candidates + feature schema"]
        PIPE["menus commands<br/>fetch_menus, extract_features"]
        API --> ENG
        API -.-> LLM
        API --> SVC
    end

    DB[("SQLite<br/>Restaurant, Food, MenuItem")]
    SIK["Siksha menu API"]
    GEM["Gemini API"]

    N <-- "REST / JSON over HTTP" --> API
    SVC --> DB
    PIPE --> DB
    PIPE -- "daily menu" --> SIK
    PIPE -- "feature tagging" --> GEM
    LLM -- "questions and proposals" --> GEM
```

The dashed arrow is planned: the LLM engine is implemented with the same session API as the MVP 1 engine, but the REST layer does not create LLM sessions yet.

**Components**

| Component | Responsibility |
|---|---|
| Android View (`MainActivity`) | One screen with five panels (start, question, guess, recommendation, unavailable) plus an error banner. Shows the panel for the current step and forwards taps. Never calls the network. |
| Android ViewModel (`RecommendViewModel`) | Owns the session state, the loading flag and the error. Allows one request at a time and decides what each failure means for the screen. |
| Android Repository and Network | `RecommendRepository` is the only class that calls Retrofit. It checks each reply before the screen uses it. `ApiService` declares the endpoints. |
| `recommend` (server) | REST endpoints and the in-memory session store. One engine instance per session, guarded by a lock. |
| `question_engines.decision_tree` (server) | The MVP 1 engine. Pure Python with no Django, HTTP or model-provider dependency. Chooses the next question or guess. |
| `question_engines.llm` (server) | The MVP 2 engine. Same session API and step shapes as MVP 1. Asks Gemini for each question or proposal, given only the dish names and the answers so far, and handles LLM failures. |
| `menus` (server) | Database models, the read API for engines (`menus.services`), and the commands that fetch the menu and tag dishes with features. |
| SQLite | The day's menu, dishes and their features. |
| Siksha API | Public source of SNU cafeteria menus. Read once per fetch. |
| Gemini API | Tags each new dish with feature values in the offline tagging command (MVP 1 needs no model call during a session). In MVP 2 it writes every question and proposal during the session. |

**Data flow of one turn**

```mermaid
sequenceDiagram
    actor U as User
    participant V as MainActivity
    participant VM as RecommendViewModel
    participant R as Repository / Retrofit
    participant API as recommend views
    participant S as RecommendSession
    participant E as DecisionTreeEngine

    U->>V: tap an answer
    V->>VM: answer(answerId)
    VM->>VM: loading = true (further taps ignored)
    VM->>R: answer(sessionId, questionId, answerId)
    R->>API: POST /api/sessions/{id}/answer/
    API->>S: lock session, check the step is current
    S->>E: answer(question_id, answer_id)
    E-->>S: next step (question or guess)
    S-->>API: session state
    API-->>R: 200 JSON
    R->>R: check the reply is complete
    R-->>VM: SessionState
    VM->>V: session updated, loading = false
    V->>U: redraw the panel for the new step
```

**External libraries**

| Area | Library | Use |
|---|---|---|
| Server | Django 5.2 | Web framework, ORM, test runner |
| Server | NumPy 2.x | Belief updates and planning in the question engine |
| Server | langchain-google-genai 4.4.0, pydantic 2 | Structured output from Gemini: feature extraction, and the questions and proposals of the MVP 2 engine |
| Server | requests 2 | Fetching the menu from Siksha |
| Server | python-dotenv 1 | Loading the API key and server settings from `.env` |
| Android | Kotlin 2.0.21, Android Gradle Plugin 8.12 | Language and build |
| Android | AndroidX Lifecycle 2.6.2 (ViewModel, LiveData), Activity KTX 1.8, Fragment KTX 1.6 | MVVM state and lifecycle |
| Android | Kotlin coroutines | Asynchronous requests in the ViewModel |
| Android | Retrofit 2.9.0, Gson converter, OkHttp logging interceptor 4.11 | REST client and JSON |
| Android | Material Components 1.10, AppCompat 1.6.1, ConstraintLayout 2.1.4 | UI widgets and theme |
| Android (build only) | JUnit 4, kotlinx-coroutines-test, AndroidX core-testing, OkHttp MockWebServer, Espresso | Test tooling; plans and results are in the Testing Documentation |

**Architectural decisions**

- **Client-server over on-device.** The candidate list changes daily, and both engines (feature-based and LLM) can be compared with the same data and logs. The LLM key also stays on the server; it is never shipped in the app.
- **REST over WebSocket.** Each answer is a single request and reply, so real-time communication is not needed for the MVP.
- **The server owns the session; the app is a renderer.** Every endpoint returns the whole current session state, and the app redraws from it. The app keeps no copy of the engine's logic, so the two cannot disagree, and the LLM engine can later be plugged in without changing the screens.
- **MVVM on Android.** The Activity only draws and forwards taps, the ViewModel owns state and coroutines, and the Repository owns the network. This keeps the session across rotation and lets each layer be replaced by a fake.
- **Engine as a plain Python package.** The engine has no web or database dependency, so it can be benchmarked and demonstrated from the command line and wrapped by any server layer.
- **Offline feature tagging.** The LLM tags dishes once, when the menu is fetched. An MVP 1 session needs no model call, which keeps a turn within the latency target and makes sessions reproducible. MVP 2 calls the LLM on purpose, to compare it with this approach.
- **Question text and answer labels come from the server.** The app shows them unchanged and draws one button per option it receives, so wording and the set of answers can change without an app release.
- **The question limit is a server setting.** The engine itself has no limit; the server caps a session at 10 answers so the demo stays short while the engine's own stopping rule is tuned.

### 2.2 Design Details

#### 2.2.1 REST API

Base path `/api/`. Bodies are JSON.

| Method and path | Body | Effect |
|---|---|---|
| `POST /sessions/` | `{"date"?, "meal"?}` | Start a session. `meal` is `BR`, `LU`, `DN`, or omitted for the whole day. `date` is an ISO date; when omitted the server uses its configured date or today in Seoul. Returns 201. |
| `GET /sessions/{id}/` | | Current state. Never changes the session. |
| `POST /sessions/{id}/answer/` | `{"question_id", "answer_id"}` | Answer the current question. |
| `POST /sessions/{id}/feedback/` | `{"guess_id", "accepted"}` | Accept (`true`) or turn down (`false`) the current guess. |
| `POST /sessions/{id}/recommend-now/` | | Ask for a guess immediately. Changes nothing if a guess is already shown or the session has ended. |
| `POST /sessions/{id}/undo/` | | Go back one step. Changes nothing at the start of a session. |

Every successful call returns the same **session state**:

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

`step.type` decides which other fields are present:

| `type` | Fields | Meaning |
|---|---|---|
| `question` | `question_id`, `text`, `options[{id, label}]` | One question and its answer options. The six option IDs are `yes`, `probably_yes`, `any`, `probably_no`, `no`, `unknown`. |
| `guess` | `guess_id`, `text`, `target_kind`, `food`, `group`? | A proposal. `target_kind` is `food` or `group`. `food` is always a real dish: `food_id`, `name`, `display_name`, `food_group`, `offers[{restaurant, meal, price}]`. For a group, `group` holds `group_id`, `display_name` and `members[{food_id, display_name}]`, and `food` is one example from it. |
| `recommendation` | `text`, `target_kind`, `food`, `group`? | The accepted dish. Ends the session. |
| `unavailable` | `text`, `reason` | No dish can be recommended. `reason` is `empty_candidates` or `candidates_exhausted`. |

All steps also carry `question_count`, the number of answers given so far.

Errors use one format, `{"error": {"code", "message"}}`:

| Status | `code` | When | App behavior |
|:---:|---|---|---|
| 400 | `invalid_request` | Body is not a JSON object, a field is missing or of the wrong type, unknown answer ID, bad date or meal | Error banner with "Try again" |
| 404 | `session_not_found` | Unknown or evicted session | Return to Start with a message |
| 409 | `stale_step` | The question or guess in the request is not the current step. The body also carries `state` | Redraw from `state`, no error shown |
| 405 | | Wrong HTTP method | Not sent by the app |

#### 2.2.2 Database schema

```mermaid
erDiagram
    RESTAURANT ||--o{ MENU_ITEM : serves
    FOOD ||--o{ MENU_ITEM : "appears as"

    RESTAURANT {
        int id PK
        string code UK "Siksha id"
        string name
        float lat "nullable"
        float lng "nullable"
        string source "default siksha"
    }
    FOOD {
        int id PK
        string name UK "cleaned menu name"
        string display_name "short name from the LLM"
        bool is_food "false for notices and side orders"
        string food_group "e.g. 국밥, 덮밥"
        json features "feature key to value in 0..1"
        string feature_version
        string extraction_model
        datetime extracted_at "nullable"
    }
    MENU_ITEM {
        int id PK
        date date
        string meal "BR, LU or DN"
        int restaurant_id FK
        string raw_name
        int food_id FK "nullable"
        int price "won, nullable"
        bool no_meat
    }
```

- `Food` is the unit that gets recommended. One row per distinct dish, shared across days and cafeterias, so a dish is tagged once and reused.
- `MenuItem` is one dish at one cafeteria for one meal on one day, unique on (date, meal, restaurant, raw name).
- Sessions are not stored in the database in this release (see 2.2.6).

**What engines read.** `menus.services.get_candidates(date, meal)` returns one entry per dish served: `food_id`, `name`, `display_name`, `food_group`, `features`, and `offers` (cafeteria, meal, price). Only real meals tagged under the current feature version are returned. `get_feature_schema()` returns the 23 feature keys with their questions.

#### 2.2.3 Class structure

Server:

```mermaid
classDiagram
    class views {
        <<module>>
        create_session(request)
        session_state(request, id)
        answer(request, id)
        feedback(request, id)
        recommend_now(request, id)
        undo(request, id)
    }
    class sessions {
        <<module>>
        create(date, meal) RecommendSession
        get(session_id) RecommendSession
    }
    class RecommendSession {
        session_id
        date
        meal
        candidate_count
        max_questions
        lock
        answer(question_id, answer_id)
        feedback(guess_id, accepted)
        recommend_now()
        undo()
        public_state() dict
    }
    class DecisionTreeEngine {
        start() step
        next_step() step
        answer(question_id, answer_id) step
        feedback(guess_id, accepted) step
        recommend_now() step
        undo() step
        snapshot() dict
        from_snapshot(candidates, schema, snapshot) DecisionTreeEngine
        diagnostics() dict
    }
    class EngineConfig {
        policy
        max_questions
        greedy_acceptance_threshold
        greedy_information_floor
    }
    class CandidateCatalog {
        candidates
        questions
        food_tree
        fingerprint
    }
    class IntentModel {
        prior
        observe(belief, salience, question, answer)
        proposal_mask(rejected)
    }
    class Planner {
        plan(belief, salience, asked, rejected) Action
    }
    class LLMEngine {
        start() step
        next_step() step
        answer(question_id, answer_id) step
        feedback(guess_id, accepted) step
        recommend_now() step
        undo() step
        snapshot() dict
        from_snapshot(candidates, snapshot) LLMEngine
        diagnostics() dict
    }
    class LLMEngineConfig {
        max_questions
        max_attempts
    }
    class GeminiSettings {
        api_key
        model
        timeout_s
        from_env() GeminiSettings
    }
    class EngineTurn {
        action
        question
        food
    }
    class menus_services {
        <<module>>
        get_candidates(date, meal)
        get_feature_schema()
    }

    views --> sessions
    sessions --> RecommendSession
    RecommendSession --> DecisionTreeEngine
    RecommendSession --> menus_services
    DecisionTreeEngine --> EngineConfig
    DecisionTreeEngine --> CandidateCatalog
    DecisionTreeEngine --> IntentModel
    DecisionTreeEngine --> Planner
    RecommendSession ..> LLMEngine : planned
    LLMEngine --> LLMEngineConfig
    LLMEngine --> GeminiSettings
    LLMEngine --> EngineTurn
```

Android:

```mermaid
classDiagram
    class MainActivity {
        render(session)
        renderQuestion()
        renderGuess()
        renderResult()
    }
    class RecommendViewModel {
        session LiveData
        loading LiveData
        error LiveData
        start(meal)
        answer(answerId)
        feedback(accepted)
        recommendNow()
        undo()
        startOver()
        retry()
    }
    class RecommendRepository {
        createSession(meal)
        answer(sessionId, questionId, answerId)
        feedback(sessionId, guessId, accepted)
        recommendNow(sessionId)
        undo(sessionId)
        errorBody(exception)
    }
    class ApiService {
        <<interface>>
    }
    class AppContainer {
        <<object>>
        repository
    }
    class SessionState {
        sessionId
        date
        meal
        candidateCount
        maxQuestions
        canUndo
        step
    }
    class Step {
        type
        questionCount
        text
        questionId
        options
        guessId
        targetKind
        food
        group
        reason
    }
    class UiError {
        message
        canRetry
    }

    MainActivity --> RecommendViewModel : observes
    MainActivity --> AppContainer
    AppContainer --> RecommendRepository
    RecommendViewModel --> RecommendRepository
    RecommendRepository --> ApiService
    RecommendViewModel --> SessionState
    RecommendViewModel --> UiError
    SessionState --> Step
    Step --> Food
    Step --> FoodGroup
    Food --> Offer
    FoodGroup --> GroupMember
```

`SessionState` and its parts mirror the server's JSON field for field.

#### 2.2.4 Session state machine

The step type is the state. The app shows one panel per state.

```mermaid
stateDiagram-v2
    [*] --> Start
    Start --> Question : Start, menu has dishes
    Start --> Unavailable : Start, no menu
    Question --> Question : answer
    Question --> Guess : answer, engine ready or 10 answers
    Question --> Guess : Just recommend something
    Guess --> Recommendation : Yes
    Guess --> Question : No, more to ask
    Guess --> Guess : No, next proposal
    Guess --> Unavailable : No, nothing left
    Recommendation --> Start : Start over
    Unavailable --> Start : Start over
```

"Back" returns to the previous state from Question and Guess. "Start over" in the header returns to Start from any state.

#### 2.2.5 Algorithms and AI models

**Dish features (LLM, offline).** Each dish is described by 23 features, each a yes/no question the app can ask. A feature value is the probability that a person who wants this dish answers "yes" to that question, from 0 to 1 in steps of 0.1.

| Family | Features |
|---|---|
| Taste | spicy, sweet, sour or fresh |
| Richness | greasy |
| Format | soupy |
| Temperature | hot, cold |
| Preparation | fried, grilled |
| Starch | rice, noodle, bread or flour |
| Protein | beef, pork, chicken, seafood, meatless |
| Weight | heavy, light and healthy |
| Cuisine | Korean, Chinese, Japanese, Western or Southeast Asian |

**Menu and feature pipeline.**

1. `fetch_menus` requests one day's menu from the Siksha API in a single call, cleans each line (removes notices, corner tags and prices embedded in names), and stores `Restaurant`, `Food` and `MenuItem` rows. Re-running it replaces that day's items.
2. `extract_features` sends dishes that are not yet tagged to Gemini (`gemini-3.5-flash`) in batches of 25 with a structured-output schema. For each dish the model returns whether it is a real meal, a short display name, a food group and the 23 feature values. Tagged dishes are skipped on later runs.
3. The feature list has a version (`v1`). Changing the list means bumping the version and re-tagging, and engines only read dishes tagged under the current version.
4. A shared snapshot of 2026-09-29 (17 cafeterias, 238 dishes, 193 lunch candidates) is checked in so development and comparison need no API key.

**Question engine (MVP 1).** The engine keeps a probability distribution over what the user wants and updates it with Bayes' rule after every answer.

- **What is being estimated.** For each dish there is a "this exact dish" intent, and for each food group with at least two dishes there is a "anything of this kind" intent. 35% of a grouped dish's prior goes to its group intent. Dishes start with equal prior probability.
- **Reading an answer.** The six answers are treated as a noisy reading of the feature value. A clear "yes" intent answers yes / probably yes / probably no / no with assumed probabilities 0.68 / 0.24 / 0.06 / 0.02, and a clear "no" intent the reverse; values in between mix the two. "Doesn't matter" lowers the estimated importance of that feature family for this session. "Not sure" lowers how answerable the family is and barely moves the dishes.
- **Choosing the next step (default policy, `greedy`).** The engine computes, for every unused question, the expected information gain over the current distribution and the six possible answers, and asks the best one. It proposes instead when the predicted chance that the best proposal is accepted reaches 0.65, when no remaining question is expected to give more than 0.001 bits, or when the questions run out. Each question is asked at most once.
- **Question limit.** The server sets the engine's limit to 10 answers. At the limit the engine must propose.
- **Proposals.** A proposal is either one dish or a group. A group proposal still names one real dish from it, the most likely one that has not been turned down. Accepting returns that dish with its cafeterias and prices.
- **Turning a proposal down.** The distribution is updated with the chance the user would have refused it, and the dish (and any dish with the same display name) is removed from later proposals. Turning down a group removes all its dishes.
- **Recommend now.** Proposes the single most likely dish that has not been turned down.
- **Undo.** The engine records each step as an event. Undo resets and replays all events but the last, which restores the earlier state exactly.
- **Optional policy (`lookahead`).** A bounded search that weighs the cost of one more question against the cost of a wrong proposal. It is kept for experiments; the paired benchmark showed no first-proposal advantage over `greedy`, so `greedy` is the default.

The acceptance and answer probabilities above are modeling assumptions, not measurements, and will be calibrated with user data.

**Question engine (MVP 2).** An LLM (`gemini-3.5-flash-lite`) chooses and phrases every question and proposes the dish. It sees only dish names, never the features, and returns the same step types as MVP 1, so the server API and the app do not change.

- **Input.** Each call sends a fixed system prompt and one message with the names of the dishes still available, the questions and answers so far, the dishes turned down and the number of questions left. The model keeps no conversation; every call carries the whole session (about 1,900 tokens for a lunch menu).
- **Output.** Structured output with three fields: `action` (`ask` or `recommend`), `question`, and `food`, the most likely dish. `food` is an enum of the names still available, rebuilt for every call, so a proposal can never leave the menu or repeat a dish the user turned down.
- **Checks in code.** An empty question or an exact repeat of an earlier question counts as invalid output. Dishes with the same display name are one choice. One remaining dish is proposed without a call, and at the question limit or on "Recommend now" the model is told it must propose.
- **Turning a proposal down.** The dish leaves the list and every earlier answer is kept; the model continues with a question or another proposal.
- **Undo and snapshots.** The session is the list of shown steps and the user's responses, so undo and restoring a snapshot never call the model again.
- **Failures.** Each call times out after 10 s (Gemini's minimum) and is tried at most twice. If both attempts time out, fail or return invalid output, the session continues with the next unused fixed question, or a random remaining dish when no question may be asked. `diagnostics()` records latency, attempts and the failure reason of every call.
- **Known limitation.** The prompt forbids revisiting an asked topic, but the model can still ask a question close in meaning to an earlier one. This needs more prompt engineering.

#### 2.2.6 Implementation-level decisions

| Decision | Choice | Why |
|---|---|---|
| Where sessions live | In server memory, one engine object per session, at most 500 sessions (oldest dropped first) | Simplest thing that supports the demo. A server restart ends sessions; the app handles that as "session lost". The engine can already save and replay a session, which is the planned route to persistence. |
| Concurrency | One lock per session, held for the whole request | The engine is not safe to change from two requests at once. |
| Repeated or late requests | The request names the question or guess it answers. If that is not the current step the server replies 409 with the current state | A double tap or a retried request cannot be applied to the next question by accident, and the app recovers without showing an error. |
| Menu changes during a session | The candidate list is read once when the session starts | A menu refresh does not disturb people who are in the middle of a session. |
| Group members | The server adds each member's display name to a group proposal | The app can list the other dishes without a second request. |
| "Recommend now" on a proposal | No effect | Repeated taps would otherwise stack steps that "Back" has to unwind one by one. |
| One request at a time on the phone | The ViewModel ignores taps while a request is running | Keeps the screen and the server in step. |
| Checking replies on the phone | The repository rejects a reply with missing fields before the screen uses it | The JSON library fills missing fields with null without complaint, which would otherwise crash the screen. A rejected reply is shown as a server error. |
| What "Try again" repeats | The exact request that failed. It is forgotten on "Start over" and when the session is lost | A retry must never act on a session the user has left. |
| Feedback for a tap | The tapped button stays highlighted until its request ends; other buttons are disabled | The user can see which answer was sent while waiting. |
| Dependency injection on the phone | The repository takes its `ApiService` as a constructor argument, and the Activity gets the repository from one `AppContainer` object | The server can be replaced by a fake without a DI framework. |
| Configuration | Server: `METCHU_MAX_QUESTIONS` (default 10, 0 removes the limit) and `METCHU_MENU_DATE` (default: today in Seoul). App: server address in the untracked `local.properties`, defaulting to the emulator's host address | The shared snapshot has one date, so the demo needs a fixed date; each developer's server address differs. |
| LLM engine settings | `GOOGLE_API_KEY` (required), `METCHU_LLM_MODEL` (default `gemini-3.5-flash-lite`) and `METCHU_LLM_TIMEOUT` (default and minimum 10 s) in the server's `.env` | Flash-Lite answered in about 1–2 s with natural questions, against 2–12 s for Flash, and has its own free-tier quota. A missing key fails when an LLM session is created, not in the middle of one. |
| Transport security | Plain HTTP to a development server on the local network | Acceptable for the course demo; no personal data is sent. HTTPS is required before any public deployment. |

### 2.3 Design Patterns

*(To be added in Iteration 5)*
