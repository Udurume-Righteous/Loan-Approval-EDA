# Loan Approval EDA

Exploratory data analysis on loan applications. The analysis looks at which applicant characteristics are associated with loan approval, and where approval decisions may deserve a second look.

## What's in this repo
- `Loan_Prediction_Analysis.ipynb`: the full analysis, covering data cleaning, preprocessing, EDA, insights, recommendations and conclusion
- `train.csv`: 614 past loan applications with the approval decision
- `test.csv`: 367 applications without a decision (used for consistent cleaning only)
- Loan_Approval_Analysis_Report.pdf: the written report

## Key findings
- 422 of 614 applications (68.7%) were approved.
- Credit history is the strongest factor in approval decisions: 79.6% of applicants whose credit history meets the guidelines were approved, against 7.9% of those who did not. Separately, 89.6% of all approved loans went to applicants who met the guidelines.
- Semiurban applicants were approved most often (76.8%) and rural applicants least often (61.5%).
- Married applicants, graduates and applicants with a co-applicant were approved more often.
- Income and loan size and repayment burden have almost no relationship with approval

## Tools used
Python, pandas, matplotlib, seaborn
