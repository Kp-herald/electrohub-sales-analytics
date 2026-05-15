#  ElectroHub Sales Analytics Dashboard
End-to-end Power BI sales analytics project for ElectroHub retail data (1-1-2020 to 1-1-2024). Includes KPI tracking, sales trends, product rankings, category analysis, period comparison, and order-level insights across multiple product categories.
---
##  Project Structure
```
 electrohub-sales-analytics/
├── ELECTROHUB_SALES_DATA_ANALYSIS.pbix         # Power BI Dashboard
├── ELECTROHUB_DATASETS.xlsx           # Source Data
├── SCREENSHOTS/
│   ├── 01_overview.png
│   ├── 02_product_rankings.png
│   ├── 03_period_comparison.png
│   └── 04_order_details.png
└── README.md
```
---
## Dashboard Pages
| Page | Description |
|------|-------------|
| **Overview** | Sales by city (map), total orders, avg discount by promotion, profit vs sales scatter, sales trend 2020–2024 |
| **Product Rankings** | Top & Bottom 5 products by Sales, Quantity, and Profit |
| **Period Comparison (DAX)** | Compare Sales, Profit, and Quantity between any two custom date ranges |
| **Order Details** | Full order-level table filterable by Date, Customer, Product, and Promotion |
---
## Data Model
| Table | Type | Description |
|-------|------|-------------|
| `fact table` | Fact | Orders with Sales, Profit, Discount, Quantity |
| `Dim Product` | Dimension | Product names and categories |
| `Dim Customers` | Dimension | Customer details |
| `Dim Promotion` | Dimension | Promotion/discount categories |
---
## Dashboard Preview
### Overview
![Overview](SCREENSHOTS/01_overview.png)
### Product Rankings
![Product Rankings](SCREENSHOTS/02_product_rankings.png)
### Period Comparison (DAX)
![Period Comparison](SCREENSHOTS/03_period_comparison.png)
### Order Details
![Order Details](SCREENSHOTS/04_order_details.png)
---
## Tools Used
- **Power BI Desktop** — Data modeling, DAX, Visualizations
- **Power Query** — Data cleaning and transformation
- **DAX** — Custom measures for Period Comparison
---
## Key Insights
- ElectroHub peaked at **32M in sales in 2023**
- **Apple iPhone 14** is the top product by Sales, Profit, and Quantity
- **Weekend Flash Sale** had the highest average discount at 23K
- **Colgate Toothpaste** had the lowest sales at 0.02M
---
## Author
**K Pramod Herald**
-  kpherald7@gmail.com
- [LinkedIn](https://www.linkedin.com/in/k-pramod-herald-92a27b295)
