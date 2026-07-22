# 💳 CreditPulse — Loan Default Risk Dashboard

A 3-page Power BI dashboard that turns a raw consumer-loan book into an early-warning system for credit risk — surfacing *who* is likely to default, *why*, and *how much money is exposed* before it becomes a write-off.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-217346?style=flat)
![Domain](https://img.shields.io/badge/Domain-Banking%20%2F%20Credit%20Risk-blue)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

![CreditPulse Dashboard](screenshots/creditpulse_loan_default_risk_dashboard.png)

---

## 📌 Business Problem

Lenders don't lose money because a borrower defaults — they lose money because they didn't see it coming *and* didn't know how much was at stake. Most loan books are analyzed after the fact (delinquency reports, write-off reports), which is reactive by design.

**CreditPulse** reframes the problem as a portfolio-monitoring question a credit risk / collections team would actually ask:

- Which segments of the book carry disproportionate default risk?
- Is risk concentrated in specific borrower profiles (income, employment, credit band) or loan structures (term, purpose, cosigner status)?
- What is the **expected monetary loss**, not just the default *rate*?
- Where should underwriting policy or collections effort be tightened first?

---

## 🗂️ Dataset

**Table:** `Loan_default`

A borrower-level consumer loan dataset with demographic, financial, and loan-structure attributes plus a binary default outcome. Core fields used across the model:

| Category | Fields |
|---|---|
| Borrower profile | `Age`, `Income`, `Education`, `EmploymentType`, `MaritalStatus`, `MonthsEmployed` |
| Credit profile | `CreditScore`, `DTIRatio` (Debt-to-Income), `NumCreditLines` |
| Loan structure | `LoanAmount`, `LoanTerm`, `LoanPurpose`, `InterestRate`, `HasMortgage`, `HasCoSigner` |
| Outcome | `Default` (0/1) |

**Engineered fields (Power Query / calculated columns):**
- `Age Group` — bucketed age bands for cohort analysis
- `Credit Score Band` — Poor / Fair / Good / Excellent tiers
- `Income Band` — low/mid/high income segmentation
- `DTI Risk Flag` — flags borrowers above a high-DTI threshold
- `Is Defaulter` — readable Yes/No version of the raw `Default` flag

---

## 📊 Dashboard Structure

### 1️⃣ Executive Overview
The portfolio at a glance — for a risk manager who has 30 seconds.

**KPI cards:** Total Loans · Total Loan Amount · Default Rate % · Avg Credit Score · Amount at Risk · Avg DTI Ratio

**Visuals:**
- Default Rate % by **Age Group** (clustered column)
- Default Rate % by **Loan Purpose** (clustered column)
- Default Rate % by **Credit Score Band** (clustered column)
- Total Loans by **Employment Type** (donut)

### 2️⃣ Risk & Segmentation
Where the exec view says *"defaults are up,"* this page answers *"defaults are up among whom, and what's it costing us."*

**KPI cards:** High-DTI Default Rate % · Cosigner Default Rate % · No-Cosigner Default Rate % · Expected Loss (Simplified)

**Visuals:**
- Default Rate % pivot — **Credit Score Band × Income Band** (cross-tab risk matrix)
- **Credit Score vs. DTI Ratio** scatter, colored by Is Defaulter (visually clusters high-risk borrowers)
- Default Rate % by **Marital Status** (bar)
- Default Rate % by **DTI Risk Flag** (bar)

![Risk & Segmentation](screenshots/risk_segment.png)

### 3️⃣ Borrower Profile Deep Dive
Drills into the human factors behind the risk numbers.

**KPI cards:** Total Defaulted Loans · Avg Loan-to-Income Ratio · Avg Months Employed · Avg Income

**Visuals:**
- Default Rate % by **Loan Term** (column)
- Default Rate % by **Education** (bar)
- Default Rate % by **Has Mortgage** (bar)
- Default Rate % pivot — **Age Group × Loan Purpose**

![Borrower Profile Deep Dive](screenshots/borrower_profile_deep_dive.png)

---

## 🧮 Analytical Approach

Rather than reporting a single blended default rate, the model is built around **conditional risk decomposition** — measuring default rate *within* segments (credit band, DTI flag, cosigner status, income band) so risk concentration becomes visible instead of averaged away.

Key measure logic includes:
- **Default Rate %** — defaults as a percentage of total loans, recalculated dynamically per filter context (age group, credit band, loan purpose, etc.) using `CALCULATE` + `DIVIDE` patterns
- **Expected Loss (Simplified)** — an approximation of monetary exposure, combining default probability with loan amount at risk, rather than relying on raw default count alone
- **Cosigner / No-Cosigner Default Rate %** — isolates the risk-mitigating effect of a cosigner on repayment behavior
- **High-DTI Default Rate %** — tests whether the classic underwriting heuristic ("high DTI = high risk") actually holds in this book

---

## 🛠️ Tools & Techniques

- **Power BI Desktop** — data modeling, DAX measures, report design
- **Power Query** — data cleaning, banding/segmentation columns (Age Group, Credit Score Band, Income Band, DTI Risk Flag)
- **DAX** — `CALCULATE`, `DIVIDE`, filter-context-aware rate measures, simplified expected-loss calculation
- Visual types used: KPI cards, clustered column/bar charts, donut chart, scatter chart, pivot/matrix tables

---

## 💡 Key Insights
*(fill in with your actual numbers once you're reviewing the published dashboard — a few prompts to guide it:)*
- Which credit score band shows the sharpest jump in default rate?
- Does the DTI-vs-credit-score scatter show a clear high-risk cluster, or is risk more diffuse?
- How much does having a cosigner actually move the default rate?
- Which loan purpose or term carries outsized risk relative to its share of the book?

---

## 📁 Repository Structure
```
CreditPulse-Loan-Default-Risk-Dashboard/
├── CreditPulse — Loan Default Risk Dashboard.pbix
├── screenshots/
│   ├── creditpulse_loan_default_risk_dashboard.png
│   ├── risk_segment.png
│   └── borrower_profile_deep_dive.png
└── README.md
```

---

## 🔗 Connect
Built by **Yogesh Shinde** — Data Analyst | Power BI · SQL · Python
📍 Pune, India

If you're hiring for data analytics roles or want to talk through the modeling decisions in this dashboard, feel free to reach out on LinkedIn.
