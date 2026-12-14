# PhonePe Transaction & Dispute Analysis

## Project Overview

This project analyzes digital payment transactions, refunds, and customer complaints using Python. The main objective is to identify payment issues, understand customer disputes, and classify transactions based on customer support priority.

The project also includes interactive dashboards to make the analytical results easier to understand.

## Live Dashboards

- [Transaction & Dispute Dashboard](https://faguns20.github.io/Phonepe-transaction-dispute-analysis/transaction_dashboard.html)
- [Customer Support Priority Dashboard](https://faguns20.github.io/Phonepe-transaction-dispute-analysis/priority_dashboard.html)

## Technologies Used

- Python
- Pandas
- NumPy
- Plotly
- OpenPyXL
- Google Colab
- GitHub Pages

## Datasets Used

- `transactions.csv` – Transaction details, payment modes, amounts and transaction status.
- `refunds.xlsx` – Refund requests, amounts and refund status.
- `customer_complaints.json` – Customer complaint details and complaint status.

## Project Objectives

- Analyze transaction success and failure rates.
- Understand payment mode distribution.
- Analyze refunds and customer complaints.
- Identify unresolved payment issues.
- Classify transactions based on support priority.
- Generate reports and interactive visualizations.

## Project Workflow

1. Load datasets directly from GitHub.
2. Perform data profiling and exploration.
3. Clean and validate the datasets.
4. Analyze transactions, refunds and complaints.
5. Aggregate and merge datasets using transaction ID.
6. Identify payment, refund and complaint issues.
7. Classify transactions based on support priority.
8. Generate CSV reports.
9. Create interactive dashboards using Plotly.

## Support Priority Classification

Transactions are classified using predefined rules based on detected issue signals.

| Priority | Criteria |
|---|---|
| High | Two or more issue signals |
| Medium | One issue signal |
| Low | No issue signals |

## Data Visualization

### Transaction & Dispute Dashboard

- Total transactions
- Transaction success rate
- Transaction status distribution
- Payment mode distribution
- Monthly transaction trends
- Complaints by city
- Refund requests by payment mode
- Payment, refund and complaint issues

### Customer Support Priority Dashboard

- High, Medium and Low priority transaction counts
- Priority percentage distribution
- Customer support workload

## Generated Reports

- `report_file.csv` – Detailed transaction, refund, complaint and priority information for 5,000 transactions.
- `summary_file.csv` – Summary of transactions grouped by support priority.
- `transaction_dashboard.html` – Interactive transaction analysis dashboard.
- `priority_dashboard.html` – Interactive support priority dashboard.

## How to Run

1. Open the project notebook in Google Colab.
2. Select Runtime → Run all.
3. The datasets will be automatically loaded from GitHub.
4. All reports and dashboards will be generated in the `phonepe_reports` directory.

## Skills Used

- Data cleaning and preprocessing
- Exploratory data analysis
- Data aggregation and merging
- Data validation
- Rule-based classification
- Data visualization
- Report generation

## Future Improvements

- SQL integration
- Power BI dashboard
- Interactive dashboard filters
- Machine learning-based dispute prediction

## Author

**Fagun Chauhan**

BCA Graduate | MSc AI Systems & ML Engineering Student

## Disclaimer

This project is created for educational and portfolio purposes. It is not affiliated with PhonePe and does not represent its actual business performance.
