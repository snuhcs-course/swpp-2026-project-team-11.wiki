# Personal RL Training

Metchu's personal engine learns to find a food the user wants now through attribute questions and concrete food proposals. Its training starts with a fixed food catalogue and a synthetic population, then trains a preference predictor and a dialogue policy in two separate stages. The new catalogue had no large matched conversation-and-choice training set; the synthetic population supplied its initial supervision. The model architecture and request-time execution are described in [[Design Documentation]]; this page explains how the training inputs and weights were produced.

This recipe describes `personal.53.1`, trained in the `posterior-v10` run and deployed with PPO checkpoint **64,643**, verified on 2026-11-20. The repository's original default export is checkpoint 42,759. Their identities are recorded separately in the Design model card. Group Mode uses the decision-tree group engine.

```mermaid
flowchart LR
    F["267 reviewed foods<br/>53 feature triples"] --> U["Synthetic profiles<br/>preferences and response tables"]
    U --> S["Observed prefixes<br/>population-conditional targets"]
    S --> P["Supervised predictor"]
    P --> R["Freeze predictor<br/>train policy/value with PPO"]
    U --> R
    R --> E["Select checkpoint<br/>export weights and manifest"]
```

## 1. Build a catalogue the model can compare

The catalogue began with the owner's list of 271 food types. 콘치즈 was removed when restricting the list to meals; the 270-row list was annotated and reviewed. Three broad labels—덮밥, 국 and 두부요리—were then removed, leaving 267 types. The surviving IDs were retained, so matrix row numbers and food IDs are different concepts.

Each food has 53 sensory and composition features, represented by mean intensity, recipe variation and a known/unknown mask. A food can be both hot and soupy, or belong to several ingredient axes; these are independent attributes. The recorded annotation and independent-review prompts, exact field conventions and corrected examples are in [[Personal RL Data and Prompts]]. The values are estimates under the project's rubric rather than sensory measurements.

Restaurant sales menus are mapped to these types. Their original names, prices and restaurants remain available through reverse references. The training target is a food type; choosing a restaurant offer and applying allergy, distance and price constraints belong to the serving layer. Campus menus keep their own directly extracted features. The operational mapping and database schema have their main explanation in [[Design Documentation]].

## 2. Construct synthetic users with coherent preferences

A profile describes a fixed hidden appetite state for one simulated meal. It contains one or more preferred feature combinations, possible ingredient-family aversion, individual disliked foods and an appetite-clarity level. A preferred combination is anchored to a real catalogue food and uses a small set of its characteristic attributes. Multiple peaks let one user be satisfied by different experiences, such as a warm, crispy meal or a vegetable-and-bread meal.

The retained population has 50% high-, 30% medium- and 20% low-clarity profiles. Thirty percent seek one specific food, drawn from popularity tiers 4–5. The remaining 70% explore a broader appetite. Across the whole population, the proportions with 1–5 peaks are 35%, 30%, 20%, 10% and 5%. These are joint construction constraints: the single-target group accounts for 30 percentage points of the one-peak group.

Food-anchor sampling uses the owner-reviewed popularity tier plus one, giving weights 2–6. The tier is an ordinal prior, not an observed order share. Familiarity is sampled once per profile. Forbidden foods cannot be accepted. For discovery profiles, a randomly drawn reservation utility determines the accepted set, bounded to at most 10% of the catalogue; target profiles accept only their target. The final accepted-set size ranges from 1 to 26, with mean 8.1511.

To avoid popular-food targets being distorted by the utility construction, candidate profiles are calibrated as whole records. Twenty independent pools of 160,000 candidates produce 20,000 retained profiles each. Selection preserves profile strata and aims to make each food's accepted-set membership frequency proportional to `popularity_tier + 1`. It does not flip individual acceptance labels. Question responses are then derived from the same accepted-food preferences, keeping answers and acceptance connected. The generation formulas and exact configuration are in the data reference.

## 3. Store users and response distributions before sampling conversations

The 400,000 retained records are **profiles with response tables**, not 400,000 fixed transcripts. For each profile, the dataset stores a distribution over six answers for every attribute and a three-way response for every food proposal. Training samples answers from these tables as the policy chooses its own path. No LLM call is made for an interaction in this final simulator.

| Partition | Profiles | Use in this run |
|---|---:|---|
| Train | 320,000 | Predictor supervision and PPO interaction |
| Validation | 40,000 | Supervised predictor selection on fixed contexts |
| Test | 40,000 | Reserved; not used in the reported run |

The split is by profile. All partitions share the same 267 foods and generation recipe; holding out profiles does not itself establish performance on real users or unseen foods.

Three counts describe different training objects:

| Object | Count | Meaning |
|---|---:|---|
| Synthetic profiles | 400,000 | Hidden preference states and response tables |
| Cached supervised contexts | 65,536 | Observed answer/refusal prefixes with soft targets |
| Collected PPO episodes at selected save | 132,390,912 | Repeated interactions sampled from training profiles |

Only public observations enter the recommender: the catalogue, answers so far and proposal feedback. The hidden target, accepted set, profile ID and utility function are used by the simulator and label generator.

## 4. Train the acceptance and response predictor

A partial dialogue usually fits many possible users. The supervisor therefore computes a distribution over all training profiles, weighting each by the likelihood of the observed answers and proposal feedback. Averaging their response tables produces two soft targets: each food's conditional acceptance probability and each unasked question's six-way answer distribution. This teaches uncertainty over compatible users instead of exposing one hidden persona as the input.

The 65,536 contexts include empty and longer histories, broad-first and unrestricted question prefixes, and unsuccessful offers. For 65% of prefixes, the sampler prioritizes broad meal-form, temperature and cuisine questions; the rest are unrestricted. These contexts are cached before optimization, while PPO later chooses its own dialogue paths. The predictor's loss is:

```text
acceptance BCE + food-ranking KL + 0.5 × answer-distribution KL
```

BCE is binary cross-entropy for acceptance; KL divergence matches the target food-ranking and answer distributions. The ranking target is normalized for that auxiliary loss. The acceptance output remains a separate probability for each food; several foods can all be acceptable. Contexts with a small effective supporting population receive a lower reliability weight.

Initialization uses seed 20261117, structured feature/answer subspaces and zero output residuals. Initial predictions follow training-only food priors and explicit feature evidence. The retained evidence scale is 2.0. Training uses AdamW at `1e-4`, weight decay `0.001`, 256 contexts per GPU and 5,000 updates. The selected predictor passes three predefined food-ordering regressions and has the lowest recorded eligible validation loss. Its 510,022 parameters are then frozen.

## 5. Train the dialogue policy with PPO

The frozen predictor estimates acceptance and likely answers. The deployed DT prior uses the information/concentration heuristic documented in Design. Proximal policy optimization (PPO) learns corrections to question selection and the ask/propose decision, including effects that emerge over several interactions. Questions retain softmax sampling; food choice is always the available food with highest predicted acceptance. There is no PPO food-ranking head.

Each episode samples a training profile and ends on acceptance or after 20 total requests. An attribute question costs 5 points; a food proposal costs 20. Acceptance adds 100, and failure at the cap subtracts 100:

```text
episode score = 100 × accepted − 5 × questions − 20 × proposals − 100 × cap_failure
```

For example, acceptance after five questions and one proposal scores 55. An episode that uses all 20 requests on questions and never reaches acceptance scores −200. The score rewards useful progress and successful selection while charging for interaction burden. The environment has no separate fatigue or dropout rule. PPO internally divides rewards by 100.

| PPO setting | Recorded value |
|---|---|
| Trainable policy/value parameters | 52,101 |
| Hardware | 4 × NVIDIA L40S |
| Episodes per iteration | 512 per GPU; 2,048 total |
| Epochs per iteration / minibatch | 2 / 1,024 transitions per GPU |
| Optimizer / learning rate / weight decay | AdamW / `3e-5` / `0.001` |
| Ratio clipping / value coefficient / entropy coefficient | `0.2` / `0.5` / `0.005` |
| Returns / maximum gradient norm | Undiscounted reward-to-go / `1.0` |
| Precision | bfloat16 mixed precision |

The initial question residuals are zero, and the action prior initially favors the DT decision with 9:1 odds. PPO updates only the policy and value network. Approximately once a minute, the run records rewards, conditional question counts, response frequencies, first questions and food proposals. Persistent collapse guards check proposal avoidance, first-question monopoly and severe food concentration. These checks monitor training behavior; their results are reported in [[Testing Documentation]].

## 6. Select, export and serve the model

The run saves checkpoints when its training-monitoring score improves and approximately every ten minutes. Checkpoint 64,643 is the selected deployment export. A monitoring window can contain several successive policies, so its selection score is not a fixed-policy test result. Testing Documentation owns the recorded metrics, curves and example outcomes.

The selected predictor and policy weights, food priors and ordered feature contract are exported to `weights.npz` and a checksum manifest. Serving uses CPU inference. A restaurant type resolves to its surviving sales offers, while a campus menu is returned directly. The training cap is terminal; production instead switches to proposal-only continuation after 20 requests, as documented in Design.

## Reference records

- [[Personal RL Data and Prompts]] — prompts, generation formulas, schemas and actual examples.
- [Recorded training configuration and deployment identity](https://raw.githubusercontent.com/wiki/snuhcs-course/swpp-2026-project-team-11/assets/personal-rl/training-config.json).
- [Pinned serving implementation](https://github.com/snuhcs-course/swpp-2026-project-team-11/tree/23e1e92b761b55078cb0a0a57e3b9cac9242d1df/backend/question_engines/rl) — runtime architecture and repository-default assets. The later deployed weight identity is in the attached record.
