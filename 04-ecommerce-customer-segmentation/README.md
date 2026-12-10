# E-commerce Customer Clustering for Better Marketing Strategy
### Customer Segmentation Using RFM Analysis & K-Means Clustering

**Author:** Muhammad Maulana  
**Date:** December 2026

[![Google Colab](https://img.shields.io/badge/Google%20Colab-Open%20Notebook-orange?logo=googlecolab)](https://colab.research.google.com/drive/1hkK48EkDu_Zpg_BweFFR3MnxMmk5MvlH#scrollTo=UuaotgXqzMR1)

---

## 1. Project Overview

This project applies customer segmentation techniques to e-commerce transaction data to identify distinct customer groups based on their purchasing behavior.

Using RFM analysis (Recency, Frequency, and Monetary Value) combined with K-Means clustering, the project identifies customer behavioral patterns and translates them into actionable marketing strategies.

The objective is to help businesses better understand their customers, improve retention, increase customer value, and develop more targeted marketing campaigns.

## 2. Business Problems

E-commerce businesses often approach customers with similar marketing strategies despite differences in purchasing behavior and customer value.

This project addresses three key business questions:

- How is the overall e-commerce business performing?
- Which customer groups contribute the most to revenue?
- How can customer segmentation help businesses develop more effective marketing strategies?

## 3. Project Objectives

1. **Evaluate Overall Business Performance:** Analyze transaction volume, revenue, completed transactions, and cancellation rates.
2. **Identify Distinct Customer Segments:** Apply K-Means clustering to group customers based on purchasing behavior.
3. **Develop Data-Driven Marketing Strategies:** Generate recommendations to improve retention, conversion, and customer value.

## 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Google BigQuery | Data extraction and SQL analysis |
| SQL | Customer-level metric calculation |
| Python | Data preprocessing and clustering |
| Pandas & NumPy | Data manipulation |
| Scikit-learn | Feature scaling and K-Means |
| Google Colab | Python development |
| Tableau | Data visualization |

## 5. Methodology

### Step 1: Data Extraction & SQL Analysis

Extracted transaction data from Google BigQuery and joined transaction records with customer information.

Calculated the following customer-level metrics:

- **Recency:** Number of days since the customer's last transaction.
- **Frequency:** Total number of transactions.
- **Monetary Value:** Total value of completed transactions.
- **Cancellation Rate:** Proportion of cancelled transactions.
- **Average Order Value (AOV):** Average value per completed transaction.

#### SQL Query

The following query aggregates transaction-level data into customer-level metrics using a Common Table Expression (CTE).

```sql
WITH CTE1 AS (
    SELECT
        t.user_id,
        MAX(DATE(t.transactions_timestamps)) AS last_date_trx,

        SUM(
            CASE
                WHEN t.status = 'completed'
                THEN t.total_amount
                ELSE 0
            END
        ) AS total_amount,

        SUM(
            CASE
                WHEN t.status = 'canceled'
                THEN t.total_amount
                ELSE 0
            END
        ) AS total_canceled_amount,

        COUNT(DISTINCT t.transactions_id) AS total_transactions,

        COUNT(
            DISTINCT CASE
                WHEN t.status = 'completed'
                THEN t.transactions_id
            END
        ) AS total_completed_trans,

        COUNT(
            DISTINCT CASE
                WHEN t.status = 'canceled'
                THEN t.transactions_id
            END
        ) AS total_canceled_trans

    FROM `nextproject-516307.DES_Ecom.transactions` AS t
    GROUP BY t.user_id
)

SELECT
    CTE1.*,

    DATE_DIFF(
        DATE '2023-01-01',
        DATE(CTE1.last_date_trx),
        DAY
    ) AS recent_transaction,

    ROUND(
        SAFE_DIVIDE(
            total_canceled_trans,
            total_transactions
        ),
        2
    ) AS cancellation_rate,

    SAFE_DIVIDE(
        total_amount,
        total_completed_trans
    ) AS AOV

FROM CTE1
JOIN `nextproject-516307.DES_Ecom.users` AS u
    ON CTE1.user_id = u.user_id;
```

### Step 2: Exploratory Data Analysis (EDA)

Conducted exploratory analysis to understand purchasing patterns and overall business performance.

Key areas:
- Overall transaction performance.
- Customer purchasing frequency.
- Customer recency distribution.
- Transaction cancellation patterns.
- Revenue contribution by purchasing frequency.

### Step 3: Data Preprocessing & Feature Engineering

Prepared customer-level data for clustering using four behavioral features:

- Recency
- Frequency
- Monetary Value
- Cancellation Rate

Applied **RobustScaler** to standardize feature scales and reduce the influence of extreme values.

### Step 4: K-Means Clustering

Applied K-Means clustering using Python and Scikit-learn.

Evaluated the number of clusters using:
- Elbow Method
- Silhouette Analysis

Selected K = 4 to develop four distinct customer segments.

### Step 5: Customer Profiling & Visualization

Analyzed the characteristics of each cluster based on purchasing behavior, spending patterns, and cancellation activity.

Visualized the results using Tableau to communicate findings and support business recommendations.

## 6. Key Business Findings

### Overall Business Performance

| Metric | Result |
|---|---:|
| Unique Customers | 7,963 |
| Total Transactions | ~19,000 |
| GMV | Rp15.31 Billion |
| Average Order Value | Rp1.24 Million |
| Cancellation Rate | 35.7% |
| Cancelled Transactions | ~6,800 |

### Finding 1: Significant Revenue Opportunity from Cancellations

Approximately 35.7% of transactions were cancelled, representing around Rp9.8 billion in associated transaction value.

This highlights an opportunity to investigate cancellation drivers and improve transaction completion.

### Finding 2: Customer Inactivity

Approximately 61.57% of customers had not recorded a transaction in more than 180 days.

Furthermore, 34.42% had a transaction gap exceeding 365 days.

This indicates an opportunity for customer reactivation through targeted win-back campaigns.

### Finding 3: Repeat Customers Drive Revenue

Repeat buyers represent approximately 39.5% of the customer base but contribute around 95.5% of total revenue.

This highlights the importance of customer retention and encouraging repeat purchases.

## 7. Customer Segmentation Results

K-Means clustering identified four distinct customer segments.

| Cluster | Customer Segment | Customers | Key Characteristics |
|---|---|---:|---|
| 0 | Inactive, Low-Value | 1,355 | Long recency, low spending, 30.85% cancellation rate |
| 1 | Consistent Buyers | 3,422 | Strong purchasing activity, lowest cancellation rate (6.89%) |
| 2 | High-Value Customers | 1,329 | Highest average spending (Rp6.79M), 18.41% cancellation rate |
| 3 | Non-Converting | 1,857 | Zero completed transactions, 100% cancellation rate |

### Cluster Profiles

**Cluster 0 – Inactive, Low-Value Customers**
- Longest median recency: 696 days.
- Low average monetary value.
- High cancellation activity.

**Cluster 1 – Consistent Buyers**
- 5,148 completed transactions.
- Lowest cancellation rate.
- Consistent purchasing behavior.

**Cluster 2 – High-Value Customers**
- Highest average monetary value.
- 5,797 completed transactions.
- Significant contribution to completed transaction value.

**Cluster 3 – Non-Converting Customers**
- Zero completed transactions.
- 4,539 cancelled transactions.
- 100% cancellation rate.

## 8. Marketing Strategies & Business Recommendations

| Customer Segment | Marketing Strategy | Business Objective |
|---|---|---|
| Inactive, Low-Value | Personalized discounts and win-back campaigns | Reactivate inactive customers |
| Consistent Buyers | Loyalty programs and personalized recommendations | Improve retention and purchase frequency |
| High-Value Customers | VIP membership and premium recommendations | Protect revenue and increase customer lifetime value |
| Non-Converting | Investigate cancellation reasons and improve checkout experience | Improve conversion and reduce cancellations |

### Recommended KPIs

- **Inactive Customers:** Reactivation Rate, Repeat Purchase Rate.
- **Consistent Buyers:** Retention Rate, Purchase Frequency.
- **High-Value Customers:** Average Order Value (AOV), Customer Lifetime Value (CLV).
- **Non-Converting Customers:** Cancellation Rate, Conversion Rate.

## 9. Conclusion

This project demonstrates how SQL, exploratory data analysis, and unsupervised machine learning can transform transactional data into actionable business insights.

By combining RFM analysis with K-Means clustering, the project identified four distinct customer segments with different purchasing behaviors, spending patterns, and cancellation characteristics.

The findings suggest that businesses should adopt differentiated marketing strategies rather than treating all customers equally.

Customer reactivation, retention optimization, high-value customer management, and cancellation reduction represent key opportunities to improve overall e-commerce performance.

## 10. Project Resources

| Resource | Link |
|---|---|
| Google Colab Notebook | [Open Notebook](https://colab.research.google.com/drive/1hkK48EkDu_Zpg_BweFFR3MnxMmk5MvlH#scrollTo=UuaotgXqzMR1) |
| SQL Analysis | Included in this README |
| Project Presentation | See Presentation folder |
| Tableau Dashboard | Add dashboard link here |

---

**Muhammad Maulana**  
[GitHub Profile](https://github.com/Lana210507)
