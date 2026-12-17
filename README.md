# Retail Sales Analysis Using PostgreSQL

# Project Overview

-This project uses PostgreSQL to explore retail transaction data and answer practical business questions. The analysis focuses on sales performance, product categories, customer purchasing patterns, monthly revenue, and transaction timing.
-SQL is used to inspect the dataset, address selected data-quality issues, summarize transaction records, and produce results that can support business discussions.

# Project Objectives

- Inspect the structure and completeness of the retail sales dataset.
- Standardize gender values and identify records with missing information.
- Measure sales and transaction activity by product category and customer group.
- Identify high-value transactions, top-spending customers, and best-selling months.
- Summarize transaction activity by time-of-day shift.

# Tools and Technologies

- PostgreSQL — relational database used to create, clean, query, and analyze the retail sales table.
- SQL — used for data inspection, filtering, cleaning, aggregation, ranking, and business analysis.
- CSV — File format used to store and import retail sales data.

# Dataset Description

The project uses a transaction-level table named retail_sales. Each row represents a recorded sales transaction identified by transaction_id.


# Dataset Columns

- transaction_id – Unique ID for each transaction.
- sale_date – Date of the sale.
- sale_time – Time of the sale.
- customer_id – Unique ID of the customer.
- gender – Gender of the customer.
- age – Age of the customer
- category – Product category.
- price_per_unit – Price of one product unit.
- quantity – Number of units purchased.
- cogs – Cost of goods sold.
- total_sale – Total sales amount of the transaction.

# Data Cleaning

The report describes the following cleaning workflow:

1. Identify missing values. A SELECT query checks for NULL values in transaction_id, sale_date, sale_time, customer_id, gender, age, category, quantity, price_per_unit, cogs, and total_sale.
2. Remove incomplete records. A DELETE query removes rows with NULL values in those same fields.
3. Standardize gender values. M is updated to Male, and F is updated to Female.
4. Verify the data. SELECT * FROM retail_sales is used to inspect the cleaned table.


# SQL Concepts Used

- Table definition: CREATE TABLE, primary key, and DROP TABLE IF EXISTS.
- Data inspection: SELECT, SELECT *, and DISTINCT.
- Filtering: WHERE, IS NULL, comparison operators, and date conditions.
- Data modification: DELETE and UPDATE.
- Aggregation: SUM, COUNT, COUNT(DISTINCT ...), and AVG.
- Grouping and sorting: GROUP BY and ORDER BY.
- Numeric formatting: ROUND.
- Limiting results: LIMIT.
- Common Table Expressions: WITH.
- Date extraction: EXTRACT(YEAR FROM ...) and EXTRACT(MONTH FROM ...).
- Window functions: RANK() with OVER and PARTITION BY.
- Conditional classification: CASE for time-of-day shifts.


# Business Questions

1. Retrieve all sales made on November 5, 2022.
2. Find Clothing transactions where the quantity is greater than 2 in November 2022.
3. Calculate total sales and transaction count for each product category.
4. Find the average age of customers purchasing Beauty products.
5. Identify transactions with total sales greater than or equal to 1,000.
6. Calculate the number of transactions by gender and product category.
7. Identify the best-selling month in each year.
8. Find the top 5 customers based on total sales.
9. Calculate the number of unique customers in each product category.
10. Categorize transactions into Morning, Afternoon, and Evening shifts.


# Additional Validation

The report includes queries to:

- Count all records using COUNT(*).
- Calculate overall sales using SUM(total_sale).
- Check for repeated transaction_id values using GROUP BY and HAVING COUNT(*) > 1.


# Key Findings

1. Top-Selling Category: Electronics generated the highest sales (313,810), followed by Clothing (311,070) and Beauty (286,840).
2. Customer Demographics: The average age of Beauty customers was 40.39 years.
3. Top Customers: Customer ID 3 had the highest sales (38,440), followed by Customer IDs 1 and 5.
4. Monthly Sales: December recorded the highest sales in both 2022 (72,880) and 2023 (69,145).
5. Sales by Time: Evening had the highest transaction count (1,062), followed by Morning (558) and Afternoon (377).
6. Unique Customers: Clothing had the highest number of unique customers (149), followed by Electronics (144) and Beauty (141).
7. Gender Analysis: Female customers recorded 354 Electronics transactions, while male customers recorded 353 Clothing transactions.



# Business Value

- Better sales decisions: Category-level sales comparisons show which product categories contribute most to recorded sales.
- Improved marketing: Customer demographics and category-level shopping patterns can inform more relevant marketing campaigns.
- Customer retention: High-spending customer segments can be considered for loyalty programs and targeted offers.
- Seasonal planning: December's highest sales in both reported years suggest investigating year-end promotions and inventory preparation.
- Operational planning: The higher evening transaction count can help management assess staffing and checkout requirements during busy periods.
- Customer reach: Unique-customer comparisons can highlight opportunities to attract more customers to categories with lower reach.
- Data-driven decisions: SQL provides a repeatable way to organize, filter, aggregate, and analyze transaction data.



# Conclusion

The analysis provides insights into product category performance, customer demographics, high-spending customers, monthly sales trends, and transaction activity throughout the day. The reported findings can support marketing, inventory, customer-retention, and operational planning.


## Author
Ravi Munagala

