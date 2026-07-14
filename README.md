# Bank Customer Churn Analysis & Dashboard
 
An end-to-end data analysis project identifying key drivers of customer churn for a retail bank, combining Python-based exploratory analysis with an interactive Power BI dashboard for business stakeholders.

## 📊 Project Overview
 
Customer churn directly impacts revenue and acquisition costs for banks. This project analyzes a 10,000-record customer dataset to uncover behavioral and demographic patterns behind churn, and translate insights into an interactive dashboard that business teams can use to identify at-risk customer segments.


## 🎯 Business Problem
 
The bank wants to understand:
- Which customer segments are most likely to churn.
- What behavioral or product-usage factors predict churn.
- How to prioritize retention efforts across geographies and customer profiles.


## 🗂️ Dataset
 
- **Size:** 10,000 customer records
- **Features:** Demographics (Age, Gender, Geography), account details (Balance, Tenure, NumOfProducts, CreditScore), engagement flags (IsActiveMember, HasCrCard), and churn label (Exited)


## 📈 Key Findings
 
- **U-shaped churn pattern by product count** - customers with either very few or several products show higher churn than those with a moderate number.
- **Age risk band** - customers aged 51–60 show the highest churn rate of any age group.
- **Geographic disparity** - Germany shows a notably higher churn rate than France or Spain.
- **Engagement matters** - inactive members churn at a meaningfully higher rate than active members.
- **Data leakage identified** - the `Complain` column was excluded from analysis due to near-perfect correlation with the churn outcome.

## 📊 Dashboard Preview
 
The Power BI dashboard includes three pages:
 
1. **Executive Overview** - KPI cards (total customers, churn rate, avg balance), churn by geography, gender, and age group.
2. **Product & Engagement** - churn by number of products, active vs. inactive member comparison, balance vs. churn analysis.
3. **Customer Segments** - credit score band analysis, high-risk customer list, and interactive slicers for filtering by geography, gender, age, and activity status.

![Churn Dashboard](assets/Customer_Churn_Dashboard.jpg)

## 📌 Business Impact
 
These findings support targeted retention strategies - for example, prioritizing outreach to inactive customers in Germany within the 51-60 age band, and reviewing product bundling strategy for customers with either minimal or excessive product counts.


## 👤 About
 
Project by Bhavika - Data Analyst specializing in Python, SQL, and Power BI. Feel free to connect or reach out for freelance data analysis work.
