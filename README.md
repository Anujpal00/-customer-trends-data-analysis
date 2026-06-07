# Customer Shopping Behavior Analysis

## Project Overview
This project analyzes customer shopping behavior using a retail transactions dataset. The analysis is performed primarily in `Customer_Shopping_Behavior_Analysis.ipynb`, with additional SQL queries saved in `customer_behavior_sql_queries.sql`.

The goal is to understand purchase trends, customer segments, product performance, discount behavior, and database integration for business intelligence.

## Project Files
- `customer_shopping_behavior.csv` - raw dataset of customer transactions.
- `Customer_Shopping_Behavior_Analysis.ipynb` - Jupyter Notebook containing dataset loading, cleaning, feature engineering, and database upload examples.
- `customer_behavior_sql_queries.sql` - SQL file with analytic queries answering key business questions.
- `customer_behavior_dashboard.pbix` - Power BI dashboard file (supplementary visualization asset).
- `Customer Shopping Behavior Analysis.pdf` - exported analysis report.
- `Business Problem Document.pdf` - project problem statement.
- `Customer-Shopping-Behavior-Analysis.pptx` - project presentation.

## Dataset Description
The dataset includes transaction-level records with the following columns:

- Customer ID
- Age
- Gender
- Item Purchased
- Category
- Purchase Amount (USD)
- Location
- Size
- Color
- Season
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Promo Code Used
- Previous Purchases
- Payment Method
- Frequency of Purchases

## Notebook Workflow
The notebook performs the following steps:

1. Load dataset using `pandas`.
2. Inspect the data with `head()`, `info()`, `describe()`, and null value counts.
3. Impute missing `Review Rating` values using the median rating within each product category.
4. Standardize column names to snake_case and rename `Purchase Amount (USD)` to `purchase_amount`.
5. Create new analytical features:
   - `age_group` using quartiles labeled `Young Adult`, `Adult`, `Middle-aged`, `Senior`
   - `purchase_frequency_days` mapped from `frequency_of_purchases`
6. Drop the redundant `promo_code_used` column.
7. Demonstrate loading the cleaned data into relational databases:
   - PostgreSQL
   - MySQL
   - Microsoft SQL Server

## SQL Analysis
The SQL file contains queries for business questions including:

- Revenue by gender
- Discount users with above-average spending
- Top products by average review rating
- Average purchase amount by shipping type
- Comparison of subscribed vs non-subscribed customers
- Products with highest discount usage rate
- Customer segmentation by previous purchases
- Top products within each category
- Subscription behavior among repeat buyers
- Revenue contribution by age group

## Setup Instructions

### Python Environment
Recommended packages:

- pandas
- sqlalchemy
- psycopg2-binary
- pymysql
- pyodbc

Install packages in your Python environment:

```bash
pip install pandas sqlalchemy psycopg2-binary pymysql pyodbc
```

### Running the Notebook
1. Open `Customer_Shopping_Behavior_Analysis.ipynb` in Jupyter Lab or Jupyter Notebook.
2. Run cells sequentially to inspect, clean, and transform the dataset.
3. Update database credentials if you want to load data into PostgreSQL, MySQL, or SQL Server.

### Running the SQL Queries
1. Load the cleaned dataset into a database table named `customer`.
2. Open `customer_behavior_sql_queries.sql` in your SQL client.
3. Execute the queries to generate business insights.

## Notes
- The notebook currently uses placeholder credentials for database connections. Replace them with your own secure credentials before executing.
- The dataset includes several categorical and numerical variables suitable for segmentation, revenue analysis, and customer retention studies.

## How to Use This Repository
- Review the business problem and project deliverables in the provided PDF and presentation files.
- Explore the dataset and feature engineering in the notebook.
- Use the SQL file to validate insights and build reports in a relational database.
- Optionally open the Power BI file to view dashboard visualizations.
