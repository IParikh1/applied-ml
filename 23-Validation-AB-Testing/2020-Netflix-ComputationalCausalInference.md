# 2020-Netflix-ComputationalCausalInference

**Paper:** Computational Causal Inference at Netflix
**Company:** Netflix
**Year:** 2020
**Link:** [Blog Post](https://netflixtechblog.com/computational-causal-inference-at-netflix-293591691c62)

---

## Summary

Netflix's approach to causal inference in experimentation, covering both A/B testing and quasi-experimental methods. The paper discusses how to measure true causal effects when controlled experiments aren't possible or sufficient.

---

## Key Topics

### 1. The Causal Inference Problem
- **Correlation vs. causation**
  - Observational data shows associations
  - Business decisions need causal effects
  - "Will this change improve metrics?"
- **Confounding variables**
  - Hidden factors affect both treatment and outcome
  - Example: Power users try new features AND engage more
  - Must account for confounders
- **Selection bias**
  - Users self-select into treatments
  - Early adopters differ from general population
  - Can't assume treated group represents all users

### 2. A/B Testing Foundation
- **Randomized controlled trials**
  - Gold standard for causal inference
  - Random assignment eliminates confounders
  - Treatment effect = outcome difference
- **Challenges at scale**
  - Network effects (users influence each other)
  - Interference between treatment groups
  - Long-term effects vs. short-term metrics
- **Statistical power**
  - Large user base helps detect small effects
  - But many simultaneous experiments
  - Must control for multiple comparisons

### 3. Quasi-Experimental Methods
- **When A/B tests aren't possible**
  - Ethical constraints (can't withhold features)
  - Technical limitations (global changes)
  - Already deployed (no control group)
- **Difference-in-differences**
  - Compare treatment group before/after
  - Subtract control group change
  - Assumes parallel trends
- **Regression discontinuity**
  - Exploit threshold-based assignments
  - Users just above/below cutoff are similar
  - Local treatment effect estimation
- **Instrumental variables**
  - Find variable that affects treatment but not outcome directly
  - Two-stage regression approach
  - Requires valid instrument

### 4. Propensity Score Methods
- **Matching**
  - Find similar users in treatment/control
  - Match on observable characteristics
  - Compare matched pairs
- **Propensity scores**
  - P(treatment | features)
  - Summarizes confounders in one number
  - Enables stratification or weighting
- **Inverse probability weighting (IPW)**
  - Weight observations by 1/propensity
  - Creates pseudo-population
  - Balances treatment/control

### 5. Heterogeneous Treatment Effects
- **Beyond average effects**
  - Different users respond differently
  - Personalization opportunities
  - Identify high-impact segments
- **Conditional average treatment effect (CATE)**
  - Treatment effect for subgroups
  - Tree-based methods (causal forests)
  - Meta-learners (S, T, X-learners)
- **Uplift modeling**
  - Predict individual treatment response
  - Target users who benefit most
  - Optimize treatment allocation

---

## System Flow Diagram

```
                    Causal Inference Pipeline at Netflix
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│                        EXPERIMENTAL DESIGN                                 │
│    ┌──────────────────────────────────────────────────────────────────┐   │
│    │                                                                   │   │
│    │   Can we randomize?                                              │   │
│    │         │                                                        │   │
│    │         ├──── YES ────► A/B TEST                                │   │
│    │         │                   │                                    │   │
│    │         │              Random Assignment                         │   │
│    │         │              Treatment vs Control                      │   │
│    │         │                                                        │   │
│    │         └──── NO ─────► QUASI-EXPERIMENT                        │   │
│    │                             │                                    │   │
│    │                        Choose Method:                            │   │
│    │                        - Diff-in-Diff                            │   │
│    │                        - Regression Discontinuity                │   │
│    │                        - Propensity Matching                     │   │
│    │                                                                   │   │
│    └──────────────────────────────────────────────────────────────────┘   │
│                                    │                                       │
│                                    ▼                                       │
│    ┌──────────────────────────────────────────────────────────────────┐   │
│    │                     DATA COLLECTION                               │   │
│    │                                                                   │   │
│    │  ┌────────────────┐   ┌────────────────┐   ┌────────────────┐   │   │
│    │  │  Treatment     │   │  Outcome       │   │  Covariates    │   │   │
│    │  │  Assignment    │   │  Metrics       │   │  (Features)    │   │   │
│    │  │                │   │                │   │                │   │   │
│    │  │  - Who got     │   │  - Engagement  │   │  - Demographics│   │   │
│    │  │    treatment?  │   │  - Retention   │   │  - Behavior    │   │   │
│    │  │  - When?       │   │  - Revenue     │   │  - History     │   │   │
│    │  └────────────────┘   └────────────────┘   └────────────────┘   │   │
│    └──────────────────────────────────────────────────────────────────┘   │
│                                    │                                       │
│                                    ▼                                       │
│    ┌──────────────────────────────────────────────────────────────────┐   │
│    │                   CAUSAL EFFECT ESTIMATION                        │   │
│    │                                                                   │   │
│    │  ┌─────────────────────────────────────────────────────────┐    │   │
│    │  │  A/B TEST ANALYSIS                                       │    │   │
│    │  │                                                          │    │   │
│    │  │  ATE = E[Y|T=1] - E[Y|T=0]                               │    │   │
│    │  │                                                          │    │   │
│    │  │  + Confidence intervals                                  │    │   │
│    │  │  + Multiple comparison correction                        │    │   │
│    │  │  + Power analysis                                        │    │   │
│    │  └─────────────────────────────────────────────────────────┘    │   │
│    │                                                                   │   │
│    │  ┌─────────────────────────────────────────────────────────┐    │   │
│    │  │  QUASI-EXPERIMENT ANALYSIS                               │    │   │
│    │  │                                                          │    │   │
│    │  │  1. Propensity Score Estimation                          │    │   │
│    │  │     P(T=1|X) via logistic regression                     │    │   │
│    │  │                                                          │    │   │
│    │  │  2. Covariate Balance Check                              │    │   │
│    │  │     Before/after matching comparison                     │    │   │
│    │  │                                                          │    │   │
│    │  │  3. Effect Estimation                                    │    │   │
│    │  │     IPW, matching, or regression                         │    │   │
│    │  │                                                          │    │   │
│    │  │  4. Sensitivity Analysis                                 │    │   │
│    │  │     How robust to hidden confounders?                    │    │   │
│    │  └─────────────────────────────────────────────────────────┘    │   │
│    └──────────────────────────────────────────────────────────────────┘   │
│                                    │                                       │
│                                    ▼                                       │
│    ┌──────────────────────────────────────────────────────────────────┐   │
│    │                  HETEROGENEOUS EFFECTS                            │   │
│    │                                                                   │   │
│    │  ┌─────────────────────────────────────────────────────────┐    │   │
│    │  │  CATE ESTIMATION                                         │    │   │
│    │  │                                                          │    │   │
│    │  │  User Segment          Treatment Effect                  │    │   │
│    │  │  ─────────────         ────────────────                  │    │   │
│    │  │  Heavy users           +5% engagement                    │    │   │
│    │  │  Light users           +1% engagement                    │    │   │
│    │  │  New users             +8% engagement                    │    │   │
│    │  │  Churning users        +12% engagement  ◄── Target these │    │   │
│    │  │                                                          │    │   │
│    │  └─────────────────────────────────────────────────────────┘    │   │
│    └──────────────────────────────────────────────────────────────────┘   │
│                                    │                                       │
│                                    ▼                                       │
│    ┌──────────────────────────────────────────────────────────────────┐   │
│    │                      DECISION MAKING                              │   │
│    │                                                                   │   │
│    │  - Ship feature globally?                                        │   │
│    │  - Personalize treatment?                                        │   │
│    │  - Further experiment?                                           │   │
│    │                                                                   │   │
│    └──────────────────────────────────────────────────────────────────┘   │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Propensity Score Matching Visualization

```
         Propensity Score Balancing
═══════════════════════════════════════════

BEFORE MATCHING:
                 Treatment    Control
Feature A:       ████████     ███
Feature B:       ██████       ████████
Feature C:       ████         ██████

Imbalanced → Confounded comparison


PROPENSITY SCORE ESTIMATION:
P(Treatment | Features) = σ(β₀ + β₁A + β₂B + β₃C)

User propensity scores:
Treatment: [0.8, 0.7, 0.9, 0.6, 0.85, ...]
Control:   [0.2, 0.3, 0.4, 0.15, 0.25, ...]


MATCHING (1:1 Nearest Neighbor):
Treatment User    Propensity    Matched Control    Propensity
─────────────────────────────────────────────────────────────
User T1           0.65          User C23           0.63
User T2           0.72          User C45           0.71
User T3           0.58          User C12           0.59
...


AFTER MATCHING:
                 Treatment    Control
Feature A:       ████         ████
Feature B:       █████        █████
Feature C:       ███          ███

Balanced → Valid causal comparison


EFFECT ESTIMATION:
ATE = mean(Y_treatment) - mean(Y_control)
    = 0.45 - 0.38
    = 0.07 (+7% lift)

95% CI: [0.03, 0.11]
```

---

## Critical Assumptions

1. **Conditional independence (ignorability)**
   - No unmeasured confounders
   - All relevant variables observed
   - Often untestable assumption

2. **Positivity (overlap)**
   - All users have non-zero probability of treatment
   - Extreme propensity scores cause issues
   - Must trim or weight carefully

3. **Stable unit treatment value (SUTVA)**
   - No interference between users
   - User's outcome depends only on their treatment
   - Violated in network effects

4. **Parallel trends (diff-in-diff)**
   - Treatment and control would trend similarly without intervention
   - Historical patterns must continue
   - Testable with pre-treatment data

---

## Lessons Learned

### For Practitioners

1. **A/B tests are gold standard, but not always possible**
   - Ethical, technical, or business constraints
   - Quasi-experiments fill the gap
   - More assumptions, more uncertainty

2. **Check covariate balance**
   - Before-matching imbalance = confounding
   - After-matching balance = valid comparison
   - Use standardized mean differences

3. **Sensitivity analysis is crucial**
   - How much hidden confounding would change conclusions?
   - Report robustness, not just point estimates
   - Be honest about assumptions

4. **Heterogeneous effects are actionable**
   - Average effects mask segment differences
   - Find users who benefit most
   - Personalize treatment allocation

5. **Long-term effects differ from short-term**
   - Novelty effects fade
   - Habit formation takes time
   - Design experiments for appropriate duration

---

## Related Papers

- **2010 - Google - Overlapping Experiments**: Multi-layer experimentation
- **2016 - Netflix - Netflix Experimentation Platform**: A/B testing infrastructure
- **2020 - LinkedIn - Detecting Interference**: Network effects in experiments
- **2021 - Netflix - False Positives and Negatives**: Statistical rigor in A/B tests
