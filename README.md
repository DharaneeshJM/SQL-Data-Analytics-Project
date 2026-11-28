# SQL Data Analytics Project

End-to-end SQL analysis of a sales data warehouse (SQL Server / T-SQL): from database exploration to reusable customer and product reports.

## Dataset
Star schema in the `gold` layer (`DataWarehouseAnalytics` database):

| Table | Rows | Description |
|---|---|---|
| `gold.fact_sales` | ~60K | Orders: dates, sales amount, quantity, price |
| `gold.dim_customers` | ~18K | Customer country, gender, marital status, birthdate |
| `gold.dim_products` | ~295 | Product category, subcategory, cost, product line |

Coverage: Dec 2010 – Jan 2014, ~27.7K orders, ~29.4M total sales.

## Project Structure
```
├── datasets/            # Source CSV files
├── scripts/
│   ├── 00_init_database.sql
│   ├── 01_database_exploration.sql
│   ├── 02_dimensions_exploration.sql
│   ├── 03_date_range_exploration.sql
│   ├── 04_measures_exploration.sql
│   ├── 05_magnitude_analysis.sql
│   ├── 06_ranking_analysis.sql
│   ├── 07_change_over_time_analysis.sql
│   ├── 08_cumulative_analysis.sql
│   ├── 09_performance_analysis.sql
│   ├── 10_data_segmentation.sql
│   ├── 11_part_to_whole_analysis.sql
│   ├── 12_report_customers.sql
│   └── 13_report_products.sql
└── README.md
```

## Analysis Steps
| Step | Focus | Key techniques |
|---|---|---|
| 01–03 | Explore schema, dimensions, date range | `INFORMATION_SCHEMA`, `DISTINCT`, `DATEDIFF` |
| 04–05 | Key measures, magnitude by dimension | `SUM`, `COUNT`, `AVG`, `GROUP BY`, joins |
| 06 | Ranking top/bottom products and customers | `TOP`, `RANK()` |
| 07–08 | Trends, running totals, moving averages | `DATETRUNC`, `SUM() OVER` |
| 09 | Year-over-year and vs-average performance | `LAG()`, CTEs, `CASE` |
| 10 | Customer and product segmentation | `CASE`, CTEs |
| 11 | Category share of total sales | window totals |
| 12–13 | Reusable reporting views | `CREATE VIEW`, CTEs, KPIs |

## Final Reports
- **`gold.report_customers`**: age group, segment (VIP / Regular / New), recency, average order value, average monthly spend.
- **`gold.report_products`**: product segment (High / Mid / Low performer), recency, average order revenue, average monthly revenue.

## How to Run
1. Install SQL Server (2022+ needed for `DATETRUNC`) and SSMS.
2. Update the CSV file paths in `scripts/00_init_database.sql`.
3. Run scripts `00` → `13` in order.

## Tools
SQL Server, T-SQL, SSMS, Git/GitHub

## Author
**Dharaneesh**: Production Engineering student, NIT Trichy, building toward supply chain and operations analytics.
