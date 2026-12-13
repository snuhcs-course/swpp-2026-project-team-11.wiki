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
| 1.7 | 2026-11-04 | Simplified the architecture, ER, class and state diagrams to what each needs to show; removed the duplicate pipeline diagram |
| 1.8 | 2026-11-20 | Iteration 4 updates: accounts (username and Google), Group Mode (group engine, rooms, voting, "Find another"), the 53-feature v3 schema with restaurant menus mapped to 267 dish types, the neural personal RL policy (detailed), price filter, catalogue cache and prewarm; the app no longer offers bans |
| 1.9 | 2026-11-20 | Add the personal-RL training/data references and reconcile the deployed checkpoint with the repository-default export |
| 2.1 | 2026-12-13 | Final release: the decision tree is the default solo engine and RL is "Quick picks" in Settings → Recommendation style (PR #89) |
| 2.0 | 2026-12-04 | Iteration 5 updates: areas and several price ranges instead of distance, the location kept on the phone, NAVER Maps, bookmarks and history, Group Mode changes (time limit, host handoff, appended picks, test bots), telemetry (Firebase, server interaction log), the five-answer RL policy `personal.53.3`; Design Patterns (Section 3) |

---

## 2. System Design

### 2.1 System Architecture

Metchu follows a **client-server architecture**; the server runs on the team's always-on mini PC.
- **Android client:** draws the current step of a solo session or a group room and sends the user's taps to the server.
- **Django server:** builds the candidate menus, keeps session and room state, and runs the selected question engine for solo sessions, the decision tree (Default) or RL (Quick picks) as picked in Settings → Recommendation style, and the group engine for rooms. RL was the default until the final release (PR #89).
- **Daily job:** fetches, cleans and tags the cafeteria menus in advance, so a live session only reads the database.
- **Telemetry (Iteration 5):** the release app reports to Firebase, and the server writes a private interaction log.

```mermaid
flowchart LR
    App["Android app<br/>(Kotlin, Compose, MVVM)"] <-- "REST / JSON<br/>over HTTPS" --> API["Django server<br/>sessions · rooms · accounts"]
    API --> Eng["Question engines<br/>RL · Decision tree · Group · LLM"]
    API --> DB[("SQLite<br/>menus, features,<br/>accounts, bookmarks, history")]
    API --> Log[("Interaction log<br/>daily JSONL, 30 days")]
    Job["Daily menu job"] --> DB
    Job --> Ext["Siksha API, Gemini"]
    API --> OR["OpenRouter<br/>(reasons)"]
    App --> G["Google sign-in<br/>(Credential Manager)"]
    App --> N["NAVER Maps SDK"]
    App --> F["Firebase<br/>Analytics · Crashlytics · Performance"]
```

#### Component Responsibilities

| Component | Responsibility |
|---|---|
| Android `ui/*` screens (Compose) | Intro, Home, Filter, Settings, Account, Bookmarks/History, Question and Result screens; the group Join, Lobby, Question, Result and Decide screens. One animated mascot (`ui/common/Churi*.kt`) moves between them. |
| `RecommendViewModel` (Android) | Holds the solo session, the question history, loading and error state, and sends one request at a time; sends the app events (home, resume, directions, bookmark, background). |
| `GroupViewModel` (Android) | Polls the room once a second, sends answers, votes and the host's actions, and drops stale poll replies. |
| `AccountViewModel`, `AuthRepository` (Android) | Sign up, log in, Google sign-in and linking; check the saved account at launch; load, add and clear bookmarks and history. |
| `RecommendRepository`, `RoomRepository`, `ApiService`, `RoomApi`, `AuthApi` (Android) | The only classes that call the server (Retrofit); validate replies before they reach a ViewModel. |
| `SettingsStore`, `AllergyStore`, `DeviceAccountStore` (Android) | Keep the engine, areas, price ranges, round time, allergies and account token on the phone. |
| `PhoneLocation`, `LocationPermission`, `NaverMapView` (Android) | Read the location from Android's `LocationManager` only to draw the user's position on a NAVER map; never sent. |
| `Telemetry`, `FirebaseTelemetry`, `TimingInterceptor` (Android) | Report feature use, crashes, ANRs and response times in release builds; nothing otherwise (Section 3.3). |
| `recommend` (Django app) | REST endpoints; in-memory sessions and rooms; area and price filters; reasons; the per-restaurant menu list; the interaction log and `interaction_report`; test bots for rooms. |
| `accounts` (Django app) | Users, per-device tokens, linked Google accounts, bookmarks and history. |
| `menus` (Django app) | Database models, the daily menu pipeline, the restaurant import, `menus.personal` (dish-type mapping) and `menus.services`, which builds candidates. |
| `question_engines.rl` | **Default solo engine.** A frozen neural policy (PyTorch, CPU) that predicts which menu the user will accept and decides what to ask and when to propose. |
| `question_engines.decision_tree` | **MVP 1 engine.** Chooses questions by expected decision value over feature scores. Pure Python + NumPy. |
| `question_engines.group` | **Group engine.** Asks one shared question per round and picks restaurants where every member can eat. Pure Python + NumPy. |
| `question_engines.llm` | **MVP 2 engine.** An LLM writes questions and proposes from the menu names (cafeteria only; disabled in the app). |

#### External Libraries

| Area | Libraries Used |
|---|---|
| **Backend** | Django 5.2, NumPy 2, **PyTorch 2.14 (CPU only)**, Pydantic 2, `google-auth` (Google ID tokens), `langchain-google-genai` (Gemini), `langchain-openai` (OpenAI and OpenRouter), Requests, `python-dotenv`, `dj-database-url`, `psycopg` 3; **uv** with a lock file (`uv.lock`) |
| **Android** | Kotlin 2.0.21, Jetpack Compose (BOM 2024.12) with Material 3, AndroidX Lifecycle 2.8 (`ViewModel`, `LiveData`), Kotlin Coroutines, Retrofit 2.9 + Gson + OkHttp, **NAVER Maps SDK 3.24** (replaced Google Maps Compose and Play Services Location in Iteration 5), **Firebase BoM 34.10** (Analytics, Crashlytics, Performance), AndroidX Lifecycle Process, **AndroidX Credential Manager 1.5 + Google ID 1.1** (Google sign-in), Pretendard font (OFL) |

#### Architectural Decisions & Rationale

- **Client-server over on-device:** Menus change daily and need LLM preprocessing, and a group needs one shared state. One server gives every user the same tagged menus and keeps API keys off phones.
- **REST over WebSocket, polling for rooms:** A session is turn-based: one tap, one state change, and every reply carries the whole state. Rooms reuse this: each phone polls the room once a second, and the server moves the round on when it reads a passed deadline. No push channel or background worker is needed.
- **One engine interface:** The solo engines expose the same methods and step types, so the API and the client do not change when an engine is swapped. The group engine reuses the same question step format.
- **Areas instead of the phone's location (Iteration 5):** The user picks campus, 서울대입구역 and/or 낙성대역, so the server never needs the location (PR #70; the store listing called for an app that collects no location). The station areas are the circles the restaurant crawl used. PR #78 brought the location back on the phone only, to draw the user's position on the map.
- **Telemetry that cannot break a request:** Firebase reports from the release app; the server appends one JSON line per event to a daily file and swallows its own errors. Developer builds and tests report nothing.
- **Filter before the engine:** Meal, allergies, areas and price ranges are applied when candidates are built, so no engine can propose a menu the user must not get, and the engines stay free of database and HTTP code. In a room each member's allergies remove offers only from that member's choice.
- **One 53-feature schema for every engine (v3):** The RL policy, the decision tree and the group engine read the same features and the same English/Korean questions.
- **Restaurant menus as reviewed dish types:** About 7,500 restaurant menu lines map to 267 reviewed dish types instead of being tagged one by one. Variants of one dish become one candidate, and each keeps its real name and price as an offer.
- **Optional accounts:** Solo use needs no account. Accounts let a room show members by name.
- **Offline menu pipeline:** Splitting menu lines and tagging features is slow and costs LLM calls. Doing it once a day means a session makes no LLM call except for the reason.
- **Always-on mini PC with SQLite:** A fixed HTTPS address, so installed apps reach the server from any network without being rebuilt.
- **MVVM with Compose:** Screens are functions of the ViewModel's state, so a session survives configuration changes and the networking code stays out of the UI.

#### Data Flow: One Question Turn (solo)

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
```

#### Data Flow: One Group Round

```mermaid
sequenceDiagram
    participant A as Phone A (host)
    participant B as Phone B
    participant S as Server (Room + GroupEngine)
    A->>S: POST /api/rooms/{code}/answer/
    B->>S: GET /api/rooms/{code}/ (poll, 1 s)
    Note over S: Round ends when all answered<br/>or the time limit passed (silent = "not sure")
    S->>S: GroupEngine picks the next shared question
    A->>S: GET /api/rooms/{code}/
    S-->>A: Same question for everyone (or the result)
    S-->>B: Same question for everyone (or the result)
```

---

### 2.2 Design Details

#### 2.2.1 REST API

**Solo sessions**

| Endpoint | Method | Purpose |
|---|:---:|---|
| `/api/sessions/` | `POST` | Start a session: `meal`, `engine` (`rl`, `decision_tree`, `llm`), `language` (`en`, `ko`), `areas` (any of `campus`, `snu_station`, `nakseongdae`), `price_levels` (any of 1, 2, 3; null or all three = any price), `allergies`, `app_events`. A signed-in `Authorization` header records history. Older apps' `area`, `price_level` and `source` are still read; `location` and `distance_scope` are ignored. The reply carries `Server-Timing: candidates;dur=…, engine;dur=…`. |
| `/api/sessions/prewarm/` | `POST` | Build the restaurant catalogue for a meal, areas and allergy set before Start. 204; creates no session. |
| `/api/sessions/{id}/` | `GET` | Current state. |
| `/api/sessions/{id}/answer/` | `POST` | Answer the current question. |
| `/api/sessions/{id}/feedback/` | `POST` | Accept or turn down the proposed menu ("Find another"). |
| `/api/sessions/{id}/recommend-now/` | `POST` | Propose immediately. |
| `/api/sessions/{id}/undo/` | `POST` | Go back one step. |
| `/api/sessions/{id}/reason/` | `GET` | Why the menu on screen fits the user's answers. |
| `/api/sessions/{id}/menu/?restaurant=` | `GET` | Everything that restaurant serves in this session. |
| `/api/sessions/{id}/ban/` | `POST` | Kept on the server; the app no longer calls it (Iteration 4). |
| `/api/sessions/{id}/event/` | `POST` | An app event for the interaction log: `home`, `resume`, `directions`, `bookmark`, `background`, optionally with the `restaurant`. 204. |

**Group rooms** (each phone sends its member token as `X-Member-Token`)

| Endpoint | Method | Purpose |
|---|:---:|---|
| `/api/rooms/` | `POST` | Create a room (the caller hosts): meal, language, `areas`, `price_levels`, `round_seconds` (10, 15, 30 or 60), allergies, and a name for guests. Returns a 4-digit code. |
| `/api/rooms/join/` | `POST` | Join by code before the start. 10 wrong codes per minute per caller → 429. |
| `/api/rooms/{code}/bots/` | `POST` | Host only, in the lobby: add a test bot. The state's `bots` counts them. |
| `/api/rooms/{code}/` | `GET` | Room state; also moves a round on when its time limit has passed. |
| `/api/rooms/{code}/start/` · `recommend-now/` | `POST` | Host only: start the rounds; stop early and show the result. |
| `/api/rooms/{code}/answer/` | `POST` | Answer the shared question (final). |
| `/api/rooms/{code}/vote/` | `POST` | Agree with a pick or take the vote back (`pick`, `agree`). |
| `/api/rooms/{code}/another/` | `POST` | Host only: add restaurants not shown yet after the earlier picks, which keep their votes (while `more` is true). Each pick has a `batch`. |
| `/api/rooms/{code}/decide/` · `leave/` | `POST` | Host decides a pick (a second decide gets 409); any member leaves. When the host leaves, the next member in join order who is still there becomes host. |

**Accounts** (`Authorization: Token <token>`)

| Endpoint | Method | Purpose |
|---|:---:|---|
| `/api/auth/signup/` · `login/` | `POST` | Username and password. A wrong username and a wrong password get the same 401. |
| `/api/auth/google/` · `google/link/` | `POST` | Sign in with a Google ID token, or link one to the signed-in account. |
| `/api/auth/me/` · `logout/` | `GET` · `POST` | The signed-in user; log out this device only. |
| `/api/auth/bookmarks/` | `GET` · `POST` · `DELETE` | List bookmarks (restaurant, address, coordinates); add one by `restaurant` (201, or 200 if already saved); delete all. |
| `/api/auth/bookmarks/{id}/` | `DELETE` | Remove one bookmark. |
| `/api/auth/history/` | `GET` · `DELETE` | The newest 100 recommendations (date, meal, dish, restaurant, address, coordinates); delete all. |

Offers and room picks carry each restaurant's `lat`, `lng` and `address` (null for cafeterias) instead of a distance.

Every state-changing endpoint returns the complete session or room state. A session's `step.type` (`question`, `guess`, `recommendation`, `unavailable`) and a room's `status` (`lobby`, `asking`, `done`) decide which screen the app draws. Errors are `{"error": {"code", "message"}}`: `invalid_request` (400), `not_authenticated` (401), `not_host` (403), `session_not_found` (404), `stale_step` (409, with the current state so the app redraws), `too_many_attempts` (429), `engine_unavailable` (503) and `area_llm_unsupported` (400, the LLM engine outside campus).

#### 2.2.2 Database Schema (ER Diagram)

```mermaid
erDiagram
    RESTAURANT ||--o{ MENU_ITEM : "serves (cafeteria, daily)"
    RESTAURANT ||--o{ STORE_MENU : "lists (nearby restaurant)"
    FOOD ||--o{ MENU_ITEM : "dish of"
    FOOD ||--o{ STORE_MENU : "dish of"
    SALES_MENU ||--o{ STORE_MENU : "identifies"
    USER ||--o{ AUTH_TOKEN : "signed-in devices"
    USER ||--o| GOOGLE_IDENTITY : "linked"
    USER ||--o{ BOOKMARK : "saves"
    USER ||--o{ HISTORY_ENTRY : "was recommended"
    RESTAURANT {
        string name
        float lat
        float lng
    }
    FOOD {
        string name
        json allergens
    }
    MENU_ITEM {
        date date
        string meal
        string raw_name
        int price
    }
    STORE_MENU {
        string raw_name
        int price
    }
    SALES_MENU {
        string key
        string source
        json features
        json feature_std
        json annotation_metadata
    }
    USER {
        string username
        string password_hash
    }
    AUTH_TOKEN {
        string key_hash
    }
    GOOGLE_IDENTITY {
        string subject
        string email
    }
    BOOKMARK {
        string restaurant
        datetime created_at
    }
    HISTORY_ENTRY {
        string session_id
        date date
        string meal
        string food_id
        string display_name
        string restaurant
    }
```

- **`MenuItem`** (cafeterias, per day and meal) and **`StoreMenu`** (restaurant menu boards, no date) link a sales menu line to its dishes and keep the line's name and price. **`Food`** holds each dish's allergen tags.
- **`SalesMenu`** gives each sales menu a durable ID. In v3 it also holds the menu's 53-feature profile: a campus menu is tagged as a whole, and a restaurant menu stores its dish type in `annotation_metadata.canonical_id`, which points to one of the 267 reviewed profiles bundled with the RL model.
- **`User`** is Django's own user. **`AuthToken`** stores only the SHA-256 of each device's token. **`GoogleIdentity`** is keyed by Google's stable `sub`; the address is kept only when Google verified it.
- **`Bookmark`** (Iteration 5) is one per user and restaurant name. **`HistoryEntry`** is written for each proposal of a signed-in solo session, unique per session and dish, and only the newest 100 per user are kept. Both name the restaurant instead of linking to it: the address and coordinates are looked up from `Restaurant` when listed, so a saved place survives a menu re-import. Group rooms record no history.
- `MenuLine` (the preprocessing cache) and `MenuLabel` (short display names) are left out of the diagram.

#### 2.2.3 Key Classes

**Backend**
```mermaid
%%{init: {"class": {"hideEmptyMembersBox": true}}}%%
classDiagram
    direction LR
    class RecommendSession {
        +session_id
        +engine: QuestionEngine
        +answer(question_id, answer_id)
        +reason()
        +public_state() dict
    }
    class Room {
        +code, status, members, bots
        +engine: GroupEngine
        +add_bot(), start(), answer(), vote()
        +another(), decide(), leave()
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
    class RLEngine {
        -world: PreparedCatalog
        -answers, rejected, rng
    }
    class PreparedCatalog {
        +decide(answers, rejected)
    }
    class PosteriorDialogueModel {
        +predictor: PreferencePredictor
        +policy: DialoguePolicy
    }
    class DecisionTreeEngine
    class LLMEngine
    class GroupEngine {
        +questions() dict
        +answer(member, question_id, answer_id)
        +recommendation(shown)
    }
    class MenuServices {
        <<module>>
        +get_catalog(date, meal, allergies)
        +get_store_catalog(meal, allergies)
    }
    RecommendSession --> QuestionEngine
    RecommendSession --> MenuServices : candidates
    Room --> GroupEngine
    Room --> MenuServices : candidates
    QuestionEngine <|.. RLEngine
    QuestionEngine <|.. DecisionTreeEngine
    QuestionEngine <|.. LLMEngine
    RLEngine --> PreparedCatalog
    PreparedCatalog --> PosteriorDialogueModel : shared, frozen
```

**Android**
```mermaid
%%{init: {"class": {"hideEmptyMembersBox": true}}}%%
classDiagram
    direction LR
    class Screens {
        <<Compose>>
        Home, Filter, Settings, Account, Saved
        Question, Result, Place
        Join, Lobby, GroupQuestion, GroupResult
    }
    class RecommendViewModel {
        +session: LiveData
        +start(), answer(), feedback(), undo()
    }
    class GroupViewModel {
        +room: LiveData
        +create(), join(), answer()
        +vote(), another(), decide()
    }
    class AccountViewModel {
        +account: LiveData
        +signUp(), logIn(), google(), logOut()
        +toggleBookmark(), clear()
    }
    class Telemetry {
        <<interface>>
        +feature(), request(), error()
    }
    class FirebaseTelemetry
    class None
    class RecommendRepository
    class RoomRepository
    class AuthRepository
    Screens --> RecommendViewModel : observes
    Screens --> GroupViewModel : observes
    Screens --> AccountViewModel : observes
    RecommendViewModel --> RecommendRepository
    GroupViewModel --> RoomRepository
    AccountViewModel --> AuthRepository
    RecommendRepository --> ApiService
    RoomRepository --> RoomApi
    AuthRepository --> AuthApi
    RecommendViewModel --> Telemetry
    GroupViewModel --> Telemetry
    Telemetry <|.. FirebaseTelemetry : release builds
    Telemetry <|.. None : otherwise
```

**Session state machine (solo).** A session asks questions until the engine proposes a menu (`guess`). Find another returns to questions or gives another proposal; undo goes back one step from any state. When no candidate is left, the session is `unavailable`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Question
    [*] --> Unavailable : no candidates
    Question --> Question : answer
    Question --> Guess : confident / recommend_now
    Guess --> Question : Find another
    Guess --> Unavailable : every menu turned down
```

**Room state machine.** Nobody joins after the start, and nobody can come back into a started room. In any state, when the host leaves, the next member in join order who is still there becomes host.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> lobby : create (host)
    lobby --> lobby : join / leave / add bot (host)
    lobby --> asking : start (host, 2–8 members)
    asking --> asking : round ends (all answered or time limit)
    asking --> done : 4 rounds / engine stops / recommend now
    done --> done : vote · find other places (host)
    done --> [*] : decide (host, after confirming)
```

---

#### 2.2.4 Algorithms & AI Models

Metchu is inspired by adaptive guessing games like [Akinator](https://kr.akinator.com/). Menus are tagged offline (1), filtered into candidates per session (2), and then one engine (3–5) chooses questions over the same candidates; the group engine (6) does the same for several people at once.

##### 1. Menu pipeline and features (`menus`)
- **Preprocessing.** Each raw cafeteria line is resolved into dishes: combos are split (*"돈가스 카레우동"* → 돈까스, 카레우동), prefixes like *"즉석"* are dropped, and non-meal notes are removed. Human overrides and a reviewed catalog come first, then the `MenuLine` cache, and only unseen lines go to the LLM.
- **Features (v3, Iteration 4).** 53 features in 8 families. Each has a `mean` in [0, 1] (intensity in a typical recipe, not preference), a `std` (variation between common recipes) and a `mask` (whether it is known). Unknown values are stored as null, never as 0.

  | Family | Features |
  |---|---|
  | Meal form (4) | soupy, rice, noodle, bread |
  | Temperature (2) | hot, cold |
  | Taste (8) | spicy, sweet, sour, salty, umami, nutty, spiced, smoky |
  | Texture (4) | crispy, chewy, soft, crunchy |
  | Heaviness (3) | oily, creamy, filling |
  | Cooking (10) | fried, grilled, stir_fried, raw, steamed, braised, boiled, stewed, pan_fried, mixed |
  | Main ingredient (16) | beef, pork, chicken, fish, shrimp, crab, clam, squid, octopus, vegetable, duck, lamb, offal, egg, tofu, cheese |
  | Cuisine (6) | korean, chinese, japanese, western, southeast_asian, indian |

  The definitions and the English/Korean questions are in `question_engines/feature_schema.json`, shared by every engine.
- **Restaurant menus → dish types.** Restaurant menu lines are not tagged one by one. An imported mapping sends each to one of **267 reviewed dish types** with fixed profiles. Of 7,698 mapped lines, 7,475 map to a type; 223 are excluded (no type, or a dropped type). Matching is exact on restaurant and menu name first, then a formatting-only fallback (brackets, spaces, underscores) that resolves 37 spelling differences. An unknown name is excluded until the mapping is reviewed; the model never guesses a type.
- **Campus menus** are tagged as a whole purchasable menu, with its component dishes as context (`extract_menu_features`). Profiles are cached by counter, title, meal, composition and prompt hash, so a price or date change reuses them.
- **Allergens.** An LLM lists which of the 19 allergens Korean labels must declare each dish may contain. Tags belong to each sales offer, independent of the features.

##### 2. Candidates (`menus.services`, `recommend.sessions`)
A candidate is either a **dish type** (restaurants) or a **campus sales menu**. A dish type enters once if at least one of its offers survives the filters, however many restaurants sell it; each offer keeps its real menu name, restaurant, price and coordinates for the result screen. Before any engine sees them, offers are filtered by:
1. meal;
2. allergies (an offer with a matching or **unknown** allergen tag is left out);
3. areas: campus keeps the cafeteria menus; 서울대입구역 and 낙성대역 keep restaurant offers within 600 m and 500 m (straight line) of the station;
4. price ranges: ₩ under 8,000원, ₩₩ 8,000–14,999원, ₩₩₩ 15,000원 and up, any combination. Unless all three are picked, offers without a price are dropped.

A menu with an incomplete or outdated feature set is withheld.

##### 3. RL engine (`question_engines.rl`, "Quick picks"; the default until PR #89) — rewritten in Iteration 4 (i4-P19)

**What changed from Iteration 3**

| | Iteration 3 (`feature-set.20.0`) | Iteration 4 (`personal.53.1`) |
|---|---|---|
| Features | 33 (v2) | 53 (v3), with a known/unknown mask |
| Candidates | Every restaurant menu line | 267 dish types + campus menus, in one pool |
| Model | A few hundred parameters, NumPy | 562,123 parameters, PyTorch on CPU |
| Food scoring | Hand-shaped likelihood of each answer | Learned acceptance probability per menu |
| Question / stop | Information-gain rule with a threshold | Same value as input, plus a learned policy (PPO) |

**Iteration 5: `personal.53.3`** (PR #76, deployed 2026-11-29). The description below is of `personal.53.1`; the new policy changes it as follows:
- **Five answers** (Very much, A little, Doesn't matter, Not really, Not at all). An "I'm not sure" from an older app is read as "Doesn't matter", in the RL engine only; the decision tree, LLM and group engines keep their meanings.
- **Joint training:** the predictor and the PPO policy are trained together (`posterior-v13-joint`) on the five-answer population `coherent-400k-v6-five`.
- **Faster planning:** the engine scores the expected acceptance gain of all five answers on CPU, and skips question look-ahead once the question limit forces a proposal.
- The [[Personal RL Training]] page still describes `personal.53.1`. Its update is owned by Mingyu Lee (PR #76).

**Pipeline per step.** The model is *inductive*: it has no per-menu ID embedding, so it runs on any candidate set, including campus menus it never saw in training.

```mermaid
flowchart LR
    C["Catalogue<br/>mean · std · mask<br/>(menus × 53 × 3)"] --> P
    H["Answers so far<br/>(53 slots, 7 codes)"] --> P
    R["Turned-down menus"] --> P
    P["PreferencePredictor"] --> A["P(accept) per menu"]
    P --> Q["P(answer) per question"]
    A --> V["Question value<br/>(information gain)"]
    Q --> V
    A --> D["DialoguePolicy (PPO)"]
    V --> D
    D -->|ask| Ask["Question q"]
    D -->|propose| Prop["argmax P(accept)"]
```

**PreferencePredictor** (predicts what the user will accept)
- **Menu encoder:** an MLP over each menu's [mean, std, mask] (159 → 128 → 128, with LayerNorm/GELU). Unknown values enter as 0 with mask 0.
- **Dialogue encoder:** for each of the 53 questions, a feature embedding plus an answer embedding (unasked, or one of the six answers), through a 2-layer Transformer encoder (128 hidden, 4 heads, feed-forward width 256).
- **User summary:** fuses the dialogue, the pooled encodings of turned-down menus, and the counts of answers and refusals.
- **Acceptance:** each menu attends to the answered questions (cross-attention). An MLP head gives a logit, to which two fixed terms are added:
  - the menu's prior acceptance, `logit(prior)`;
  - a learned weight × the *directional evidence*: Σ answer strength × (2·mean − 1) × (1 − 4·std²) over the answered questions. Strengths: Very much +1, A little +0.5, Not really −0.5, Not at all −1, and 0 for "Doesn't matter" and "I'm not sure".

  The result is a sigmoid, and turned-down menus are set to 0.
- **Answer model:** for each question, a distribution over the six answers the user would give, used to value the question.

**Question value** (a computed heuristic). Each menu's value on a feature, `v = 0.5 + (mean − 0.5)·(1 − 4·std²)` (0.5 when unknown), defines how likely each answer is for that menu. Over the normalized acceptance probabilities, the engine computes for every unasked question:
- the mutual information between the answer and the menu, and
- a concentration term: how much the answer is expected to sharpen the belief.

The value is 0.712 × mutual information + 0.288 × concentration. It is a heuristic for narrowing the food distribution, not a direct estimate of reward improvement. A rule carried over from Iteration 3 would stop when the best value is at most 0.266·(p/(1−p))^0.716, with p the top menu's share.

**DialoguePolicy** (trained with PPO)
- **Ask or propose:** a head reads the user summary and 8 statistics: best probability, its gap to the second, mean probability, best question value, share of questions left, questions and proposals so far (/20), and entropy. The stop rule above enters as a learned bias. The action is sampled.
- **Which question:** softmax over unasked questions of `log(max(value, 1e-8))` + a learned correction, sampled.
- **Which menu:** always the menu with the highest acceptance probability. There is no learned food head.
- **Cap:** after 20 interactions (answers and proposal decisions in total), the engine stops asking. It keeps proposing the next-best menu until one is accepted or all are turned down.

**Prior for new menus.** Dish types carry acceptance priors from training. A campus menu keeps its own features and identity. Its prior is a weighted mean of the priors of the 8 nearest dish-type profiles, with weights `exp(−8 · mean absolute difference)` over the features both know. This is a serving assumption; it is not calibrated on real campus choices.

**Serving**
- **Assets:** `weights.npz` (weights and dish-type priors) and `manifest.json`. At load, the server checks the weights' SHA-256 and that the feature order matches the frozen model.
- **Loading:** the network loads once per process under a lock, runs on one CPU thread and is shared by every session. There is no training code, simulator or CUDA in the server.
- **Per session:** a `PreparedCatalog` turns the session's candidates into tensors. The session keeps only its 53 answers, the turned-down mask and an RNG.
- **Undo and snapshots:** undo restores the RNG state, so a re-asked step is the same. Snapshots (version 2) replay the events against a fingerprint of the checkpoint and the catalogue.

**Model card** (from `rl/assets/manifest.json` on `main` `c36c72b`; the Iteration 4 values in brackets)

| Field | Value |
|---|---|
| Version | `personal.53.3`, feature version v3 [`personal.53.1`] |
| Parameters | 561,813 [562,123] |
| Checkpoint | PPO 37,733, the committed assets [deployed: PPO 64,643; committed: 42,759] |
| Population | `coherent-400k-v6-five`, `posterior-v13-joint` [`coherent-400k-v5`, `posterior-v10`] |
| Selection score | 30.91 on the fixed 1,024-profile synthetic validation panel ([[Testing Documentation]] Section 3.4) |
| `personal.53.1` record (Iteration 4) | [Recorded configuration and hashes](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/training-config.json); [[Testing Documentation]] Section 3.3 |

**Training**

The acceptance/response predictor is trained with population-conditional supervision, then frozen while PPO trains the dialogue policy and value network. [[Personal RL Training]] explains the data construction, initialization and optimization recipe. [[Personal RL Data and Prompts]] contains the recorded prompts, formulas, schemas and actual examples. Training curves and evaluation boundaries have their main home in Testing Documentation.

##### 4. Decision tree engine (`question_engines.decision_tree`, the default since PR #89)
The `preference` policy maps answers to weights (*Very much* +1, *A little* +0.5, *Doesn't matter / I'm not sure* 0, *Not really* −0.5, *Not at all* −1) and scores each menu by the dot product with its features, pulling uncertain features toward neutral: score = mean + (0.5 − mean) · 4 · std². In v3 an unknown feature counts as neutral. It asks the question with the highest expected improvement in the top choice only while that exceeds a fixed question cost, then proposes the top menu.

##### 5. LLM engine (`question_engines.llm`)
Each turn sends the remaining menu names, the conversation and the rejected menus to `gemini-3.5-flash-lite` via OpenRouter, with structured output and a fallback after a 10 s timeout. It works on cafeteria sessions only, so the app disables it.

##### 6. Group engine (`question_engines.group`, i4-P3)
Recommends a **restaurant** for 2–8 people, plus each member's own dish there.
- **Beliefs:** each member *i* keeps a belief `b_i(f)` over menus, with the decision tree's answer model. Menus *i* cannot eat have belief 0.
- **Satisfaction:**
  - `fit_i(r, f)` is the similarity (1 − mean absolute feature difference) of *f* to the closest menu at restaurant *r* that *i* can eat.
  - `S_i(r) = Σ_f b_i(f) · fit_i(r, f)` is *i*'s expected satisfaction at *r*.
  - The group score is the Nash welfare `G(r) = Σ_i log S_i(r)`, so no member can be ignored.
- **One shared question per round:** the engine asks the question with the largest Σ_i gain(i, q), where gain(i, q) = E_a[max_r G_a] − max_r E_a[G_a]. When no single answer can change the leading restaurant, it asks what tells the members most about their own tastes (summed mutual information). Questions never repeat. It stops after 4 rounds, or earlier when no answer can change the leading restaurant and no member's own planner would ask again.
- **Picks:** only restaurants with a menu for every member qualify.
  - *balanced* = argmax G.
  - *no one unhappy* = argmax min_i S_i among the rest.
  - Each member is told their closest menu in expectation over `b_i`.
  - "Find another" repeats this among restaurants not shown yet.
- The group engine uses the decision tree's model; there is no group RL.

##### 7. Recommendation reason (`recommend/reasons.py`)
When a result is shown, the server gives the LLM the menu, its strongest features and the user's numbered answers. A draft is retried if it is longer than two sentences, names another menu, is in the wrong language, or cites an answer that does not point to this menu. With no key or after failures, a template sentence is used. Reasons are cached per menu and answer history and never block the user.

---

#### 2.2.5 Implementation-Level Decisions

| Area | Decision | Rationale |
|---|---|---|
| **Session and room storage** | In server memory: sessions LRU-capped at 500, rooms at 200; versioned `snapshot()` for sessions | No extra infrastructure. A room keeps only what "Find another" needs after the result (satisfaction, beliefs, menus per restaurant), not the engine's fit tables. |
| **Concurrency** | One lock per session or room, and a step index on every answer | A stale or repeated tap gets `409 stale_step` with the current state instead of answering twice. |
| **Room rounds** | The host's time limit per round (10, 15, 30 or 60 s); a silent or departed member answers "not sure"; deadlines checked on every read | No timer thread: the phones' polling moves the round on. "Not sure" changes neither the member's belief nor how relevant the question's family is. |
| **Late poll replies** | The app sends no poll while its own request is out and drops a poll reply once a newer request has gone out | A slow poll could otherwise bring back old picks, and "Go here" would decide a place the host was not looking at. |
| **Catalogue cache and prewarm** | The built restaurant catalogue is cached per (meal, allergies) for 5 min; the filter screen calls `prewarm` | Building ~4,400 restaurant candidates took most of the 2–3 s Start. Each session gets its own copy of the offers, because the area and price filters remove offers from it. |
| **Frozen RL model** | Checked-in weights with SHA-256 checksums, loaded once, CPU-only PyTorch from a locked uv environment | Reproducible serving on the mini PC; a changed file or feature order fails at load instead of giving wrong recommendations. |
| **Accounts** | Own token table: random tokens, only their SHA-256 stored, one per device; no DRF or JWT | Small, revocable per device and independent of `SECRET_KEY`. The app keeps the token in its own preferences file, excluded from backup, and redacts `Authorization` in logs. |
| **Host handoff** | When the host leaves, the next member in join order who is still in the room becomes host | The room survives the host's exit (UAT cycle 1), and the order is predictable for everyone. |
| **Earlier picks kept** | "Find other places" appends picks with a `batch` number instead of replacing them | Members can still choose a place shown earlier, and its votes stay (i5-P2). |
| **Test bots** | Server-side room members added by the host; each answers every question at once like the benchmark's `ResponseOracle` toward a random dish; they never vote, host or leave | One person can test Group Mode, also in the alpha. Every log line counts bots, `interaction_report` drops bot rooms, and the app stops counting room actions once a bot joins, so tests never reach the beta numbers. |
| **Interaction log** | Opt-in by `METCHU_INTERACTION_LOG_DIR`; one JSON line per event in a daily file, pruned after 30 days; random IDs, no IPs, device IDs, names, room codes or question text; errors are logged, never raised | Enough to compute drop-off, completion and room outcomes for the beta without a database table or a third party. |
| **Client telemetry** | Firebase behind the app's own `Telemetry` interface; only release builds (or `-Pmetchu.telemetry=on`) with `google-services.json` report; advertising-ID permissions removed; non-fatal reports carry exception types only | Developers' runs and UI tests never mix into the beta's numbers, and swapping or removing Firebase touches one class. |
| **Bans** | Removed from the app; "Find another" is the one way past a dish | Dish types already group variants, so turning down a proposal covers the old food-group ban. Undo can bring a turned-down menu back. |
| **Versioned tags** | `FEATURE_VERSION` (now v3), `ALLERGEN_VERSION`, `PREPROCESS_VERSION`; a change re-tags or re-resolves | A session never mixes old and new feature meanings, and an outdated allergen tag counts as unknown. |
| **Third-party vs in-house** | LangChain + Pydantic for LLM output; `google-auth` for ID tokens; Credential Manager on Android; RL inference, the decision tree and the group engine in-house | Libraries handle protocols and schemas; the engines need custom math. |
| **Deployment** | Mini PC with a fixed HTTPS address and a scheduled daily menu task; immutable release folders with rollback | Always on, reachable from any network, and an update can be rolled back without a cloud host. |

---

## 3. Design Patterns

Links point to `main` at `c36c72b`.

| Pattern | Where | Use |
|---|---|---|
| **Strategy** (3.1) | `backend/recommend/sessions.py`, `question_engines/{decision_tree,rl,llm}/engine.py` | Interchangeable question engines behind one interface |
| **Memento** (3.2) | `snapshot()` / `from_snapshot()` in each engine; caretaker `question_engines/benchmark/harness.py` | Save and restore an engine's state without exposing it |
| **Null Object + Adapter** (3.3) | `client/…/data/telemetry/Telemetry.kt`, `FirebaseTelemetry.kt` | Telemetry that is Firebase in release builds and nothing elsewhere |
| Repository | `client/…/data/repository/RecommendRepository.kt`, `RoomRepository.kt`, `AuthRepository.kt` | The only classes that call Retrofit; they reject incomplete replies (`SessionState.checked()`) |
| Observer | `RecommendViewModel` (`LiveData`) observed by Compose screens (`observeAsState`) | MVVM: screens redraw when the state changes |
| Facade | `backend/menus/services.py` (`get_catalog`, `get_store_catalog`) | Hides the ORM models, allergens and profiles from the engines |
| Factory | `RecommendViewModelFactory` and the other `ViewModelProvider.Factory` classes; `EngineFactory` in the benchmark | Builds ViewModels with their repository; builds and restores engines |
| Chain of Responsibility | `TimingInterceptor` in the OkHttp chain (`data/network/RetrofitInstance.kt`) | Times each request and passes it on |
| Singleton | `question_engines/rl/policy.py` (`model()` cached once under a lock) | The frozen network loads once per process and is shared by every session |

### 3.1 Strategy: question engines

**Where.**
- Context: `RecommendSession` ([`sessions.py` L156–183](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/c36c72b/backend/recommend/sessions.py#L156-L183)).
- Strategies: `DecisionTreeEngine` (`question_engines/decision_tree/engine.py`), `RLEngine` (`rl/engine.py`), `LLMEngine` (`llm/engine.py`).

**Problem.** The team built three ways to choose the next question:
- an information-gain planner (pure Python and NumPy);
- a frozen neural policy (PyTorch);
- an LLM that needs an API key.

The REST API, the interaction log, the reasons and the Android app had to behave the same with each, and the engine had to be selectable per session, from Settings and in the benchmark.

**Why Strategy.**
- One class with `if engine == …` branches would mix three algorithms and their dependencies; the decision tree must stay free of PyTorch and LLM code.
- One endpoint set per engine would triple the API and the client.

**Benefit.**
- Everything after the constructor is engine-independent.
- The RL engine (Iteration 3) and the five-answer policy (Iteration 5) were added behind the same calls; the step JSON the app reads did not change.
- The benchmark drives all three engines through the same calls.

```python
if engine == "llm":
    try:
        self.engine = LLMEngine(candidates, config=config)
    ...
elif engine == "rl":
    try:
        self.engine = RLEngine(candidates, **config)
    ...
else:
    self.engine = DecisionTreeEngine(candidates, schema, ...)
self.engine.start()
...
def answer(self, question_id: str, answer_id: str) -> None:
    step = self.engine.next_step()
    if step["type"] != "question" or step["question_id"] != question_id:
        raise StaleStep("That question is no longer the current step.")
    ...
    self.engine.answer(question_id, answer_id)
```

| Role | Component |
|---|---|
| Strategy interface | The shared engine methods (`start`, `next_step`, `answer`, `feedback`, `recommend_now`, `undo`, `snapshot`, `from_snapshot`, `answered`, `diagnostics`) and step types (`question`, `guess`, `recommendation`, `unavailable`). It is duck-typed: there is no abstract class, and the answer IDs come from `decision_tree/contracts.py`. |
| Concrete strategies | `DecisionTreeEngine`, `RLEngine`, `LLMEngine` |
| Context | `RecommendSession`: holds `self.engine` and adds the session rules (stale-step checks, locking, bans) |
| Client | `recommend/views.py`, which passes the `engine` the app sent |

The group engine has a different interface (one question for many members) and is not one of these strategies.

### 3.2 Memento: engine snapshots

**Where.**
- Originators: `DecisionTreeEngine.snapshot` / `from_snapshot` ([`decision_tree/engine.py` L307–329](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/c36c72b/backend/question_engines/decision_tree/engine.py#L307-L329)), and the same pair in `RLEngine` and `LLMEngine`.
- Caretaker: `EngineFactory.restore` and `_recommend_now` (`question_engines/benchmark/harness.py`).

**Problem.** Each engine's state is private and different:
- the decision tree's beliefs;
- the RL engine's answers and random-number state;
- the LLM's call history.

The benchmark must branch a session at every question count and ask the copy to "recommend now" without disturbing the original. Later, sessions should survive a server restart.

**Why Memento.**
- `deepcopy` of a live engine would copy the shared catalogue, the PyTorch model and the LLM client, and could not be stored.
- A pickle would tie saved state to the code layout.

Instead, each engine exports a small JSON snapshot of what happened (configuration, events, the pending step) and rebuilds itself by replaying it.

**Benefit.**
- **Versioned:** `version` and `engine_version` (e.g. `POLICY_VERSION`, the RL `MODEL_VERSION`) reject a snapshot from another engine version.
- **Fingerprinted:** a SHA-256 of the catalogue and configuration makes a restore against a different menu fail loudly, instead of restoring wrong state.
- **No paid calls:** an LLM restore replays recorded steps and calls no API.

```python
def snapshot(self):
    self.next_step()
    return {"version": 1, "engine_version": POLICY_VERSION, "fingerprint": self.fingerprint,
            "config": asdict(self.config), "planner_config": asdict(self.planner_config),
            "events": copy.deepcopy(self._events), "pending": copy.deepcopy(self._descriptor)}

@classmethod
def from_snapshot(cls, candidates, feature_schema, snapshot, *, priors=None, context=None):
    if not isinstance(snapshot, dict) or snapshot.get("version") != 1 or snapshot.get("engine_version") != POLICY_VERSION:
        raise ValueError("Unsupported snapshot version")
    ...
    expected = engine.fingerprint
    if snapshot.get("fingerprint") != expected:
        raise ValueError("Snapshot data, context, prior, or configuration differs")
    for event in snapshot["events"]:
        engine._transition(event)
    engine._set_pending(snapshot["pending"])
    return engine
```

| Role | Component |
|---|---|
| Originator | Each engine: creates the memento (`snapshot()`) and restores from it (`from_snapshot()`) |
| Memento | The returned dict: `version`, `engine_version`, `fingerprint`, `config`, `events`, `pending` (RL adds its random-number state) |
| Caretaker | The benchmark harness: `branch = factory.restore(engine.snapshot())`; it never reads the contents |

**Limits.**
- Live sessions are still kept in memory. Persisting snapshots is planned (`sessions.py` docstring).
- `undo()` replays the event log and does not use the memento.

### 3.3 Null Object with Adapter: client telemetry

**Where.**
- Interface and null object: `Telemetry`, `Telemetry.None` ([`Telemetry.kt` L14–39](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/c36c72b/client/app/src/main/java/com/example/metchu/data/telemetry/Telemetry.kt#L14-L39)).
- Adapter: `FirebaseTelemetry` (`FirebaseTelemetry.kt`).
- Selection: `AppContainer.telemetry` ([`AppContainer.kt` L33–35](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/c36c72b/client/app/src/main/java/com/example/metchu/data/repository/AppContainer.kt#L33-L35)).
- Users: the ViewModels and `TimingInterceptor`. Test double: `FakeTelemetry`.

**Problem.** Crash, usage and response-time reports must go out from release builds that have the Firebase configuration. Developer builds, builds without that file and all tests must report nothing, and must not touch the Firebase SDK.

**Why Null Object and Adapter.**
- Checking `BuildConfig.TELEMETRY` or `null` at every call site (three ViewModels, the OkHttp interceptor) would spread build logic through the app.
- Instead, callers depend on a small interface. `FirebaseTelemetry` adapts Analytics, Crashlytics and Performance to it, and a do-nothing `Telemetry.None` stands in everywhere else.

**Benefit.**
- **No branches at call sites:** callers run `telemetry.feature(...)` and `request(...).finish(...)` unconditionally.
- **One switch:** turning telemetry off is one decision in `AppContainer`.
- **Testable:** tests inject `FakeTelemetry` to check which features were counted.
- **Contained:** Firebase workarounds stay in the adapter, such as logging a request with no reply as an Analytics event, because Performance drops traces without a status code.

```kotlin
interface Telemetry {
    fun feature(name: String, params: Map<String, String> = emptyMap())
    fun request(method: String, url: String): Request
    fun error(error: Throwable)
    ...
    object None : Telemetry {
        private val untimed = Request { _, _, _ -> }
        override fun feature(name: String, params: Map<String, String>) = Unit
        override fun request(method: String, url: String) = untimed
        override fun error(error: Throwable) = Unit
    }
}

// AppContainer
var telemetry: (Context) -> Telemetry = {
    (if (BuildConfig.TELEMETRY) FirebaseTelemetry.from(it) else null) ?: Telemetry.None
}
```

| Role | Component |
|---|---|
| Target interface | `Telemetry` (with the nested `Request`) |
| Adapter | `FirebaseTelemetry`; `from(context)` returns null when Firebase is not configured |
| Adaptees | Firebase Analytics, Crashlytics, Performance |
| Null object | `Telemetry.None` (and its no-op `untimed` request) |
| Selector | `AppContainer.telemetry` |
| Clients | `RecommendViewModel`, `GroupViewModel`, `AccountViewModel`, `TimingInterceptor` |
