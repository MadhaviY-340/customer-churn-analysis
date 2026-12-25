# Customer-Churn-Analysis
Customer Churn Analysis using Python (Pandas), SQL and Power BI. I cleaned and explored customer data, studied churn by contract, tenure and charges, built a dashboard to show key trends and suggested ways to improve customer retention.
The project is designed as an end-to-end pipeline — from raw CSV data to a cleaned SQL database, exploratory analysis in Python, and finally an interactive Power BI dashboard for storytelling.
# Project Goals
Import and clean customer churn data using PostgreSQL.
Perform Exploratory Data Analysis (EDA) in Python to uncover churn drivers.
Build an interactive Power BI dashboard to visualize churn KPIs and trends.
Deliver business insights & recommendations to reduce churn.
# 1. Database Creation & Cleaning (SQL)
Loaded raw CSV into PostgreSQL.

Created churn table with all customer attributes.

Performed initial exploration:

% of Gender distribution
Types of Contracts and their percentage
Payment Method distribution
Top 5 Churn Reasons
Checked and handled null values using COALESCE.

Created a cleaned final table churn_final ready for analysis【93†SQL Queries.sql】.
# 2. Exploratory Data Analysis (Python)
Performed detailed EDA in Jupyter Notebook (EDA.ipynb) covering:

Univariate Analysis: Distribution of churn, tenure, charges.

Bivariate Analysis: Crosstabs of churn with contract type, payment method, internet type, and service features.

Key Findings:

Most churned customers were on Month-to-Month contracts, while One-Year and Two-Year contracts showed much lower churn.
Bank Withdrawal users churned the most (34%), while Credit Card users churned less (15%).
Customers paying the highest monthly charges churned the most.
Customers without Online Security, Online Backup, Device Protection, or Customer Support had churn rates of ~29–32%.
# 3. Dashboard Building (Power BI)
Connected Power BI directly to the PostgreSQL database (churn_final table) and built an interactive churn dashboard (Churn Dashboard.pbix).

Dashboard features:

KPI Cards: Total Customers, Churn Rate, Retained Customers.
Bar/Column Charts: Churn by contract type, payment method, internet type.
Map: Customers by state.
Trend Chart: Churn by tenure group.
Stacked Bars: Service features (Online Security, Backup, Support) vs churn.
# 4. Documentation
Prepared this README as a structured project report.
Contains workflow, tech stack, key insights, and recommendations.

