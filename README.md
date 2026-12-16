# Sales Performance & Business Intelligence

An end-to-end Business Intelligence portfolio project developed using **SQL Server** and **Power BI** to analyze sales performance, product trends, customer behavior, employee performance, and shipping operations.

## 1. Project Overview

This project demonstrates the process of transforming relational sales data into an analytical data model and developing interactive dashboards to support business analysis and decision-making.

The project is based on the **TSQL2012 sample database** and training materials provided by my instructor during a Power BI training course.

Building on this initial material, I extended the project through SQL development, data validation, analytical modeling, DAX measure development, and the design of a four-page Power BI report.

## 2. Tools & Technologies

- **SQL Server:** Database querying, data preparation, and validation.
- **Power BI Desktop:** Data modeling and interactive dashboard development.
- **DAX:** KPI calculations and business analysis.
- **GitHub:** Project organization and documentation.

## 3. Data Model

The project uses a Star Schema analytical model.

### Fact Table

- `FactSale`: Sales transactions at the order-line level.

### Dimension Tables

- `DimDate`: Date-related attributes, including Gregorian and Persian calendar fields.
- `DimCustomer`: Customer information.
- `DimProduct`: Product information.
- `DimEmployee`: Employee information.
- `DimShipper`: Shipping company information.

The model enables sales analysis across different business dimensions.

## 4. Power BI Dashboard

The report contains four analytical pages:

### 4.1 Sales Overview

Provides an executive-level summary of sales performance through key KPIs and sales analysis across countries and time periods.

### 4.2 Product Analysis

Analyzes product performance, sales contribution, product rankings, and cumulative sales percentages.

### 4.3 Customer Analysis

Examines customer purchasing behavior, customer sales contribution, repeat purchasing, and customer rankings.

### 4.4 Operations & Employee Analysis

Evaluates sales representative performance and shipping operations through employee and shipper-related metrics.

## 5. Key DAX Measures

The project includes 27 implemented DAX measures covering:

- Sales KPIs and financial performance.
- Average Order Value and Discount Rate.
- Product ranking and cumulative sales percentage.
- Customer ranking and repeat purchase analysis.
- Employee sales performance.
- Top-performing shipping company.
- Country grouping and tooltip information.

For detailed formulas and explanations, see:

[View DAX Measures Documentation](Documentation/DAX_Measures.md)

## 6. Country Grouping

An additional Power BI table named `Country Group` was created to improve the readability of country-level visualizations.

The grouping logic is based on country sales ranking:

- The top 18 countries are displayed individually.
- The remaining countries are grouped under `Others`.

A dedicated DAX measure named `Others Countries` displays the names of countries included in the `Others` group through report tooltips.

[View Country Group Logic](Documentation/Country_Group_Logic.md)

## 7. Key Data Metrics

The following figures were obtained and validated from the project dataset:

| Metric | Result |
|---|---:|
| Total Orders | 830 |
| FactSale Rows | 2,155 |
| Unique Products | 77 |
| Unique Customers | 89 |
| Total Discounts | 88,665.55 |
| Net Sales | 1,265,793.04 |

## Repository Structure

```text
Sales-Performance-Business-Intelligence/
│
├── Documentation/
│   ├── Country_Group_Logic.md
│   └── DAX_Measures.md
│
├── Power BI/
│   ├── Sales Performance & Business Intelligence.pbix
│   └── Sales Performance & Business Intelligence.pbit
│
├── SQL/
│   └── 01_Create_and_Load_StarSchema.sql
│
├── Screenshots/
│   ├── 01-Sales-Overview.png
│   ├── 02-Product- Analysis.png
│   ├── 03-Customer- Analysis.png
│   └── 04-Operations-And-Employee-Analysis.png
│
└── README.md
```

### Folder Description

- **Documentation:** Technical documentation for DAX measures and country grouping logic.
- **Power BI:** Contains the interactive Power BI report and its template.
- **SQL:** Contains the SQL Server script for creating and populating the project's Star Schema.
- **Screenshots:** Contains visual previews of the four Power BI report pages.

## How to Open the Power BI Project

This repository includes two Power BI files:

- **PBIX (.pbix):** The main Power BI report file. Open this file using Power BI Desktop to explore the report pages, visuals, and interactive features.
- **PBIT (.pbit):** The Power BI report template. It contains the report structure and design and can be used as a starting point for creating another report.

**Recommended file:** Open `Sales Performance & Business Intelligence.pbix` to view and explore the completed project.


## 9. Skills Demonstrated

- SQL querying and database analysis.
- Data validation and preparation.
- Star Schema data modeling.
- DAX measure development.
- KPI design and business analysis.
- Interactive dashboard development.
- Data visualization and report design.
- Technical documentation using Markdown and GitHub.

## 10. Dashboard Preview

### 1. Sales Overview
![Sales Overview](Screenshots/01-Sales-Overview.png)

### 2. Product Analysis
![Product Analysis](Screenshots/02-Product-%20Analysis.png)

### 3. Customer Analysis
![Customer Analysis](Screenshots/03-Customer-%20Analysis.png)

### 4. Operations & Employee Analysis
![Operations & Employee Analysis](Screenshots/04-Operations-And-Employee-Analysis.png)

## 11. Data Source & Project Context

This is an educational portfolio project based on the TSQL2012 sample database and training materials provided by my instructor.

The SQL development, analytical model, DAX measures, additional country grouping, and Power BI report development were extended as part of my project work, with AI-assisted guidance.

The dataset represents sample training data. The reported metrics should not be interpreted as actual business performance.

---

**Project:** Sales Performance & Business Intelligence  
**Technologies:** SQL Server | Power BI | DAX  
**Purpose:** Data Analytics & Business Intelligence Portfolio

Created as part of my Data Analytics and Business Intelligence learning and portfolio development.
