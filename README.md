## 2. Risk register analytics and Power BI dashboard
**Problem:** Find control gaps, loss drivers, KRI breaches and duplicate risks in an enterprise risk register.
**Method:** Generated a synthetic register (152 risks), incident log (300) and 12 months of KRI data in Python. Analysed them in SQL (SQLite), then built a 3-page Power BI dashboard.
**Dashboard:**
- Page 1: residual risk heat map coloured by severity (DAX measure), KPI cards, control effectiveness by category, entity slicer
- Page 2: KRI table with green/amber/red status, KRI trends, incident losses by quarter
- Page 3: 8 duplicate risk pairs identified for merging
**Findings:** 15 Critical risks, 91 risks with overdue reviews, control-execution failures drive the largest losses.
**Files:** Risk_dashboard.pbix, powerbi_page1-3.png, Risk_register_dashboard.ipynb
