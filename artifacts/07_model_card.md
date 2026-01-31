# Model Card

> **Organization:** Innovesta Bank | **Date:** ________ | **Author:** ________

---

## Model Card: Churn Prediction Model

### 1. Model Overview

| Field | Detail |
|-------|--------|
| **Model Name** | Innovesta Churn Predictor v1.0 |
| **Model Type** | XGBoost binary classifier |
| **Task** | Predict customer churn within 90-day window |
| **Target Variable** | `is_churned` (1 = no transactions in 90 days, 0 = active) |
| **Intended Use** | Proactive retention campaigns -- flag at-risk customers for outreach |
| **Not Intended For** | Credit decisioning, loan approval, or any regulated lending decision |

### 2. Training Data

| Field | Detail |
|-------|--------|
| **Source** | Innovesta Bank customer records (Finacle + Salesforce) |
| **Size** | 10,000 customers |
| **Class Distribution** | 12% churned, 88% active |
| **Time Period** | 12-month observation window |
| **Data Type** | Synthetic (generated to match real distributions) |
| **Known Limitations** | Synthetic data may not capture all real-world edge cases |

### 3. Features

| Feature | Source | Description |
|---------|--------|-------------|
| `recency` | Finacle | Days since last transaction |
| `frequency` | Finacle | Number of transactions in observation window |
| `monetary` | Finacle | Total transaction value |
| `tenure_months` | Salesforce | Months as customer |
| `num_accounts` | Finacle | Number of active accounts |
| `num_tickets` | ServiceNow | Support tickets filed |
| `avg_sentiment` | Salesforce | Average NPS/sentiment score |
| `balance_trend` | Finacle | 3-month rolling balance slope |

### 4. Performance Metrics

| Metric | Target | Baseline (Random) | Notes |
|--------|--------|--------------------|-------|
| **AUC-ROC** | >= 0.85 | 0.50 | Primary evaluation metric |
| **Precision** | >= 0.50 | 0.12 | Minimize false positives (wasted retention spend) |
| **Recall** | >= 0.60 | 1.00 (trivial) | Catch majority of actual churners |
| **F1 Score** | >= 0.55 | 0.21 | Balance precision and recall |

### 5. Fairness & Bias

| Check | Method | Threshold | Status |
|-------|--------|-----------|--------|
| **Four-fifths rule** | Compare selection rates across segments | Ratio >= 0.80 | Pending |
| **Demographic parity** | Churn prediction rate by age group, geography | <5% gap | Pending |
| **Equal opportunity** | True positive rate across segments | <5% gap | Pending |

**Protected Attributes Monitored:** Age group, geography (zip code as proxy for race), account type.

**Known Bias Risks:** Zip code may serve as proxy for race; customers with fewer digital touchpoints (older demographics) may have less feature data, leading to lower prediction confidence.

### 6. Limitations

| Limitation | Impact | Mitigation |
|-----------|--------|------------|
| Behavioral churn label (no txn in 90 days) includes snowbirds and seasonally inactive customers | Noise ceiling on recall; some false positives | Validate against actual account closures when available |
| Synthetic training data | May not capture tail-end distributions or rare behaviors | Retrain on real data as soon as available |
| No real-time features | Cannot capture intra-day signals (e.g., sudden large withdrawal) | Phase 2: add streaming features from Finacle |
| 12-month observation window | Seasonal patterns may not be fully captured | Extend to 24 months when data available |

### 7. Deployment & Monitoring

| Field | Detail |
|-------|--------|
| **Serving** | Batch scoring (weekly); results written to Supabase |
| **Retraining** | Monthly or when AUC drops below 0.80 |
| **Drift Detection** | Monitor feature distributions weekly; alert on >2 std dev shift |
| **Human Oversight** | Retention team reviews top 100 flagged customers before outreach |
| **Rollback Plan** | Revert to previous model version; manual review of all flagged customers |

---

## YOUR TURN: Model Card for Ticket Classifier

Fill in for your ticket classifier (or your own model):

### 1. Model Overview

| Field | Detail |
|-------|--------|
| Model Name | |
| Model Type | |
| Task | |
| Target Variable | |
| Intended Use | |
| Not Intended For | |

### 2. Training Data

| Field | Detail |
|-------|--------|
| Source | |
| Size | |
| Class Distribution | |
| Known Limitations | |

### 3. Features

| Feature | Source | Description |
|---------|--------|-------------|
| | | |
| | | |

### 4. Performance Metrics

| Metric | Target | Notes |
|--------|--------|-------|
| | | |
| | | |

### 5. Fairness & Bias

What protected attributes will you monitor?

> ________________________________________________________________________

### 6. Limitations

| Limitation | Impact | Mitigation |
|-----------|--------|------------|
| | | |
| | | |
