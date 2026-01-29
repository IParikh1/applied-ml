# 2018-Airbnb-DeepLearning-SearchRanking

**Paper:** Applying Deep Learning To Airbnb Search
**Company:** Airbnb
**Year:** 2018
**Link:** [Paper](https://arxiv.org/abs/1810.09591)

---

## Summary

This paper describes Airbnb's journey from gradient boosted decision trees to deep learning for search ranking. It provides practical lessons on transitioning to neural networks in a production system with two-sided marketplace dynamics.

---

## Key Topics

### 1. Problem Context
- **Two-sided marketplace**
  - Guests search for listings
  - Hosts accept or reject booking requests
  - Must optimize for both sides
- **Booking as success metric**
  - Not just clicks (engagement)
  - Actual completed bookings matter
  - Includes guest request + host acceptance
- **Cold start challenges**
  - New listings have no history
  - New users have no preferences
  - Seasonality affects all listings

### 2. Evolution from GBDT to DNN
- **Starting point: GBDT**
  - XGBoost with hand-engineered features
  - ~100 features, interpretable
  - Strong baseline, hard to beat
- **First DNN attempt (failed)**
  - Direct feature replacement
  - Worse offline metrics
  - Overfit to training data
- **Successful DNN approach**
  - Added capacity carefully
  - Better regularization
  - New features enabled by NN

### 3. Model Architecture
- **Input features**
  - Listing features: price, location, amenities
  - User features: previous searches, bookings
  - Query features: dates, guests, location
  - Context: device, time of day
- **Embedding layers**
  - Categorical features → dense embeddings
  - Shared embeddings across feature types
  - Dimension tuning per feature cardinality
- **Hidden layers**
  - 2-3 fully connected layers
  - ReLU activations
  - Batch normalization
  - Dropout for regularization
- **Output layer**
  - Binary classification: book or not
  - Probability calibrated for ranking

### 4. Feature Engineering for DNNs
- **Price features**
  - Raw price (normalized)
  - Price vs. market average
  - Price vs. user's historical range
  - Enables non-linear price sensitivity
- **Location features**
  - Distance to search center
  - Neighborhood embeddings
  - Geographic hierarchies
- **Interaction features**
  - User-listing affinity scores
  - Past engagement with similar listings
  - Host response rate to similar guests

### 5. Training Infrastructure
- **Data pipeline**
  - Logged impressions and outcomes
  - Negative sampling from non-booked listings
  - Careful handling of position bias
- **Offline evaluation**
  - NDCG, booking probability
  - Simulated A/B test (replay)
  - Offline-online correlation monitoring
- **Online A/B testing**
  - Primary metric: bookings
  - Secondary: guest satisfaction, host acceptance
  - Statistical significance requirements

---

## System Flow Diagram

```
                    Airbnb Search Ranking Pipeline
┌───────────────────────────────────────────────────────────────────────┐
│                                                                       │
│                         SEARCH REQUEST                                │
│    ┌─────────────────────────────────────────────────────────────┐   │
│    │  Query: Location, Dates, Guests, Filters                    │   │
│    │  User: ID, History, Preferences                             │   │
│    │  Context: Device, Time, Session                             │   │
│    └─────────────────────────────┬───────────────────────────────┘   │
│                                  │                                    │
│                                  ▼                                    │
│    ┌─────────────────────────────────────────────────────────────┐   │
│    │               CANDIDATE RETRIEVAL                            │   │
│    │  - Geographic filtering (search area)                       │   │
│    │  - Availability filtering (dates)                           │   │
│    │  - Basic eligibility (instant book, etc.)                   │   │
│    │  → Thousands of candidates                                   │   │
│    └─────────────────────────────┬───────────────────────────────┘   │
│                                  │                                    │
│                                  ▼                                    │
│    ┌─────────────────────────────────────────────────────────────┐   │
│    │                 FEATURE EXTRACTION                           │   │
│    │                                                              │   │
│    │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │   │
│    │  │   Listing    │  │    User      │  │  Query       │      │   │
│    │  │   Features   │  │   Features   │  │  Features    │      │   │
│    │  │              │  │              │  │              │      │   │
│    │  │ - Price      │  │ - History    │  │ - Location   │      │   │
│    │  │ - Location   │  │ - Bookings   │  │ - Dates      │      │   │
│    │  │ - Amenities  │  │ - Preferences│  │ - Guests     │      │   │
│    │  │ - Reviews    │  │ - Device     │  │ - Filters    │      │   │
│    │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │   │
│    └─────────┼─────────────────┼─────────────────┼────────────────┘   │
│              │                 │                 │                    │
│              ▼                 ▼                 ▼                    │
│    ┌─────────────────────────────────────────────────────────────┐   │
│    │                    DNN RANKING MODEL                         │   │
│    │                                                              │   │
│    │  ┌─────────────────────────────────────────────────────┐   │   │
│    │  │              EMBEDDING LAYERS                        │   │   │
│    │  │  Categorical → Dense Vectors (dim 8-64)             │   │   │
│    │  └─────────────────────────┬───────────────────────────┘   │   │
│    │                            │                                │   │
│    │  ┌─────────────────────────▼───────────────────────────┐   │   │
│    │  │              CONCATENATION                           │   │   │
│    │  │  Embeddings + Numerical Features                     │   │   │
│    │  └─────────────────────────┬───────────────────────────┘   │   │
│    │                            │                                │   │
│    │  ┌─────────────────────────▼───────────────────────────┐   │   │
│    │  │              HIDDEN LAYERS                           │   │   │
│    │  │  FC(256) → BN → ReLU → Dropout                      │   │   │
│    │  │  FC(128) → BN → ReLU → Dropout                      │   │   │
│    │  │  FC(64)  → BN → ReLU → Dropout                      │   │   │
│    │  └─────────────────────────┬───────────────────────────┘   │   │
│    │                            │                                │   │
│    │  ┌─────────────────────────▼───────────────────────────┐   │   │
│    │  │              OUTPUT LAYER                            │   │   │
│    │  │  Sigmoid → P(booking)                               │   │   │
│    │  └─────────────────────────┬───────────────────────────┘   │   │
│    └────────────────────────────┼────────────────────────────────┘   │
│                                 │                                    │
│                                 ▼                                    │
│    ┌─────────────────────────────────────────────────────────────┐   │
│    │                    POST-PROCESSING                           │   │
│    │  - Diversity injection (location, price range)              │   │
│    │  - Business rules (superhost boost, etc.)                   │   │
│    │  - Position allocation                                       │   │
│    └─────────────────────────────┬───────────────────────────────┘   │
│                                  │                                    │
│                                  ▼                                    │
│                          RANKED RESULTS                              │
│                     (Top 20 listings shown)                          │
│                                                                       │
└───────────────────────────────────────────────────────────────────────┘
```

---

## Marketplace Dynamics Diagram

```
             Two-Sided Marketplace Optimization
═══════════════════════════════════════════════════════

                    SEARCH RANKING
                         │
          ┌──────────────┴──────────────┐
          ▼                             ▼
    ┌───────────┐                 ┌───────────┐
    │   GUEST   │                 │   HOST    │
    │           │                 │           │
    │ Wants:    │                 │ Wants:    │
    │ - Good    │                 │ - Quality │
    │   match   │  ──────────►    │   guests  │
    │ - Fair    │  Booking        │ - Fair    │
    │   price   │  Request        │   price   │
    │ - Trust   │                 │ - Trust   │
    └─────┬─────┘                 └─────┬─────┘
          │                             │
          │                             │
          │    SUCCESSFUL BOOKING       │
          │         (Goal)              │
          │           │                 │
          └─────────► ◆ ◄───────────────┘
                      │
                      ▼
              ┌───────────────┐
              │   METRICS     │
              │               │
              │ - Booking     │
              │   rate        │
              │ - Guest       │
              │   satisfaction│
              │ - Host        │
              │   acceptance  │
              │ - LTV         │
              └───────────────┘

Key Insight: Ranking must satisfy BOTH sides
- High guest click rate but low host acceptance = poor ranking
- Must predict full booking funnel, not just clicks
```

---

## Critical Assumptions

1. **Booking probability is learnable from features**
   - Assumes past behavior predicts future
   - May miss emerging preferences or trends

2. **Position bias can be corrected**
   - Higher positions get more clicks regardless of relevance
   - Need careful debiasing in training data

3. **Host acceptance is predictable**
   - Assumes hosts have consistent acceptance patterns
   - New hosts have unknown patterns

4. **Offline metrics correlate with online**
   - Must validate with A/B tests
   - Can have significant offline-online gaps

---

## Lessons Learned

### For Practitioners

1. **Don't underestimate GBDT baselines**
   - Well-tuned GBDT is hard to beat
   - DNNs need significant data and tuning

2. **Add capacity gradually**
   - Start simple, add layers carefully
   - Monitor for overfitting at each step

3. **Embeddings are powerful**
   - Categorical features benefit most from DNNs
   - Shared embeddings reduce parameters

4. **Feature engineering still matters**
   - Price relative to market > raw price
   - Domain knowledge in feature design

5. **Two-sided marketplaces need joint optimization**
   - Clicks alone mislead
   - Full funnel conversion matters

6. **Regularization is critical**
   - Dropout, batch norm, weight decay
   - DNNs overfit easily on tabular data

---

## Related Papers

- **2018 - Airbnb - Listing Embeddings**: Embedding-based recommendations
- **2019 - Airbnb - ML-Powered Experience Search**: Extension to experiences
- **2020 - Airbnb - Improving Deep Learning for Search**: Follow-up improvements
- **2020 - Airbnb - Managing Diversity**: Diversity in search results
