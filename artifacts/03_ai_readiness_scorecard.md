# AI Readiness Scorecard

> **Organization:** Innovesta Bank | **Date:** ________ | **Assessed by:** ________

---

## 1. The 5P Framework

| Dimension | Score (1-5) | Evidence | Gap |
|-----------|-------------|----------|-----|
| **Purpose** | 4/5 | CEO Margaret Chen publicly championing AI; $5M budget allocated; clear churn reduction mandate | No formal AI strategy document yet |
| **People** | 2/5 | 2 data engineers, 1 data scientist; no MLOps specialist | Need ML engineer, AI governance lead |
| **Process** | 3/5 | Some automation in ticket routing; manual policy search still dominant | No CI/CD for models; no model monitoring |
| **Platform** | 3/5 | Cloud-ready with Supabase; pgvector available; REST APIs on core systems | No feature store; no experiment tracking |
| **Performance** | 2/5 | Business KPIs tracked (churn rate, handle time); no ML-specific metrics | Need AUC dashboards, drift detection, fairness metrics |

### Overall Score

| Total Points | Max Points | Percentage | Maturity Level |
|-------------|------------|------------|----------------|
| **14** | 25 | **56%** | **Level 2 -- Emerging** |

### Maturity Levels

| Level | Range | Description |
|-------|-------|-------------|
| 1 -- Ad Hoc | 0-20% | No AI strategy; isolated experiments |
| **2 -- Emerging** | **21-40%** | **Executive awareness; pilot projects; limited infrastructure** |
| 3 -- Defined | 41-60% | Formal AI strategy; dedicated team; repeatable processes |
| 4 -- Managed | 61-80% | MLOps in place; models in production; governance framework |
| 5 -- Optimized | 81-100% | AI embedded in culture; continuous improvement; industry leader |

---

## 2. Four-Dimension Deep Dive

| Dimension | Score (1-5) | Key Strengths | Key Gaps |
|-----------|-------------|---------------|----------|
| **Data** | 3/5 | Clean transactional data in Finacle; centralized in Supabase | No feature store; SharePoint docs unstructured; 24-hr batch lag |
| **Technology** | 3/5 | Cloud-ready (Supabase + pgvector); REST APIs available | No MLOps pipeline; no experiment tracking (MLflow, W&B) |
| **Organization** | 2/5 | CEO sponsorship strong; CDO engaged | CISO skeptical; no AI governance committee; thin ML talent |
| **Strategy** | 4/5 | Clear problem statements; quantified pain points ($90M churn) | No formal AI roadmap; ROI targets not yet board-approved |

### Four-Dimension Score

| Total | Max | Percentage |
|-------|-----|------------|
| **12** | 20 | **60%** |

---

## 3. Recommended Actions (Next 90 Days)

| Priority | Action | Owner | Timeline |
|----------|--------|-------|----------|
| 1 | Hire ML engineer / MLOps specialist | CTO (Rajesh) | 30 days |
| 2 | Establish AI governance committee (monthly) | CDO (Lisa) + CISO (Michael) | 14 days |
| 3 | Deploy experiment tracking (MLflow on Supabase) | Engineering | 30 days |
| 4 | Create formal AI strategy document for board | CEO (Margaret) + CDO (Lisa) | 45 days |
| 5 | Implement model monitoring dashboard | Engineering | 60 days |

---

## YOUR TURN

Score your organization on the 5P Framework:

| Dimension | Score (1-5) | Evidence | Gap |
|-----------|-------------|----------|-----|
| Purpose | /5 | | |
| People | /5 | | |
| Process | /5 | | |
| Platform | /5 | | |
| Performance | /5 | | |
| **Total** | **/25** | | |

**Your Maturity Level:** Level __ -- ________________

**Top 3 Actions for Your Organization:**

1. ________________________________________________________________________
2. ________________________________________________________________________
3. ________________________________________________________________________
