# 2019-Google-DataValidation-ML

**Paper:** Data Validation for Machine Learning
**Company:** Google
**Year:** 2019
**Link:** [Paper](https://research.google/pubs/pub47967/)

---

## Summary

Google's approach to automated data validation in ML pipelines using TensorFlow Data Validation (TFDV). The paper addresses the critical but often overlooked problem of catching data issues before they corrupt models.

---

## Key Topics

### 1. The Data Validation Problem
- **Data is the #1 source of ML failures**
  - Upstream pipeline changes
  - Schema drift over time
  - Missing or corrupted values
  - Distribution shifts
- **Silent failures are dangerous**
  - Model trains successfully but performs poorly
  - Issues may not surface for weeks
  - Hard to debug after the fact
- **Scale challenges**
  - Billions of training examples
  - Thousands of features
  - Can't manually inspect data

### 2. Validation Types
- **Schema validation**
  - Expected features and types
  - Value constraints (ranges, sets)
  - Required vs. optional features
- **Statistical validation**
  - Distribution comparisons
  - Anomaly detection
  - Drift measurement
- **Cross-dataset validation**
  - Training vs. serving data
  - Current vs. historical data
  - Expected relationships

### 3. Schema Inference
- **Automatic schema generation**
  - Analyze data to infer schema
  - Feature types and domains
  - Statistical properties
- **Schema evolution**
  - Track schema changes over time
  - Controlled updates
  - Backward compatibility

### 4. Anomaly Detection
- **Feature-level anomalies**
  - Missing features
  - Type mismatches
  - Out-of-range values
- **Dataset-level anomalies**
  - Size changes
  - Label distribution shifts
  - Feature correlation changes
- **Drift detection**
  - Training-serving skew
  - Temporal drift
  - Seasonal variations

---

## System Flow Diagram

```
                    Data Validation Pipeline
┌────────────────────────────────────────────────────────────────────┐
│                                                                    │
│                         DATA SOURCES                               │
│    ┌─────────────┐   ┌─────────────┐   ┌─────────────┐           │
│    │  Training   │   │  Serving    │   │  Historical │           │
│    │  Data       │   │  Data       │   │  Data       │           │
│    └──────┬──────┘   └──────┬──────┘   └──────┬──────┘           │
│           │                 │                 │                   │
│           └─────────────────┼─────────────────┘                   │
│                             │                                     │
│                             ▼                                     │
│    ┌──────────────────────────────────────────────────────────┐  │
│    │              STATISTICS GENERATION                        │  │
│    │                                                           │  │
│    │  ┌─────────────────────────────────────────────────┐     │  │
│    │  │  For each feature:                               │     │  │
│    │  │  - Count, missing count                          │     │  │
│    │  │  - Mean, stddev, min, max (numeric)             │     │  │
│    │  │  - Top values, unique count (categorical)        │     │  │
│    │  │  - Histogram/distribution                        │     │  │
│    │  └─────────────────────────────────────────────────┘     │  │
│    └────────────────────────────┬─────────────────────────────┘  │
│                                 │                                 │
│                                 ▼                                 │
│    ┌──────────────────────────────────────────────────────────┐  │
│    │              SCHEMA INFERENCE/VALIDATION                  │  │
│    │                                                           │  │
│    │  ┌─────────────────────────────────────────────────┐     │  │
│    │  │  Schema:                                         │     │  │
│    │  │  ┌────────────────────────────────────────┐     │     │  │
│    │  │  │ feature: "user_age"                    │     │     │  │
│    │  │  │   type: INT                            │     │     │  │
│    │  │  │   min: 0                               │     │     │  │
│    │  │  │   max: 120                             │     │     │  │
│    │  │  │   presence: REQUIRED                   │     │     │  │
│    │  │  ├────────────────────────────────────────┤     │     │  │
│    │  │  │ feature: "country"                     │     │     │  │
│    │  │  │   type: STRING                         │     │     │  │
│    │  │  │   domain: ["US", "UK", "CA", ...]     │     │     │  │
│    │  │  └────────────────────────────────────────┘     │     │  │
│    │  └─────────────────────────────────────────────────┘     │  │
│    └────────────────────────────┬─────────────────────────────┘  │
│                                 │                                 │
│                                 ▼                                 │
│    ┌──────────────────────────────────────────────────────────┐  │
│    │                 ANOMALY DETECTION                         │  │
│    │                                                           │  │
│    │  ┌─────────────────────────────────────────────────┐     │  │
│    │  │  Checks:                                         │     │  │
│    │  │  ✗ Feature "user_age" has 5% missing (was 0.1%) │     │  │
│    │  │  ✓ Feature "country" domain unchanged           │     │  │
│    │  │  ⚠ Feature "clicks" mean shifted 20%            │     │  │
│    │  │  ✗ Feature "price" has negative values          │     │  │
│    │  └─────────────────────────────────────────────────┘     │  │
│    └────────────────────────────┬─────────────────────────────┘  │
│                                 │                                 │
│                                 ▼                                 │
│    ┌──────────────────────────────────────────────────────────┐  │
│    │                    DRIFT DETECTION                        │  │
│    │                                                           │  │
│    │  Training Data          Serving Data                      │  │
│    │  ┌──────────────┐       ┌──────────────┐                 │  │
│    │  │ ▓▓▓▓▓▓▓▓░░░░ │  vs   │ ▓▓▓▓░░░░░░░░ │                 │  │
│    │  │ Distribution │       │ Distribution │                 │  │
│    │  └──────────────┘       └──────────────┘                 │  │
│    │                                                           │  │
│    │  L-infinity distance: 0.15 > threshold 0.1               │  │
│    │  ⚠ DRIFT DETECTED                                        │  │
│    └────────────────────────────┬─────────────────────────────┘  │
│                                 │                                 │
│                                 ▼                                 │
│    ┌──────────────────────────────────────────────────────────┐  │
│    │                    DECISION                               │  │
│    │                                                           │  │
│    │  Anomalies Found?                                        │  │
│    │       │                                                   │  │
│    │       ├── Critical → BLOCK training, alert team          │  │
│    │       ├── Warning  → Log, continue with caution          │  │
│    │       └── None     → Proceed with training               │  │
│    │                                                           │  │
│    └──────────────────────────────────────────────────────────┘  │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## Anomaly Types Visualization

```
                    Common Data Anomalies
═══════════════════════════════════════════════════════

1. MISSING VALUES SPIKE
   ─────────────────────
   Normal:    ██████████████████████████ 99.9%
   Anomaly:   █████████████████░░░░░░░░░ 75%

   Cause: Upstream data pipeline failure

2. DISTRIBUTION SHIFT
   ─────────────────────
   Training:  ▁▂▄▆█▆▄▂▁  (normal distribution)
   Serving:   █▇▅▃▁▁▁▁▁  (left-skewed)

   Cause: User behavior change, seasonal effect

3. NEW CATEGORICAL VALUES
   ─────────────────────
   Training domain: {A, B, C, D}
   Serving data:    {A, B, C, D, E, F}  ← NEW

   Cause: New product categories, schema evolution

4. TYPE MISMATCH
   ─────────────────────
   Expected: INT
   Actual:   STRING ("123", "N/A", "unknown")

   Cause: Upstream format change

5. FEATURE CORRELATION BREAK
   ─────────────────────
   Historical: price ↔ quantity (correlation: -0.7)
   Current:    price ↔ quantity (correlation: -0.2)

   Cause: Pricing strategy change

6. LABEL IMBALANCE SHIFT
   ─────────────────────
   Training: Positive 5%, Negative 95%
   Serving:  Positive 15%, Negative 85%  ← 3x shift

   Cause: Fraud surge, market change
```

---

## Critical Assumptions

1. **Schema captures data intent**
   - Assumes schema accurately represents valid data
   - Edge cases may be incorrectly flagged
   - Requires careful schema design

2. **Statistical stability expected**
   - Assumes data distributions are relatively stable
   - May flag legitimate changes as anomalies
   - Need to tune thresholds

3. **Training data is representative**
   - Uses training data as baseline
   - If training data is biased, validation inherits bias
   - Doesn't catch systematic issues in training

4. **Anomalies are detectable**
   - Some corruptions are subtle
   - May miss semantic errors (valid type, wrong meaning)
   - Can't replace domain expertise

---

## Lessons Learned

### For Practitioners

1. **Validate early and often**
   - Check data before training
   - Check data before serving
   - Automate validation in pipelines

2. **Start with schema validation**
   - Catches obvious errors quickly
   - Low false positive rate
   - Foundation for more sophisticated checks

3. **Statistical validation finds subtle issues**
   - Distribution shifts
   - Correlation changes
   - Requires baseline comparison

4. **Training-serving skew is common**
   - Different code paths
   - Different data freshness
   - Must compare systematically

5. **Tune thresholds for your domain**
   - Too sensitive = alert fatigue
   - Too lenient = missed issues
   - Start strict, relax based on experience

6. **Document schema decisions**
   - Why is this range valid?
   - What caused this constraint?
   - Future-you will thank present-you

---

## Related Papers

- **2017 - Google - Data Management Challenges**: Overview of ML data issues
- **2018 - Amazon - Automating Data Quality**: Automated verification at scale
- **2020 - Netflix - Data Quality for Personalization**: Streaming data validation
