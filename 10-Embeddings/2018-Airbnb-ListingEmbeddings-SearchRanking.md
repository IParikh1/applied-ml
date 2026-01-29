# 2018-Airbnb-ListingEmbeddings-SearchRanking

**Paper:** Listing Embeddings for Similar Listing Recommendations and Real-Time Personalization in Search
**Company:** Airbnb
**Year:** 2018
**Link:** [Paper](https://www.kdd.org/kdd2018/accepted-papers/view/real-time-personalization-using-embeddings-for-search-ranking-at-airbnb)

---

## Summary

Airbnb's approach to learning listing and user embeddings for recommendations and search personalization. The paper introduces techniques for learning from user sessions and handling the unique challenges of booking-based conversions.

---

## Key Topics

### 1. Embedding Learning Motivation
- **Cold start problem**
  - New listings have no interaction history
  - New users have no booking history
  - Need to generalize from similar items/users
- **Real-time personalization**
  - User preferences change during session
  - Can't wait for batch processing
  - Embeddings enable instant similarity
- **Marketplace dynamics**
  - Limited inventory (unique listings)
  - Bookings are rare events
  - Geography matters significantly

### 2. Listing Embeddings
- **Training data: Click sessions**
  - Sequence of listings viewed in a session
  - Skip-gram style objective
  - Listings clicked together should be similar
- **Negative sampling strategy**
  - Random negatives from corpus
  - Hard negatives from same market
  - Improves discrimination within regions
- **Booking signals**
  - Booked listing is positive context for all session listings
  - Global context: entire session knows the outcome
  - Captures conversion intent, not just browsing

### 3. User-Type Embeddings
- **Problem: Sparse user data**
  - Many users book infrequently (1-2x/year)
  - Not enough data for per-user embeddings
  - Need to generalize across users
- **User-type clustering**
  - Group users by behavior patterns
  - Features: booking history, search patterns
  - Learn embedding per user-type
- **Cross-market learning**
  - Users travel to different markets
  - Embedding captures preferences across locations
  - Enables cold start in new markets

### 4. Embedding Training Details
- **Skip-gram formulation**
  - Predict context listings from center listing
  - Window size based on session analysis
  - Sub-sampling frequent listings
- **Loss function modifications**
  - Standard negative sampling loss
  - + Booking-aware global context loss
  - + Same-market negative loss
- **Hyperparameter choices**
  - Embedding dimension: 32
  - Window size: 5
  - Negative samples: 5

### 5. Production Application
- **Similar listings recommendations**
  - Nearest neighbors in embedding space
  - Diversity constraints
  - Real-time updates
- **Search ranking personalization**
  - User embedding + listing embedding similarity
  - Real-time during search
  - Captures session intent
- **Offline training, online serving**
  - Daily embedding retraining
  - Embeddings loaded in serving layer
  - Fast dot product similarity

---

## System Flow Diagram

```
                    Airbnb Embedding Pipeline
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                            │
│                        TRAINING DATA COLLECTION                            │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │                                                                 │     │
│    │   User Session:                                                │     │
│    │   ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐            │     │
│    │   │ L1  │ → │ L2  │ → │ L3  │ → │ L4  │ → │ L5  │ → BOOK L3  │     │
│    │   │click│   │click│   │click│   │click│   │click│   (convert) │     │
│    │   └─────┘   └─────┘   └─────┘   └─────┘   └─────┘            │     │
│    │                                                                 │     │
│    │   Training pairs (skip-gram):                                  │     │
│    │   (L1, L2), (L1, L3), (L2, L1), (L2, L3), (L2, L4), ...       │     │
│    │                                                                 │     │
│    │   Booking context (global):                                    │     │
│    │   (L1, L3_booked), (L2, L3_booked), (L4, L3_booked), ...      │     │
│    │                                                                 │     │
│    └────────────────────────────────────────────────────────────────┘     │
│                                    │                                       │
│                                    ▼                                       │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │                      EMBEDDING TRAINING                         │     │
│    │                                                                 │     │
│    │  ┌──────────────────────────────────────────────────────────┐  │     │
│    │  │  Loss Function:                                           │  │     │
│    │  │                                                           │  │     │
│    │  │  L = L_skip_gram + L_booking + L_negative                │  │     │
│    │  │                                                           │  │     │
│    │  │  L_skip_gram: Maximize P(context | center)               │  │     │
│    │  │  L_booking:   Booked listing as global context           │  │     │
│    │  │  L_negative:  Hard negatives from same market            │  │     │
│    │  └──────────────────────────────────────────────────────────┘  │     │
│    │                            │                                    │     │
│    │                            ▼                                    │     │
│    │  ┌──────────────────────────────────────────────────────────┐  │     │
│    │  │  LISTING EMBEDDINGS                                       │  │     │
│    │  │                                                           │  │     │
│    │  │  Listing L1: [0.12, -0.34, 0.56, ..., 0.23]  (dim=32)   │  │     │
│    │  │  Listing L2: [0.45, -0.12, 0.78, ..., -0.11]            │  │     │
│    │  │  ...                                                      │  │     │
│    │  │  Listing Ln: [0.67, 0.89, -0.23, ..., 0.45]             │  │     │
│    │  └──────────────────────────────────────────────────────────┘  │     │
│    │                                                                 │     │
│    │  ┌──────────────────────────────────────────────────────────┐  │     │
│    │  │  USER-TYPE EMBEDDINGS                                     │  │     │
│    │  │                                                           │  │     │
│    │  │  UserType "budget_traveler": [0.11, -0.22, ...]         │  │     │
│    │  │  UserType "luxury_seeker":   [0.88, 0.77, ...]          │  │     │
│    │  │  UserType "family_vacation": [0.33, -0.44, ...]         │  │     │
│    │  └──────────────────────────────────────────────────────────┘  │     │
│    └────────────────────────────────────────────────────────────────┘     │
│                                    │                                       │
│                                    ▼                                       │
│    ┌────────────────────────────────────────────────────────────────┐     │
│    │                      ONLINE SERVING                             │     │
│    │                                                                 │     │
│    │  ┌──────────────────────────────────────────────────────────┐  │     │
│    │  │  SIMILAR LISTINGS                                         │  │     │
│    │  │                                                           │  │     │
│    │  │  Given: Listing L_current                                │  │     │
│    │  │  Find:  argmax_L cos(emb(L), emb(L_current))            │  │     │
│    │  │  Return: Top-K similar listings                          │  │     │
│    │  └──────────────────────────────────────────────────────────┘  │     │
│    │                                                                 │     │
│    │  ┌──────────────────────────────────────────────────────────┐  │     │
│    │  │  SEARCH PERSONALIZATION                                   │  │     │
│    │  │                                                           │  │     │
│    │  │  User's session: clicked [L1, L2, L3]                    │  │     │
│    │  │  User embedding: avg(emb(L1), emb(L2), emb(L3))         │  │     │
│    │  │  Ranking score += cos(user_emb, listing_emb)            │  │     │
│    │  └──────────────────────────────────────────────────────────┘  │     │
│    └────────────────────────────────────────────────────────────────┘     │
│                                                                            │
└────────────────────────────────────────────────────────────────────────────┘
```

---

## Skip-Gram Training Visualization

```
              Skip-Gram with Booking Context
═══════════════════════════════════════════════════════════

SESSION: [L1] → [L2] → [L3] → [L4] → [L5] → BOOK(L3)

STANDARD SKIP-GRAM (window=2):
─────────────────────────────────────────
Center  |  Positive Context
────────┼───────────────────
  L1    |  L2, L3
  L2    |  L1, L3, L4
  L3    |  L1, L2, L4, L5
  L4    |  L2, L3, L5
  L5    |  L3, L4

BOOKING GLOBAL CONTEXT:
─────────────────────────────────────────
Center  |  Booked Listing (Global)
────────┼───────────────────
  L1    |  L3 (booked)
  L2    |  L3 (booked)
  L4    |  L3 (booked)
  L5    |  L3 (booked)

→ All non-booked listings in session learn
  to be similar to the booked listing


NEGATIVE SAMPLING:
─────────────────────────────────────────
For positive pair (L2, L3):
  - Random negatives: [L_rand1, L_rand2, ...]
  - Hard negatives:   [L_same_city1, L_same_city2, ...]
                       (from same market as L2)

→ Hard negatives force model to learn
  fine-grained differences within markets
```

---

## Embedding Space Visualization

```
              Listing Embedding Space (2D Projection)
═══════════════════════════════════════════════════════════

    NYC Apartments
         ●                            SF Bay Area
        ● ●                              ●
       ●   ●                           ● ●
        ●●●                           ●   ●
                                       ●●●

    NYC Townhouses           Paris Apartments
        ■                        ◆
       ■ ■                      ◆ ◆
        ■                        ◆


    Tokyo Apartments         London Flats
        ▲                        ★
       ▲ ▲                      ★ ★
        ▲                        ★


Key Observations:
─────────────────
1. Listings cluster by location (NYC vs SF vs Paris)
2. Within location, cluster by type (apartment vs townhouse)
3. Similar markets are closer in embedding space
   (NYC ↔ SF closer than NYC ↔ Tokyo)
4. Users who like NYC apartments → suggest SF apartments
   (cross-market cold start)
```

---

## Critical Assumptions

1. **Session clicks indicate preference**
   - Co-clicked listings are similar
   - May include diverse exploration
   - Booking is strongest signal

2. **User preferences are consistent within session**
   - Users looking for similar things
   - Session may span multiple intents
   - Long sessions may mix signals

3. **Embedding dimension is sufficient**
   - 32 dimensions capture listing similarity
   - May lose fine-grained attributes
   - Trade-off with computation cost

4. **Daily updates are fresh enough**
   - New listings wait for next batch
   - User preferences don't change rapidly
   - May miss trending listings

---

## Lessons Learned

### For Practitioners

1. **Session data is valuable**
   - Implicit feedback from clicks
   - Sequence captures user journey
   - More data than explicit ratings

2. **Booking signal as global context is powerful**
   - Conversion is the goal
   - All session clicks learn from booking
   - Distinguishes browsing from intent

3. **Hard negatives improve discrimination**
   - Random negatives are too easy
   - Same-market negatives force fine-grained learning
   - Improves ranking within search results

4. **User-type clustering addresses sparsity**
   - Can't learn per-user with few bookings
   - Cluster similar users
   - Balance personalization vs. data volume

5. **Embeddings enable real-time personalization**
   - Pre-compute embeddings offline
   - Online dot product is fast
   - Adapt to user behavior in-session

6. **Cold start via embedding similarity**
   - New listings: nearest neighbor in feature space
   - New users: map to user-type
   - Gradual warm-up as data accumulates

---

## Related Papers

- **2016 - YouTube - Deep Neural Networks**: Two-tower embedding model
- **2017 - Pinterest - Pixie**: Graph-based embeddings
- **2018 - Alibaba - Billion-scale Embedding**: Scaling to massive catalogs
- **2020 - Google - ScaNN**: Efficient similarity search
