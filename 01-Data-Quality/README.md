# Data Quality

Papers and resources on data ingestion, validation, monitoring, and quality assurance for ML systems.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2016 | Airbnb | Reliable and Scalable Data Ingestion | Data pipeline reliability |
| 2017 | Uber | Monitoring Data Quality at Scale | Statistical monitoring |
| 2017 | Google | Data Management Challenges in Production ML | Problem taxonomy |
| 2018 | Amazon | Automating Large-Scale Data Quality Verification | Automated validation |
| 2019 | Gojek | Meet Hodor — Upstream Data Quality Tool | Upstream validation |
| 2019 | Google | [Data Validation for Machine Learning](./2019-Google-DataValidation-ML.md) | TFDV framework |
| 2020 | Netflix | Data Quality for Netflix Personalization | Streaming validation |
| 2020 | Facebook | Certainty Estimation of Human Decisions | Human labeling quality |

## Key Themes

1. **Validation Types**
   - Schema validation (types, constraints)
   - Statistical validation (distributions, drift)
   - Cross-dataset validation (train vs. serve)

2. **Common Issues**
   - Missing values and schema changes
   - Distribution shift over time
   - Training-serving skew
   - Silent data corruption

3. **Best Practices**
   - Automate validation in pipelines
   - Monitor data freshness and completeness
   - Track data lineage for debugging
   - Alert on anomalies before training

## Tools & Frameworks

- **TensorFlow Data Validation (TFDV)** - Google's validation library
- **Great Expectations** - Open source data validation
- **Deequ** - Amazon's data quality library for Spark
- **Pandera** - Python data validation for pandas
