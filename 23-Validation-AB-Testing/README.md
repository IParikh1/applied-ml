# Validation & A/B Testing

Papers and resources on experimentation, A/B testing, and causal inference.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2010 | Google | Overlapping Experiment Infrastructure | Multi-layer experiments |
| 2015 | Google | The Reusable Holdout | Preserving statistical validity |
| 2016 | Netflix | The Netflix Experimentation Platform | Scale experimentation |
| 2017 | Uber | Building Intelligent Experimentation Platform | XP platform |
| 2018 | Uber | Analyzing Experiment Outcomes: Beyond ATE | Heterogeneous effects |
| 2019 | LinkedIn | Detecting Interference in A/B Tests | Network effects |
| 2020 | Netflix | [Computational Causal Inference](./2020-Netflix-ComputationalCausalInference.md) | Quasi-experiments |
| 2020 | DoorDash | Improving Experimental Power (CUPAC) | Variance reduction |
| 2020 | Spotify | Spotify's New Experimentation Platform | Platform design |
| 2021 | Netflix | Interpreting A/B Test Results | Statistical rigor |
| 2021 | Airbnb | Designing Experimentation Guardrails | Guardrail metrics |
| 2022 | DoorDash | Meet Dash-AB: Statistics Engine | Experimentation engine |
| 2022 | Airbnb | Interleaving for Search Ranking | Beyond A/B tests |
| 2023 | Uber | Supercharging A/B Testing | Scale and speed |

## Key Themes

1. **Experimentation Fundamentals**
   - Randomization for causal inference
   - Statistical power and sample size
   - Multiple comparison correction
   - Novelty and primacy effects

2. **Platform Features**
   - Traffic allocation and targeting
   - Metric computation and dashboards
   - Automated decision rules
   - Holdout groups for long-term effects

3. **Advanced Methods**
   - CUPED/CUPAC (variance reduction)
   - Interleaving (faster ranking experiments)
   - Quasi-experiments (when randomization isn't possible)
   - Causal forests (heterogeneous effects)

4. **Statistical Challenges**
   - Network effects (user interference)
   - Long-term vs. short-term effects
   - Metric sensitivity vs. stability
   - Guardrail metrics

## Experiment Lifecycle

```
Hypothesis → Design → Launch → Analysis → Decision
              ↓        ↓         ↓
          Power    Monitor   Stats
          Sizing   Guardrails Review
```

## Common Pitfalls

| Pitfall | Impact | Solution |
|---------|--------|----------|
| Peeking | False positives | Sequential testing |
| SRM | Invalid results | Check randomization |
| Network effects | Biased estimates | Cluster randomization |
| Short experiments | Miss long-term effects | Holdout groups |
