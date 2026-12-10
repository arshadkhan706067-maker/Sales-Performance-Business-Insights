# Sales-Performance-Business-Insights
Sales Performance Analysis
A data analysis project using Python, Pandas, NumPy, and Matplotlib to evaluate sales performance across regions, categories, products, months, and payment methods.

# Project Overview
The analysis is based on the workflow documented in the supplied `SALES PERFORMANCE.pdf`. The PDF shows an Excel dataset with 800 rows and 17 columns and demonstrates data inspection, missing-value handling, KPI calculation, grouped analysis, and a regional sales chart.

# Objectives
Inspect and understand the sales dataset.
Clean missing values in `Customer_Rating`, `Payment_Method`, and `Salesperson`.
Calculate key business KPIs.
Compare sales and profit across regions and categories.
Identify the top five products by sales.
Analyze monthly sales and profit trends.
Compare performance by payment method.

# Tools & Libraries
Python
Pandas
NumPy
Matplotlib
Jupyter Notebook
Excel (`.xlsx`) source data

# Dataset
The original notebook shown in the PDF reads `sales_data_800_orders.xlsx` and reports a shape of (800, 17).
The dataset itself was not included with the uploaded PDF. Add your Excel file to the `data/` directory using this exact filename:
`sales_data_800_orders.xlsx`
Expected columns shown in the PDF:
`Order_ID`, `Order_Date`, `Region`, `City`, `Category`, `Product`, `Salesperson`, `Quantity`, `Unit_Price`, `Discount`, `Sales`, `Profit`, `Customer_Rating`, `Payment_Method`, `Month`, `Month_No`, `Profit_Margin_%`.

# Project Structure
```text
Sales-Performance-Analysis/
├── data/
│   └── README.md
├── notebooks/
│   └── Sales_Performance_Analysis.ipynb
├── reports/
│   └── README.md
├── .gitignore
├── requirements.txt
└── README.md
```

# How to Run
Download or clone this repository.
Install Python 3.
Install dependencies:
```bash
   pip install -r requirements.txt
   ```
Put `sales_data_800_orders.xlsx` inside the `data/` folder.
Open the notebook:
```bash
   jupyter notebook
   ```
Open `notebooks/Sales_Performance_Analysis.ipynb` and run the cells from top to bottom.

# Key KPIs
Total Sales
Total Profit
Total Quantity Sold
Total Orders
Average Order Value (AOV)
Profit Margin

# Analysis Sections
Data loading and inspection
Data cleaning
Business KPI calculation
Region analysis
Category analysis
Top 5 product analysis
Monthly sales and profit trend
Payment method analysis
Exporting analysis tables to CSV

# Results
The notebook creates CSV outputs in `reports/` after it is run with the dataset. Add screenshots of your actual charts and results here after execution.

# Author
ARSHAD KHAN
---
If you found this project useful, feel free to star the repository.
