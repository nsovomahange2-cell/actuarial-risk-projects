# Actuarial and Risk Projects

Two portfolio projects using synthetic data. All assumptions are illustrative.

## 1. ORSA mini-model (Python)
**Problem:** Can a fictional life insurer (Demo Life) stay above a 150% solvency risk appetite floor under stress?
**Method:** 1,000 synthetic 20-year term policies, cash flow projection, Best Estimate Liability, own funds, required capital and six stress scenarios.
**Results:** Base solvency ratio 182%. Mortality +25% gives 126% (breach). Combined stress (mortality +25%, lapse -50%, equity -30%) gives 71% (breach).
**Insight:** Mortality is the dominant risk, lapses must be tested in both directions, and risks compound in combination.
**Files:** ORSA_mini_model.ipynb, ORSA_results (3).xlsx, solvency_chart (3).png

## 2. Risk register analytics and Power BI dashboard
**Problem:** Find control gaps, loss drivers, KRI breaches and duplicate risks in an enterprise risk register.
**Method:** Generated a synthetic register (152 risks), incident log (300) and 12 months of KRI data in Python. Analysed them in SQL (SQLite), then built a 3-page Power BI dashboard.
**Dashboard:**
- Page 1: residual risk heat map coloured by severity (DAX measure), KPI cards, control effectiveness by category, entity slicer
- Page 2: KRI table with green/amber/red status, KRI trends, incident losses by quarter
- Page 3: 8 duplicate risk pairs identified for merging

**Findings:** 15 Critical risks, 91 risks with overdue reviews, and control-execution failures drive the largest losses.
**Files:** Risk_dashboard.pbix, powerbi_page1-3.png, Risk_register_dashboard.ipynb, pbi_*.csv
