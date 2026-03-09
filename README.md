# SQL-PYTHON-ECOMMERCE PROJECT

## 📌 Project Overview
This project focuses on building a robust data pipeline and performing deep-dive analytics for an e-commerce platform. It showcases the use of **Python** for data preprocessing and database management, and **SQL** for performing complex business intelligence queries.

## 🛠️ Tech Stack
- **Language:** Python 3.x
- **Database:** MySQL
- **Libraries:**
  - `pandas`: Data manipulation and cleaning
  - `mysql-connector-python`: Database connectivity
  - `matplotlib` & `seaborn`: Data visualization
  - `os`: File path management

## 📂 Dataset Details
The project utilizes a comprehensive e-commerce dataset consisting of the following tables:
- **Customers:** Unique identifiers and location details (city, state).
- **Orders:** Order status, timestamps (purchase, delivery, etc.).
- **Order Items:** Product-level data per order, including prices and freight.
- **Payments:** Payment methods, installments, and transaction values.
- **Products:** Categories and physical attributes.
- **Sellers:** Seller locations and IDs.
- **Geolocation:** Detailed zip code coordinates.

## 🚀 Key Features
### 1. Automated Data Ingestion
- Dynamically generates SQL schemas based on CSV headers.
- Handles data type mapping (INT, FLOAT, TEXT, DATETIME).
- Manages missing values (NaN) for seamless SQL insertion.

### 2. Business Intelligence Queries
The project answers critical business questions through three levels of complexity:
- **Basic:** Unique city counts, 2017 order volumes, and state-wise customer distribution.
- **Intermediate:** Monthly trends for 2018, category revenue contribution, and seller rankings by revenue.
- **Advanced:** - **Moving Averages:** Tracking customer spending patterns over time.
  - **Growth Metrics:** Year-over-Year (YoY) sales growth rates.
  - **Customer Retention:** Calculating the percentage of repeat buyers within a 6-month window.
  - **Top Performers:** Identifying the top 3 high-spending customers per year.

## 📊 Visualizations
The notebook includes several graphical representations, such as:
- **Bar Plots:** Comparing top customer spending across different years.
- **Retention Analysis:** Visualizing customer loyalty trends.

## 📂 Project Structure
```text
├── Target_sales_dataset/      # Folder containing raw CSV files
├── python+sql_ecommerce.ipynb # Main Jupyter Notebook with code and analysis
└── README.md                  # Project documentation
