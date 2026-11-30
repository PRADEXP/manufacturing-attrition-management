# ForgePeople — Manufacturing Employee Attrition Management

Frontend-only React + Vite research prototype for the simulated manufacturing shop-floor attrition study.

## Run locally
1. Install Node.js 18 or newer.
2. Extract this folder and open a terminal inside it.
3. Run `npm install`.
4. Run `npm run dev` and open the local URL printed by Vite.

## Modules
- Dashboard: workforce KPIs, monthly exits, shift findings and model fit.
- Employees: 300 anonymised records, search, filters, details and CSV export.
- Attrition analysis: shift, overtime and downtime comparisons.
- Shop-floor operations: shift overtime, machine downtime, production targets and machine exposure.
- Questionnaire: 22 items and 172 synthetic responses on a five-point Likert scale.
- Statistical analysis: descriptive statistics, chi-square, t-tests, correlation, logistic regression and exploratory factor analysis plan.
- Reports: CSV exports for employee records, questionnaire responses and headline research metrics.
- Settings: restore sample data.

## Research-data integrity note
All employee-level records and questionnaire responses are simulated. Headline metrics in the dashboard reproduce the supplied abstract: 18.3% attrition, shift attrition percentages, overtime comparison and McFadden pseudo-R². The synthetic row-level records are illustrative and are not claimed to be the original dataset used to calculate those abstract results. P-values, coefficients, confidence intervals and factor adequacy diagnostics are not invented. Factor loadings are explicitly illustrative.

No backend, API or database is included. The sample data is generated in `src/data.js` and held in frontend memory. CSV files are created locally in the browser.
