# sales-performance-business-intelligence
End-to-end Sales Performance and Business Intelligence project using SQL Server and Power BI.
# Sales Performance & Business Intelligence

An end-to-end Business Intelligence portfolio project developed using **SQL Server** and **Power BI**, focused on analyzing sales performance, customer behavior, product performance, and operational activities.

## Project Overview

This project demonstrates how relational sales data can be transformed into an analytical data model and presented through interactive Power BI dashboards.

The project started with the **TSQL2012 sample database** and training materials provided during a Power BI training course. I extended and developed the project by organizing SQL scripts, building a star-schema analytical model, creating DAX measures, and designing a four-page interactive Power BI report.

## Tools & Technologies

- **SQL Server:** Database querying, data preparation, and validation.
- **Power BI Desktop:** Data modeling and interactive report development.
- **DAX:** KPI calculations and analytical measures.
- **GitHub:** Project version control and documentation.

## Data Model

The analytical model follows a **Star Schema** structure.

### Fact Table
- `FactSale` – Contains sales transaction details at the order-line level.

### Dimension Tables
- `DimDate`
- `DimCustomer`
- `DimProduct`
- `DimEmployee`
- `DimShipper`

The fact and dimension tables are connected to support sales analysis across different business perspectives.

## Dashboard Pages

The Power BI report consists of four analytical pages:

### 1. Sales Overview
Provides a high-level view of sales performance and key business KPIs.

### 2. Product Analysis
Explores product performance, sales contribution, and product-level trends.

### 3. Customer Analysis
Examines customer purchasing behavior, sales contribution, and repeat purchasing patterns.

### 4. Operations & Employee Analysis
Evaluates employee sales performance and shipping operations.

## Key DAX Measures

The project includes measures for:

- Sales KPIs and financial performance.
- Average Order Value and Discount Rate.
- Product sales ranking and cumulative sales percentage.
- Customer ranking, repeat customers, and repeat purchase rate.
- Employee performance and sales per representative.
- Top-performing shipper.
- Country grouping and tooltip details.

Detailed formulas and explanations are available in the [DAX Measures Documentation](Documentation/DAX_Measures.md).

## Additional Country Grouping

An additional Power BI table named `Country Group` was created to improve the readability of country-level visualizations.

The top 18 countries are displayed individually, while the remaining countries are grouped under `Others`.

A dedicated DAX measure displays the names of countries in the `Others` group through report tooltips.

See [Country Group Logic](Documentation/Country_Group_Logic.md) for details.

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

## Repository Structure

```text
sales-performance-business-intelligence/
│
├── Power BI/
│   └── Power BI report files
│
├── SQL/
│   └── SQL scripts
│
├── Screenshots/
│   └── Dashboard screenshots
│
├── Documentation/
│   ├── DAX_Measures.md
│   └── Country_Group_Logic.md
│
└── README.md
```

## Project Objectives & Skills Demonstrated

- Working with relational databases using SQL Server.
- Preparing and validating analytical data.
- Designing a Star Schema data model.
- Creating DAX measures for business KPIs.
- Analyzing sales, products, customers, employees, and shipping operations.
- Designing interactive Power BI dashboards.
- Documenting and organizing a BI project using GitHub.

## Data Source & Project Context

This is an educational portfolio project based on the TSQL2012 sample database and training materials provided by my instructor.

The analytical model, SQL development, DAX calculations, additional country grouping, and dashboard development were extended as part of my project work, with AI-assisted guidance.

The figures presented are sample-dataset results and should not be interpreted as actual business performance.

## Author

Created as part of my Data Analytics and Business Intelligence learning and portfolio development.
