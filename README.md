# Netflix India Subscription & Support Priority Analytics

## Project Overview

The **Netflix India Subscription & Support Priority Analytics** project focuses on understanding subscription-related issues and improving customer support prioritization through data analysis.

The project brings together subscription records, payment attempts, cancellation feedback, and customer support tickets to build a consolidated view of customer activity and potential service risks.

Using Python and Pandas, the data is cleaned, transformed, analysed, and combined to identify customers who may require additional attention. A priority-based approach is then used to classify cases and recommend suitable support actions.

The objective is to turn operational data into meaningful insights that can help support teams make better-informed decisions.

> **Note:** This project uses synthetic data for educational and analytical purposes. It is not affiliated with or officially connected to Netflix.

## Business Objectives

- Analyse subscription and payment-related activities.
- Identify failed payments and repeated payment attempts.
- Understand customer cancellation feedback and refund requests.
- Examine support tickets, escalations, and resolution-related issues.
- Identify subscriptions that may require immediate attention.
- Assign support priority levels based on defined business rules.
- Generate structured reports to support operational decision-making.

## Key Features

- **Data Cleaning:** Handles missing values, inconsistent formats, duplicate records, and data type issues.
- **Payment Analysis:** Identifies failed transactions, payment risks, and repeated payment attempts.
- **Customer Feedback Analysis:** Examines cancellation reasons, negative feedback, and refund requests.
- **Support Ticket Analysis:** Tracks open tickets, escalations, customer sentiment, and SLA exposure.
- **Data Integration:** Combines multiple operational datasets while preserving subscription-level records.
- **Priority Classification:** Categorizes subscriptions into Critical, High, Medium, and Low priority levels.
- **Recommended Actions:** Generates suggested actions based on identified customer risks.
- **Report Generation:** Exports detailed CSV reports and Excel summaries.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning, transformation, and aggregation |
| NumPy | Numerical operations |
| Google Colab | Development and execution environment |
| SQLite | Database-related analytical work, where applicable |
| Excel | Summary reporting and data presentation |
| CSV / JSON | Input data formats and report exports |

## Skills Demonstrated

| Data Cleaning and Preprocessing |

| Exploratory Data Analysis |

| Data Integration and Merging |

| Business Rule Implementation |

| Customer Risk Analysis |

| Payment and Support Analytics |

| Data Aggregation and Validation |

| Automated Report Generation |

| Python and Pandas Programming |

## Project Workflow

The project follows a structured analytics workflow:

1. **Data Loading:** Import subscription, payment, subscriber, plan, feedback, and support ticket datasets.
2. **Data Cleaning:** Standardize columns, handle missing values, validate records, and prepare the datasets for analysis.
3. **Payment Analysis:** Calculate payment failures, retry patterns, and billing risk indicators.
4. **Reference Data Integration:** Connect subscriber and plan information with subscription records.
5. **Feedback Analysis:** Aggregate cancellation feedback, negative sentiment, and refund requests.
6. **Support Analysis:** Examine ticket volumes, escalations, and SLA exposure.
7. **Data Consolidation:** Combine the analytical results into a subscription-level master dataset.
8. **Priority Assessment:** Apply business rules to identify support priority levels.
9. **Action Recommendations:** Generate recommended actions and structured AI-ready prompts.
10. **Reporting:** Export the final report and summary workbook for further analysis.

## Support Priority Framework

Each subscription is assigned a priority based on payment, retention, and support-related risk indicators.

| Priority | Description |
|---|---|
| Critical | Multiple high-risk indicators involving support escalation and payment or retention concerns. |
| High | Significant support or combined billing and retention concerns. |
| Medium | Payment, retention, or open-ticket issues requiring attention. |
| Low | No major risk indicators identified; routine monitoring is appropriate. |

The classification is based on predefined analytical rules rather than an actual Netflix customer support system.
