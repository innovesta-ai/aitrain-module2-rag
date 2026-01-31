# Use Case Prioritization Matrix

> **Organization:** Innovesta Bank | **Date:** ________ | **Prepared by:** ________

---

## 1. Scoring Criteria

| Criterion | Scale | Description |
|-----------|-------|-------------|
| **Business Impact** | 1-5 | Revenue saved/generated, efficiency gains, strategic alignment |
| **Implementation Effort** | 1-5 | 1 = low effort (quick), 5 = high effort (complex) |
| **Data Readiness** | Yes / Partial / No | Is training/inference data available and clean? |
| **Priority Score** | Impact - Effort | Higher = do first |

---

## 2. Prioritization Matrix

| # | Use Case | Impact (1-5) | Effort (1-5) | Data Ready | Net Score | Priority | Quadrant |
|---|----------|-------------|-------------|------------|-----------|----------|----------|
| 1 | **Churn Prediction** | 5 | 2 | Yes | **+3** | **P1** | Quick Win |
| 2 | **Ticket Classifier** | 4 | 2 | Yes | **+2** | **P2** | Quick Win |
| 3 | **Policy RAG Q&A** | 4 | 3 | Partial | **+1** | **P3** | Major Project |
| 4 | **SQL Data Agent** | 3 | 4 | Yes | **-1** | **P4** | Strategic |

---

## 3. Impact/Effort Quadrant

```
  HIGH IMPACT
       |
   5   |  [Churn]
       |    P1
   4   |  [Tickets]    [RAG]
       |    P2           P3
   3   |              [SQL Agent]
       |                  P4
   2   |
       |
   1   |
       +---------------------------
       1     2     3     4     5
                              HIGH EFFORT

  Quadrant Guide:
  +-------------------+-------------------+
  | QUICK WINS        | MAJOR PROJECTS    |
  | High Impact,      | High Impact,      |
  | Low Effort        | High Effort       |
  | --> DO FIRST      | --> PLAN CAREFULLY |
  +-------------------+-------------------+
  | FILL-INS          | STRATEGIC         |
  | Low Impact,       | Low Impact,       |
  | Low Effort        | High Effort       |
  | --> IF TIME ALLOWS| --> DEFER / KILL  |
  +-------------------+-------------------+
```

---

## 4. Sequencing Rationale

| Phase | Solution | Timeline | Why This Order |
|-------|----------|----------|----------------|
| **Phase 1** | Churn Prediction | Weeks 1-4 | Highest ROI ($18M); clean data in Finacle; CEO priority |
| **Phase 2** | Ticket Classifier | Weeks 3-6 | Quick win; ServiceNow data ready; COO wants 8-min target |
| **Phase 3** | Policy RAG Q&A | Weeks 5-10 | Requires document chunking + embedding; partial data readiness |
| **Phase 4** | SQL Data Agent | Weeks 8-14 | Highest complexity; needs guardrails for SQL injection; strategic value |

**Note:** Phases overlap intentionally. Churn and Tickets can run in parallel (different teams, different data).

---

## 5. Decision Factors Beyond the Matrix

| Factor | Churn | Tickets | RAG | SQL Agent |
|--------|-------|---------|-----|-----------|
| Executive sponsor | CEO (Margaret) | COO (Sandra) | CDO (Lisa) | CDO (Lisa) |
| Regulatory risk | Medium (fair lending) | Low | Medium (compliance accuracy) | High (data access) |
| User adoption risk | Low (analysts use dashboard) | Low (auto-routing) | Medium (trust in AI answers) | High (SQL literacy varies) |
| Maintenance burden | Medium (drift monitoring) | Low (retrain quarterly) | Medium (doc refresh) | High (schema changes) |

---

## YOUR TURN

Add a use case from your organization:

| # | Use Case | Impact (1-5) | Effort (1-5) | Data Ready | Net Score | Priority | Quadrant |
|---|----------|-------------|-------------|------------|-----------|----------|----------|
| | | | | | | | |

**Which quadrant does your use case fall in?** ________________

**Who is the executive sponsor?** ________________

**What is the biggest risk to adoption?** ________________
