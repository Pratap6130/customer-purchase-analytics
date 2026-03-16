# Project Setup Guide

Complete step-by-step guide to run the Customer Shopping Behavior Analysis project.

## Prerequisites

### System Requirements
- Windows/Mac/Linux with Python 3.7+
- At least 1 GB available disk space
- Internet connection for package installation

### Required Software
- Python 3.7 or higher
- Jupyter Notebook (will be installed via pip)
- One of: PostgreSQL, MySQL, or SQL Server

## Installation Steps

### 1. Install Python & Dependencies

```bash
# Create a virtual environment (recommended)
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Mac/Linux:
source venv/bin/activate

# Install required Python packages
pip install pandas numpy jupyter sqlalchemy psycopg2-binary pymysql pyodbc
```

### 2. Database Setup

#### For PostgreSQL:
```bash
# Install PostgreSQL from https://www.postgresql.org/download/

# After installation, create database:
# Using pgAdmin GUI:
# 1. Right-click on Databases > Create > Database
# 2. Enter name: customer_behavior

# OR using command line:
# psql -U postgres -c "CREATE DATABASE customer_behavior;"
```

#### For MySQL:
```bash
# Install MySQL from https://dev.mysql.com/downloads/mysql/

# Create database using MySQL Workbench or command line:
# mysql -u root -p
# CREATE DATABASE customer_behavior;
```

#### For MS SQL Server:
```bash
# Install MS SQL Server from:
# https://www.microsoft.com/en-us/sql-server/sql-server-downloads

# Download ODBC Driver 17 or 18 for SQL Server:
# https://docs.microsoft.com/en-us/sql/connect/odbc/download-odbc-driver-for-sql-server

# Create database using SQL Server Management Studio
# Or using T-SQL:
# CREATE DATABASE customer_behavior;
```

### 3. Run the Analysis

```bash
# Navigate to project directory
cd customer-trends-data-analysis-SQL-Python-PowerBI

# Start Jupyter Notebook
jupyter notebook

# Open Customer_Shopping_Behavior_Analysis.ipynb
# Run cells sequentially from top to bottom
```

### 4. Database Configuration

In the notebook, find the database connection section and update with your credentials:

#### PostgreSQL Example:
```python
username = "postgres"
password = "your_password_here"  # Replace with your password
host = "localhost"
port = "5432"
database = "customer_behavior"
```

#### MySQL Example:
```python
username = "root"
password = "your_password_here"  # Replace with your password
host = "localhost"
port = "3306"
database = "customer_behavior"
```

#### SQL Server Example:
```python
username = "sa"
password = "your_password_here"  # Replace with your password
host = "localhost"
port = "1433"
database = "customer_behavior"
```

### 5. Execute SQL Queries

After data is loaded into your database:

1. Open your database management tool:
   - PostgreSQL: pgAdmin
   - MySQL: MySQL Workbench
   - SQL Server: SQL Server Management Studio

2. Open `customer_behavior_sql_queries.sql`
3. Execute queries to analyze customer behavior

### 6. Create Visualizations

Connect your database to Power BI or Tableau:

**Power BI:**
1. Open Power BI Desktop
2. Get Data > Database > [Your Database Type]
3. Connect to `customer_behavior` database
4. Select `customer` table
5. Create visualizations and dashboard

**Tableau:**
1. Open Tableau Desktop
2. Connect to Data > [Your Database Type]
3. Select server and database
4. Build interactive dashboard

## Common Issues & Solutions

### Issue: "ModuleNotFoundError: No module named 'pandas'"
**Solution:** 
```bash
pip install pandas
```

### Issue: "Could not connect to database"
**Solution:**
- Verify database credentials in notebook
- Ensure database server is running
- Check firewall settings
- Verify hostname/port are correct

### Issue: "Permission denied for creating database"
**Solution:**
- Use admin/root user credentials
- Or create database separately using admin account

### Issue: "psycopg2 installation fails"
**Solution:**
```bash
pip install psycopg2-binary  # Use binary version
```

### Issue: "SQL Server ODBC Driver not found"
**Solution:**
- Download and install ODBC Driver from Microsoft
- Restart Jupyter Notebook after installation

## Project Workflow

```
1. Run Jupyter Notebook
   ↓
2. Execute data cleaning cells (Steps 1-6)
   ↓
3. Run database connectivity section (Step 7-8)
   ↓
4. Data now in SQL database
   ↓
5. Execute SQL queries from customer_behavior_sql_queries.sql
   ↓
6. Analyze results and create business insights
   ↓
7. Build Power BI/Tableau dashboard (optional)
   ↓
8. Generate final report
```

## Tips for Portfolio Enhancement

1. **Document Your Process**: Add markdown cells explaining your decisions
2. **Add Custom Queries**: Create industry-specific queries relevant to your target role
3. **Visualization Examples**: Include sample insights from your analysis
4. **Performance Analysis**: Document query execution times and optimization
5. **Business Recommendations**: Add strategic insights based on findings

## Next Steps

- Modify queries to answer your own business questions
- Create comprehensive dashboard in Power BI
- Write analysis report with key findings
- Practice presenting insights to stakeholders
- Build on this foundation for more advanced projects

## Resources

- [Pandas Documentation](https://pandas.pydata.org/docs/)
- [SQL Queries Tutorial](https://www.w3schools.com/sql/)
- [Power BI & SQL Server](https://docs.microsoft.com/en-us/power-bi/desktop-sql-server-step-by-step)
- [PostgreSQL & Python](https://www.postgresql.org/docs/current/plpython.html)
- [Jupyter Notebook Guide](https://jupyter-notebook.readthedocs.io/)

## Support

For issues or questions:
1. Check the README.md for project overview
2. Review the Jupyter notebook comments
3. Consult SQL query comments for business logic
4. Verify database connectivity and credentials
