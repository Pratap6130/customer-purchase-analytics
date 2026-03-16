# Quick Start Guide

Get the project running in 5 minutes!

## 1. Clone/Download Project
```bash
# If using Git:
git clone <repository-url>
cd customer-trends-data-analysis-SQL-Python-PowerBI

# Or just download the files
```

## 2. Install Python Packages (2 minutes)
```bash
# Create virtual environment (recommended)
python -m venv venv

# Activate it:
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install packages:
pip install pandas numpy jupyter sqlalchemy psycopg2-binary
```

## 3. Start Jupyter Notebook (1 minute)
```bash
jupyter notebook

# Opens in browser - click on:
# Customer_Shopping_Behavior_Analysis.ipynb
```

## 4. Run Data Analysis (1 minute)
- Click "Kernel" → "Restart & Run All"
- OR manually click Run (▶️) for each cell

## 5. Load Data to Database (1 minute)
- Choose PostgreSQL, MySQL, or SQL Server section
- Update credentials with your database info
- Run the database connection cell

## That's it! 🎉

Your data is now in the database. Next:
1. Run SQL queries from `customer_behavior_sql_queries.sql`
2. Check `README.md` for full documentation
3. Review `PROJECT_SUMMARY.md` for portfolio tips

---

## Troubleshooting

**"python: command not found"**
- Make sure Python is installed: `python --version`
- On some systems use: `python3`

**"ModuleNotFoundError"**
- Activated virtual environment? 
- Run: `pip install pandas numpy jupyter sqlalchemy`

**"Cannot connect to database"**
- Is database running?
- Check credentials in notebook
- See `SETUP_GUIDE.md` for details

**Need full setup?**
- Read [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed instructions

---

**Questions?** Check [README.md](README.md) or [PROJECT_SUMMARY.md](PROJECT_SUMMARY.md)
