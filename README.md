# BingePlay – Streaming Analytics Project

## Project Overview
BingePlay is a fictional Indian OTT streaming platform developed as part of the Week 4 Advanced SQL project under The Unlox Academy's Data Analytics & Data Science track.

This project focuses on analysing user subscriptions, streaming activity, ratings, content performance, user engagement, and churn signals using SQL and Python. It answers 12 business questions to generate meaningful insights and support data-driven business decisions.

## Project Objective
The main objective of this project is to analyse OTT platform data and identify insights related to:
- Subscription revenue and user growth
- Streaming behaviour across different devices
- User ratings and content performance
- User engagement and binge-watching patterns
- Subscription upgrades and user retention
- Churn signal detection

## Technologies Used
- MySQL
- Python
- Pandas
- SQLAlchemy
- PyMySQL
- Google Colab

## Business Questions & Key Insights

### Q1 – Active Revenue
- Identified 2,340 active subscriptions as of June 30, 2024.
- Calculated monthly recurring revenue of ₹7,84,260.

### Q2 – Signup Momentum
- Analysed monthly user signups from January to June 2024.
- May and June recorded the highest signups, with 600 users each.

### Q3 – Device Analytics
- Analysed streaming sessions, total watch time, average watch time, and completion rates across devices.
- Mobile recorded the highest sessions (50,172) and total watch time (1,504,355 minutes).
- TV recorded the highest average watch time per session (30.04 minutes).
- Laptop achieved the highest completion rate (60.51%).

### Q4 – Rating Distribution
- Analysed the distribution of 5,000 user ratings.
- Identified that 71.34% of ratings were positive (4 or 5 stars).

### Q5 – Originals vs Acquired Content
- Compared BingePlay Originals with acquired content based on show count, IMDb ratings, and release years.
- Originals achieved an average IMDb rating of 7.92, compared to 6.63 for acquired content.

### Q6 – Binge Day Detection
- Identified 414 binge days during Q2 2024.
- User U02956 recorded the highest number of binge days, with 8.

### Q7 – Q1 Signups Who Never Watched
- Identified 226 users out of 1,250 Q1 signups who never watched any content.
- Calculated a never-watched percentage of 18.08%.

### Q8 – Over-Paying Premium/Family Users
- Identified 6 Premium or Family subscribers whose watch history consisted only of Basic-tier content.

### Q9 – Upgrade Success Cohort
- Identified 55 January 2024 users who upgraded from Basic to Premium or Family and remained active.
- Calculated an average upgrade time of 64.96 days.

### Q10 – Cliffhanger Comebacks
- Identified 4,345 cliffhanger comeback events.
- Rayalaseema Raga recorded the highest number of comeback events, with 64.

### Q11 – Consecutive-Week Engagement
- Identified 1,675 users with at least four consecutive active weeks.
- The longest consecutive engagement streak was 26 weeks.

### Q12 – Churn Signal Detection
- Identified 521 users whose watch time dropped by 50% or more in June compared to May 2024.
- Highlighted users who may be at risk of churn.

## SQL Concepts Implemented
- SELECT, WHERE, GROUP BY, ORDER BY
- Aggregate functions (COUNT, SUM, AVG)
- JOINs
- Subqueries
- Common Table Expressions (CTEs)
- CASE WHEN
- NOT EXISTS
- Self-Join
- Date functions
- Window functions
- ROW_NUMBER()
- Gaps-and-Islands technique
- Conditional aggregation

## Project Workflow
1. Installed and configured MySQL Server.
2. Created a MySQL user and database connection.
3. Imported the BingePlay database.
4. Connected MySQL with Python using SQLAlchemy and PyMySQL.
5. Executed SQL queries to answer 12 business questions.
6. Retrieved query results using Pandas.
7. Analysed results and generated business insights.

## Business Impact
This project demonstrates how SQL-based data analysis can help an OTT platform:
- Monitor subscription revenue.
- Understand user acquisition trends.
- Improve content recommendations.
- Analyse viewer engagement.
- Identify inactive and high-value users.
- Detect potential churn.
- Support subscription optimization and retention strategies.

## Learning Outcomes
- Gained practical experience in advanced SQL querying.
- Improved understanding of relational databases and MySQL.
- Implemented complex analytical queries using CTEs and window functions.
- Learned to analyse streaming data using Python and Pandas.
- Developed skills in translating business questions into SQL queries.
- Strengthened data-driven problem-solving and business interpretation skills.

## Project Details
Organization: The Unlox Academy

Track: Data Analytics & Data Science

Project: Week 4 – Advanced SQL

Platform: BingePlay – Fictional Indian OTT Streaming Service

## Conclusion
The BingePlay Streaming Analytics Project demonstrates the application of advanced SQL and Python in analysing OTT platform data. By answering 12 business questions, the project provides insights into revenue, user behaviour, content performance, engagement, subscription upgrades, and churn detection.

This project helped develop practical data analytics skills and an understanding of how data-driven insights can support business decision-making.
