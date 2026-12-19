# Retail Sales Data Warehouse - SSIS Practice Dataset

## Scenario
A retail company has customers, products, stores, orders and order lines. Build an ETL pipeline with SSIS and load a dimensional data warehouse.

## Files
- source_customers.csv, source_products.csv, source_stores.csv: source master data.
- source_orders_full.csv, source_order_items_full.csv: initial full-load transaction data.
- delta_batch_01_*.csv: first incremental batch. Includes new orders, updates to selected existing orders/order lines, and changed customers for SCD2.
- delta_batch_02_*.csv: second incremental batch. Includes new orders, updates to selected existing orders/order lines, and changed customers for SCD2.

## Recommended warehouse
Dimensions:
- DimCustomer (CustomerKey surrogate key; CustomerID business key; attributes; StartDate, EndDate, IsCurrent for SCD2)
- DimProduct (ProductKey; ProductID; product attributes)
- DimStore (StoreKey; StoreID; store attributes)
- DimDate (DateKey; full date attributes)

Fact:
- FactSales (SalesKey optional; OrderID; LineNumber; DateKey; CustomerKey; ProductKey; StoreKey; Quantity; UnitPrice; DiscountPct; SalesAmount; CostAmount; ProfitAmount; OrderStatus)

## Grain
One row per order line (OrderID + LineNumber).

## Incremental loading suggestion
1. Load full source data on first run.
2. For later runs, process delta_batch_01 then delta_batch_02.
3. Use ModifiedDate as a watermark for incremental extraction in a real source system. For this practice dataset, each delta file explicitly contains changed/new rows.
4. Use a staging table and MERGE/upsert for dimensions and changed orders. For the fact table, update/reload affected OrderID + LineNumber rows so changes to status/discount are reflected.
5. Store the last successful watermark in an ETL_Control table. Advance it only after the whole batch succeeds.

## Calculations
GrossAmount = Quantity * UnitPrice
SalesAmount = Quantity * UnitPrice * (1 - DiscountPct)
CostAmount = Quantity * Product.UnitCost
ProfitAmount = SalesAmount - CostAmount

## Data quality exercises
Try adding a Derived Column, Conditional Split, Lookup, error output, row counts, and audit logging. Do not assume OrderStatus=Completed for every source row.

## Suggested package order
- Package 00: Master / Full Load
- Package 01: Incremental Batch Load
- Package 02: Data Quality & Audit (optional)

## Note
Synthetic practice data; no real customer information.
