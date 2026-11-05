# PaisaBazar Credit Risk & Portfolio Performance Dashboard (Power BI)

An interactive Power BI dashboard that turns 100,000 monthly customer credit records into risk insights for underwriting and leadership teams: portfolio risk rate, outstanding exposure, repayment behaviour, and compliance violations.

![Dashboard] <img width="1455" height="745" alt="image" src="https://github.com/user-attachments/assets/e99c9540-1c0e-4ff8-a7ba-97c424b4673c" />


**Live Dashboard:** <add your Power BI Service / published link here>

## Business Problem
Lending teams need a single view of portfolio health. Which applications are high risk, what drives that risk, and where should credit-gating rules be tightened? This dashboard answers those questions from eight months of customer data.

## Dataset
- File: `dataset.csv`, 100,000 rows x 28 columns
- Period: 8 months (Month 1-8), about 12,500 unique customers (shown as 13K on the dashboard)
- Key fields: Annual_Income, Outstanding_Debt, Num_Credit_Card, Num_of_Loan, Num_of_Delayed_Payment, Delay_from_due_date, Credit_Utilization_Ratio, Payment_Behaviour, Credit_Score (Good / Standard / Poor)
- Note: the file contains synthetic Name and SSN columns. Mask these before using real customer data.

## Tools & Technologies
Power BI Desktop, DAX, Power Query (data cleaning)

## Risk Logic (DAX)
Each record gets a calculated flag, **`Fraud_Flag`**, set to 1 when **2 or more** of these 4 warning signs are present:
1. Credit utilisation ratio above 80%
2. 3 or more delayed payments
3. 4 or more concurrent loans
4. Credit score classified as "Poor"

## Dashboard KPIs
| KPI | Value |
|---|---|
| Total Applications | 100K |
| Total Customers | ~13K |
| Total High Risk | 54K |
| Total Risk Rate | 54.05% |
| Total Outstanding Exposure | $142.62M |
| Compliance Violations (applicants under 18) | 5,868 |

## Key Insights
- **Risk rate is above 54%.** More than half of applications trigger two or more risk indicators, which points to lenient screening.
- **Credit score mix:** Standard 53.17%, Poor 29%, Good 17.83% of applications.
- **Delays rise sharply with worse credit tier.** Average delay past due date is 29.73 days for Poor, 19.76 for Standard and 10.96 for Good.
- **Debt follows the same pattern.** Average outstanding debt is about $2.1K for Poor, $1.3K for Standard and $0.8K for Good.
- **Month 4 step-up.** Monthly high-risk applications rose from about 6.6K (months 1-3) to about 6.8K from month 4 onward and stayed there.
- **Credit card concentration.** High-risk volume peaks for customers holding 5-7 cards (about 9.6K-9.8K each).
- **Payment behaviour.** The "Low spent, small value payments" segment contributes the most high-risk records (about 18K).
- **Compliance.** 5,868 applications came from applicants under 18, which are legally invalid credit contracts and should be auto-rejected.

## Recommendations
1. Tighten approval rules for applicants with 5+ credit cards and 3+ delayed payments.
2. Investigate what changed in month 4 (campaign, product, or macro factor).
3. Add an automatic age check to block under-18 applications.
4. Use risk-based pricing for the Poor and Standard tiers.

## Notes & Limitations
- `Fraud_Flag` is a **credit-risk** rule, not confirmed fraud detection.
- Outstanding exposure sums debt across all 100K monthly records, so each customer's debt is counted once per month. A latest-month or per-customer view would give a fairer exposure figure.
- In this dataset no record exceeds 80% utilisation, so rule 1 never triggers. The flag is effectively driven by rules 2-4.

## Repository Contents
```
├── project.pbix          # Power BI report
├── dataset.csv           # source data
├── Project Docx.docx     # project write-up
└── screenshots/          # dashboard images
```

## How to Use
1. Download `project.pbix` and open it in Power BI Desktop.
2. If prompted, point the data source to `dataset.csv`.
3. Use the visuals to explore risk by credit score, month, credit cards and payment behaviour.

## Author
Murali Krishna | [LinkedIn](#) | [Email](#)
