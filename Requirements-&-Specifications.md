# Requirements and Specifications
 
## 1. Document Revision History
 
| Version | Date | Description |
|:---:|:---:|---|
| 1.0 | 2026-09-26 | Initial draft |
 
## 2. Project Abstract

Metchu! is a mobile app that helps people around SNU decide what to eat. Instead of scrolling through long lists on delivery or map apps, users answer a few simple questions such as "Something spicy?" or "In the mood for soup?". Each answer updates a probability distribution over candidate dishes, and the app always asks the question with the highest expected information gain. Once one dish is confident enough, it is recommended. Context such as weather, time, budget, recent meals, and dietary restrictions sets the starting point, so fewer questions are needed, and dishes that violate hard restrictions are never recommended. In Group Mode, members join a shared session on their own phones and receive one dish that balances everyone's satisfaction. The chosen dish is then matched to nearby restaurants with a one-line reason and directions. If the user dislikes the result, "Another menu" suggests the next-best dish without starting over.
 
## 3. Customer

- **General audience:** People who eat out or order delivery around the SNU campus, who spend 5–10 minutes scrolling through familiar options before every meal.
- **Specific customers:**
  - **Indecisive solo eaters** who want a quick decision between classes.
  - **Constrained eaters** with dietary restrictions or a tight budget.
  - **Groups** (friends, labs, clubs) who need to agree on one meal.

## 4. Competitive Landscape

| Feature | Map Apps | Delivery Apps | LLM Chatbots | **Metchu!** |
|---|:---:|:---:|:---:|:---:|
| Recommends one dish, not a list | X | X | O | **O** |
| Adaptive questions | X | X | O | **O** |
| Only real, available options (no hallucination) | O | O | X | **O** |
| Group decision on individual phones | X | X | X | **O** |
 
## 5. Functional Requirements

**US-1. Start a session**
As a hungry student, I want to start a recommendation with one tap, so that I can decide without any setup.
- **Given** today's menu is loaded, **when** I tap "Start", **then** the first question is shown.

**US-2. Answer adaptive questions**
As an undecided user, I want to answer simple questions one at a time, so that the app narrows down options for me.
- **Given** a question is shown, **when** I select an answer, **then** the app updates the candidates and shows the most informative next question.

**US-3. Get one recommendation**
As a user, I want one clear recommendation as soon as the app is confident, so that I don't answer unnecessary questions.
- **Given** I am answering questions, **when** one dish passes the confidence threshold or the question limit is reached, **then** the app shows the top dish (e.g., "Today: Mazesoba").

**US-4. Request another menu**
As a user who dislikes the result, I want another suggestion without starting over, so that my previous answers are still used.
- **Given** I am on the Result screen, **when** I tap "Another menu", **then** the rejected dish is removed and the next-best dish is shown, or one more question is asked.

**US-5. Dietary restrictions**
As a user with dietary restrictions, I want to register them, so that I am never recommended a dish I cannot eat.
- **Given** I saved "vegetarian", **when** I start a session, **then** no dish with meat or fish is recommended.

**US-6. Group Mode**
As a member of a group, I want to join a shared session on my phone, so that we can agree on one dish that suits everyone.
- **Given** all members have answered, **when** the result is computed, **then** every member sees the same dish, which violates no member's restrictions.

## 6. Non-functional Requirements

- **Efficiency:** Fewer questions on average than the baseline algorithm on the same food set.
- **Quality:** First-pick acceptance rate ≥ 50%, and ≥ 15%p above the baseline.
- **Latency:** Next question appears within 0.5 s (feature-based engine) / 3 s (LLM engine).
- **Correctness:** Recommendations are always within the candidate list and never violate hard restrictions.
- **Privacy:** Location and dietary data are not shared with third parties without consent.

## 7. User Interface Requirements

*(To be added)*