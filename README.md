# AdventureWorks Sales Analysis

## About the Project

This project is about analyzing sales data from the AdventureWorks2025 database using SQL and Python.

The project looks at:

- Sales by product category
- Monthly sales
- Sales by region
- Number of unique customers
- First and last order dates
- Sales comparisons between different periods

## Notebook

The main file is:

`AdventureWorks_Sales_Analysis.ipynb`

## Python Packages

The project uses these Python packages:

- pyodbc
- pandas
- matplotlib
- jupyter
- ipykernel

Install them with this command:

```bash
pip install pyodbc pandas matplotlib jupyter ipykernel
```

## Requirements

You need SQL Server with the AdventureWorks2025 database and the ODBC driver named `SQL Server`.

Change these settings in the first code cell to match your SQL Server:

- server: `localhost`
- port: `1433`
- username: `sa`
- database: `AdventureWorks2025`

The notebook asks for your password when you run it. The password is not saved in the file.

`TrustServerCertificate=yes` is only for a local test server.

## How to Run

1. Open the notebook.
2. Click **Restart** and then **Run All**.
3. Enter your SQL password when prompted.
