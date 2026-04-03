# Yield Management - Stadium Ticketing Optimization

**Predictive pricing model for dynamic revenue optimization of a major French football club's ticketing.**

Research project built within ECE Paris Intelligence Lab (selective program), in partnership with Olympique de Marseille. The goal: maximize stadium fill rate and revenue by dynamically adjusting ticket prices based on historical patterns and match context.

> This repository documents the approach and methodology. Data and model code are confidential.

---

## Context

Professional football clubs face a complex pricing challenge: fixed-capacity stadiums (67,000 seats), highly variable demand depending on opponent, day, weather, season context, and fan behavior. Traditional static pricing leaves revenue on the table.

This project aims to build a data-driven pricing recommendation system that a non-technical commercial team can actually use and trust.

---

## Approach

### Data
- **10 years of historical ticketing data** covering match-level granularity
- **~20 features** per match: opponent, competition, day of week, time slot, season stage, weather, team form, historical attendance, pricing tiers, and more
- Data cleaning and feature engineering to handle missing seasons, COVID impact, and stadium configuration changes

### Modeling pipeline

```
Raw Data (10 years)
       |
       v
Feature Engineering
  - Match context encoding
  - Historical demand patterns
  - Seasonal decomposition
  - Opponent strength proxy
       |
       v
Predictive Model
  - Demand forecasting per pricing tier
  - Price elasticity estimation
       |
       v
Optimization Layer
  - Revenue maximization under capacity constraints
  - Fill rate targets per zone
       |
       v
Recommendation Output
  - Suggested price per tier per match
  - Confidence intervals
  - Plain-language justification for commercial team
```

### Key challenge: explainability

The recommendations need to be understood and trusted by commercial teams who don't read Python. Every pricing suggestion must come with a justification: *why* this price, *what* drives the prediction, and *how confident* the model is. This is not a Kaggle competition - it's a decision-support tool.

---

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python |
| Data processing | Pandas, NumPy |
| Modeling | Scikit-learn, statistical methods |
| Visualization | Matplotlib, Seaborn |
| Environment | Jupyter Notebooks (research phase) |

---

## Team

Project built as a team within ECE Paris Intelligence Lab, a selective research program where students work on real-world AI problems with industry partners.

---

## Status

Currently in research and modeling phase. The project covers the full pipeline from raw data exploration to pricing recommendations, with a focus on producing results that are both statistically sound and operationally useful.

---

## Author

**Jules Mortreux** - Engineering student in Data & AI at ECE Paris.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jules-mortreux-960421292/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/julesmortreux)
