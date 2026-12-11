# Sales Management Project

An executive sales report for sales managers, built with SQL Server and Power BI on the AdventureWorks data warehouse. It covers internet sales for 2021-2022 with a sales value budget, an orders budget and year-over-year analysis.

## Tools
SQL Server (SSMS), T-SQL, Power BI (PBIP project), Power Query, DAX (including user-defined functions), Excel, Git, Bash

## Database
- Source: [AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms)
- Database used in the project: `AdventureWorksDW2019` (restored from the Microsoft `.bak` file on SQL Server Express, instance `SQLEXPRESS`).
- The backup file is not stored in the repository because of its size. Download the **AdventureWorksDW2019** backup (the data warehouse version, not LT) from the link above.
- The sample database contains orders from 2010-2014. The project views shift all dates by +9 years, so the report works on 2021-2022.

## Business Request & User Stories
The business request was an executive sales report for sales managers.
Based on this request, the following user stories were defined to ensure that the acceptance criteria were met throughout the project.

| No # | As a (role)          | I want (request / demand)                          | So that I (user value)                                                  | Acceptance Criteria                                                  |
|------|----------------------|----------------------------------------------------|-------------------------------------------------------------------------|----------------------------------------------------------------------|
| 1    | Sales Manager        | A dashboard overview of Internet Sales             | Can better follow which customers and products sell the best            | A Power BI dashboard which updates data once a day                   |
| 2    | Sales Representative | A detailed overview of Internet Sales per Customer | Can follow up with customers who buy the most and sell more to them     | A Power BI dashboard which allows me to filter data for each customer |
| 3    | Sales Representative | A detailed overview of Internet Sales per Product  | Can follow up on the products that sell the most                        | A Power BI dashboard which allows me to filter data for each product  |
| 4    | Sales Manager        | A dashboard overview of Internet Sales vs budget   | Can follow sales over time against budget                               | A Power BI dashboard with graphs comparing sales against budget      |

## SQL Data Cleaning, Transformation and Exploration
Files: [SQL Data Exploration.sql](SQL%20Data%20Exploration.sql)


The data model is built from the following SQL objects:
- `dbo.v_fact_internet_sales`: view on `FactInternetSales`, columns renamed to snake_case, dates shifted by +9 years.
- `dbo.v_dim_customer`: view on `DimCustomer` joined to `DimGeography` for the customer city.
- Product query (in Power Query): `DimProduct` joined to subcategory and category, with the status `Outdated` where the source status is empty.

I also explored the data and made a preliminary analysis in MS SQL Server.

### Views
The sample database contains orders from 2010-2014. The views shift all dates by +9 years, so the report works on 2021-2022.

```sql
USE AdventureWorksDW2019;
GO

CREATE OR ALTER VIEW dbo.v_fact_internet_sales AS
SELECT
    ProductKey                                AS product_key,
    CAST(DATEADD(YEAR, 9, OrderDate) AS date) AS order_date,
    CAST(DATEADD(YEAR, 9, DueDate)   AS date) AS due_date,
    CAST(DATEADD(YEAR, 9, ShipDate)  AS date) AS ship_date,
    CustomerKey                               AS customer_key,
    SalesOrderNumber                          AS sales_order_number,
    SalesAmount                               AS sales_amount
FROM dbo.FactInternetSales;
GO

CREATE OR ALTER VIEW dbo.v_dim_customer AS
SELECT
    cust.CustomerKey                                         AS customer_key,
    cust.FirstName                                           AS first_name,
    cust.LastName                                            AS last_name,
    cust.FirstName + ' ' + cust.LastName                     AS full_name,
    CAST(DATEADD(YEAR, 9, cust.DateFirstPurchase) AS date)   AS date_first_purchase,
    cust.YearlyIncome                                        AS yearly_income,
    cust.CommuteDistance                                     AS commute_distance,
    geo.City                                                 AS customer_city
FROM dbo.DimCustomer AS cust
LEFT JOIN dbo.DimGeography AS geo
    ON geo.GeographyKey = cust.GeographyKey;
GO
```

### Queries used in Power Query
Power BI reads the data with native queries (server `localhost\SQLEXPRESS`, database `AdventureWorksDW2019`). The date filter of the fact table is applied here, with a date literal that does not depend on the language setting.

```sql
-- Fact_Internet_Sales
SELECT *
FROM dbo.v_fact_internet_sales
WHERE order_date BETWEEN '20210101' AND '20221231';

-- Dim_Customer
SELECT *
FROM dbo.v_dim_customer;

-- Dim_Products
SELECT
    prod.ProductKey                     AS product_key,
    prod.ProductAlternateKey            AS product_code,
    prod.EnglishProductName             AS product_name,
    prod.Color                          AS product_color,
    prod.Size                           AS product_size,
    prod.ProductLine                    AS product_line,
    prod.ModelName                      AS product_model_name,
    prod.EnglishDescription             AS product_description,
    sub.EnglishProductSubcategoryName   AS product_subcategory,
    cat.EnglishProductCategoryName      AS product_category,
    COALESCE(prod.Status, 'Outdated')   AS product_status
FROM dbo.DimProduct AS prod
LEFT JOIN dbo.DimProductSubcategory AS sub
    ON prod.ProductSubcategoryKey = sub.ProductSubcategoryKey
LEFT JOIN dbo.DimProductCategory AS cat
    ON sub.ProductCategoryKey = cat.ProductCategoryKey;
```
### Budgets
Both budgets are sample (synthetic) CSV files connected to the data model:
- `fact_budget.csv`: sales value budget, one row per month x customer city x product (2021-2022, total 22.04M).
- `fact_budget_orders.csv`: orders budget, one row per month x customer city (2021-2022, total 23.7K orders). It has no product breakdown, because one order can contain several products, so orders are not additive across products.

## Power BI Report
I connected Power BI to MS SQL Server, imported the tables and the budget files, created relationships (see below), built a Calendar table with DAX and set proper data types. The project is stored in the PBIP format (`PBIP_project`), which works well with Git.

![Data model](https://github.com/user-attachments/assets/69975825-ae7f-420e-b24a-8ca7e732d9aa)

Star schema: facts `fact_internet_sales`, `fact_budget`, `fact_budget_orders`; dimensions `dim_calendar`, `dim_customer`, `dim_product`, `dim_customer_city`; field parameter `param_metric`; measures in `_measures`.

### DAX user-defined functions
Repeated time intelligence logic is written once as DAX user-defined functions (UDF) and reused by the measures:
- `previous_year`: value for the same period one year earlier (blank when the previous period is not fully in the data)
- `vs_previous_year`: percentage change versus the previous year
- `vs_previous_month`: percentage change versus the previous month
- `difference_vs_previous_year`: difference versus the previous year, in percentage points for ratios

The finished report has two pages:

### 1. Sales Overview
![Sales Overview (by Number of Orders)](https://github.com/user-attachments/assets/3d5f2050-6803-40fd-a083-5f2ccf4a56a7)
![Sales Overview (by Sales Value)](https://github.com/user-attachments/assets/373573c5-9e6e-41f9-af0f-951b33e296e0)

### 2. Customer Details
![Customer Details (by Number of Orders)](https://github.com/user-attachments/assets/8315914c-e907-4b59-ba75-539f31ff3d08)
![Customer Details (by Sales Value)](https://github.com/user-attachments/assets/d32f626f-8f40-412c-8fe3-b19f696be57a)

Highlights:
- Field parameter to switch charts between Number of Orders and Sales Value
- Top 10 customers and top 10 products charts that respond to the selected metric
- Sales vs budget and orders vs budget comparison over time, with variance and attainment
- Year-over-year comparison for sales, orders, customers and budgets
- Slicers for date, city, product, category and subcategory

## Documentation
- [Technical documentation](docs/Sales%20Management%20Report%20Documentation.docx): data sources, SQL views, data model, data dictionary, all measures, UDFs, conventions, limitations and troubleshooting
- [User guide](docs/Sales%20Report%20User%20Guide.docx): how to navigate the report, use the filters and the metric selector, and read the numbers

The technical documentation and the user guide were drafted with Claude Desktop (Anthropic) connected to semantic model and then reviewed, adjusted and edited by me.

## Getting Started
1. Install SQL Server Express (instance `SQLEXPRESS`) and SQL Server Management Studio.
2. Restore `AdventureWorksDW2019` from the Microsoft `.bak` file.
3. Create the views `v_fact_internet_sales` and `v_dim_customer` (see the documentation).
4. Open the PBIP project in Power BI Desktop.
5. In Power Query, point the `fact_budget` and `fact_budget_orders` sources to the CSV files in your local copy of the repository, and check the server name (`localhost\SQLEXPRESS`).
6. Refresh the model.

## Data Refresh
The report is designed to refresh once a day (user story 1). After publishing to Power BI Service, a scheduled refresh can be configured with an on-premises data gateway, because the data comes from a local SQL Server and local CSV budget files.

## Key Insights
Figures are for 2022 unless stated otherwise.

**Sales vs budget**
- **Sales finished the year slightly above budget.** Total sales value reached 16.35M against a budget of 16.17M (+181.55K, about +1.1%).
- **The year started below plan and ended above it.** Sales were under budget from January to April (the biggest gap was in February: 0.77M vs 1.00M). June was the strongest overperformance month (1.64M vs 1.35M), and December closed above budget (1.87M vs 1.80M).
- **Strong growth over the year.** Monthly sales value more than doubled (0.86M in January to 1.87M in December), while the monthly number of orders grew about 3.5x (from roughly 0.6K to 2.2K).
- **Orders grew faster than value** (3.5x vs 2.2x over the year), which fits the high share of cheap, high-volume accessories in the order count.

**Year over year (2022 vs 2021)**
- **Sales value grew by 179.9%** (5.84M to 16.35M), the number of orders by 551.2% (3.3K to 21.3K) and the number of customers by 435.5%. The average number of orders per customer grew by 21.6%.
- **2021 was close to plan:** sales of 5.84M against a budget of 5.87M (-0.5%) and 3,269 orders against a budget of 3,470 (-5.8%). In 2022 orders were 5.2% above budget (21,289 vs 20,230).

**Products**
- **Bikes generate almost all the revenue.** Bikes account for 93.9% of sales value (15.36M) but only 28.4% of orders by category. Accessories are the opposite: 50.8% of orders by category, but only 4.1% of value (0.67M). Clothing is 20.8% of orders by category and just 2.0% of value (0.32M). An order can contain several categories, so the category counts add up to more than the 21.3K orders.
- **Volume leaders and value leaders are different products.** The top 10 products by number of orders are low-priced accessories and clothing (Water Bottle - 30 oz., Patch Kit/8 Patches, Mountain Tire Tube). The top 10 by sales value are all bike models, with the six best Mountain bike variants making 0.90-0.97M each, followed by Touring and Road-350 models at around 0.4M.

**Customers**
- **The customer base is broad, not concentrated.** There are 17.4K customers and 21.3K orders (about 1.2 orders per customer), with average revenue of roughly 940 per customer. The top 10 customers by sales value (9.2K-10.9K each, led by Maurice Shan at 10.9K) together make up only about 0.6% of total sales value.
- **Frequent buyers are not the biggest spenders.** None of the top 10 customers by number of orders (24-27 purchases, led by Fernando Barnes) appear in the top 10 by sales value.
- **Sales are geographically concentrated** in the US (West Coast and East) and Western Europe, with a few isolated locations in Australia and the Indian Ocean.
