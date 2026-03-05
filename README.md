# CUSTOMER-SEGMENTATION-WITH-K-MEANS-CLUSTERING[README_project7.md](https://github.com/user-attachments/files/25755623/README_project7.md)
# 🎯 Customer Segmentation with K-Means Clustering & RFM Analysis

## Overview
Unsupervised learning project that segments customers into actionable groups using K-Means clustering on RFM (Recency, Frequency, Monetary) features. Identifies Champions, Loyal Customers, At-Risk, and Lost customers with tailored business strategies for each segment.

**Built by:** Nithin Kumar Kokkisa — Senior Demand Planner with 12+ years in manufacturing operations & supply chain analytics.

---

## Business Problem
A company has 500 customers but treats them all the same — same emails, same discounts, same marketing. This project segments customers by purchasing behavior so marketing, sales, and retention teams can personalize their approach. Champions get VIP treatment. At-risk customers get win-back campaigns. Lost customers get reactivation offers.

## Approach

### RFM Feature Engineering
- **Recency**: Days since last purchase (lower = better)
- **Frequency**: Total number of purchases (higher = better)
- **Monetary**: Total amount spent (higher = better)

### Clustering Pipeline
1. Calculate RFM metrics per customer
2. Scale features with StandardScaler (critical for distance-based algorithms)
3. Determine optimal K using Elbow Method + Silhouette Score
4. Fit K-Means clustering
5. Profile and name clusters based on RFM characteristics
6. Visualize with PCA (3D → 2D) and 3D scatter plots

## Key Results

| Segment | Customers | Avg Recency | Avg Frequency | Avg Monetary | Strategy |
|---------|-----------|-------------|---------------|--------------|----------|
| Champions | TBD | Low | High | High | VIP rewards, referrals |
| Loyal | TBD | Medium | High | High | Upsell, loyalty programs |
| At Risk | TBD | High | Medium | Medium | Win-back campaigns |
| Lost | TBD | Very High | Low | Low | Reactivation or accept loss |

## Visualizations

| Chart | Insight |
|-------|---------|
| RFM Distributions | Spending and frequency patterns across customer base |
| Elbow Method | Optimal number of clusters (K) selection |
| Silhouette Score | Cluster quality validation |
| Cluster Profiles | RFM comparison across segments |
| PCA 2D Projection | Visual cluster separation |
| Revenue by Segment | Pareto analysis — which segments drive revenue |

## Concepts Demonstrated
- Unsupervised learning (K-Means clustering)
- RFM analysis (industry-standard customer segmentation)
- Feature scaling (StandardScaler)
- Optimal K selection (Elbow Method + Silhouette Score)
- PCA dimensionality reduction
- Business interpretation of clusters

## Tools & Technologies
- **Python** (Pandas, NumPy, Matplotlib, Seaborn)
- **scikit-learn** (KMeans, StandardScaler, PCA, silhouette_score)

---

## About
Part of a **30-project data analytics portfolio**. See [GitHub profile](https://github.com/Kokkisa) for the full portfolio.

**Previous Projects:**
- [Project 1 — Demand Forecasting with Prophet](https://github.com/Kokkisa/demand-forecasting-prophet)
- [Project 2 — ARIMA vs Prophet vs ETS](https://github.com/Kokkisa/forecasting-model-comparison)
- [Project 3 — Customer Churn Prediction with SHAP](https://github.com/Kokkisa/customer-churn-prediction)
- [Project 4 — SQL Business Analytics](https://github.com/Kokkisa/sql-business-analytics)
- [Project 5 — Interactive Sales Dashboard](https://github.com/Kokkisa/sales-analytics-dashboard)
- [Project 6 — Sentiment Analysis NLP](https://github.com/Kokkisa/sentiment-analysis-nlp)
