# 2019-Gojek-Feast-OpenSourceFeatureStore

**Paper:** Introducing Feast: An Open Source Feature Store for Machine Learning
**Company:** Gojek / Google Cloud
**Year:** 2019
**Link:** [Blog Post](https://cloud.google.com/blog/products/ai-machine-learning/introducing-feast-an-open-source-feature-store-for-machine-learning)

---

## Summary

Feast is an open-source feature store that addresses the gap between data engineering and ML modeling. It provides a centralized system for feature storage, serving, and discovery, ensuring consistency between training and serving environments.

---

## Key Topics

### 1. The Feature Store Problem
- **Training-serving skew**
  - Features computed differently in training vs. inference
  - Subtle bugs cause model performance degradation
  - Hard to detect: model "works" but poorly
- **Feature recomputation**
  - Same features rebuilt by different teams
  - Wasted engineering effort
  - Inconsistent implementations
- **Point-in-time correctness**
  - Training features must reflect what was known at prediction time
  - Data leakage if using future information
  - Complex to implement correctly

### 2. Feast Architecture
- **Feature ingestion**
  - Batch: Apache Beam jobs from data warehouse
  - Streaming: Apache Kafka for real-time updates
  - Schema validation and data quality checks
- **Feature storage**
  - Historical store: BigQuery for training data
  - Online store: Redis/Bigtable for low-latency serving
  - Same features, different serving patterns
- **Feature retrieval**
  - Python SDK for training (batch)
  - gRPC/REST API for serving (online)
  - Consistent feature definitions

### 3. Feature Definitions
- **Feature sets**
  - Grouped features with common entity and timestamp
  - Versioned and immutable
  - Metadata: owners, descriptions, data types
- **Entities**
  - Primary keys for feature lookup
  - Examples: user_id, driver_id, order_id
  - Support for composite keys
- **Data types**
  - Primitives: int, float, string, bytes
  - Complex: lists, maps
  - Timestamp handling for point-in-time joins

### 4. Feature Serving
- **Online serving**
  - Low latency (<10ms p99)
  - Key-value lookup by entity
  - Latest feature values only
- **Historical serving**
  - Point-in-time joins for training
  - Handles late-arriving data
  - Parallel processing for large datasets
- **Feature references**
  - `project/feature_set:feature_name`
  - Unambiguous lookup across teams

---

## System Flow Diagram

```
                         Feast Feature Store Architecture
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│                           DATA SOURCES                                     │
│    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐              │
│    │   Data       │    │   Streaming  │    │   Real-time  │              │
│    │   Warehouse  │    │   (Kafka)    │    │   Services   │              │
│    └──────┬───────┘    └──────┬───────┘    └──────┬───────┘              │
│           │                   │                   │                       │
│           ▼                   ▼                   ▼                       │
│    ┌─────────────────────────────────────────────────────┐               │
│    │                 INGESTION LAYER                      │               │
│    │  ┌─────────────────┐    ┌─────────────────┐         │               │
│    │  │  Apache Beam    │    │  Streaming      │         │               │
│    │  │  (Batch Jobs)   │    │  Processor      │         │               │
│    │  └────────┬────────┘    └────────┬────────┘         │               │
│    │           │                      │                   │               │
│    │           │  Schema Validation   │                   │               │
│    │           │  Data Quality        │                   │               │
│    └───────────┼──────────────────────┼───────────────────┘               │
│                │                      │                                   │
│                ▼                      ▼                                   │
│    ┌─────────────────────────────────────────────────────┐               │
│    │                  STORAGE LAYER                       │               │
│    │                                                      │               │
│    │  ┌─────────────────┐    ┌─────────────────┐         │               │
│    │  │  OFFLINE STORE  │    │  ONLINE STORE   │         │               │
│    │  │  (BigQuery)     │    │  (Redis/BT)     │         │               │
│    │  │                 │    │                 │         │               │
│    │  │  - Historical   │    │  - Latest       │         │               │
│    │  │  - Training     │    │  - Low latency  │         │               │
│    │  │  - Point-in-time│    │  - Real-time    │         │               │
│    │  └────────┬────────┘    └────────┬────────┘         │               │
│    └───────────┼──────────────────────┼───────────────────┘               │
│                │                      │                                   │
│                ▼                      ▼                                   │
│    ┌─────────────────────────────────────────────────────┐               │
│    │                  SERVING LAYER                       │               │
│    │                                                      │               │
│    │  ┌─────────────────┐    ┌─────────────────┐         │               │
│    │  │  Python SDK     │    │  gRPC/REST API  │         │               │
│    │  │  (Training)     │    │  (Inference)    │         │               │
│    │  └────────┬────────┘    └────────┬────────┘         │               │
│    └───────────┼──────────────────────┼───────────────────┘               │
│                │                      │                                   │
│                ▼                      ▼                                   │
│    ┌─────────────────┐    ┌─────────────────┐                            │
│    │  ML Training    │    │  ML Serving     │                            │
│    │  Pipeline       │    │  (Real-time)    │                            │
│    └─────────────────┘    └─────────────────┘                            │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Point-in-Time Join Visualization

```
Entity Timeline with Feature Values
═══════════════════════════════════

Entity: user_123

Feature: purchase_count_7d

   ──────┬────────┬────────┬────────┬────────►  Time
         │        │        │        │
         │        │        │        │
    value=5   value=7   value=3   value=8

    Jan 1    Jan 8    Jan 15   Jan 22


Training Labels (prediction events):
         ★                    ★
    Jan 10               Jan 20


Point-in-Time Join Result:
─────────────────────────────
│ event_ts │ feature_value │
│──────────┼───────────────│
│  Jan 10  │      7        │  ← Uses Jan 8 value (latest before event)
│  Jan 20  │      3        │  ← Uses Jan 15 value (latest before event)
─────────────────────────────

❌ WRONG: Using Jan 22 value=8 for Jan 20 event (data leakage!)
✓ CORRECT: Using Jan 15 value=3 for Jan 20 event
```

---

## Critical Assumptions

1. **Features are keyed by entities**
   - Works well for user/item features
   - Complex for cross-entity features (user-item interactions)

2. **Latest value is sufficient for online serving**
   - Historical values in online store add complexity
   - May need time-windowed features separately

3. **Batch ingestion handles most features**
   - Real-time features need streaming infrastructure
   - Not all organizations have Kafka setup

4. **Schema stability**
   - Feature schemas should be stable
   - Breaking changes require versioning

---

## Lessons Learned

### For Practitioners

1. **Start with the training-serving skew problem**
   - This is the #1 source of ML bugs
   - Feature store solves it systematically

2. **Separate online vs. offline stores**
   - Different access patterns, different optimizations
   - Don't try to serve training data online

3. **Point-in-time correctness is hard**
   - Easy to leak future data accidentally
   - Feature store enforces it automatically

4. **Feature discovery enables reuse**
   - Central catalog with metadata
   - Teams can build on each other's work

5. **Consider build vs. buy**
   - Feast is open source but needs expertise
   - Managed options: Tecton, Databricks, SageMaker

---

## Related Papers

- **2018 - Uber - Michelangelo Palette**: Feature platform at Uber
- **2020 - DoorDash - Gigascale Feature Store**: Redis-based serving
- **2022 - LinkedIn - Feathr**: LinkedIn's feature store open-sourced
- **2022 - Netflix - Evolution of ML Fact Store**: Netflix's approach
