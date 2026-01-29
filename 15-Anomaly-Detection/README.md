# Anomaly Detection

Papers and resources on fraud detection, abuse prevention, and outlier identification.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2019 | Netflix | Detecting Performance Anomalies | Firmware monitoring |
| 2019 | LinkedIn | Isolation Forests for Abuse Detection | Unsupervised detection |
| 2020 | Ant Financial | Insurance Fraud Conspiracy | Graph-based fraud |
| 2020 | Facebook | AI for Hate Speech Detection (Parts 1-4) | Content moderation |
| 2020 | Stack Exchange | How Spam Protection Works | Community moderation |
| 2020 | Slack | Blocking Invite Spam with ML | Platform abuse |
| 2020 | Cloudflare | Bot Management with ML | Bot detection |
| 2021 | LinkedIn | Deep Learning for Abusive Sequences | Sequential abuse |
| 2022 | Uber | [Project RADAR](./2022-Uber-ProjectRADAR-FraudDetection.md) | Early fraud detection |
| 2022 | Grab | Graph for Fraud Detection | Graph ML for fraud |
| 2022 | Netflix | ML for Fraud Detection in Streaming | Account sharing |
| 2022 | Cloudflare | Evolving ML to Stop Mobile Bots | Mobile bot detection |

## Key Themes

1. **Detection Approaches**
   - Rule-based (known patterns)
   - Supervised ML (labeled fraud)
   - Unsupervised (anomaly detection)
   - Graph-based (fraud rings)

2. **Feature Types**
   - Behavioral features (velocity, patterns)
   - Device/session features (fingerprinting)
   - Network features (graph connectivity)
   - Temporal features (time patterns)

3. **Challenges**
   - Class imbalance (rare fraud)
   - Adversarial adaptation (cat and mouse)
   - Real-time requirements (block before damage)
   - False positive costs (user friction)

4. **Human-in-the-Loop**
   - Expert review queues
   - Active learning
   - Continuous model updates
   - Pattern mining for new rules

## Detection Architecture

```
Event → Feature Engineering → ML Scoring → Decision
            ↓                    ↓            ↓
        Behavioral         Rules + ML    Block/Review/Allow
        Graph              Ensemble
        Temporal
```

## Metrics Trade-offs

| Metric | Optimizing For | Trade-off |
|--------|---------------|-----------|
| Precision | Fewer false positives | May miss fraud |
| Recall | Catch more fraud | More false positives |
| F1 | Balance | Ignores cost asymmetry |
| $ Saved | Business value | Harder to compute |

Always consider dollar-weighted metrics for fraud.
