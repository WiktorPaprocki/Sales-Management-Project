# Sales Management Project

An executive sales report for sales managers, built with SQL Server and Power BI on the AdventureWorks data warehouse.

## Tools
SQL Server (SSMS), Power BI, Power Query, DAX, Excel, Git, Bash

## Database
- Source: [AdventureWorks sample databases](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver15&tabs=ssms)
- Database used in the project: `AdventureWorksDW2022.bak`
- Uploaded lightweiht version of database because of too big size of the original database file.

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
Files: [SQL Data Exploration.sql](SQL%20Data%20Exploration.sql), [SQL table queries.sql](SQL%20table%20queries.sql)

The following tables were extracted with SQL to build the data model:
- `Dim_Product`
- `Dim_Customer`
- `Fact_Internet_Sales`

Sales budgets were provided in Excel and connected to the data model at a later stage.
I also explored the data and made a preliminary analysis in MS SQL Server.

## Power BI Report
I connected Power BI to MS SQL Server, imported the tables, created relationships (see below), built a Calendar table and set proper data types.

![Data model](https://github.com/WiktorPaprocki/Sales-Management-Project/assets/125204368/3c3793f1-127c-47e5-a0e8-0b6a06213275)

The finished report has two pages:

### 1. Sales Overview
![Sales Overview (by Number of Sales)](https://github.com/user-attachments/assets/3d5f2050-6803-40fd-a083-5f2ccf4a56a7)
![Sales Overview (by Sales Value)](https://github.com/user-attachments/assets/373573c5-9e6e-41f9-af0f-951b33e296e0)

### 2. Customer Details
![Customer Details (by Number of Sales)](https://github.com/user-attachments/assets/8315914c-e907-4b59-ba75-539f31ff3d08)
![Customer Details (by Sales Value)](https://github.com/user-attachments/assets/d32f626f-8f40-412c-8fe3-b19f696be57a)

Highlights:
- Field parameter to switch charts between Number of Sales and Total Sales Value
- Top 10 customers and top 10 products charts that respond to the selected metric
- Sales vs budget comparison over time
- Slicers for date, city, product, category and subcategory

## Data Refresh
The report is designed to refresh once a day (user story 1). After publishing to Power BI Service, a scheduled refresh can be configured with an on-premises data gateway, because the data comes from a local SQL Server and an Excel budget file.

## Key Insights

**Sales vs budget**
- **Sales finished the year slightly above budget.** Total sales value reached 16.35M against a budget of 16.17M (+181.55K, about +1.1%).
- **The year started below plan and ended above it.** Sales were under budget from January to April (the biggest gap was in February: 0.77M vs 1.00M). June was the strongest overperformance month (1.64M vs 1.35M), and December closed above budget (1.87M vs 1.80M).
- **Strong growth over the year.** Monthly sales value more than doubled (0.86M in January to 1.87M in December), while monthly quantity grew about 3.7x (from roughly 0.6K to 2.2K units).

**Products**
- **Bikes generate almost all the revenue.** Bikes account for 93.9% of sales value (15.36M) but only 28.4% of the number of sales. Accessories are the opposite: 50.8% of the number of sales, but only 4.1% of value (0.67M). Clothing is 20.8% of sales count and just 2.0% of value (0.32M).
- **Volume leaders and value leaders are different products.** The top 10 products by number of sales are low-priced accessories and clothing (Water Bottle - 30 oz., Patch Kit/8 Patches, Mountain Tire Tube). The top 10 by sales value are all bike models, with the six best Mountain bike variants making 0.90-0.97M each, followed by Touring and Road-350 models at around 0.4M.
- **Quantity grew faster than value** (3.7x vs 2.2x over the year), which fits the high share of cheap, high-volume accessories in the sales count.

**Customers**
- **The customer base is broad, not concentrated.** There are 17.4K customers and 21.3K orders (about 1.2 orders per customer), with average revenue of roughly 940 per customer. The top 10 customers by sales value (9.6K-11.5K each, led by Jordan Turner at 11.5K) together make up only about 0.6% of total sales value.
- **Frequent buyers are not the biggest spenders.** None of the top 10 customers by number of sales (24-27 purchases, led by Fernando Barnes) appear in the top 10 by sales value.
- **Sales are geographically concentrated** in the US (West Coast and East) and Western Europe, with a few isolated locations in Australia and the Indian Ocean.
