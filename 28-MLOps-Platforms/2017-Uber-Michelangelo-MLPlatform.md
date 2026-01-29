# 2017-Uber-Michelangelo-MLPlatform

**Paper:** Meet Michelangelo: Uber's Machine Learning Platform
**Company:** Uber
**Year:** 2017
**Link:** [Blog Post](https://eng.uber.com/michelangelo-machine-learning-uber/)

---

## Summary

Michelangelo is Uber's end-to-end ML platform that standardizes the workflow from data preparation to model deployment. It was one of the first published comprehensive ML platforms, influencing the design of many subsequent systems.

---

## Key Topics

### 1. Platform Motivation
- **Scaling ML at Uber**
  - Hundreds of ML use cases across the company
  - ETA prediction, fraud detection, recommendations
  - Need consistent, reproducible workflows
- **Pre-platform challenges**
  - Each team built custom pipelines
  - No standardized deployment
  - Difficult to share and reuse work
- **Platform goals**
  - Democratize ML (empower non-experts)
  - Standardize best practices
  - Accelerate time-to-production

### 2. Data Management
- **Feature store (Palette)**
  - Centralized repository of features
  - Shared across teams and models
  - Versioned and documented
- **Feature engineering**
  - DSL for feature definitions
  - Batch and real-time computation
  - Automatic backfilling
- **Data pipelines**
  - Kafka for real-time
  - Hive/Spark for batch
  - Unified interface for both

### 3. Model Training
- **Training workflow**
  - Configuration-driven training
  - Distributed training on clusters
  - Hyperparameter optimization
- **Supported algorithms**
  - Tree-based: XGBoost, LightGBM
  - Linear models: Logistic regression
  - Deep learning: TensorFlow
- **Training management**
  - Experiment tracking
  - Model versioning
  - Training reproducibility

### 4. Model Evaluation
- **Offline metrics**
  - Standard metrics (AUC, RMSE, etc.)
  - Custom business metrics
  - Automated reporting
- **Model comparison**
  - Side-by-side evaluation
  - Feature importance analysis
  - Error analysis tools
- **Model registry**
  - Centralized model storage
  - Metadata and lineage
  - Approval workflows

### 5. Model Deployment
- **Serving modes**
  - Online: Real-time predictions
  - Offline: Batch scoring
  - Near-line: Precomputed predictions
- **Deployment pipeline**
  - One-click deployment
  - Canary releases
  - Automatic rollback
- **Serving infrastructure**
  - Low-latency prediction service
  - Feature retrieval integration
  - Monitoring and alerting

### 6. Monitoring
- **Model performance**
  - Prediction distribution
  - Feature drift detection
  - Accuracy degradation alerts
- **Operational metrics**
  - Latency, throughput
  - Error rates
  - Resource utilization
- **Business metrics**
  - Integration with A/B testing
  - Business KPI tracking
  - Model impact measurement

---

## System Flow Diagram

```
                      Michelangelo ML Platform
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│    ┌─────────────────────────────────────────────────────────────────┐     │
│    │                     DATA MANAGEMENT                              │     │
│    │                                                                  │     │
│    │  ┌────────────────┐    ┌────────────────┐    ┌──────────────┐  │     │
│    │  │  Data Sources  │    │   Feature      │    │  Training    │  │     │
│    │  │                │    │   Store        │    │  Data        │  │     │
│    │  │  - Kafka       │───►│   (Palette)    │───►│  Generation  │  │     │
│    │  │  - Hive        │    │                │    │              │  │     │
│    │  │  - Cassandra   │    │  - Shared      │    │  - Point-in- │  │     │
│    │  │                │    │    features    │    │    time join │  │     │
│    │  │                │    │  - Versioned   │    │  - Sampling  │  │     │
│    │  │                │    │  - Real-time   │    │              │  │     │
│    │  └────────────────┘    └────────────────┘    └──────┬───────┘  │     │
│    └─────────────────────────────────────────────────────┼───────────┘     │
│                                                          │                  │
│                                                          ▼                  │
│    ┌─────────────────────────────────────────────────────────────────┐     │
│    │                      MODEL TRAINING                              │     │
│    │                                                                  │     │
│    │  ┌────────────────┐    ┌────────────────┐    ┌──────────────┐  │     │
│    │  │  Configuration │    │   Distributed  │    │   Hyper-     │  │     │
│    │  │                │    │   Training     │    │   parameter  │  │     │
│    │  │  - Algorithm   │───►│                │◄───│   Tuning     │  │     │
│    │  │  - Features    │    │  - Spark       │    │              │  │     │
│    │  │  - Hyperparams │    │  - GPU clusters│    │  - Grid      │  │     │
│    │  │                │    │  - TensorFlow  │    │  - Bayesian  │  │     │
│    │  └────────────────┘    └────────────────┘    └──────────────┘  │     │
│    │                               │                                 │     │
│    │                               ▼                                 │     │
│    │                    ┌────────────────┐                          │     │
│    │                    │   Trained      │                          │     │
│    │                    │   Model        │                          │     │
│    │                    └────────┬───────┘                          │     │
│    └─────────────────────────────┼───────────────────────────────────┘     │
│                                  │                                          │
│                                  ▼                                          │
│    ┌─────────────────────────────────────────────────────────────────┐     │
│    │                     MODEL EVALUATION                             │     │
│    │                                                                  │     │
│    │  ┌────────────────┐    ┌────────────────┐    ┌──────────────┐  │     │
│    │  │  Offline       │    │   Model        │    │   Model      │  │     │
│    │  │  Metrics       │    │   Comparison   │    │   Registry   │  │     │
│    │  │                │    │                │    │              │  │     │
│    │  │  - AUC, RMSE   │    │  - A vs B      │    │  - Versioning│  │     │
│    │  │  - Business    │    │  - Feature     │    │  - Metadata  │  │     │
│    │  │    metrics     │    │    importance  │    │  - Approval  │  │     │
│    │  └────────────────┘    └────────────────┘    └──────┬───────┘  │     │
│    └─────────────────────────────────────────────────────┼───────────┘     │
│                                                          │                  │
│                                                          ▼                  │
│    ┌─────────────────────────────────────────────────────────────────┐     │
│    │                      MODEL SERVING                               │     │
│    │                                                                  │     │
│    │  ┌────────────────┐    ┌────────────────┐    ┌──────────────┐  │     │
│    │  │  Online        │    │   Offline      │    │   Near-line  │  │     │
│    │  │  Serving       │    │   Scoring      │    │   Precompute │  │     │
│    │  │                │    │                │    │              │  │     │
│    │  │  REST API      │    │  Batch jobs    │    │  Cache       │  │     │
│    │  │  <10ms p99     │    │  Daily/hourly  │    │  predictions │  │     │
│    │  │                │    │                │    │              │  │     │
│    │  └────────────────┘    └────────────────┘    └──────────────┘  │     │
│    └─────────────────────────────────────────────────────────────────┘     │
│                                  │                                          │
│                                  ▼                                          │
│    ┌─────────────────────────────────────────────────────────────────┐     │
│    │                       MONITORING                                 │     │
│    │                                                                  │     │
│    │  ┌────────────────┐    ┌────────────────┐    ┌──────────────┐  │     │
│    │  │  Model         │    │  Operational   │    │   Business   │  │     │
│    │  │  Performance   │    │  Metrics       │    │   Impact     │  │     │
│    │  │                │    │                │    │              │  │     │
│    │  │  - Drift       │    │  - Latency     │    │  - A/B tests │  │     │
│    │  │  - Accuracy    │    │  - Throughput  │    │  - KPIs      │  │     │
│    │  │  - Alerts      │    │  - Errors      │    │  - Revenue   │  │     │
│    │  └────────────────┘    └────────────────┘    └──────────────┘  │     │
│    └─────────────────────────────────────────────────────────────────┘     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## End-to-End Workflow Example: ETA Prediction

```
                    ETA Model Development on Michelangelo
═══════════════════════════════════════════════════════════════════

STEP 1: FEATURE ENGINEERING
─────────────────────────────
Feature Store Query:
┌──────────────────────────────────────────────────────────────┐
│ SELECT                                                        │
│   driver.historical_speed,                                   │
│   driver.acceptance_rate,                                    │
│   route.distance_miles,                                      │
│   route.num_turns,                                           │
│   traffic.current_congestion,                                │
│   weather.precipitation                                      │
│ FROM feature_store                                           │
│ WHERE model = 'eta_prediction'                               │
└──────────────────────────────────────────────────────────────┘

STEP 2: TRAINING CONFIGURATION
──────────────────────────────
model_config.yaml:
┌──────────────────────────────────────────────────────────────┐
│ model:                                                        │
│   type: xgboost                                              │
│   objective: reg:squarederror                                │
│   features:                                                  │
│     - driver_historical_speed                                │
│     - driver_acceptance_rate                                 │
│     - route_distance_miles                                   │
│     - traffic_current_congestion                             │
│   hyperparameters:                                           │
│     max_depth: [4, 6, 8]                                     │
│     learning_rate: [0.01, 0.1]                               │
│     n_estimators: [100, 500]                                 │
└──────────────────────────────────────────────────────────────┘

STEP 3: DISTRIBUTED TRAINING
────────────────────────────
┌─────────────────────────────────────────────────────────────┐
│                    Spark Cluster                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │ Worker 1│  │ Worker 2│  │ Worker 3│  │ Worker 4│        │
│  │         │  │         │  │         │  │         │        │
│  │ Data    │  │ Data    │  │ Data    │  │ Data    │        │
│  │ Shard 1 │  │ Shard 2 │  │ Shard 3 │  │ Shard 4 │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
│       │            │            │            │               │
│       └────────────┴─────┬──────┴────────────┘               │
│                          │                                   │
│                          ▼                                   │
│                   Model Aggregation                          │
└─────────────────────────────────────────────────────────────┘

STEP 4: EVALUATION
─────────────────
┌──────────────────────────────────────────────────────────────┐
│ Model: eta_v3.2                                              │
│ ─────────────────────────────────────────────────────────    │
│ RMSE: 2.3 minutes (vs 2.8 baseline) ✓                       │
│ MAE:  1.8 minutes (vs 2.1 baseline) ✓                       │
│ P90 Error: 5.1 minutes                                       │
│                                                              │
│ Feature Importance:                                          │
│ ████████████████████  traffic_congestion (0.35)             │
│ ███████████████       route_distance (0.28)                 │
│ ██████████            driver_speed (0.18)                   │
│ █████                 num_turns (0.10)                      │
│ ████                  weather (0.09)                        │
└──────────────────────────────────────────────────────────────┘

STEP 5: DEPLOYMENT
─────────────────
┌──────────────────────────────────────────────────────────────┐
│ Deployment Pipeline:                                         │
│                                                              │
│ [Model Registry] ──► [Canary 1%] ──► [Validation]           │
│                                           │                  │
│                                           ▼                  │
│                      [Canary 10%] ◄── [Pass]                │
│                           │                                  │
│                           ▼                                  │
│                      [Full Rollout 100%]                    │
│                                                              │
│ Rollback trigger: Error rate > 0.1% or latency > 50ms       │
└──────────────────────────────────────────────────────────────┘
```

---

## Critical Assumptions

1. **Standardization is beneficial**
   - Assumes most ML workflows are similar enough
   - Some specialized cases need escape hatches
   - Balance flexibility vs. guardrails

2. **Feature reuse is common**
   - Teams actually use shared features
   - Feature discovery is effective
   - Governance doesn't slow teams down

3. **Centralized platform scales**
   - Platform team can support all use cases
   - Infrastructure handles growing load
   - Costs are sustainable

4. **Automation doesn't lose context**
   - Automated deployments are safe
   - Monitoring catches issues
   - Rollbacks work reliably

---

## Lessons Learned

### For Practitioners

1. **Start with the feature store**
   - Features are the foundation
   - Sharing features multiplies value
   - Training-serving consistency is critical

2. **Configuration over code**
   - Most training jobs are similar
   - Config-driven reduces errors
   - Still need code escape hatches

3. **Make deployment boring**
   - One-click deployment
   - Automatic canary and rollback
   - Engineers focus on models, not infra

4. **Monitor everything**
   - Prediction distribution
   - Feature drift
   - Business metrics
   - Catch issues before users do

5. **Balance standardization and flexibility**
   - 80% of use cases should be easy
   - 20% need custom solutions
   - Don't force everything into the platform

6. **Invest in tooling UX**
   - Data scientists are users
   - Good UX drives adoption
   - Bad UX leads to shadow infrastructure

---

## Related Papers

- **2019 - Netflix - Metaflow**: Data science workflow framework
- **2020 - Lyft - Flyte**: ML workflow orchestration
- **2021 - LinkedIn - DARWIN**: LinkedIn's ML workbench
- **2022 - Shopify - Merlin**: Shopify's ML platform
