# Search & Ranking

Papers and resources on learning-to-rank, search systems, and result ranking.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2016 | Amazon | The Joy of Ranking Products | E-commerce search fundamentals |
| 2016 | Yahoo | Ranking Relevance in Yahoo Search | Web search ranking |
| 2016 | LinkedIn | Learning to Rank Personalized Search Results | Personalized search |
| 2017 | DoorDash | Powering Search & Recommendations | Marketplace search |
| 2018 | Airbnb | [Applying Deep Learning to Search](./2018-Airbnb-DeepLearning-SearchRanking.md) | Deep learning for ranking |
| 2018 | Uber Eats | Query Understanding Engine | Food search |
| 2019 | Google | Understanding Searches Better (BERT) | Semantic understanding |
| 2019 | Amazon | Semantic Product Search | Product embeddings |
| 2020 | Airbnb | Managing Diversity in Search | Result diversity |
| 2020 | Facebook | Embedding-based Retrieval in Search | Social graph search |
| 2020 | LinkedIn | GDMix: Deep Ranking Personalization | Personalization framework |
| 2021 | Amazon | QUEEN: Neural Query Rewriting | Query expansion |
| 2022 | DoorDash | 3 Changes to Expand Product Search | Multi-vertical search |
| 2022 | Airbnb | Learning To Rank Diversely | Diversity optimization |

## Key Themes

1. **Search Pipeline**
   - Query understanding (intent, entities)
   - Retrieval (candidate generation)
   - Ranking (ML-based scoring)
   - Re-ranking (business rules, diversity)

2. **Learning-to-Rank Methods**
   - Pointwise (predict relevance score)
   - Pairwise (predict relative order)
   - Listwise (optimize list metrics)

3. **Key Features**
   - Query features (terms, intent, history)
   - Document features (content, quality, freshness)
   - Query-document features (match scores, BM25)
   - User features (personalization signals)

4. **Evaluation Metrics**
   - NDCG (Normalized Discounted Cumulative Gain)
   - MRR (Mean Reciprocal Rank)
   - MAP (Mean Average Precision)
   - Business: Click-through rate, conversions

## Search Architecture

```
Query → Query Understanding → Retrieval → Ranking → Results
           (NER, intent)    (BM25, ANN)  (LTR model)
```

## Relevance vs. Engagement

| Metric | Measures | Risk |
|--------|----------|------|
| Relevance | Query-result match | May not engage users |
| Engagement | Clicks, time | Clickbait, filter bubbles |
| Business | Conversions, revenue | May sacrifice UX |

Balance all three for sustainable search quality.
