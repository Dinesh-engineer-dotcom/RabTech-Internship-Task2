# RabTech-Internship-Task2
Retail Data Analytics - KPI Dictionary, Data Profiling and Data Quality Contract
# Retail Data Analytics – KPI Definition and Data Quality Assessment

## Project Overview

This project focuses on translating an ambiguous retail business requirement into measurable Key Performance Indicators (KPIs) and establishing a data quality framework.

The objective is to define trustworthy data standards, perform data profiling, identify data-quality issues, and document corrective actions to support better business decisions.

## Business Context

- **Domain:** Retail / Commerce
- **Dataset:** Retail Orders Dataset
- **Decision Owner:** Retail Sales Manager
- **Business Goal:** Monitor sales performance, payment performance, and data reliability.

## Tools and Technologies

- Python
- Jupyter Notebook
- Pandas
- Excel
- GitHub

## KPI Dictionary

Eight business KPIs were defined with their formulas, grain, filters, owners, and refresh cadence.

| KPI | Purpose |
|---|---|
| Total Orders | Measures the number of distinct orders |
| Paid Orders | Measures successfully paid orders |
| Payment Success Rate | Measures the percentage of paid orders |
| Units Sold | Measures the total quantity sold |
| Gross Sales | Measures sales before discounts |
| Discount Amount | Measures the total discount provided |
| Net Sales | Measures sales after discounts |
| Average Order Value | Measures average net revenue per paid order |

## Data Quality Assessment

The retail dataset was evaluated across five dimensions.

| Dimension | Measured Result | Status |
|---|---:|---|
| Completeness | 97.22% | Fail |
| Uniqueness | 91.67% | Fail |
| Quantity Validity | 90.91% | Fail |
| Price Validity | 100% | Pass |
| Discount Validity | 90.91% | Fail |
| Date Validity | 90.91% | Fail |
| Customer Segment Consistency | 91.67% | Fail |
| Payment Status Consistency | 91.67% | Fail |
| Freshness | Unverified | Unverified |

### Key Data Quality Issues Identified

- Missing values in required fields.
- Duplicate Order ID.
- Negative quantity.
- Non-numeric quantity value.
- Discount percentage exceeding 100%.
- Invalid and missing order dates.
- Inconsistent capitalization in customer segment and payment status.
- Missing dataset refresh timestamp.

## Data Quality Contract

A data-quality contract was created with defined acceptance thresholds and escalation actions.

| Dimension | Acceptance Threshold |
|---|---|
| Completeness | At least 98% |
| Uniqueness | 100% |
| Validity | At least 99% |
| Consistency | At least 98% |
| Freshness | Within 24 hours |

The contract also defines corrective actions, responsible owners, and escalation procedures for failed checks.

## Project Deliverables

1. `Task2_Data_Profiling.ipynb` – Executable data profiling notebook.
2. `Retail_KPI_Dictionary.xlsx` – KPI definitions and formulas.
3. `Retail_KPI_Actual_Results.xlsx` – Calculated KPI results.
4. `Retail_Data_Quality_Contract.txt` – Data-quality standards and escalation actions.
5. `Retail_Data_Quality_Report.xlsx` – Consolidated profiling results and recommended actions.

## Conclusion

This project demonstrates how raw retail data can be assessed against measurable business and data-quality requirements.

By defining KPIs, performing executable data checks, and establishing a data-quality contract, the project provides a structured foundation for reliable retail analytics and informed business decisions.

---

**Project:** RabTech Academy – Data Analytics Internship  
**Task:** Task 2 – KPI Definition and Data Quality Assessment
