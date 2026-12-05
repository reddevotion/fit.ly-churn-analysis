# Fit.ly Customer Churn & Retention Analysis

---

🌐 **Language:** **English** | [Русский](README_RU.md)

---

An end-to-end data analytics case study identifying the primary behavioral and operational drivers of customer churn for a subscription fitness platform, combining statistical hypothesis testing in **Python** with an interactive executive dashboard in **Power BI**.

---

## Executive Dashboard
![Fit.ly Power BI Dashboard](dashboard.png)

---

## Key Findings & Business Impact
* **Overall & Paid Churn:** Across **357** validated accounts (after excluding 43 GDPR deletion requests), overall churn is **27.2%** and paid churn is **23.2%**, representing **$3,929 in lost MRR**.
* **Support Resolution Speed (Primary Operational Driver):** Churned customers waited nearly **3× longer** for ticket resolution than retained users (**median 18.8 hours vs. 6.5 hours**, Mann-Whitney U test, $p < 0.001$).
* **Habit Formation & Activation (Primary Behavioral Driver):** Churn drops sharply from **51.9%** (0 logged events) to **20.6%** (1 event) and **5.3%** (2+ events) ($\chi^2$ test, $p < 0.001$). Active workout tracking retains **99.0%** of activity compared to passive content consumption (~85–86%).
* **Tier Vulnerability:** While **Free** tier churn is highest (**38.3%**), **Enterprise** accounts show elevated churn (**25.6%**) relative to **Pro** (**18.9%**), signaling high-value revenue risk.

---

## Data Architecture (Star Schema)
![Power BI Star Schema](data_model.png)
* **Fact Tables:** `Fact_User_Activity`, `Fact_Support_Tickets`
* **Dimension Tables:** `Dim_Customer`, `Dim_Date`
* **Key DAX Measures:** `Churn Rate`, `Paid Churn Rate`, `MRR Lost`, `2+ Event Activation Rate`, `Median Customer Resolution Time`

---

## Repository Structure
* `fitly_churn_analysis.ipynb` — Data cleaning, GDPR filtering, EDA, and statistical hypothesis testing (Python: `pandas`, `SciPy`, `seaborn`).
* `fitly_tech.pbix` — Interactive Power BI report and Star Schema data model.
* `dashboard.png` / `data_model.png` — Visual previews of the report and dimensional model.
