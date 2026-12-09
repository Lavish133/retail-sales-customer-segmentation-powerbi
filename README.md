# retail-sales-customer-segmentation-powerbi
Retail Sales &amp; Customer Segmentation dashboard built using Power BI. Utilizes data modelling, DAX, and interactive visualizations to analyse sales performance, revenue, profitability, product trends, customer behaviour, and store performance.

## Project Objectives

- Track core financial KPIs: Total Revenue, Total Cost, Total Profit, Profit Margin, Total Orders, and Average Order Value (AOV).
- Evaluate monthly revenue trends and category-level profitability across Electronics, Fashion, and Groceries.
- Segment customer purchasing behavior by Age Group, Gender, and City.
- Compare regional and store-level performance and examine the relationship between discounts and profit margin.

## Dataset Overview

- **File:** `Dataset/retail_sales_dataset.xlsx`
- **Source:** [Kaggle – Retail Sales Dataset](https://www.kaggle.com/datasets/buharishehu/retail-sales-dataset)
- **Date Range:** September 10, 2023 – September 9, 2025
- **Schema:** Star schema with `Transactions` as the fact table and `Customers`, `Products`, `Stores`, and `Date` as dimension tables.

### Tables & Fields

| Table | Rows | Fields |
|---|---:|---|
| **Transactions** (Fact) | 5,000 | `TransactionID`, `Date`, `CustomerID`, `ProductID`, `StoreID`, `Quantity`, `Discount`, `PaymentMethod` |
| **Customers** (Dim) | 200 | `CustomerID`, `FirstName`, `LastName`, `Gender`, `BirthDate`, `City`, `JoinDate` (+ calculated `Age Group`) |
| **Products** (Dim) | 50 | `ProductID`, `ProductName`, `Category`, `SubCategory`, `UnitPrice`, `CostPrice` |
| **Stores** (Dim) | 5 | `StoreID`, `StoreName`, `City`, `Region` |
| **Date** (Dim) | Auto | `Date`, `Year`, `Month Name`, `Month Number` (marked as Date table) |

> **Scope note:** The source workbook does not include `Income Segment`, `State`, or `Country` columns. Accordingly, this report focuses on the verified demographic (`Age Group`, `Gender`, `City`) and regional (`Region`, `StoreName`) dimensions present in the data.

## Key Verified Metrics

All figures below are independently verified against `retail_sales_dataset.xlsx`:

| KPI | Verified Value |
|---|---:|
| **Total Revenue** | 14,301,903.15 (14.30M) |
| **Total Cost** | 10,475,588.48 (10.48M) |
| **Total Profit** | 3,826,314.67 (3.83M) |
| **Profit Margin** | 26.75% |
| **Total Orders** | 5,000 |
| **Average Order Value (AOV)** | 2,860.38 |
| **Average Discount** | 7.59% (values: 0%, 5%, 10%, 15%) |

### Category Performance

| Category | Total Revenue | Total Profit | Profit Margin |
|---|---:|---:|---:|
| **Electronics** | 6,316,917.27 | 1,632,229.17 | 25.84% |
| **Fashion** | 6,232,279.64 | 1,660,525.00 | 26.64% |
| **Groceries** | 1,752,706.25 | 533,560.50 | 30.44% |

### Store Performance

| Region | Store Name | Total Revenue | Total Profit | Profit Margin |
|---|---|---:|---:|---:|
| **West** | MegaMart New Michele | 2,920,406.59 | 804,011.47 | 27.53% |
| **North** | MegaMart Brianahaven | 2,900,700.78 | 769,983.35 | 26.54% |
| **South** | MegaMart Jimenezborough | 2,880,114.95 | 753,860.93 | 26.17% |
| **East** | MegaMart Johnmouth | 2,847,048.03 | 772,924.95 | 27.15% |
| **East** | MegaMart Peckmouth | 2,753,632.81 | 725,533.97 | 26.35% |

## Dashboard Pages

### Page 1 – Executive Overview
- **KPI Cards:** Total Revenue, Total Profit, Total Cost, Total Orders, Profit Margin (%), and Previous Year Revenue.
- **Monthly Trend:** Line chart tracking Total Revenue across months.
- **Category Breakdown:** Clustered bar chart comparing Total Revenue and Total Profit by Product Category.
- **Top 10 Products:** Horizontal bar chart ranking the highest-revenue products.
- **Demographic Split:** Clustered column chart showing Total Revenue by Age Group and Gender.
- **Interactive Slicers:** Year, Region, and Category.

### Page 2 – Customer & Store Analysis
- **Order Mix by Age Group:** 100% stacked bar chart showing `% of Total Orders by Age Group and Category`.
- **Customer Detail Table:** Customer-level breakdown (`FirstName`, `LastName`, `City`, Total Orders, Total Revenue, Profit Margin).
- **Store Performance Matrix:** Store-level comparison of Total Revenue, Total Profit, Average Order Value (AOV), and Profit Margin.
- **Discount vs. Profitability Scatter Plot:** Sub-category scatter analysis plotting Discount against Profit Margin, sized by Total Revenue.
- **Interactive Slicers:** Region, Category, and Year.


## Tools & Skills

- **Microsoft Power BI** (Interactive Dashboards, Slicers, Custom Formatting)
- **DAX** (Time Intelligence, Aggregations, Margin & AOV Measures)
- **Power Query & Star-Schema Data Modelling**
- **Retail & Customer Analytics**

## Repository Structure

```text
retail-sales-customer-segmentation-powerbi/
├── README.md
├── .gitignore
├── PowerBI/
│   └── retailsales.pbix
├── Dataset/
│   ├── retail_sales_dataset.xlsx
│   └── DATASET_SOURCE.md
├── Dashboard_Screenshots/
│   └── ADD_PAGE_SCREENSHOTS_HERE.txt
└── Documentation/
    ├── DAX_Measures.md
    ├── Data_Model.md
    └── Validation_Checklist.md
```

## How to View

1. Clone or download this repository.
2. Open `PowerBI/retailsales.pbix` in **Microsoft Power BI Desktop**.
3. If prompted to update the data source path, point it to `Dataset/retail_sales_dataset.xlsx`.
4. Use the page tabs and slicers (Year, Region, Category) to explore the dashboard.

## Author

**Lavish Sharma**  
GitHub: [Lavish133](https://github.com/Lavish133)
