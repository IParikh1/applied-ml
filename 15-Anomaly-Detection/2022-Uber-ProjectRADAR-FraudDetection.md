# 2022-Uber-ProjectRADAR-FraudDetection

**Paper:** Project RADAR: Intelligent Early Fraud Detection System with Humans in the Loop
**Company:** Uber
**Year:** 2022
**Link:** [Blog Post](https://eng.uber.com/project-radar-intelligent-early-fraud-detection/)

---

## Summary

Project RADAR is Uber's fraud detection system that combines machine learning with human expert review. It focuses on early detection of novel fraud patterns before they cause significant damage, using a human-in-the-loop approach to adapt to evolving threats.

---

## Key Topics

### 1. Fraud Detection Challenges
- **Adversarial nature**
  - Fraudsters adapt to detection methods
  - Cat-and-mouse game
  - Static rules become obsolete quickly
- **Class imbalance**
  - Fraud is rare (<1% of transactions)
  - Most data is legitimate
  - Hard to train accurate classifiers
- **Cost asymmetry**
  - False negatives: financial loss, reputation damage
  - False positives: user friction, churn
  - Must balance precision and recall
- **Novel attacks**
  - New fraud patterns emerge constantly
  - Models trained on old data miss new attacks
  - Need rapid adaptation

### 2. RADAR Architecture
- **Multi-layer detection**
  - Layer 1: Rule-based filters (known patterns)
  - Layer 2: ML models (learned patterns)
  - Layer 3: Anomaly detection (unknown patterns)
- **Real-time scoring**
  - Every transaction scored at request time
  - Sub-100ms latency requirement
  - Feature computation must be fast
- **Offline analysis**
  - Deep investigation of flagged cases
  - Pattern mining for new rules
  - Model retraining pipeline

### 3. Human-in-the-Loop Design
- **Expert review queue**
  - High-risk cases surfaced to analysts
  - Domain experts provide ground truth
  - Labeled data feeds back to models
- **Active learning**
  - Prioritize uncertain cases for review
  - Maximize information gain from limited experts
  - Focus effort on decision boundaries
- **Feedback loops**
  - Analyst decisions update model features
  - New patterns become rules
  - Continuous improvement cycle

### 4. Feature Engineering
- **Behavioral features**
  - Trip patterns (frequency, distance, timing)
  - Payment behavior (method changes, velocity)
  - Account activity (login locations, device changes)
- **Graph features**
  - Connections between accounts
  - Shared devices/payment methods
  - Fraud rings identification
- **Temporal features**
  - Time since account creation
  - Velocity of activity changes
  - Seasonal patterns
- **Embedding features**
  - Account embeddings from behavior
  - Device fingerprint embeddings
  - Location embeddings

### 5. Model Ensemble
- **Gradient boosting (XGBoost)**
  - Primary model for known patterns
  - Interpretable feature importance
  - Fast inference
- **Deep neural networks**
  - Captures complex interactions
  - Embedding-based features
  - Sequence modeling for behavior
- **Isolation forests**
  - Unsupervised anomaly detection
  - Catches novel patterns
  - No labeled data required
- **Ensemble combination**
  - Weighted average of model scores
  - Different models catch different fraud types
  - Robust to single model failures

---

## System Flow Diagram

```
                        Project RADAR Architecture
┌──────────────────────────────────────────────────────────────────────────┐
│                                                                          │
│                         TRANSACTION REQUEST                              │
│    ┌────────────────────────────────────────────────────────────────┐   │
│    │  User Action: Trip, Payment, Account Change                    │   │
│    └───────────────────────────────┬────────────────────────────────┘   │
│                                    │                                     │
│                                    ▼                                     │
│    ┌────────────────────────────────────────────────────────────────┐   │
│    │                 REAL-TIME FEATURE COMPUTATION                   │   │
│    │                                                                 │   │
│    │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐            │   │
│    │  │ Behavioral  │  │   Graph     │  │  Temporal   │            │   │
│    │  │ Features    │  │  Features   │  │  Features   │            │   │
│    │  │             │  │             │  │             │            │   │
│    │  │ - Velocity  │  │ - Connected │  │ - Recency   │            │   │
│    │  │ - Patterns  │  │   accounts  │  │ - Velocity  │            │   │
│    │  │ - History   │  │ - Shared    │  │ - Trends    │            │   │
│    │  │             │  │   devices   │  │             │            │   │
│    │  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘            │   │
│    └─────────┼────────────────┼────────────────┼─────────────────────┘   │
│              │                │                │                         │
│              └────────────────┼────────────────┘                         │
│                               ▼                                          │
│    ┌────────────────────────────────────────────────────────────────┐   │
│    │                    MULTI-LAYER DETECTION                        │   │
│    │                                                                 │   │
│    │  ┌─────────────────────────────────────────────────────────┐   │   │
│    │  │  LAYER 1: RULES                                          │   │   │
│    │  │  - Known fraud patterns                                  │   │   │
│    │  │  - Velocity limits                                       │   │   │
│    │  │  - Blacklists                                            │   │   │
│    │  └─────────────────────────┬───────────────────────────────┘   │   │
│    │                            │ Pass                               │   │
│    │                            ▼                                    │   │
│    │  ┌─────────────────────────────────────────────────────────┐   │   │
│    │  │  LAYER 2: ML MODELS                                      │   │   │
│    │  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │   │
│    │  │  │ XGBoost  │  │   DNN    │  │ Isolation│              │   │   │
│    │  │  │          │  │          │  │  Forest  │              │   │   │
│    │  │  └────┬─────┘  └────┬─────┘  └────┬─────┘              │   │   │
│    │  │       │             │             │                     │   │   │
│    │  │       └─────────────┼─────────────┘                     │   │   │
│    │  │                     ▼                                   │   │   │
│    │  │              ┌─────────────┐                            │   │   │
│    │  │              │  ENSEMBLE   │                            │   │   │
│    │  │              │   SCORE     │                            │   │   │
│    │  │              └──────┬──────┘                            │   │   │
│    │  └─────────────────────┼───────────────────────────────────┘   │   │
│    └────────────────────────┼────────────────────────────────────────┘   │
│                             │                                            │
│                             ▼                                            │
│    ┌────────────────────────────────────────────────────────────────┐   │
│    │                    DECISION ENGINE                              │   │
│    │                                                                 │   │
│    │         Score < 0.3          0.3 ≤ Score ≤ 0.7      Score > 0.7│   │
│    │              │                      │                     │     │   │
│    │              ▼                      ▼                     ▼     │   │
│    │         ┌────────┐           ┌────────────┐          ┌───────┐ │   │
│    │         │ ALLOW  │           │   REVIEW   │          │ BLOCK │ │   │
│    │         │        │           │   QUEUE    │          │       │ │   │
│    │         └────────┘           └─────┬──────┘          └───────┘ │   │
│    └────────────────────────────────────┼────────────────────────────┘   │
│                                         │                                │
│                                         ▼                                │
│    ┌────────────────────────────────────────────────────────────────┐   │
│    │                   HUMAN-IN-THE-LOOP                             │   │
│    │                                                                 │   │
│    │  ┌─────────────────┐    ┌─────────────────┐                    │   │
│    │  │  EXPERT REVIEW  │    │  ACTIVE LEARNING │                   │   │
│    │  │                 │    │                  │                   │   │
│    │  │  - Case details │    │  - Uncertain     │                   │   │
│    │  │  - Evidence     │    │    samples       │                   │   │
│    │  │  - Decision     │    │  - Label request │                   │   │
│    │  │    (Fraud/OK)   │    │                  │                   │   │
│    │  └────────┬────────┘    └────────┬─────────┘                   │   │
│    │           │                      │                              │   │
│    │           └──────────┬───────────┘                              │   │
│    │                      ▼                                          │   │
│    │              ┌───────────────┐                                  │   │
│    │              │ LABELED DATA  │                                  │   │
│    │              │               │──────► Model Retraining          │   │
│    │              │               │──────► New Rules                 │   │
│    │              └───────────────┘                                  │   │
│    └────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Active Learning Loop

```
              Active Learning for Fraud Detection
═══════════════════════════════════════════════════════

    ┌─────────────────────────────────────────────────┐
    │                                                 │
    │            UNCERTAINTY SAMPLING                 │
    │                                                 │
    │   Model Confidence Distribution:                │
    │                                                 │
    │   High Conf.     Uncertain      High Conf.     │
    │   (Legitimate)                  (Fraud)        │
    │                                                 │
    │      ████         ░░░░░░         ████          │
    │      ████         ░░░░░░         ████          │
    │      ████         ░░░░░░         ████          │
    │      ████         ░░░░░░         ████          │
    │   ─────────────────────────────────────────    │
    │   0.0           0.5             1.0            │
    │                  ↑                              │
    │                  │                              │
    │           Cases sent to                         │
    │           human review                          │
    │                                                 │
    └─────────────────────────────────────────────────┘
                         │
                         ▼
    ┌─────────────────────────────────────────────────┐
    │                                                 │
    │            EXPERT ANNOTATION                    │
    │                                                 │
    │   Analyst reviews case → Labels as fraud/OK    │
    │                                                 │
    └─────────────────────────────────────────────────┘
                         │
                         ▼
    ┌─────────────────────────────────────────────────┐
    │                                                 │
    │            MODEL UPDATE                         │
    │                                                 │
    │   New labeled data → Retrain model             │
    │   Decision boundary shifts                      │
    │                                                 │
    │   Before:    ────●────────●────                │
    │   After:     ──────●────●──────                │
    │                                                 │
    │   More accurate in uncertain region             │
    │                                                 │
    └─────────────────────────────────────────────────┘
```

---

## Critical Assumptions

1. **Experts can accurately identify fraud**
   - Assumes human judgment is reliable
   - May have inconsistent labeling between experts

2. **Fraud patterns have detectable signals**
   - Assumes features capture fraud indicators
   - Sophisticated fraud may evade detection

3. **Labeled data is representative**
   - Active learning may bias toward certain fraud types
   - May miss entire fraud categories

4. **Real-time scoring is feasible**
   - Assumes features can be computed fast
   - Complex graph features may be slow

---

## Lessons Learned

### For Practitioners

1. **Layer your defenses**
   - Rules for known patterns (fast, interpretable)
   - ML for learned patterns (generalizable)
   - Anomaly detection for unknown patterns

2. **Human-in-the-loop is essential**
   - Experts catch what models miss
   - Provides high-quality training data
   - Builds institutional knowledge

3. **Active learning maximizes expert time**
   - Don't review obvious cases
   - Focus on decision boundary
   - Continuous improvement from each review

4. **Graph features catch coordinated fraud**
   - Individual features miss fraud rings
   - Shared devices/payments are signals
   - Build entity resolution systems

5. **Measure the right metrics**
   - Precision/recall at different thresholds
   - Dollar loss prevented, not just case count
   - False positive impact on user experience

6. **Plan for model degradation**
   - Fraudsters adapt to your models
   - Regular retraining is necessary
   - Monitor for concept drift

---

## Related Papers

- **2019 - LinkedIn - Isolation Forests**: Unsupervised anomaly detection
- **2020 - Ant Financial - Insurance Fraud**: Graph-based fraud detection
- **2020 - Facebook - Hate Speech Detection**: Content moderation at scale
- **2022 - Grab - Graph for Fraud**: Graph ML for fraud
