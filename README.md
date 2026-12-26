# Zippto Night Owl – Nighttime Profitability Analysis

## Project Overview
Zippto Night Owl is a Data Analytics project that evaluates the profitability of late-night grocery delivery operations.

The project compares Day orders with Night orders (12 AM–4 AM IST) to identify revenue patterns, operational costs, customer behavior, and profitability.

## Business Objective
To determine whether nighttime grocery delivery operations are profitable and identify opportunities to improve business performance.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- Data Analysis
- Data Visualization

## Analysis Performed
This project addresses 12 business questions covering:

1. Total delivered orders
2. City-wise Net GMV
3. Night order share
4. Average Order Value (AOV)
5. On-time delivery performance
6. Contribution margin per order
7. City-wise nighttime profitability
8. Night customer repeat rate
9. Refund rate comparison
10. Duplicate order removal
11. UTC timestamp identification
12. Free-delivery experiment analysis

## Key Findings

| Metric | Result |
|---|---:|
| Total delivered orders | 316,981 |
| Night order share | 16.89% |
| Day AOV | ₹575.30 |
| Night AOV | ₹475.08 |
| Day on-time rate | 66.58% |
| Night on-time rate | 80.31% |
| Day contribution/order | ₹94.88 |
| Night contribution/order | -₹25.62 |
| Night repeat rate | 85.72% |
| Free-delivery experiment lift | +14.85% |

## Key Business Insight
Nighttime operations currently generate a negative contribution margin of ₹25.62 per delivered order, compared with a positive ₹94.88 during daytime operations.

Hyderabad has the highest nighttime loss per order at ₹56.49.

## Business Recommendations
- Review fixed nighttime store operating costs.
- Investigate profitability challenges in Hyderabad and Gurugram.
- Improve nighttime average order value.
- Monitor nighttime refund rates.
- Evaluate the free-delivery experiment before scaling it.

## Repository Contents
- `Zippto_Night_Owl_Profitability_Analysis.ipynb` – Complete Python analysis notebook.
- `README.md` – Project documentation.

## Conclusion
The analysis highlights that nighttime deliveries have strong customer repeat behavior and better on-time performance, but current operating costs make them unprofitable. Targeted cost optimization and city-level improvements are recommended.
