# DAX Measures Documentation

## Project: Sales Performance & Business Intelligence

This document describes the DAX measures developed for the Sales Performance & Business Intelligence project using Power BI.

The measures are organized into six categories: Sales KPIs, Product Analysis, Customer Analysis, Employee Analysis, Shipper Analysis, and Country Group Analysis.

---

## 1. Sales KPIs

| Measure | Description |
|---|---|
| Total Sales | Calculates total net sales. |
| Gross Sales | Calculates sales before discounts. |
| Total Discount | Calculates the total discount amount. |
| Total Orders | Counts distinct orders. |
| Total Quantity | Calculates the total quantity of products sold. |
| Total Customers | Counts distinct customers. |
| Average Order Value | Calculates average sales value per order. |
| Discount Rate | Calculates discounts as a percentage of gross sales. |
| Products Sold | Counts distinct products sold. |
| Net Sales | Calculates net sales after discounts. |
| Orders Count | Counts distinct orders. |

### DAX Formulas

**Total Sales**
```dax
Total Sales = SUM(FactSale[NetSales])
```

**Gross Sales**
```dax
Gross Sales = SUM(FactSale[GrossSales])
```

**Total Discount**
```dax
Total Discount = SUM(FactSale[DiscountAmount])
```

**Total Orders**
```dax
Total Orders = DISTINCTCOUNT(FactSale[OrderID])
```

**Total Quantity**
```dax
Total Quantity = SUM(FactSale[Quantity])
```

**Total Customers**
```dax
Total Customers = DISTINCTCOUNT(FactSale[CustomerKey])
```

**Average Order Value**
```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders])
```

**Discount Rate**
```dax
Discount Rate = DIVIDE([Total Discount], [Gross Sales])
```

**Products Sold**
```dax
Products Sold = DISTINCTCOUNT(FactSale[ProductKey])
```

**Net Sales**
```dax
Net Sales = SUM(FactSale[NetSales])
```

**Orders Count**
```dax
Orders Count = DISTINCTCOUNT(FactSale[OrderID])
```

---

## 2. Product Analysis

**Cumulative Sales %**

Calculates the cumulative percentage of sales across products, ranked by sales amount in descending order. This measure supports Pareto-style product analysis.

```dax
Cumulative Sales % =
VAR CurrentRank =
    RANKX(
        ALLSELECTED(DimProduct[ProductName]),
        [Total Sales],
        ,
        DESC,
        DENSE
    )
VAR CumulativeSales =
    CALCULATE(
        [Total Sales],
        FILTER(
            ALLSELECTED(DimProduct[ProductName]),
            RANKX(
                ALLSELECTED(DimProduct[ProductName]),
                [Total Sales],
                ,
                DESC,
                DENSE
            ) <= CurrentRank
        )
    )
VAR AllSales =
    CALCULATE(
        [Total Sales],
        ALLSELECTED(DimProduct[ProductName])
    )
RETURN
    DIVIDE(CumulativeSales, AllSales)
```

---

## 3. Customer Analysis

| Measure | Description |
|---|---|
| Active Customers | Counts distinct customers in the current filter context. |
| Average Sales per Customer | Calculates average net sales per active customer. |
| Repeat Customers | Counts customers who have placed more than one order. |
| Repeat Purchase Rate | Calculates the percentage of customers who placed multiple orders. |
| Customer Sales Rank | Ranks customers based on net sales. |
| Customer Cumulative Sales | Calculates cumulative sales based on customer ranking. |
| Customer Cumulative % | Calculates cumulative customer sales as a percentage of total customer sales. |
| Total Customer Sales | Calculates total sales across the selected customers. |
| Customer Orders | Counts distinct orders in the current filter context. |
| Customers by Segment | Counts distinct customers in the current filter context; segmentation depends on the visual or filtering context. |

### DAX Formulas

**Active Customers**
```dax
Active Customers = DISTINCTCOUNT(FactSale[CustomerKey])
```

**Average Sales per Customer**
```dax
Average Sales per Customer =
DIVIDE([Net Sales], [Active Customers])
```

**Repeat Customers**
```dax
Repeat Customers =
COUNTROWS(
    FILTER(
        VALUES(FactSale[CustomerKey]),
        CALCULATE(DISTINCTCOUNT(FactSale[OrderID])) > 1
    )
)
```

**Repeat Purchase Rate**
```dax
Repeat Purchase Rate =
DIVIDE([Repeat Customers], [Active Customers])
```

**Customer Sales Rank**
```dax
Customer Sales Rank =
RANKX(
    ALLSELECTED(DimCustomer),
    [Net Sales],
    ,
    DESC,
    DENSE
)
```

**Customer Cumulative Sales**
```dax
Customer Cumulative Sales =
VAR CurrentRank = [Customer Sales Rank]
VAR CustomerSalesTable =
    ADDCOLUMNS(
        ALLSELECTED(DimCustomer[ContactName]),
        "@Sales", [Net Sales]
    )
RETURN
    SUMX(
        TOPN(
            CurrentRank,
            CustomerSalesTable,
            [@Sales],
            DESC
        ),
        [@Sales]
    )
```

**Customer Cumulative %**
```dax
Customer Cumulative % =
DIVIDE(
    [Customer Cumulative Sales],
    [Total Customer Sales]
)
```

**Total Customer Sales**
```dax
Total Customer Sales =
CALCULATE(
    [Net Sales],
    ALLSELECTED(DimCustomer[ContactName])
)
```

**Customer Orders**
```dax
Customer Orders =
CALCULATE(
    DISTINCTCOUNT(FactSale[OrderID])
)
```

**Customers by Segment**
```dax
Customers by Segment =
DISTINCTCOUNT(FactSale[CustomerKey])
```

---

## 4. Employee Analysis

| Measure | Description |
|---|---|
| Active Sales Representatives | Counts employees associated with sales, excluding blank employee keys. |
| Sales per Active Representative | Calculates average net sales per active sales representative. |
| Top Sales Representative | Returns the name of the sales representative with the highest sales. |
| Orders per Active Representative | Calculates average order count per active sales representative. |

### DAX Formulas

**Active Sales Representatives**
```dax
Active Sales Representatives =
CALCULATE(
    DISTINCTCOUNT(FactSale[EmployeeKey]),
    FactSale[EmployeeKey] <> BLANK()
)
```

**Sales per Active Representative**
```dax
Sales per Active Representative =
DIVIDE(
    [Net Sales],
    [Active Sales Representatives]
)
```

**Top Sales Representative**
```dax
Top Sales Representative =
VAR EmployeeSales =
    ADDCOLUMNS(
        SUMMARIZE(
            DimEmployee,
            DimEmployee[EmployeeKey],
            DimEmployee[FullName]
        ),
        "@Sales", [Net Sales]
    )
VAR ValidEmployees =
    FILTER(
        EmployeeSales,
        NOT ISBLANK([@Sales])
    )
VAR TopEmployee =
    TOPN(
        1,
        ValidEmployees,
        [@Sales],
        DESC,
        DimEmployee[EmployeeKey],
        ASC
    )
RETURN
    CONCATENATEX(
        TopEmployee,
        DimEmployee[FullName]
    )
```

**Orders per Active Representative**
```dax
Orders per Active Representative =
DIVIDE(
    [Total Orders],
    [Active Sales Representatives]
)
```

---

## 5. Shipper Analysis

**Top Shipper**

Returns the shipping company associated with the highest number of orders.

```dax
Top Shipper =
VAR ShipperTable =
    ADDCOLUMNS(
        SUMMARIZE(
            DimShipper,
            DimShipper[ShipperKey],
            DimShipper[CompanyName]
        ),
        "@Orders", [Total Orders]
    )
VAR TopShipperTable =
    TOPN(
        1,
        ShipperTable,
        [@Orders],
        DESC,
        DimShipper[ShipperKey],
        ASC
    )
RETURN
    CONCATENATEX(
        TopShipperTable,
        DimShipper[CompanyName],
        ", "
    )
```

---

## 6. Country Group Analysis

**Others Countries**

Returns the names of countries assigned to the `Others` group. Country names are separated by line breaks, making the measure useful for report tooltips.

```dax
Others Countries =
VAR CountriesList =
    CALCULATETABLE(
        VALUES('Country Group'[Country]),
        'Country Group'[Country Group] = "Others"
    )
RETURN
    CONCATENATEX(
        CountriesList,
        'Country Group'[Country],
        UNICHAR(10),
        'Country Group'[Country],
        ASC
    )
```

---

## Notes & Development Considerations

- `Total Sales` and `Net Sales` currently use the same formula.
- `Total Orders` and `Orders Count` currently use the same formula.
- `Total Customers` and `Active Customers` currently use the same formula.
- `Customer Orders` also counts distinct orders in the current filter context.
- `Customers by Segment` counts distinct customers; it does not independently create customer segments.
- These measures are documented as currently implemented. Similar measures may be consolidated in a future model-cleanup phase if they are not needed separately by report visuals.

---

**Tools:** Power BI Desktop, DAX  
**Project:** Sales Performance & Business Intelligence
