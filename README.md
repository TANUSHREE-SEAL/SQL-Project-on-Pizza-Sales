# SQL-Project-on-Pizza-Sales
🍕 **SQL Project: Pizza Sales Analysis**

📌 **Project Overview**-

This project focuses on analyzing pizza sales data using SQL. The goal is to extract meaningful insights such as revenue, customer ordering patterns, and product performance by writing efficient SQL queries.
Through this project, different business-related questions are solved using database operations like JOIN, GROUP BY, aggregation functions, and subqueries.

🎯 **Objectives**-

Analyze total sales and revenue
Identify best-selling pizzas
Understand customer ordering behavior
Explore time-based trends in orders
Evaluate category-wise performance

🗂️ **Database Schema**-

The project uses the following tables:
1. **orders**-
order_id – Unique ID for each order
date – Order date
time – Order time
2. **order_details**-
order_details_id – Unique ID for each record
order_id – References orders table
pizza_id – References pizzas table
quantity – Number of pizzas ordered
3. **pizzas**-
pizza_id – Unique pizza ID
pizza_type_id – References pizza_types table
price – Price of pizza
size – Size (Small, Medium, Large, etc.)
4. **pizza_types**-
pizza_type_id – Unique pizza type ID
name – Name of pizza
category – Category (Veg, Non-Veg, etc.)
ingredients – Ingredients used

🔑 **Keys**-

Primary Keys: order_id, pizza_id, pizza_type_id

Foreign Keys:
order_id in order_details
pizza_id in order_details
pizza_type_id in pizzas

📊 **Key Analysis & Queries**-

1. Total Orders-
Calculated total number of orders placed.
2. Total Revenue-
Computed total revenue using:
revenue = price × quantity
3. Highest Priced Pizza-
Identified the most expensive pizza available.
4. Most Common Pizza Size-
Found which pizza size is ordered the most.
5. Top 5 Ordered Pizza Types-
Retrieved top 5 pizzas based on quantity sold.
6. Category-wise Quantity-
Analyzed total quantity sold for each pizza category.
7. Orders by Time-
Studied distribution of orders by hour to understand peak times.
8. Category Distribution-
Determined how different categories contribute to total sales.
9. Average Pizzas per Day-
Calculated daily average number of pizzas ordered.
10. Top 3 Pizzas by Revenue-
Identified pizzas generating highest revenue.
11. Revenue Contribution (%)-
Calculated percentage contribution of each pizza type to total revenue.
12. Cumulative Revenue-
Analyzed how revenue grows over time.
13. Top 3 Pizzas per Category-
Found best-performing pizzas within each category.

🛠️ **Tools & Technologies**-

SQL (MySQL / PostgreSQL)
Database concepts (Joins, Aggregations, Subqueries)
Data Analysis Techniques

📈 **Key Insights**-

Certain pizza types contribute significantly to revenue
Peak order times can be identified for business optimization
Large-size pizzas are often more popular
A small number of pizzas drive most of the sales

🚀 **Conclusion**-

This project demonstrates how SQL can be used to analyze real-world business data and generate actionable insights. It helps in understanding customer preferences, improving sales strategies, and optimizing product offerings.

🙋‍♀️ **About Me**-

Hi, my name is Tanushree Seal.
In this project, I have used SQL queries to analyze pizza sales data and answer business-related questions.

⭐ If you like this project
Feel free to ⭐ star the repository and share your feedback!

<img width="1888" height="864" alt="Screenshot 2026-04-13 220852" src="https://github.com/user-attachments/assets/ed1cf2c3-3a6f-4d28-9afa-c2c089787320" />
