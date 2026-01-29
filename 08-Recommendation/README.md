# Recommendation Systems

Papers and resources on recommender systems, personalization, and content discovery.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2003 | Amazon | Item-to-Item Collaborative Filtering | Foundation of e-commerce recs |
| 2012 | Netflix | Beyond the 5 Stars (Part 1 & 2) | Personalization at scale |
| 2015 | Netflix | Learning a Personalized Homepage | Homepage optimization |
| 2016 | YouTube | [Deep Neural Networks for Recommendations](./2016-YouTube-DeepLearning-VideoRecommendations.md) | Two-stage architecture |
| 2017 | Pinterest | Pixie: Real-Time Recommendations | Graph-based at 3B+ items |
| 2017 | Netflix | Artwork Personalization | Visual personalization |
| 2018 | Uber Eats | Food Discovery: Recommending for Marketplace | Two-sided marketplace |
| 2019 | Alibaba | Behavior Sequence Transformer | Sequential modeling |
| 2019 | Spotify | Explore, Exploit, and Explain | Explainable bandits |
| 2020 | TikTok | How TikTok Recommends Videos #ForYou | Short-form video recs |
| 2020 | Spotify | For Your Ears Only: Personalizing Home | Audio personalization |
| 2022 | Netflix | RecSysOps: Operating Large-Scale RecSys | Production operations |
| 2022 | Pinterest | Realtime User Actions in Recommendation | Real-time signals |

## Key Themes

1. **Architecture Patterns**
   - Two-stage: Candidate generation → Ranking
   - Multi-task learning for multiple objectives
   - Real-time vs. batch personalization

2. **Algorithm Types**
   - Collaborative filtering (user-item interactions)
   - Content-based (item features)
   - Hybrid approaches
   - Sequential/session-based

3. **Challenges**
   - Cold start (new users/items)
   - Diversity vs. relevance trade-off
   - Position bias in training data
   - Real-time feature updates

4. **Evaluation**
   - Offline: NDCG, precision, recall
   - Online: A/B tests, engagement metrics
   - Business: Revenue, retention

## Common Architecture

```
User → Candidate Generation → Ranking → Re-ranking → Served Items
         (ANN retrieval)    (ML model)  (business rules)
```
