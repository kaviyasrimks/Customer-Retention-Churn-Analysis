# Customer Retention & Churn Analytics (Power BI)

An interactive 1-page Power BI retention dashboard built to diagnose customer churn, identify high-risk subscriber segments, and simulate retention strategies for a subscription fiber & cloud startup (**StreamNet Fiber & Cloud**).

## Dashboard Preview
![Customer Retention & Churn Dashboard](dashboard_overview.png)

## Key Metrics
- **Total Customers:** 7,043
- **Churn Rate:** 26.54% (1,869 churned customers)
- **Churned MRR:** $139.13K
- **Average Tenure:** 32.37 Months

## Core Business Questions Answered
1. **Why are customers leaving?** Customers without **Tech Support** churn at **41.6%** (vs. **15.2%** with support), **Fiber Optic** users churn at **41.9%**, and **Electronic Check** payers churn at **45.3%**.
2. **Which segments are most likely to churn?** **Month-to-month** contracts account for the highest churn at **42.7%** ($120.8K lost MRR), compared to **11.3%** for 1-year and **2.8%** for 2-year contracts.
3. **How long do customers stay active?** **52.9%** of customers in their first **0–6 Months** churn, while churn drops to **14.0%** for customers staying **2+ Years**.
4. **What actions improve retention?**

## Strategic Retention Recommendations
1. **Convert Month-to-Month Subscribers (42.7% → 11.3% Churn):** Offer a 15% loyalty discount or 1 month free to migrate month-to-month users onto 1-year plans during months 1–6.
2. **Bundle Onboarding Tech Support & Security (41.6% → 15.2% Churn):** Include 90 days of free Tech Support and Online Security on all Fiber Optic plans to cut early-stage churn by more than half.
3. **Incentivize Auto-Pay Migration (45.3% → ~16% Churn):** Offer a $5/month bill credit for Electronic Check payers to switch to automatic credit card or bank transfer billing.

## Tools & Skills Used
- **Power Query:** Cleaned blank errors in `TotalCharges`, mapped `SeniorCitizen` (`0/1` → `No/Yes`), and created `Tenure Cohort` / `Tenure Sort` helper columns.
- **DAX:** Custom measures for `Total Customers`, `Churned Customers`, `Churn Rate %`, `Retention Rate %`, `Churned MRR`, and `Avg Tenure`.
- **Data Modeling & Visuals:** Interactive slicers, custom `Retention_Targets` simulation table, cross-filtering, and executive storytelling.
