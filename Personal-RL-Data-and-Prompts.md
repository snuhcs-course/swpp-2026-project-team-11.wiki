# Personal RL Data and Prompts

This reference contains the recorded inputs and formulas behind [[Personal RL Training]]. The main page explains the learning sequence; [[Design Documentation]] owns the serving architecture and shared feature families.

## Public records

| Record | Purpose |
|---|---|
| [Feature extraction prompt](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/feature-extraction-270-original.md) | Original Korean CSV instructions and all 53 definitions |
| [Independent review prompt](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/feature-review-270-original.md) | Schema checks, food-by-food review and issue-report format |
| [Population configuration](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/population-config.json) | Generator constants, seed schedule, retained counts and calibration report |
| [Popularity priors](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/popularity-priors.csv) | The 267 reviewed ordinal tier records |
| [Training configuration](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/training-config.json) | Optimization settings, recorded metrics, source fingerprints and deployment hashes |
| [Actual examples](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/examples.json) | Catalogue excerpts, one retained profile, response rows and two recorded dialogues |

The prompt attachments preserve the **270-food annotation stage**. Three broad types were subsequently removed; the trained model uses the reviewed 267-row subset. Keeping the original row count in these versioned records preserves what was issued. Their inclusion records the annotation/review protocol; it does not identify the LLM used for every owner-supplied CSV value.

## 1. Feature extraction interface

The extractor receives fixed IDs, names and optional scope/variant examples. It must preserve their identity and order. Its output has 161 columns: `food_id`, `name`, then 53 `mean,std,mask` triples. Features describe the food experience, not how much a user likes it.

| Field | Meaning | Constraint |
|---|---|---|
| `mean` | Typical intensity under the food's stated scope | 0–1 |
| `std` | Variation among common recipes | 0–0.5; `std² ≤ mean(1−mean)` |
| `mask` | Whether the attribute can be estimated | 1: numeric mean/std; 0: both blank |

The review prompt checks every row and requires `validation_report.json`, `review_coverage.csv`, `feature_review_issues.csv` and `review_summary.md`. Proposed changes remain separate from the original CSV. Owner corrections then become part of the reviewed input. For example, the frozen catalogue contains:

| Food / feature | Mean | Std | Mask | Project interpretation |
|---|---:|---:|---:|---|
| 냉면 / 국물 | 0.80 | 0.15 | 1 | Broad 냉면 scope retains soup variation |
| 순대국 / 밥 중심 | 0.20 | 0.10 | 1 | The name is not automatically treated as 순대국밥 |
| 수제비 / 면 중심 | 0.00 | 0.00 | 1 | The owner-defined noodle axis excludes 수제비 |

An unknown feature and a known zero therefore remain different. Ingredient axes measure how central an ingredient feels; they are not allergen labels. The [full frozen catalogue](https://github.com/snuhcs-course/swpp-2026-project-team-11/blob/23e1e92b761b55078cb0a0a57e3b9cac9242d1df/backend/question_engines/rl/assets/foods.csv) supplies all values and IDs. Daily campus tagging wraps the shared rubric in a whole-menu input/output contract; its [implemented prompt transport](https://github.com/snuhcs-course/swpp-2026-project-team-11/tree/23e1e92b761b55078cb0a0a57e3b9cac9242d1df/backend/menus/features) should be followed when integrating new menus.

## 2. Programmatic persona construction

The final population is generated with rules and numerical sampling. There is no final LLM persona-generation prompt. The population configuration records the executable recipe's constants; the following steps explain their effect.

1. Draw the profile type, appetite clarity and number of peaks under the recorded joint proportions. A specific-target profile has one peak and one accepted food. Discovery profiles provide the other peak-count strata.
2. Select food anchors using weights proportional to `popularity_tier + 1`. For each peak, draw one to five characteristic positive coordinates and sometimes a negative coordinate from the anchor's known features. Peak weights come from a Dirichlet distribution.
3. Match foods to each sparse feature combination. The core match is `exp(−4 × distance) × (0.80 + 0.20 × peak_weight)`, where distance is a variation-weighted squared feature error. The best-matching peak supplies the main utility, with a small feature-space tie preference.
4. Apply ingredient-family aversion and individual food dislikes. To limit unknown-feature advantage, discovery utility averages known-feature matching and an expected-error calculation. For a missing coordinate, reference foods supply a mean and variance; expected squared error is `(mean−target)² + variance`. These simulator estimates do not replace unknown entries in the catalogue.
5. Sample familiarity once using the recognition-tier prior. Among known, permitted foods, draw one reservation utility. The boundary is strictly above the utility of the 27th feasible food, and tolerance is sampled between the best utility and that boundary. This produces 1–26 accepted foods without drawing their count first; an unresolvable oversized tie is rejected rather than broken by ID.
6. Select whole personas within split/type/clarity/peak strata to match the intended popularity margins, then derive question responses from their accepted-food distribution. The final maximum relative per-food margin discrepancy is about 1.48%. This is a construction check against the chosen prior, not agreement with measured human demand.

The popularity worksheet has separate familiarity, availability and choice-popularity tiers. Choice popularity supplies anchor/calibration weights; familiarity supplies the known-food draw. The recipe does not use availability tier as an extra preference reward.

One retained training profile, `session_0000057`, has high appetite clarity, two anchors (랩 and 김치전), an 내장류 aversion and 23 accepted types. This excerpt shows the stored state; the attachment also supplies accepted foods and response rows. The coordinates, not a written personality story, define the simulated preference.

```json
{
  "id": "session_0000057",
  "split": "train",
  "type": "discovery",
  "awareness": "high",
  "target_food": null,
  "peaks": [
    {
      "anchor_food": "food_114",
      "weight": 0.09353,
      "features": {
        "채소 중심": 0.67,
        "빵 중심": 0.8,
        "부드러움": 0.6
      }
    },
    {
      "anchor_food": "food_067",
      "weight": 0.90647,
      "features": {
        "든든함": 0.58,
        "바삭함": 0.61,
        "따뜻함": 0.92
      }
    }
  ],
  "disliked_family": "내장류",
  "accepted_count": 23
}
```

## 3. Six-way attribute responses

For each profile, utilities define a soft distribution over its accepted foods, at temperature `0.05`. For feature `f`, let `mu` be its known-feature mean under that distribution and `baseline` its popularity-weighted catalogue mean. The signed preference is:

```text
s = clip((mu − baseline) / max(baseline, 1 − baseline), −1, 1)
z = abs(s)
c = 1.0 for high clarity, 0.6 for medium, 0.2 for low

u = 0.05 + 0.25(1−c) + 0.15(1−z)      # unknown
n = (1−u)(1−z)(0.20 + 0.40(1−c))     # indifferent
r = 1 − u − n
o = (0.01 + 0.05(1−c))(1−z)         # weak opposite-side response
h = z(0.30 + 0.70c)                   # strong response within the preferred side
```

For positive `s`, allocate `r(1−o)h` to 당겨요, `r(1−o)(1−h)` to 조금 당겨요, and `ro` to 별로 당기지 않아요. For negative `s`, mirror those masses to 아니요, 별로 당기지 않아요 and 조금 당겨요. Add `n` to 상관없어요 and `u` to 모르겠어. At exactly zero preference, the implementation uses only indifferent and unknown responses. If none of the preferred foods has a known value for this feature, the response is entirely unknown.

For the retained profile above, its 국물 row is:

| 당겨요 | 조금 당겨요 | 상관없어요 | 별로 당기지 않아요 | 아니요 | 모르겠어 |
|---:|---:|---:|---:|---:|---:|
| 0.0000 | 0.0042 | 0.0944 | 0.4184 | 0.3515 | 0.1315 |

Thus answers combine preference direction, its strength and clarity. Competing appetites can yield a weak marginal preference even for a high-clarity user. Repeated simulations sample categorical answers from the same profile's fixed tables; they do not ask an LLM to improvise.

## 4. Stored arrays and conditional supervision

| Object | Per-profile shape / fields |
|---|---|
| `profiles.jsonl` | `id`, `split`, `type`, `awareness`, `target_food`, `peaks`, dislikes and acceptance metadata |
| `question_prob` | `53 × 6`, in the response order above |
| `offer_prob` | `267 × 3`: accept, reject, unknown |
| `utility` | `267` |
| `feature_preference` | `53` signed values |
| Catalogue contract | Ordered `food_ids` and `feature_keys` |

The JSON field `awareness` means appetite clarity. Food familiarity is a separate session-fixed draw. A permitted known food above the reservation threshold is accepted; an unfamiliar, non-forbidden food produces unknown; other proposals are rejected.

Retained training profiles have a uniform prior; popularity has already entered their construction. For an observed history `H`, the supervisor weights them by answer and feedback likelihoods:

```text
w(u | H) ∝ prior(u) × product P_u(observed answer | question)
                    × product P_u(observed feedback | proposed food)
accept_target(d | H) = sum_u w(u | H) × offer_prob[u,d,accept]
answer_target(q,a | H) = sum_u w(u | H) × question_prob[u,q,a]
```

The implementation works in log space with a numerical floor for attribute likelihoods. Effective population size controls the reliability weight. Food acceptance targets need not sum to one; the six answers for each question do. Hidden profile details supply targets offline and never become predictor inputs.

## 5. Recorded dialogue examples

The attachment includes the first accepted and first failed rows in rank 0 of rollout 64,644. That rollout used policy 64,643 **before** its next update. The accepted row has 15 attribute questions and 4 proposals (19 requests, reward −55). The failed row has 17 questions and 3 proposals (20 requests, reward −245). Their complete actions and responses are preserved; these are simulated interactions, not user-study transcripts. Testing Documentation explains their relationship to the training-window averages.
