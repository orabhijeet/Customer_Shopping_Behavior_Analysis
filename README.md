# Customer Shopping Behavior Analysis

## Project Overview

This project focuses on analyzing customer shopping behavior using Python, Pandas, MySQL, and Power BI. The objective is to explore customer purchase patterns, identify trends, understand customer segments, and generate actionable business insights.

The analysis is based on a dataset containing **3,900 customer purchase records and 18 columns**.

## Business Objectives

- Understand customer purchasing patterns and preferences.
- Analyze revenue and spending behavior across customer segments.
- Identify the impact of discounts and subscriptions on purchases.
- Explore product performance and customer ratings.
- Provide data-driven recommendations to improve business performance.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and manipulation |
| Pandas | Data cleaning and exploration |
| Jupyter Notebook | Python analysis |
| MySQL | Database management and SQL analysis |
| Power BI | Interactive dashboard and visualization |
| Gamma AI | Project presentation |

## Project Workflow

1. **Data Loading:** Imported the dataset into Python using Pandas.
2. **Data Exploration:** Examined dataset structure, data types, summary statistics, and missing values.
3. **Data Cleaning:** Handled missing review ratings using category-wise median imputation and standardized column names.
4. **Feature Engineering:** Created age groups and purchase frequency features.
5. **SQL Analysis:** Loaded the cleaned dataset into MySQL and performed business analysis using SQL queries.
6. **Dashboard Development:** Connected MySQL data to Power BI and created an interactive dashboard.
7. **Business Recommendations:** Summarized insights and recommendations based on the analysis.

## Data Cleaning & Preparation

The dataset contained 3,900 records and 18 columns.

Key data preparation steps included:

- Identifying and handling 37 missing values in `Review Rating`.
- Imputing missing ratings using the median rating within each product category.
- Renaming columns using snake_case naming conventions.
- Creating age groups for customer segmentation.
- Engineering purchase frequency features.
- Reviewing potentially redundant discount-related columns.

## SQL Business Analysis

The following business questions were explored using MySQL:

1. What is the total purchase revenue by gender?
2. Which customers use discounts but spend more than the average purchase amount?
3. What are the top 5 products based on average customer review ratings?
4. How does average purchase amount differ between Standard and Express shipping?
5. How do subscribers and non-subscribers compare in average spending and total revenue?
6. Which 5 products have the highest percentage of discounted purchases?
7. How can customers be segmented into New, Returning, and Loyal groups based on purchase history?
8. What are the top 3 most purchased products in each category?
9. Are repeat buyers (more than 5 purchases) more likely to subscribe?
10. What is the revenue contribution of each customer age group?

## Power BI Dashboard

An interactive Power BI dashboard was developed to visualize customer shopping behavior and present key business metrics.

**Dashboard Preview**

<!-- Add your Power BI dashboard screenshot to the repository and update the filename below. -->

![Power BI Dashboard](dashboard_preview.png.png)

## Key Business Recommendations

Based on the analysis, the project explores recommendations such as:

- Improving subscription strategies to encourage customer retention.
- Introducing loyalty programs for repeat customers.
- Reviewing discount strategies to improve purchase performance.
- Optimizing product positioning based on customer preferences.
- Targeting high-revenue customer age groups through focused marketing campaigns.

## Repository Structure

```text
Customer_Shopping_Behavior_Analysis/
│
├── Customer_Shopping_Behavior_Analysis.ipynb
├── customer_behavior_sql_queries.sql
├── customer_behavior_dashboard.pbix
├── Business_Problem_Document.pdf
├── Customer_Shopping_Behavior_Presentation.pptx
└── README.md
```

## How to Explore This Project

1. Clone or download this repository.
2. Open the Jupyter Notebook to review Python data cleaning and analysis.
3. Run the SQL queries in MySQL using the cleaned dataset.
4. Open the Power BI `.pbix` file to explore the dashboard.

## Author

**Abhijeet Singh Parmar**

- GitHub: [orabhijeet](https://github.com/orabhijeet)
- LinkedIn: [Abhijeet Singh](https://linkedin.com/in/abhijeet-singh-585305259)

---

*This project demonstrates an end-to-end data analytics workflow, from data preparation and SQL analysis to dashboard development and business recommendations.*
