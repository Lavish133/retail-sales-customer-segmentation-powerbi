# Data Model Notes

The Power BI model uses a **Star Schema** centered on the `Transactions` fact table connected to four dimension tables (`Customers`, `Products`, `Stores`, and `Date`).

## Verified Relationships

All relationships use single-direction filtering from dimension tables to the fact table:

- `Customers[CustomerID]` (1) → `Transactions[CustomerID]` (*)
- `Products[ProductID]` (1) → `Transactions[ProductID]` (*)
- `Stores[StoreID]` (1) → `Transactions[StoreID]` (*)
- `Date[Date]` (1) → `Transactions[Date]` (*)

## Schema Verification Notes

- **Cost Location:** `CostPrice` resides in the `Products` table (alongside `UnitPrice`), not in `Stores`.
- **Discount Format:** `Transactions[Discount]` is stored as a decimal fraction (`0.00`, `0.05`, `0.10`, `0.15`), so revenue uses `(1 - Transactions[Discount])`.
- **Geographic & Income Fields:** `Customers` contains `City`, and `Stores` contains `City` and `Region`. `State`, `Country`, and `Income Segment` are not present in the source Excel workbook.
- **Date Coverage:** Transactions span `2023-09-10` to `2025-09-09` (covering calendar years 2023, 2024, and 2025).
