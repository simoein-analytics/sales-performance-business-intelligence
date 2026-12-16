# sales-performance-business-intelligence
End-to-end Sales Performance and Business Intelligence project using SQL Server and Power BI.
# Sales Performance & Business Intelligence

An end-to-end Business Intelligence project built with **SQL Server** and **Power BI** to analyze sales performance across products, customers, employees, and shipping operations.

## Project Overview

This project transforms sales data into an interactive Power BI report designed to help business stakeholders understand sales performance and explore key business metrics.

The project includes SQL-based data preparation, a star-schema data model, and a four-page interactive Power BI dashboard.

## Tools & Technologies

- **SQL Server** – Database management, SQL queries, and data preparation
- **Power BI Desktop** – Data modeling, DAX measures, and interactive visualizations
- **DAX** – Business metrics and analytical calculations

## Data Model

The project uses a star-schema model with a central fact table connected to dimension tables.

**Fact Table:**
- FactSale

**Dimension Tables:**
- DimDate
- DimCustomer
- DimProduct
- DimEmployee
- DimShipper

The FactSale table contains sales transaction details at the order-line level.

## Dashboard Pages

### 1. Sales Overview
Provides a high-level view of overall sales performance and key business metrics.

![Sales Overview](Screenshots/Executive_Overview.png)

### 2. Product Analysis
Explores product performance and sales distribution across products and categories.

![Product Analysis](Screenshots/Product_Analysis.png)

### 3. Customer Analysis
Examines customer purchasing behavior, sales contribution, and customer segmentation.

![Customer Analysis](Screenshots/Customer_Analysis.png)

### 4. Operations & Employee Analysis
Analyzes employee sales performance and shipping operations.

![Operations & Employee Analysis](Screenshots/Operations_Employee_Analysis.png)

## Project Structure

```text
sales-performance-business-intelligence/
│
├── Power BI/
│   └── Sales_Performance.pbix
│
├── SQL/
│   └── 01_Create_and_Load_StarSchema.sql
│
├── Screenshots/
│   ├── Executive_Overview.png
│   ├── Product_Analysis.png
│   ├── Customer_Analysis.png
│   └── Operations_Employee_Analysis.png
│
└── README.md
```

## Key Data Metrics

| Metric | Value |
|---|---:|
| Total Orders | 830 |
| FactSale Rows | 2,155 |
| Unique Products | 77 |
| Unique Customers | 89 |
| Gross Sales | 1,354,458.59 |
| Total Discounts | 88,665.55 |
| Net Sales | 1,265,793.04 |

## Project Objectives

- Build a structured sales data model.
- Analyze sales performance using SQL and Power BI.
- Identify product and customer performance patterns.
- Evaluate employee and shipping operations.
- Present business metrics through interactive dashboards.

## Notes

This is an educational portfolio project based on the TSQL2012 sample database. The results are intended for analytical demonstration and should not be interpreted as actual business performance.

## Author

Created as a Data Analytics and Business Intelligence portfolio project.
