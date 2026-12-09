# Pre-Publication Validation Checklist

## Data & Model Verification
- [x] Verified actual sheet names: `Transactions`, `Customers`, `Products`, `Stores`.
- [x] Verified `CostPrice` is located in `Products` (not `Stores`).
- [x] Verified `Discount` is stored as a decimal (`0.00`, `0.05`, `0.10`, `0.15`).
- [x] Verified all core KPIs against `retail_sales_dataset.xlsx` (Revenue: 14.30M, Profit: 3.83M, Margin: 26.75%, Orders: 5,000, AOV: 2,860.38).
- [x] Documented that `Income Segment`, `State`, and `Country` are not present in the source workbook.

## Report Structure (`retailsales.pbix`)
- [x] Confirmed 2 report pages (Executive Overview & Customer/Store Analysis).
- [x] Confirmed `.pbix` file included in `PowerBI/retailsales.pbix`.
- [x] Confirmed dataset included in `Dataset/retail_sales_dataset.xlsx`.

## Optional Polish Before Final Push
- [ ] Add PNG screenshots of Page 1 and Page 2 into `Dashboard_Screenshots/`.
- [ ] In Page 2 scatter chart (`Average Discount vs. Profit Margin by SubCategory`), confirm X-axis uses `Average Discount` rather than `Sum of Discount`.
- [ ] Rename report tabs from `Page 1` / `Page 2` to `Executive Overview` / `Customer & Store Analysis` if desired.
