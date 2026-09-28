# Design Documentation

## 1. Document Revision History

| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-28 | Initial draft |

## 2. System Design

### 2.1 System Architecture

```mermaid
flowchart LR
    A[Android App<br/>MVVM] <-->|REST| B[Backend Server]
    B <--> C[(Database)]
    B <--> D[LLM API]
    E[Menu Crawler] -->|daily| C
```

- **Android App:** Shows one question per screen and the final recommendation.
- **Backend Server:** Runs the question engine (MVP 1: feature-based, MVP 2: LLM-driven) and manages sessions.
- **Database:** Stores daily candidate foods, extracted features, and session logs.
- **Menu Crawler:** Collects the SNU cafeteria menu every day, and the LLM extracts features (e.g., spicy, soupy, heavy).

**External Libraries:** *(TBD)*

**Architectural Decisions**
- **Client-server over on-device:** The candidate list changes daily, and both engines can be compared with the same data and logs.
- **REST:** Each answer is a single request-response, so real-time communication is not needed for the MVP.

### 2.2 Design Details

*(TBD)*

### 2.3 Design Patterns

*(To be added in Iteration 5)*
