# E-Commerce Funnel & Retention Analysis 
This project highlights customer retention patterns and conversion funnel performance, providing data-driven insights to guide strategic decision-making for the e-commerce business.

The goal of this project is to turn raw user activity logs into business metrics to evaluate how well the site converts visitors into customers and how well it retains them over time.
## Tools Used
Google Sheets
Pivot Tables
Formulas: VLOOKUP(), TEXT(), DATEDIF()
Data preparation (filters, calculated fields, cohorts)
## Approach & Methodology
Data Preparation
Filtered raw_user_activity for purchase events.
Created new columns: event_month, first_purchase_month, cohort_age.
Used pivot tables to calculate first purchase dates per user.
## Conversion Funnel
Stages: Product Page View → Cart Open → Purchase.
Counted unique users at each stage.
Added total conversion rate and step-to-step conversion rate.
## Cohort Analysis
Grouped users by month of first purchase.
Calculated cohort ages (0–4 months).
Built pivot tables to count unique users by cohort age.
Retention Rates
Calculated retention by dividing active users at each age by the original cohort size.
Built retention tables to track each cohort month by month.
## Key Findings from the Data
Conversion Funnel → About 1 in 10 users who view a product complete a purchase.
Retention Rates → Acquisition increased in later cohorts, but retention consistently declined.
Best Cohort → The earliest cohort had the strongest retention rate.
## Recommendations
Conversion Funnel: Investigate where users drop between product views and purchases.
Retention: Strengthen post-purchase engagement since later cohorts churn faster.
Cohorts: Keep tracking cohorts monthly to monitor acquisition vs. retention trends.
## Project Structure
conversion_funnel → Funnel of unique users with conversion calculations.
purchase_activity → Filtered purchase-only dataset with added columns.
first_purchase → Pivot table with minimum purchase date per user.
cohort_analysis → Cohorts grouped by first purchase month.
retention_rates → Retention table with cohort percentages.
executive_summary → Results synopsis + analysis description.
table_of_contents → Ordered sheet map with descriptions.
raw_user_activity → Original dataset.
