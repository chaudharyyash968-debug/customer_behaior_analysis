Customer Shopping Behavior Analysis

A data analytics project that finds out who buys, what they buy, and how discounts, subscriptions, and shipping affect spending.


Overview

I analyzed customer shopping data to answer simple business questions:

--Which customers bring in the most revenue?
--Do subscribers spend more than non-subscribers?
--Which products are rated best, and which depend on discounts?
--How loyal are the customers?

I cleaned the data in Python, answered 10 questions with SQL, built a Power BI dashboard, and shared the findings in a report and a Gamma presentation.


Dataset

--File: customer_shopping_behavior.csv
--Size: 3,900 rows and 18 columns
--Customer details: age, gender, location, subscription status, previous purchases
--Product details: item, category, size, color, season
--Purchase details: amount, review rating, shipping type, discount, payment method
--Missing data: 37 missing values in Review Rating, no duplicates


Tools

--Python (pandas, SQLAlchemy)
--PostgreSQL (the SQL also works on MySQL or SQL Server with small changes)
--Power BI
--Gamma
--Git and GitHub


Steps

--Load and explore: read the CSV in Python and checked the data types, summary statistics, and missing values.
--Clean: filled missing ratings with the median rating of each category, renamed columns, created age_group and purchase_frequency_days, and dropped promo_code_used        because it was the same as discount_applied.
--Load into PostgreSQL: saved the clean data in a table called customer.
--Analyze with SQL: wrote 10 queries on revenue, discounts, ratings, shipping, subscriptions, and customer groups.
--Build the dashboard: created an interactive Power BI dashboard.
--Report and presentation: wrote a short report and made a presentation in Gamma.


Dashboard

The dashboard (Customer_behavior_Dashboard.pbix) shows:

--Number of customers, average purchase amount, and average rating
--Revenue and customers by age group and by category
--Subscription split
--Filters for gender, category, subscription, and shipping type


Results

--Total revenue is about $233K, with an average purchase of $59.76 and an average rating of 3.75 out of 5.


--Male customers brought in about $158K and female customers about $75K.
--Clothing is the top category, with about 45% of revenue.
--Subscribers do not spend more than non-subscribers ($59.49 vs $59.87).
--Most customers are loyal: 3,116 loyal, 701 returning, and 83 new.
--About 43% of orders use a discount.
--Express shipping has a slightly higher average spend than Standard ($60.48 vs $58.46).
--Gloves, Sandals, Boots, Hat, and Skirt are the top-rated products.


Dashboard --- https://github.com/chaudharyyash968-debug/customer_behaior_analysis/blob/main/Dashboard.png
