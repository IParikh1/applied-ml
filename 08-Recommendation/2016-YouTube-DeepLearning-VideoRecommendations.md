# 2016-YouTube-DeepLearning-VideoRecommendations

**Paper:** Deep Neural Networks for YouTube Recommendations
**Company:** YouTube/Google
**Year:** 2016
**Link:** [Paper](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45530.pdf)

---

## Summary

This seminal paper describes YouTube's recommendation system that serves billions of users. It introduces the two-stage architecture (candidate generation + ranking) that became the industry standard for large-scale recommendations.

---

## Key Topics

### 1. System Architecture
- **Two-stage funnel approach**
  - Stage 1: Candidate generation (millions → hundreds)
  - Stage 2: Ranking (hundreds → dozens for display)
  - Reason: Computational efficiency at billion-scale
- **Heterogeneous signals**
  - Watch history, search history, demographics
  - Contextual features (time of day, device)

### 2. Candidate Generation
- **Deep neural network as a classifier**
  - Predict next video watch from corpus
  - Softmax over millions of classes (videos)
  - Use negative sampling for training efficiency
- **Embedding representation**
  - Video embeddings learned jointly
  - User represented by aggregating watch history embeddings
  - Average pooling over variable-length sequences
- **Training data construction**
  - Use all watch events (not just likes)
  - Predict held-out watch from history
  - Asymmetric consumption: users watch many videos

### 3. Ranking Network
- **Feature engineering focus**
  - Hundreds of features per candidate
  - Video features: impressions, watches, time since upload
  - User-video interaction: previous watches, topic overlap
- **Expected watch time prediction**
  - Weighted logistic regression (watch time as weight)
  - Optimizes for engagement, not just clicks
- **Feature transformations**
  - Continuous features: normalized, powers, buckets
  - Categorical: embeddings shared across features

### 4. Production Challenges
- **Example age feature**
  - Training data is historical, but users want fresh content
  - Add "example age" feature (time since event)
  - At serving time, set to zero or small value
- **Surrogate problem**
  - Can't directly optimize business metrics
  - Train on watches as proxy for user satisfaction
- **Freshness vs. relevance**
  - Viral content needs fast promotion
  - Balance exploration of new videos

---

## System Flow Diagram

```
                    YouTube Recommendation Pipeline
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│   Video Corpus        User History          Context                 │
│   (Millions)          (Watches, Search)     (Device, Time)          │
│       │                    │                    │                   │
│       ▼                    ▼                    ▼                   │
│  ┌─────────────────────────────────────────────────────────┐       │
│  │              CANDIDATE GENERATION                        │       │
│  │  ┌─────────┐    ┌──────────────┐    ┌─────────┐        │       │
│  │  │ Video   │    │ User Watch   │    │ Search  │        │       │
│  │  │Embeddings│   │ History Avg  │    │ Tokens  │        │       │
│  │  └────┬────┘    └──────┬───────┘    └────┬────┘        │       │
│  │       │                │                 │              │       │
│  │       └────────────────┼─────────────────┘              │       │
│  │                        ▼                                │       │
│  │              ┌─────────────────┐                        │       │
│  │              │  Deep NN Layers │                        │       │
│  │              │  (ReLU, 3 layers)│                       │       │
│  │              └────────┬────────┘                        │       │
│  │                       ▼                                 │       │
│  │              ┌─────────────────┐                        │       │
│  │              │   Softmax       │                        │       │
│  │              │ (Millions of    │                        │       │
│  │              │  video classes) │                        │       │
│  │              └────────┬────────┘                        │       │
│  └───────────────────────┼─────────────────────────────────┘       │
│                          │                                          │
│                          ▼                                          │
│                 Hundreds of Candidates                              │
│                          │                                          │
│                          ▼                                          │
│  ┌─────────────────────────────────────────────────────────┐       │
│  │                    RANKING                               │       │
│  │  ┌──────────────────────────────────────────────┐       │       │
│  │  │ Feature Engineering:                          │       │       │
│  │  │ - Video: impressions, watches, freshness     │       │       │
│  │  │ - User: demographics, history summary        │       │       │
│  │  │ - User×Video: topic match, channel affinity  │       │       │
│  │  └──────────────────────┬───────────────────────┘       │       │
│  │                         ▼                                │       │
│  │              ┌─────────────────┐                        │       │
│  │              │ Weighted LR     │                        │       │
│  │              │ (Watch Time)    │                        │       │
│  │              └────────┬────────┘                        │       │
│  └───────────────────────┼─────────────────────────────────┘       │
│                          ▼                                          │
│                  Final Ranked List                                  │
│                  (Dozens of videos)                                 │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Critical Assumptions

1. **Watch time correlates with satisfaction**
   - Users don't always watch what they'd rate highly
   - Clickbait can increase clicks but reduce satisfaction

2. **Historical data represents future preferences**
   - User interests evolve over time
   - Training on old data may miss trends

3. **Embedding averaging captures user intent**
   - Order of watches may matter (sequence modeling could help)
   - Attention mechanisms could weight important watches

4. **Example age corrects for data staleness**
   - Assumes linear relationship between age and relevance
   - May not capture viral dynamics well

---

## Lessons Learned

### For Practitioners

1. **Two-stage architecture is the standard**
   - Candidate generation for recall at scale
   - Ranking for precision with more features
   - Easier to iterate each stage independently

2. **Example age is crucial**
   - Training data is old, but users want fresh content
   - Simple feature can correct for temporal bias

3. **Optimize for business metrics, not proxies**
   - Watch time > clicks for user satisfaction
   - Think about what behavior indicates value

4. **Feature engineering still matters in deep learning**
   - Hundreds of features in ranking model
   - Domain expertise in feature design pays off

5. **Scale requires approximations**
   - Softmax over millions = negative sampling
   - ANN for nearest neighbor retrieval

---

## Related Papers

- **2019 - Alibaba - Behavior Sequence Transformer**: Adds attention for sequence modeling
- **2020 - Google - Mixed Negative Sampling**: Improved negative sampling strategies
- **2021 - ByteDance - Deep Retrieval**: End-to-end learnable retrieval
