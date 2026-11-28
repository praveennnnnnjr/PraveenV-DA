# Task 2: Executive Sales & Profit Dashboard

Status: implementation guide and DAX measures. A native Power BI report (.pbix) and PDF export have NOT been generated.

Source: Datheon Superstore CSV supplied for Task 1. Import the CSV in Power BI Desktop (Get Data > Text/CSV). In Power Query set Order Date and Ship Date to Date, Sales/Profit/Discount to Decimal Number, Quantity to Whole Number. Name the imported table Orders. Keep line items; Order ID repeats across products. Do not publish customer-level data publicly.

## Model
Fact: Orders. Create DimDate using the supplied DAX. Create DimCustomer from distinct Customer ID and Segment; DimProduct from distinct Product ID, Category and Sub-Category. Remove duplicate dimension keys and check uniqueness. Relate each dimension one-to-many to Orders, single direction. DimDate[Date] -> Orders[Order Date]. Mark DimDate as date table.

## Report pages
1. Executive Overview: Total Sales, Total Profit, Profit Margin %, Total Orders cards; monthly Sales line chart; Category/Sub-Category treemap; Date and Region slicers.
2. Profitability: Region treemap, Category/Sub-Category matrix with Sales, Profit and Profit Margin %, discount vs profit scatter; date and region slicers.

## Deliverables
Save as Executive_Sales_Profit.pbix in Power BI Desktop. Export the report to PDF after clearing slicers. Verify totals, relationships, date filtering and YoY results. Commit the actual PBIX and PDF to this folder. PDF is a static snapshot; PBIX is interactive.

## Data note
The CSV contains customer names and locations. Review Datheon's data-sharing permissions before committing raw data to a public repository. Use a permitted anonymized extract if required.
