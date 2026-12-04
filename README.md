# Power BI Assignment: Retail Sales & Profit Analytics

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Power Query M](https://img.shields.io/badge/Power%20Query%20M-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)

## Objective
Build a Power BI report to analyze retail sales performance, profit margins, and Year-over-Year (YoY) revenue growth using Power Query (M) for data transformation and DAX for analytical measures.

---

## 1. Repository Structure

| File | Description |
| :--- | :--- |
| `.gitignore` | Git ignore rules for Power BI temporary and local workspace files |
| `README.md` | Project documentation, data model schema, M script, DAX reference, and visual guide |
| `measures.dax` | Standalone DAX measures script for Core KPIs and Time Intelligence |

---

## 2. Data Model (Star Schema)

### Fact Table: `FactSales`
| Column | Data Type | Description |
| :--- | :--- | :--- |
| `OrderID` | Text | Unique identifier for each sales order |
| `OrderDate` | Date | Date of the order (joins to `DimDate[Date]`) |
| `ProductID` | Text | Product key (joins to `DimProduct[ProductID]`) |
| `CustomerID` | Text | Customer key (joins to `DimCustomer[CustomerID]`) |
| `Quantity` | Whole Number | Units sold |
| `UnitPrice` | Currency | Price per unit |
| `Discount` | Percentage | Discount applied to the line item |
| `Cost` | Currency | Unit cost |
| `NetRevenue` | Currency | Calculated revenue after discount |
| `Profit` | Currency | Calculated net profit |

### Dimension Tables
| Table | Key Column | Attributes |
| :--- | :--- | :--- |
| `DimDate` | `Date` | `Year`, `Quarter`, `MonthName`, `MonthNumber` |
| `DimProduct` | `ProductID` | `ProductName`, `Category`, `SubCategory` |
| `DimCustomer` | `CustomerID` | `CustomerName`, `Segment`, `Region` |

---

## 3. Power Query M Script (`FactSales` Transformation)

```powerquery
let
    Source = Csv.Document(File.Contents("C:\Data\RetailSales.csv"), [Delimiter=",", Encoding=65001, QuoteStyle=QuoteStyle.None]),
    PromotedHeaders = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    ChangedTypes = Table.TransformColumnTypes(PromotedHeaders, {
        {"OrderID", type text},
        {"OrderDate", type date},
        {"ProductID", type text},
        {"CustomerID", type text},
        {"Quantity", Int64.Type},
        {"UnitPrice", Currency.Type},
        {"Discount", Percentage.Type},
        {"Cost", Currency.Type}
    }),
    FilteredRows = Table.SelectRows(ChangedTypes, each [Quantity] > 0 and [UnitPrice] > 0),
    AddedRevenue = Table.AddColumn(FilteredRows, "NetRevenue", each [Quantity] * [UnitPrice] * (1 - [Discount]), Currency.Type),
    AddedProfit = Table.AddColumn(AddedRevenue, "Profit", each [NetRevenue] - ([Quantity] * [Cost]), Currency.Type)
in
    AddedProfit
```

---

## 4. DAX Measures Reference

| Category | Measure Name | DAX Formula |
| :--- | :--- | :--- |
| Core KPI | `Total Sales` | `SUM(FactSales[NetRevenue])` |
| Core KPI | `Total Profit` | `SUM(FactSales[Profit])` |
| Core KPI | `Profit Margin %` | `DIVIDE([Total Profit], [Total Sales], 0)` |
| Core KPI | `Total Orders` | `DISTINCTCOUNT(FactSales[OrderID])` |
| Time Intelligence | `YTD Sales` | `TOTALYTD([Total Sales], DimDate[Date])` |
| Time Intelligence | `Previous Year Sales` | `CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimDate[Date]))` |
| Time Intelligence | `YoY Sales Growth %` | `VAR CurrentSales = [Total Sales] VAR PriorSales = [Previous Year Sales] RETURN DIVIDE(CurrentSales - PriorSales, PriorSales, 0)` |

---

## 5. Recommended Report Visuals

| Visual Type | Fields / Measures | Purpose |
| :--- | :--- | :--- |
| **KPI Cards** | `Total Sales`, `Total Profit`, `Profit Margin %`, `YoY Sales Growth %` | Executive summary of top-level performance |
| **Line & Clustered Column Chart** | `DimDate[MonthName]`, `Total Sales`, `YoY Sales Growth %` | Track monthly revenue trends and YoY growth |
| **Stacked Bar Chart** | `DimProduct[Category]`, `DimProduct[SubCategory]`, `Total Profit` | Identify top-performing product categories and subcategories |
| **Matrix Table** | `DimCustomer[Segment]`, `Total Orders`, `Total Sales`, `Profit Margin %` | Compare order volume and profitability across customer segments |
| **Slicers** | `DimDate[Year]`, `DimDate[Quarter]`, `DimProduct[Category]` | Interactive filtering across all report visuals |
