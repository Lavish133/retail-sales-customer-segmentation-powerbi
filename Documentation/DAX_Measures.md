# DAX Measures

All measures below are aligned with the verified column and table names in `retail_sales_dataset.xlsx` and `retailsales.pbix`.

```dax
Total Revenue =
SUMX(
    Transactions,
    Transactions[Quantity] *
    RELATED(Products[UnitPrice]) *
    (1 - Transactions[Discount])
)

Total Cost =
SUMX(
    Transactions,
    Transactions[Quantity] *
    RELATED(Products[CostPrice])
)

Total Profit =
[Total Revenue] - [Total Cost]

Profit Margin (%) =
DIVIDE([Total Profit], [Total Revenue], 0)

Total Orders =
DISTINCTCOUNT(Transactions[TransactionID])

Average Order Value (AOV) =
DIVIDE([Total Revenue], [Total Orders], 0)

Previous Year Revenue =
CALCULATE(
    [Total Revenue],
    SAMEPERIODLASTYEAR('Date'[Date])
)

Average Discount =
AVERAGE(Transactions[Discount])
```

## Verified Baseline Outputs (Full Dataset)

- **Total Revenue:** 14,301,903.15
- **Total Cost:** 10,475,588.48
- **Total Profit:** 3,826,314.67
- **Profit Margin (%):** 26.75%
- **Total Orders:** 5,000
- **Average Order Value (AOV):** 2,860.38
- **Average Discount:** 7.59%
