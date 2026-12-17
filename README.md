# Canada Federal Procurement Analytics (FY 2016-17 – 2025-26)

An end-to-end data analytics portfolio project analyzing **1.33M+ federal contract records** from the Government of Canada Open Data portal. This project covers large-scale data cleaning, relational database modeling, advanced SQL analytics, BI data mart preparation, and interactive executive dashboarding in Power BI.

![Dashboard Overview](dashboard/dashboard_overview.png)

---

## 1. Business Context & Objectives
Public procurement represents hundreds of billions of dollars in taxpayer expenditure. Analyzing historical contract awards and post-award amendments helps identify spending concentration, vendor dependency, and cost-overrun risks across federal departments.

**Key Questions Addressed:**
1. **Expenditure Concentration:** Which federal departments and vendors account for the majority of procurement spend?
2. **Temporal Trends:** How has annual federal procurement spending evolved over the past 10 fiscal years?
3. **Contract Amendment Risk:** Which commodity categories (Services, Goods, Construction) experience the highest rate and financial impact of post-award contract amendments?

---

## 2. Project Structure

```text
    canada-federal-procurement-analytics/
├── .gitignore
├── README.md
├── dashboard/
│   ├── procurement_dashboard.pbix
│   └── dashboard_overview.png
└── notebooks/
    ├── 01_contracts_etl_and_cleaning.ipynb
    ├── 02_sql_procurement_analysis.ipynb
    └── 03_bi_dataset.ipynb
```

---

## 3. Tech Stack & Architecture
* **Data Engineering & Cleaning (`01_contracts_etl_and_cleaning.ipynb`):** Python (`pandas`, `numpy`, `re`) — standardized 1.33M+ raw records, resolved inconsistent vendor naming conventions, mapped commodity codes, and handled fiscal year formatting.
* **Database & Analytical Querying (`02_sql_procurement_analysis.ipynb`):** SQLite & SQL — utilized **CTEs**, **Window Functions** (`RANK()`, `LAG()`, cumulative Pareto shares), and conditional aggregations to extract multi-dimensional insights directly from `contracts.db`.
* **BI Data Mart Preparation (`03_bi_dataset.ipynb`):** Python (`pandas`) — extracted a streamlined 9-column analytical table (`contracts_bi.csv`) excluding multiline free-text descriptions to prevent CSV parsing conflicts and optimize Power BI ingestion performance.
* **Business Intelligence & Visualization (`dashboard/procurement_dashboard.pbix`):** Power BI Desktop — built DAX measures (`Total Spend`, `Total Contracts`, `Avg Contract Value`, `Amendment Rate %`) and designed a single-page executive overview dashboard.

---

## 4. Key Analytical Findings (FY 2016-17 – 2025-26)

### Executive Summary Metrics
* **Total Procurement Spend:** **$766.15B** across **831.91K** contracts
* **Average Contract Value:** **$920.96K**
* **Overall Amendment Rate:** **17.96%** of contracts experienced post-award value adjustments

### Core Insights
1. **High Departmental Concentration (Pareto Effect):**
   * The top 3 departments—**National Defence ($236B)**, **Public Services and Procurement Canada ($196B)**, and **Shared Services Canada ($105B)**—account for **~70.1%** of total federal procurement expenditure.
2. **Services Dominate Spend & Amendment Exposure:**
   * **Services** represent **55.75%** of total spend ($427.12B) and exhibit a **24.1%** amendment rate ($47.87B in post-award amendments), driven by multi-year IT consulting and maintenance extensions.
   * **Construction** shows the highest amendment frequency (**24.9%**), whereas **Goods** have a much lower amendment rate (**6.8%**) due to standardized unit pricing.
3. **10-Year Spending Trajectory:**
   * Annual procurement peaked in **FY 2017-18 ($128B)** and hit a 10-year low in **FY 2025-26 ($38B)**.

---

## 5. Data Caveats & Methodology Notes
* **Partial Fiscal Years Excluded:** Records outside the complete 10-year window (`FY 2016-17` to `FY 2025-26`, including ongoing `FY 2026-27` entries) were filtered out from summary KPIs to prevent incomplete-year distortion.
* **Original vs. Total Contract Value:** Certain legacy and multi-year standing offer records report `contract_value` without populating `original_value` or `amendment_value`; these fields were preserved as `NULL` rather than imputed to maintain financial accuracy.

---

## 6. Future Roadmap
* **Statistical Validation:** Perform hypothesis testing (Chi-square & Mann-Whitney U tests) to validate whether amendment rates differ significantly across solicitation procedures (competitive vs. sole-source).
* **Predictive Risk Modeling:** Develop a binary classification model (`LightGBM`) using contract-award features (`original_value`, `department`, `commodity_type`, `contract_month`) to predict post-award amendment risk at the time of contract signing.