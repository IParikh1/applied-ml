# 2021-Uber-Orbit-TimeSeriesForecasting

**Paper:** Introducing Orbit, An Open Source Package for Time Series Inference and Forecasting
**Company:** Uber
**Year:** 2021
**Link:** [Blog Post](https://eng.uber.com/orbit/)
**Code:** [GitHub](https://github.com/uber/orbit)

---

## Summary

Orbit is Uber's open-source Bayesian time series forecasting library. It provides interpretable decomposition models with uncertainty quantification, designed for business forecasting at scale.

---

## Key Topics

### 1. Forecasting at Uber
- **Use cases**
  - Driver supply forecasting
  - Ride demand prediction
  - Financial planning
  - Capacity allocation
- **Challenges**
  - Hundreds of time series
  - Multiple seasonalities
  - External regressors (holidays, events)
  - Uncertainty matters for decisions

### 2. Orbit Models
- **Local Global Trend (LGT)**
  - Decomposition: level + trend + seasonality
  - Global trend for long-term direction
  - Local trend for short-term fluctuations
- **Damped Local Trend (DLT)**
  - Damped trend towards zero
  - Better for short-term forecasts
  - Less prone to explosive forecasts
- **Exponential Smoothing (ETS)**
  - Classic statistical approach
  - Bayesian implementation
  - Handles multiple seasonalities

### 3. Bayesian Framework
- **Why Bayesian?**
  - Uncertainty quantification
  - Prior knowledge incorporation
  - Robust to overfitting
- **Inference methods**
  - MCMC (Stan backend)
  - Maximum a posteriori (MAP)
  - Variational inference
- **Posterior predictive**
  - Full distribution of forecasts
  - Prediction intervals
  - Scenario analysis

### 4. Model Components
- **Trend component**
  - Linear trend (local level)
  - Logistic growth (saturation)
  - Damped trend (mean reversion)
- **Seasonality component**
  - Fourier series representation
  - Multiple frequencies
  - Holiday effects
- **Regression component**
  - External regressors
  - Lagged effects
  - Regularization priors

### 5. Production Features
- **Scalability**
  - Batch forecasting for many series
  - Parallel inference
  - Model caching
- **Interpretability**
  - Component decomposition plots
  - Feature importance
  - Posterior diagnostics
- **Integration**
  - Python API
  - Compatible with Pandas
  - MLflow integration

---

## System Flow Diagram

```
                        Orbit Forecasting Pipeline
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│                           INPUT DATA                                       │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │  Time Series: y_t (observed values over time)                  │     │
│    │  Regressors: X_t (holidays, events, external factors)          │     │
│    │  Dates: t = 1, 2, ..., T                                       │     │
│    └───────────────────────────────┬────────────────────────────────┘     │
│                                    │                                       │
│                                    ▼                                       │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │                    MODEL SPECIFICATION                          │     │
│    │                                                                 │     │
│    │  y_t = level_t + trend_t + seasonality_t + regression_t + ε_t │     │
│    │                                                                 │     │
│    │  ┌─────────────────┐  ┌─────────────────┐  ┌──────────────┐   │     │
│    │  │     LEVEL       │  │     TREND       │  │ SEASONALITY  │   │     │
│    │  │                 │  │                 │  │              │   │     │
│    │  │ l_t = l_{t-1}   │  │ b_t = ρb_{t-1}  │  │ Fourier      │   │     │
│    │  │     + ηl_t      │  │     + ηb_t      │  │ components   │   │     │
│    │  │                 │  │                 │  │              │   │     │
│    │  │ (random walk)   │  │ (damped AR(1))  │  │ (periodic)   │   │     │
│    │  └─────────────────┘  └─────────────────┘  └──────────────┘   │     │
│    │                                                                 │     │
│    │  ┌─────────────────┐  ┌─────────────────┐                     │     │
│    │  │   REGRESSION    │  │     NOISE       │                     │     │
│    │  │                 │  │                 │                     │     │
│    │  │ β'X_t           │  │ ε_t ~ N(0,σ²)   │                     │     │
│    │  │ (regressors)    │  │ (observation)   │                     │     │
│    │  └─────────────────┘  └─────────────────┘                     │     │
│    └───────────────────────────────┬────────────────────────────────┘     │
│                                    │                                       │
│                                    ▼                                       │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │                    BAYESIAN INFERENCE                           │     │
│    │                                                                 │     │
│    │  ┌─────────────────────────────────────────────────────────┐   │     │
│    │  │  Priors:                                                 │   │     │
│    │  │  - Level smoothing: α ~ Beta(a, b)                      │   │     │
│    │  │  - Trend smoothing: β ~ Beta(a, b)                      │   │     │
│    │  │  - Damping factor: ρ ~ Beta(a, b)                       │   │     │
│    │  │  - Regression coefficients: β ~ N(0, σ²_β)              │   │     │
│    │  │  - Noise: σ ~ Half-Cauchy(0, s)                         │   │     │
│    │  └─────────────────────────────────────────────────────────┘   │     │
│    │                            │                                    │     │
│    │                            ▼                                    │     │
│    │  ┌─────────────────────────────────────────────────────────┐   │     │
│    │  │  Inference Method:                                       │   │     │
│    │  │                                                          │   │     │
│    │  │  [MCMC]          [MAP]           [Variational]          │   │     │
│    │  │  Full posterior  Point estimate  Approximate            │   │     │
│    │  │  Slow, accurate  Fast, no UQ     Medium                 │   │     │
│    │  └─────────────────────────────────────────────────────────┘   │     │
│    └───────────────────────────────┬────────────────────────────────┘     │
│                                    │                                       │
│                                    ▼                                       │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │                    POSTERIOR PREDICTIVE                         │     │
│    │                                                                 │     │
│    │  ┌─────────────────────────────────────────────────────────┐   │     │
│    │  │                                                          │   │     │
│    │  │  Forecast Horizon: T+1, T+2, ..., T+H                   │   │     │
│    │  │                                                          │   │     │
│    │  │  For each posterior sample:                              │   │     │
│    │  │    - Propagate level, trend, seasonality                │   │     │
│    │  │    - Add regressor effects                               │   │     │
│    │  │    - Sample observation noise                            │   │     │
│    │  │                                                          │   │     │
│    │  │  Result: Distribution of y_{T+h} for each h              │   │     │
│    │  │                                                          │   │     │
│    │  └─────────────────────────────────────────────────────────┘   │     │
│    └───────────────────────────────┬────────────────────────────────┘     │
│                                    │                                       │
│                                    ▼                                       │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │                       OUTPUT                                    │     │
│    │                                                                 │     │
│    │  ┌─────────────────────────────────────────────────────────┐   │     │
│    │  │  Point Forecast:        ŷ_{T+h} (posterior mean)        │   │     │
│    │  │  Prediction Intervals:  [q_5, q_95] (80% interval)      │   │     │
│    │  │  Component Breakdown:   level, trend, seasonality       │   │     │
│    │  │  Regressor Effects:     coefficient estimates           │   │     │
│    │  └─────────────────────────────────────────────────────────┘   │     │
│    └────────────────────────────────────────────────────────────────┘     │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Component Decomposition Visualization

```
                    Time Series Decomposition
═══════════════════════════════════════════════════════════

OBSERVED DATA (y_t):
│
│      *         *                 *         *
│    *   *     *   *             *   *     *   *
│   *     *   *     *           *     *   *     *
│  *       * *       *         *       * *       *
│ *         *         *       *         *         *
└──────────────────────────────────────────────────────► t

LEVEL COMPONENT (l_t):
│
│                                      ─────────
│                           ───────────
│               ────────────
│  ─────────────
│
└──────────────────────────────────────────────────────► t
  (captures local average)

TREND COMPONENT (b_t):
│
│                                              /
│                                         /
│                                    /
│                               /
│  ────────────────────────/
└──────────────────────────────────────────────────────► t
  (captures growth direction)

SEASONALITY COMPONENT (s_t):
│     ∩       ∩       ∩       ∩       ∩
│    / \     / \     / \     / \     / \
│   /   \   /   \   /   \   /   \   /   \
│──/─────\─/─────\─/─────\─/─────\─/─────\──
│          ∪       ∪       ∪       ∪
└──────────────────────────────────────────────────────► t
  (captures recurring patterns)

REGRESSION COMPONENT (β'X_t):
│
│                    █                      █
│                    █                      █
│                    █                      █
│────────────────────█──────────────────────█──────────
│
└──────────────────────────────────────────────────────► t
  (captures holiday/event effects)

RESIDUAL (ε_t):
│      +       +        -        +       -
│   -     +       -  +      -       +  -     +
│──────────────────────────────────────────────────────
│
└──────────────────────────────────────────────────────► t
  (unexplained variation)
```

---

## Uncertainty Quantification Example

```
                    Forecast with Prediction Intervals
═══════════════════════════════════════════════════════════════

                Historical              Forecast
                   │                       │
                   ▼                       ▼
    │                           ░░░░░░░░░░░░░░░░░░░░░░
    │                        ░░░▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒▒░░░
    │                     ░░░▒▒▒▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▒▒░░░
    │                  ░░░▒▒▒▓▓▓███████████▓▓▓▒▒▒░░░
    │               ░░░▒▒▒▓▓▓███─────────███▓▓▓▒▒▒░░░
    │  ╱╲      ╱╲ ░░▒▒▒▓▓▓███               ███▓▓▓▒▒░░
    │ ╱  ╲    ╱  ╲▒▒▓▓▓███                     ███▓▓▓▒▒
    │╱    ╲╱╱    ╲▓▓███                           ███▓▓
    │──────────────────────────────────────────────────────
    └──────────────────────────────────────────────────────► t
          T-4  T-3  T-2  T-1   T   T+1  T+2  T+3  T+4  T+5

    Legend:
    ─── Point forecast (posterior mean)
    ███ 50% prediction interval
    ▓▓▓ 80% prediction interval
    ▒▒▒ 90% prediction interval
    ░░░ 95% prediction interval

    Key Insight: Uncertainty grows with forecast horizon
```

---

## Critical Assumptions

1. **Decomposition is appropriate**
   - Assumes additive components
   - May need multiplicative for some series
   - Requires domain knowledge to choose

2. **Seasonality is periodic**
   - Fourier series captures regular patterns
   - May miss irregular seasonal effects
   - Holiday effects need explicit modeling

3. **Priors are informative**
   - Default priors work for typical business data
   - May need tuning for unusual series
   - Affects uncertainty estimates

4. **Stationarity of components**
   - Level and trend evolve smoothly
   - Sudden regime changes are problematic
   - May need change point detection

---

## Lessons Learned

### For Practitioners

1. **Uncertainty quantification is crucial**
   - Point forecasts are often wrong
   - Prediction intervals enable better decisions
   - Communicate uncertainty to stakeholders

2. **Decomposition aids interpretability**
   - Explain what drives forecasts
   - Debug when forecasts are wrong
   - Build trust with business users

3. **Choose the right model for horizon**
   - DLT for short-term (damped trend)
   - LGT for medium-term (global trend)
   - Consider ensemble for robustness

4. **Include external regressors**
   - Holidays significantly impact many series
   - Marketing events, promotions
   - Economic indicators

5. **Monitor forecast accuracy**
   - Track MAPE, RMSE over time
   - Compare against baselines
   - Retrain when accuracy degrades

6. **Start simple, add complexity**
   - Basic ETS is often competitive
   - Add components when justified
   - Occam's razor for forecasting

---

## Related Papers

- **2017 - Uber - Extreme Event Forecasting**: Deep learning for forecasting
- **2020 - Facebook - Prophet**: Similar decomposition approach
- **2021 - LinkedIn - Greykite**: Alternative forecasting library
- **2022 - Uber - DeepETA**: Deep learning for ETAs
