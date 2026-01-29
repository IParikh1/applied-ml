# ML Practices

Papers and resources on best practices, methodologies, and lessons learned in production ML.

## Papers

| Year | Company | Title | Key Contribution |
|------|---------|-------|------------------|
| 2012 | Yoshua Bengio | Practical Recommendations for Gradient-Based Training | Deep learning training tips |
| 2014 | Google | [ML: High Interest Credit Card of Technical Debt](./2014-Google-MLTechnicalDebt.md) | ML maintenance costs |
| 2018 | Google | Rules of Machine Learning | Best practices guide |
| 2018 | Amazon | Challenges in ML Model Management | Model lifecycle |
| 2019 | Booking | Machine Learning in Production | End-to-end ML approach |
| 2019 | Booking | 150 Successful ML Models: 6 Lessons | Scale deployment lessons |
| 2019 | Rabobank | Successes and Challenges at Global Bank | Enterprise ML adoption |
| 2020 | Cambridge | Challenges in Deploying ML: Survey | Real-world deployment failures |
| 2020 | Facebook | Reengineering DL Platforms for Interoperability | Platform evolution |
| 2020 | Databricks | Problem with AI Developer Tools | Tooling gaps |
| 2020 | Uber | CI/CD for ML Online Serving | MLOps practices |

## Key Themes

### 1. The Real Cost of ML

- **Data preparation takes 80% of effort** - Cleaning, labeling, and transforming data is the bulk of real ML work
- **Models need constant maintenance** - Unlike traditional software, ML degrades over time as data drifts
- **Simple baselines often win** - Complex models aren't always worth the operational overhead
- **ML debt compounds faster than code debt** - Feedback loops, data dependencies, and configuration create hidden costs

### 2. Common Failure Modes

| Failure | Cause | Prevention |
|---------|-------|------------|
| Training-serving skew | Different code paths for train/serve | Use unified feature stores |
| Silent model degradation | No monitoring for accuracy | Track business metrics |
| Feedback loops | Model affects its own training data | Holdout experiments |
| Data pipeline breaks | Upstream changes | Schema validation |
| Concept drift | World changes | Regular retraining |

### 3. Google's Rules of ML

The most cited practical guide in the field:

1. **Don't be afraid to launch without ML** - Start with heuristics, add ML when needed
2. **First, design and implement metrics** - Know how you'll measure success before building
3. **Choose ML over complex heuristics** - But only when you have enough data
4. **Keep the first model simple** - Launch quickly, iterate based on learnings
5. **When the model doesn't work, focus on data** - Data quality often matters more than algorithms
6. **Don't try to learn rare events** - ML struggles with insufficient examples
7. **Plan for model staleness** - Build retraining into the system from the start

### 4. Booking.com's 6 Lessons

From deploying 150+ successful ML models:

1. **Model performance ≠ business value** - A better model doesn't always mean better outcomes
2. **Response latency kills models** - Users won't wait for predictions
3. **Simple models often win** - Operational simplicity has real value
4. **Feature engineering is key** - Better features beat better algorithms
5. **Monitor everything** - What's not measured will degrade
6. **Iterate quickly** - Many small experiments beat few large ones

### 5. When to Use ML

| Use ML When | Don't Use ML When |
|-------------|-------------------|
| Problem is too complex for rules | Simple rules work fine |
| Patterns exist in data | No historical data available |
| Errors are tolerable | Perfect accuracy required |
| Data is available and clean | Data is scarce or garbage |
| You can iterate and improve | One-shot deployment only |

## ML Project Lifecycle

```
┌─────────────────────────────────────────────────────────────────┐
│                     ML PROJECT LIFECYCLE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. PROBLEM FRAMING (Often skipped, always regretted)          │
│     └─ Is ML the right solution? What metric defines success?  │
│                                                                 │
│  2. DATA COLLECTION & PREPARATION (80% of effort)              │
│     └─ Gathering, cleaning, labeling, feature engineering      │
│                                                                 │
│  3. MODEL DEVELOPMENT (The "fun" part, ~10% of effort)         │
│     └─ Training, evaluation, iteration                         │
│                                                                 │
│  4. DEPLOYMENT (Where most projects die)                       │
│     └─ Serving infrastructure, integration, monitoring         │
│                                                                 │
│  5. MAINTENANCE (Forever, ~10% ongoing)                        │
│     └─ Monitoring, retraining, handling drift                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

## Recommended Reading Order

1. Start with **Google's Rules of ML** - Foundational guidance
2. Then **Technical Debt paper** - Understand long-term costs
3. Then **Booking.com lessons** - Real-world deployment wisdom
4. Then **Challenges in Deploying ML** - Common pitfalls to avoid
