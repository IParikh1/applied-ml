# Forecasting

Papers and resources on time series prediction, demand forecasting, and arrival time estimation.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2017 | Uber | Engineering Extreme Event Forecasting with RNN | Deep learning for time series |
| 2018 | Uber | Forecasting at Uber: An Introduction | Forecasting platform overview |
| 2018 | Uber | Transforming Financial Forecasting | ML for finance |
| 2019 | Gojek | Under the Hood of Gojek's Automated Forecasting Tool | Automated forecasting |
| 2020 | Google | BusTr: Predicting Bus Travel Times | Real-time traffic forecasting |
| 2020 | DoorDash | Retraining ML Models in Wake of COVID-19 | Handling distribution shift |
| 2020 | Atlassian | Automatic Forecasting using Prophet | Prophet implementation |
| 2021 | Uber | [Introducing Orbit](./2021-Uber-Orbit-TimeSeriesForecasting.md) | Bayesian forecasting library |
| 2021 | DoorDash | Managing Supply and Demand Balance | Marketplace forecasting |
| 2021 | LinkedIn | Greykite: Flexible Forecasting Library | Open-source forecasting |
| 2021 | Amazon | History of Amazon's Forecasting Algorithm | Retail demand forecasting |
| 2022 | Uber | DeepETA: Arrival Times with Deep Learning | ETA prediction |
| 2022 | Grubhub | Forecasting Order Volume at Scale | Food delivery demand |
| 2022 | Lyft | Causal Forecasting (Part 1) | Causal inference in forecasting |

## Key Themes

### 1. Decomposition Models
- **Trend component** captures long-term direction (growth or decline)
- **Seasonality component** captures recurring patterns (daily, weekly, yearly cycles)
- **Holiday/event effects** capture one-time or irregular spikes
- **Residual** captures unexplained variation

### 2. Common Challenges
- **Multiple seasonalities** - Business data often has daily, weekly, AND yearly patterns
- **Cold start** - New products/markets have no history to learn from
- **Distribution shift** - COVID-19 showed how historical patterns can suddenly become irrelevant
- **Uncertainty quantification** - Point forecasts are often wrong; prediction intervals help decisions

### 3. Model Types

| Model | Best For | Trade-offs |
|-------|----------|------------|
| Prophet | Multiple seasonalities, holidays | May overfit with small data |
| ARIMA | Stationary time series | Struggles with multiple seasonalities |
| Orbit/Bayesian | Uncertainty quantification | Slower training |
| Deep Learning | Complex patterns, many series | Needs lots of data |
| Gradient Boosting | Feature-rich forecasting | Less interpretable |

### 4. Evaluation Metrics
- **MAPE** (Mean Absolute Percentage Error) - Scale-independent, but problematic near zero
- **RMSE** (Root Mean Square Error) - Penalizes large errors more
- **WAPE** (Weighted APE) - Handles zeros better than MAPE
- **Coverage** - Are 80% of actuals within 80% prediction intervals?

## Forecasting Pipeline

```
Historical Data → Feature Engineering → Model Training → Forecast → Evaluation
       ↓               ↓                    ↓              ↓
  Clean outliers   Calendar features   Cross-validation  Monitor
  Handle missing   External signals    Hyperparameter    accuracy
  Aggregate/split  Lag features        tuning            over time
```

## Tools & Libraries

- **Prophet** (Meta) - Decomposition model with holiday handling
- **Orbit** (Uber) - Bayesian forecasting with uncertainty
- **Greykite** (LinkedIn) - Flexible, interpretable forecasting
- **GluonTS** (Amazon) - Deep learning for time series
- **statsmodels** - Classical statistical methods (ARIMA, ETS)
