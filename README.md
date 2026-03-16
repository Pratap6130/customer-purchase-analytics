# Customer Shopping Behavior Analysis

A comprehensive end-to-end data analytics project analyzing customer shopping behavior, purchase patterns, and demographic trends using Python, SQL, and data visualization.

## Project Overview

This project demonstrates a complete data analytics workflow applied to a real-world customer dataset containing **3,900+ transaction records**. The analysis covers customer segmentation, revenue analysis, product performance, and purchase behavior insights.

### Key Objectives
- **Data Cleaning & Transformation**: Prepare raw customer data for analysis using Python and Pandas
- **Exploratory Data Analysis (EDA)**: Understand data distributions, patterns, and relationships
- **SQL-Based Analytics**: Extract actionable insights using advanced SQL queries
- **Business Intelligence**: Generate key metrics for strategic decision-making

## Dataset

**customer_shopping_behavior.csv** - Contains 3,900+ records with the following attributes:
- **Customer Information**: Customer ID, Age, Gender, Location
- **Purchase Details**: Item Purchased, Category, Purchase Amount, Payment Method
- **Product Attributes**: Size, Color, Season
- **Purchase Behavior**: Previous Purchases, Frequency, Subscription Status, Discount Applied
- **Logistics**: Shipping Type, Review Rating

## Project Structure

```
├── customer_shopping_behavior.csv          # Raw customer dataset (3,900+ records)
├── Customer_Shopping_Behavior_Analysis.ipynb  # Data cleaning & EDA (Python)
├── customer_behavior_sql_queries.sql       # Business analytics queries (10 queries)
└── README.md                               # Project documentation
```

## Analysis & Findings

### Key Questions Answered (SQL Queries)

1. **Revenue Analysis**: Total revenue by gender and age group
2. **Customer Segmentation**: Classification into New, Returning, and Loyal customers
3. **Product Performance**: Top-performing products by category and review ratings
4. **Discount Effectiveness**: Products with highest discount penetration rates
5. **Subscription Impact**: Revenue comparison between subscribers and non-subscribers
6. **Shipping Analysis**: Average purchase amount by shipping type
7. **Repeat Customer Behavior**: Subscription patterns among high-frequency buyers
8. **Category Performance**: Top 3 most purchased products within each category
9. **Customer Loyalty**: Repeat buyers (5+ purchases) subscription patterns
10. **Age Group Insights**: Revenue contribution by customer age segments

### Notable Insights Discoverable

- Customer spending patterns vary significantly by gender and age group
- Subscription status correlates with higher average customer lifetime value
- Specific product categories show higher discount effectiveness
- Shipping type influences average transaction values
- New customers show different purchase behavior compared to repeat buyers

## Technologies Used

- **Python 3.x**
  - Pandas: Data manipulation and cleaning
  - NumPy: Numerical analysis
  
- **SQL**
  - PostgreSQL/MySQL/MS SQL Server for data querying and analysis
  
- **Tools**
  - Jupyter Notebook for interactive analysis
  - SQLAlchemy for database connectivity

## How to Use

### 1. Data Preparation (Python)
```bash
# Open and run the Jupyter notebook
jupyter notebook Customer_Shopping_Behavior_Analysis.ipynb
```

Steps covered:
- Load dataset from CSV
- Data exploration and statistical summary
- Handle missing values (median imputation by category)
- Feature engineering (age groups, purchase frequency categorization)
- Data normalization and renaming for consistency
- Database integration preparation

### 2. Load Data to Database
The notebook includes code to load the cleaned data into:
- **PostgreSQL**
- **MySQL**
- **MS SQL Server**

Choose the database section relevant to your environment and configure credentials.

### 3. Run Analytics Queries
Execute SQL queries in `customer_behavior_sql_queries.sql`:
- Revenue analysis by demographics
- Customer segmentation and lifecycle classification
- Product performance rankings
- Purchase behavior pattern analysis
- Promotion and discount impact analysis

### 4. Visualize & Report
Connect your database to Power BI or Tableau for:
- Interactive dashboards
- Business intelligence reports
- Executive summaries

## Technical Highlights

✅ **Data Quality**: Handling missing values using intelligent category-based median imputation  
✅ **Feature Engineering**: Creating meaningful business segments (age groups, customer lifecycle)  
✅ **Advanced SQL**: Window functions, CTEs, GROUP BY aggregations  
✅ **Multi-Platform Support**: PostgreSQL, MySQL, and SQL Server compatibility  
✅ **Production-Ready**: Clean, documented, and reproducible code  

## Installation

### Prerequisites
- Python 3.7+
- Jupyter Notebook
- SQL Database (PostgreSQL, MySQL, or SQL Server)

### Python Dependencies
```bash
pip install pandas numpy sqlalchemy psycopg2-binary pymysql pyodbc
```

### Database Setup
1. Create a database named `customer_behavior`
2. Run the notebook with PostgreSQL/MySQL/SQL Server credentials
3. Data will auto-populate in the database

## Code Quality

- Clean, well-commented code following PEP 8 and SQL conventions
- Reproducible analysis workflow
- Modular approach for easy extension and modification
- Proper error handling and data validation

## Key SQL Queries

- **Q1**: Revenue by gender
- **Q2**: Discount adoption among high-value customers
- **Q3**: Top 5 products by review rating
- **Q4**: Shipping type impact on spending
- **Q5**: Subscription impact on revenue
- **Q6**: Discount rate by product
- **Q7**: Customer segmentation (New/Returning/Loyal)
- **Q8**: Top products by category
- **Q9**: Repeat buyer subscription correlation
- **Q10**: Revenue by age group

## Future Enhancements

- Interactive Power BI/Tableau dashboard
- Machine learning models for customer lifetime value prediction
- RFM (Recency, Frequency, Monetary) segmentation analysis
- Churn prediction modeling
- Real-time data pipeline integration

## Performance Metrics

- **Data Completeness**: 100% (minimal missing values handled)
- **Query Efficiency**: Optimized for large datasets
- **Analysis Coverage**: 10 critical business questions answered

## License

MIT License - Free to use for personal, educational, and professional purposes.

## Summary

This project showcases the complete data analytics lifecycle from raw data to actionable insights. It's ideal for demonstrating proficiency in data cleaning, SQL analytics, and business intelligence - key skills sought by employers in data analyst roles.
