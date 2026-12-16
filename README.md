# MySQL-Module-End-Assignment
E-Commerce  Customer Churn Analysis
Project Overview:This project analyzes historical transactional and behavioral customer data in MySQL to uncover patterns and key drivers of customer churn in an e-commerce business. By cleaning raw records, standardizing attributes, and querying customer segments, the analysis provides actionable insights to improve customer retention and reduce attrition.
Tools & SQL Concepts Used:
-RDBMS: MySQL
-Techniques: DDL (CREATE, ALTER, DROP), DML (INSERT, UPDATE, DELETE), Aggregations (COUNT, AVG, SUM, MAX), GROUP BY & HAVING, CASE statements, Subqueries, and INNER JOIN.

1. Data Cleaning:
 Missing Value Imputation:
-Imputed mean values (rounded to the nearest integer) for WarehouseToHome, HourSpendOnApp, OrderAmountHikeFromlastYear, and DaySinceLastOrder.
- Imputed mode values for Tenure, CouponUsed, and OrderCount.
Outlier Removal: Removed records where WarehouseToHome exceeded 100.
Value Standardization:
Replaced "Phone" in PreferredLoginDevice and "Mobile" in PreferedOrderCat with "Mobile Phone".
Standardized PreferredPaymentMode by replacing "COD" with "Cash on Delivery" and "CC" with "Credit Card".
2. Data Transformation:
Column Renaming:
- PreferedOrderCat -> PreferredOrderCat
-HourSpendOnApp -> HoursSpentOnApp
created new column:
  -Added ComplaintReceived ("Yes" if Complain = 1, else "No").
- Added ChurnStatus ("Churned" if Churn = 1, else "Active").
column dropping: Dropped the Churn and Complain columns .
3.data exploration and analysis:
Key business questions answered using SQL aggregations, filtering, conditional logic (CASE), and subqueries.

4.Joins (customer_returns)
Created  the customer_returns table inside the ecomm database.
Joined customer_returns with customer_churn on CustomerID to inspect return and refund details specifically for churned customers who submitted complaints.
