# 🛒 SQL-Python E-Commerce Project
End-to-end e-commerce data analysis using Python &amp; MySQL. Covers data ingestion, cleaning, and 15 SQL queries (basic to advanced) — including moving averages, YoY growth, customer retention rate, and top spender rankings. Visualized with Matplotlib &amp; Seaborn.
📌 Project Overview
This project performs end-to-end data analysis on a real-world e-commerce dataset using Python and MySQL. It covers everything from raw data ingestion and cleaning to advanced SQL querying and data visualization — simulating the work of a data analyst working with a live transactional database.
The dataset is inspired by the Brazilian E-Commerce (Olist) public dataset and includes customers, orders, products, sellers, payments, and geolocation data.

🗂️ Dataset Description
The project works with the following CSV files loaded into a MySQL database:
TableDescriptioncustomers.csvCustomer IDs, cities, states, zip codesorders.csvOrder IDs, status, timestampsorder_items.csvProducts per order, seller, price, freightproducts.csvProduct categories, dimensions, weightpayments.csvPayment types, installments, payment valuesellers.csvSeller IDs, cities, statesgeolocation.csvZip code lat/lng mapping

🛠️ Tech Stack

Python 3.x
MySQL — relational database for storing and querying data
mysql-connector-python — Python–MySQL bridge
Pandas — data manipulation and DataFrame handling
Matplotlib & Seaborn — data visualization
Jupyter Notebook — interactive analysis environment


📊 Analysis Breakdown
🟢 Basic Queries

List all unique cities where customers are located
Count the number of orders placed in 2017
Find the total sales per product category
Calculate the percentage of orders paid in installments
Count the number of customers from each state

🟡 Intermediate Queries

Calculate the number of orders per month in 2018
Find the average number of products per order, grouped by customer city
Calculate the percentage of total revenue contributed by each product category
Identify the correlation between product price and purchase frequency
Calculate total revenue per seller and rank them by revenue

🔴 Advanced Queries

Calculate the moving average of order values for each customer over their order history
Calculate cumulative sales per month for each year
Calculate year-over-year growth rate of total sales
Calculate the customer retention rate (repeat purchases within 6 months)
Identify the top 3 customers by spending in each year


🚀 How to Run This Project
1. Clone the Repository
bashgit clone https://github.com/your-username/sql-python-ecommerce.git
cd sql-python-ecommerce
2. Install Required Libraries
bashpip install pandas matplotlib seaborn mysql-connector-python jupyter
3. Set Up MySQL Database

Create a MySQL database (e.g., ecommerce)
Update the connection credentials in the notebook:

pythonconn = mysql.connector.connect(
    host="localhost",
    user="your_username",
    password="your_password",
    database="ecommerce"
)
4. Load the Data
The notebook automatically reads the CSV files, handles missing values, and loads them into MySQL tables.
5. Run the Notebook
bashjupyter notebook python_sql_ecommerce.ipynb

📁 Project Structure
sql-python-ecommerce/
│
├── python_sql_ecommerce.ipynb   # Main Jupyter Notebook
├── customers.csv
├── orders.csv
├── order_items.csv
├── products.csv
├── payments.csv
├── sellers.csv
├── geolocation.csv
└── README.md

📈 Sample Visualizations
The project includes bar charts, line graphs, and correlation plots for insights such as:

Monthly order trends
Revenue by product category
Top-spending customers per year
Seller revenue rankings
Year-over-year sales growth


🔍 Key Insights

Identified the highest-revenue product categories and top-performing sellers
Revealed monthly and yearly order trends with cumulative sales tracking
Measured customer retention and loyalty behavior over time
Uncovered the correlation between product pricing and purchase volume
