# E-Commerce Customer Segmentation Using RFM Analysis

## Project Overview
This project focuses on analyzing e-commerce customer purchasing behavior using **RFM Analysis (Recency, Frequency, Monetary)** and **K-Means Clustering**. The objective is to segment customers based on their purchasing patterns and identify valuable, loyal, at-risk, and inactive customers.

The analysis helps businesses understand customer behavior and develop effective marketing strategies to improve customer retention and sales.

## Objectives
- Analyze customer purchasing behavior.
- Calculate Recency, Frequency, and Monetary values.
- Assign RFM scores to customers.
- Segment customers into meaningful groups.
- Apply K-Means clustering to identify customer groups.
- Build an interactive Power BI dashboard.
- Provide business recommendations based on customer segments.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Excel
- Power BI
- Jupyter Notebook

## Dataset
**Dataset:** Online Retail Dataset

**Source:** [UCI Machine Learning Repository – Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail)

The dataset contains online retail transactions, including invoice details, product information, quantity, price, customer ID, and country.

## Data Cleaning
The following cleaning steps were performed:
- Removed records with missing Customer IDs.
- Removed duplicate records.
- Converted Customer ID into integer format.
- Removed transactions with zero or negative quantities.
- Removed transactions with zero or negative unit prices.
- Created a TotalAmount column using Quantity × UnitPrice.

## RFM Analysis
RFM analysis was performed using three metrics:

- **Recency:** Number of days since the customer's last purchase.
- **Frequency:** Total number of unique invoices/orders made by the customer.
- **Monetary:** Total amount spent by the customer.

RFM scores were assigned to customers based on these three metrics.

## Customer Segmentation
Customers were divided into five segments:

| Customer Segment | Strategy |
|---|---|
| Champions | VIP membership, exclusive offers, and early access |
| Loyal Customers | Loyalty points, rewards, and repeat-purchase discounts |
| At Risk | Personalized emails and special discounts |
| Lost Customers | Win-back campaigns and reactivation offers |
| Others | Targeted promotions |

## K-Means Clustering
K-Means clustering was applied using standardized Recency, Frequency, and Monetary values.

The Elbow Method was used to select the number of clusters.

Three clusters were selected:

| Cluster | Customer Count | Interpretation |
|---|---:|---|
| Cluster 0 | 1,082 | Inactive / Low-value Customers |
| Cluster 1 | 3,230 | Regular Customers |
| Cluster 2 | 26 | High-value Customers |

## Power BI Dashboard
An interactive dashboard was created to visualize customer segmentation and purchasing behavior.

Dashboard visuals include:
- Total Customers
- Champions, Loyal, At Risk, and Lost Customer KPIs
- Customer Segment Distribution
- Customer Distribution by Cluster
- Recency vs Monetary Scatter Chart
- Average Monetary Value by Customer Segment

## Key Findings
- Total customers analyzed: **4,338**
- Lost Customers: **1,074**
- Loyal Customers: **1,000**
- Champions: **942**
- At Risk Customers: **661**
- Others: **661**
- Three distinct customer clusters were identified using K-Means.

## Business Recommendations
- Reward Champions with exclusive benefits to maintain loyalty.
- Encourage Loyal Customers through reward programs.
- Re-engage At Risk Customers using personalized offers.
- Run win-back campaigns for Lost Customers.
- Use targeted promotions to convert Others into loyal customers.

## Project Files
- `Ecommerce_RFM_Analysis.ipynb` – Python analysis and customer segmentation.
- `RFM_Customer_Segmentation.xlsx` – Final RFM analysis dataset.
- `RFM_Analysis_Dashboard.pbix` – Interactive Power BI dashboard.

## Conclusion
This project demonstrates how RFM Analysis and K-Means Clustering can be used to understand customer purchasing behavior and identify different customer groups. The Power BI dashboard provides clear insights that can help businesses make data-driven marketing and customer retention decisions.

---
**Project Category:** Data Analytics  
**Skills:** Python, SQL concepts, Excel, Power BI, RFM Analysis, K-Means Clustering
