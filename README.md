# Power BI Assignment: Retail Sales & Profit Analytics

## Objective
Build a Power BI report to analyze retail sales performance, profit margins, and Year-over-Year (YoY) revenue growth using Power Query (M) for data transformation and DAX for analytical measures.

---

## 1. Data Model (Star Schema)
- **Fact Table:** `FactSales` (`OrderID`, `OrderDate`, `ProductID`, `CustomerID`, `Quantity`, `UnitPrice`, `Discount`, `Cost`)
- **Dimension Tables:**
  - `DimDate` (`Date`, `Year`, `Quarter`, `MonthName`, `MonthNumber`)
  - `DimProduct` (`ProductID`, `ProductName`, `Category`, `SubCategory`)
  - `DimCustomer` (`CustomerID`, `CustomerName`, `Segment`, `Region`)

---

## 2. Power Query M Script (`FactSales` Transformation)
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
    FilteredRows = Table.SelectRows(ChangedTypes, each [OrderID] <> null and [Quantity] > 0),
    AddedRevenue = Table.AddColumn(FilteredRows, "NetRevenue", each [Quantity] * [UnitPrice] * (1 - [Discount]), Currency.Type),
    AddedProfit = Table.AddColumn(AddedRevenue, "Profit", each [NetRevenue] - ([Quantity] * [Cost]), Currency.Type)
in
    AddedProfit
```

---

## 3. DAX Measures

### Core KPIs
```dax
Total Sales = SUM(FactSales[NetRevenue])

Total Profit = SUM(FactSales[Profit])

Profit Margin % = 
DIVIDE([Total Profit], [Total Sales], 0)

Total Orders = DISTINCTCOUNT(FactSales[OrderID])
```

### Time Intelligence
```dax
YTD Sales = TOTALYTD([Total Sales], DimDate[Date])

Previous Year Sales = 
CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimDate[Date]))

YoY Sales Growth % = 
VAR CurrentSales = [Total Sales]
VAR PriorSales = [Previous Year Sales]
RETURN
DIVIDE(CurrentSales - PriorSales, PriorSales, 0)
```

---

## 4. Recommended Report Visuals
1. **KPI Cards:** `Total Sales`, `Total Profit`, `Profit Margin %`, `YoY Sales Growth %`
2. **Line Chart:** Monthly `Total Sales` vs. `Previous Year Sales`
3. **Bar Chart:** `Total Sales` and `Profit Margin %` by `Category`
4. **Map / Filled Map:** `Total Profit` by `Region`
5. **Slicers:** `Year`, `Region`, and `Segment`
