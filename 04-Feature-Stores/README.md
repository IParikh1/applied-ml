# Feature Stores

Papers and resources on feature engineering, feature stores, and ML data infrastructure.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2016 | Netflix | Distributed Time Travel for Feature Generation | Point-in-time correctness |
| 2017 | LinkedIn | Building the Activity Graph (Part 2) | Graph features |
| 2018 | Airbnb | Zipline: ML Data Management Platform | Feature platform |
| 2019 | Gojek | [Introducing Feast](./2019-Gojek-Feast-OpenSourceFeatureStore.md) | Open-source feature store |
| 2019 | Uber | Michelangelo Palette | Uber's feature platform |
| 2020 | DoorDash | Gigascale ML Feature Store with Redis | Real-time serving |
| 2021 | DoorDash | Building Riviera: Real-Time Feature Engineering | Real-time features |
| 2021 | Lyft | ML Feature Serving Infrastructure | Serving architecture |
| 2022 | LinkedIn | Open Sourcing Feathr | LinkedIn's feature store |
| 2022 | Netflix | Evolution of ML Fact Store | Netflix's approach |
| 2023 | Constructor | Feature Store Design at Constructor | E-commerce features |

## Key Themes

1. **Core Problems Solved**
   - Training-serving skew (same features in both)
   - Point-in-time correctness (no data leakage)
   - Feature reuse across teams
   - Feature discovery and documentation

2. **Architecture Components**
   - Offline store (for training)
   - Online store (for serving)
   - Feature registry (metadata)
   - Ingestion pipelines (batch + stream)

3. **Storage Technologies**
   - Offline: BigQuery, Hive, S3/Parquet
   - Online: Redis, DynamoDB, Cassandra
   - Hybrid: Feast, Tecton, Feathr

4. **Feature Types**
   - Batch features (computed periodically)
   - Real-time features (computed on request)
   - Streaming features (updated continuously)

## Feature Store Architecture

```
Data Sources → Ingestion → Storage → Serving
  (Kafka,      (Spark,     (Online +   (REST API,
   Hive)       Flink)      Offline)     Python SDK)
```

## Build vs. Buy

| Option | Pros | Cons |
|--------|------|------|
| Feast (OSS) | Free, flexible | Requires expertise |
| Tecton | Managed, mature | Cost |
| Databricks | Integrated with lakehouse | Vendor lock-in |
| Custom | Tailored to needs | Maintenance burden |
