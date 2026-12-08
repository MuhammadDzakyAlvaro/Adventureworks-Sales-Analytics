# AdventureWorks Sales Analytics: SQL to Power BI

An interactive Power BI dashboard for tracking internet sales, top customers and products, and sales performance against budget. This project replaces a static sales report with a dashboard that can be filtered by year, month, city, category, and product.

**Tools:** SQL Server (T-SQL) · SQL Server Management Studio · Power BI Desktop · Excel/CSV

---

## Table of Contents

1. [Business Problem](#1-business-problem)
2. [About the Data](#2-about-the-data)
3. [Dashboard](#3-dashboard)
4. [Answering the Business Request](#4-answering-the-business-request)
5. [Next Steps](#5-next-steps)
6. [Business Recommendations](#6-business-recommendations)
7. [Folder Structure](#7-folder-structure)

---

## 1. Business Problem

The request comes from **Bambang, Sales Manager**. In short:

> The sales team still relies on static reports. Bambang wants a report that is easy to understand and shows how much has been sold, which products sell the most, which customers buy the most, and how sales develop over time. Sales results also need to be compared against the budget. The budget is for 2026, and the analysis covers the previous two years (2024–2026).

Full documents (in Indonesian): [Business Request.pdf](BusinessRequestAndPlanning/Business%20Request.pdf) · [Business Demand Overview.pdf](BusinessRequestAndPlanning/Business%20Demand%20Overview.pdf)

### User Stories

| # | As a | I want | So that I | Acceptance Criteria |
|---|---|---|---|---|
| 1 | Sales Manager | A dashboard overview of internet sales | Can better follow which customers and products sell the best | A Power BI dashboard that updates data once a day |
| 2 | Sales Representative | A detailed overview of internet sales per customer | Can follow up on the customers that buy the most and those we can sell more to | A Power BI dashboard that lets me filter data for each customer |
| 3 | Sales Representative | A detailed overview of internet sales per product | Can follow up on the products that sell the most | A Power BI dashboard that lets me filter data for each product |
| 4 | Sales Manager | A dashboard overview of internet sales | Can follow sales over time against budget | A Power BI dashboard with graphs and KPIs compared against budget |

---

## 2. About the Data

### Database: AdventureWorks

The data comes from **AdventureWorks**, Microsoft's official sample database for SQL Server. It contains fictional business data from **Adventure Works Cycles**, a multinational company that manufactures and sells bicycles, bicycle components, accessories, and clothing. The database is widely used for learning SQL, data warehousing, and BI.

There are two backup files (`.bak`) in the [`CleaningAndTransformation`](CleaningAndTransformation) folder:

| File | Type | Description |
|---|---|---|
| `AdventureWorksDW2025.bak` | Data Warehouse (OLAP) | Already structured as a star schema (`Dim*` and `Fact*` tables), suited for analysis and BI. **This is the one used in this project.** |
| `AdventureWorksLT2025.bak` | Lightweight (OLTP) | A lightweight version of the transactional database with a simpler schema. |

Source and installation guide: [AdventureWorks sample databases – Microsoft Learn](https://learn.microsoft.com/en-us/sql/samples/adventureworks-install-configure?view=sql-server-ver17&tabs=ssms)

**How to restore in SSMS:** right-click **Databases** → **Restore Database...** → select **Device** → add the `.bak` file → **OK**.

### Data Cleaning and Transformation (SQL)

Data was extracted from `AdventureWorksDW2025` with T-SQL queries. Unneeded columns were commented out, column names were cleaned up, and several tables were joined to keep the Power BI model lean.

| Table | Source | Main transformations |
|---|---|---|
| [`DIM_Calender`](CleaningAndTransformation/DIM_Calender.sql) | `DimDate` | Selects date, day, week, month, quarter, and year. Adds `MonthShort` (3-letter month). Filters `CalendarYear >= 2024`. |
| [`DIM_Customer`](CleaningAndTransformation/DIM_Customer.sql) | `DimCustomer` + `DimGeography` | Combines `FirstName` + `LastName` into `FullName`, maps gender `M/F` to `Male/Female`, and joins the city from the geography table. |
| [`DIM_Products`](CleaningAndTransformation/DIM_Products.sql) | `DimProduct` + `DimProductSubcategory` + `DimProductCategory` | Joins subcategory and category. Fills `NULL` product status with `Outdated`. |
| [`FACT_InternetSales`](CleaningAndTransformation/FACT_InternetSales.sql) | `FactInternetSales` | Selects the date, customer, and product keys plus `SalesAmount`. Filters to the last two years from the current year (2024–2026). |
| [`FACT_Budget`](BusinessRequestAndPlanning/FACT_Budget.csv) | Excel/CSV file from the Sales Manager | Monthly budget from January 2024 to January 2026. |

### Data Model

The Power BI model uses a **star schema**: two fact tables (`FACT_InternetSales` and `FACT_Budget`) are connected to dimension tables through one-to-many relationships. `FACT_Budget` connects to `DIM_Calender` by date, so sales and budget can be compared month by month.

![Class Diagram](images/class%20diagram.png)

**How to read the diagram:**

- **Dimension tables (`DIM_*`)** hold descriptive attributes used to filter and group data, such as customer name, city, product category, month, and year.
- **Fact tables (`FACT_*`)** hold the numbers being measured: `SalesAmount` in `FACT_InternetSales` and `budget` in `FACT_Budget`.
- **The `1` and `*` marks** at the ends of each line indicate a **one-to-many** relationship. One row in a dimension table (for example, one customer) can match many rows in a fact table (many transactions).
- **The arrow in the middle of each line** shows the filter direction: from dimension to fact. When a City or Year slicer is selected on the dashboard, the filter flows from the dimension table to the fact table.

**Table relationships:**

| From (1 side) | To (* side) | Key columns | Purpose |
|---|---|---|---|
| `DIM_Calender` | `FACT_InternetSales` | `DateKey` → `OrderDateKey` | Groups sales by day, month, and year based on order date |
| `DIM_Customer` | `FACT_InternetSales` | `CustomerKey` → `CustomerKey` | Links transactions to customer name and city, used for Top 10 Customers |
| `DIM_Products` | `FACT_InternetSales` | `ProductKey` → `ProductKey` | Links transactions to product name, category, and subcategory, used for Top 10 Products |
| `DIM_Calender` | `FACT_Budget` | `Date` → `date` | Aligns budget periods with sales periods |

`DIM_Calender` is the bridge between the two fact tables. Because `FACT_InternetSales` and `FACT_Budget` are both connected to the calendar table, they can be shown together in a single monthly Sales vs Budget line chart, and both respond to the Year and Month slicers. Budget is recorded monthly (on the 1st of each month), while sales are recorded per daily transaction, so the comparison is made at the month level.

`FACT_Budget` is connected only to `DIM_Calender`. This means the City, Category, SubCategory, and ProductName slicers filter sales only, while the budget figure always shows the total budget.

Data size after transformation: **58,168** transaction rows, **18,484** customers, **606** products, and **1,096** calendar days.

---

## 3. Dashboard

The dashboard has three pages. Every page has **Year**, **Month**, **City**, **Category**, **SubCategory**, and **ProductName** slicers, so the data shown can be adjusted to the selected parameters. Dashboard file: [`visualization.pbix`](visualization.pbix).

### Sales Overview
![Sales Overview](images/dashboard-sales-overview.png)

### Customer Details
![Customer Details](images/dashboard-customer-detail.png)

### Product Details
![Product Details](images/dashboard-product-detail.png)

---

## 4. Answering the Business Request

The dashboard is interactive, so the data shown can be adjusted with parameters.

In summary, the revenue earned from product sales (Sales Amount, USD) is:

| Period | Total Sales | Budget | Achievement |
|---|---:|---:|---:|
| 2024 | 5,842,485 | 5,650,000 | 103.4% |
| 2025 | 16,351,550 | 13,250,000 | 123.4% |
| January 2026 (data through Jan 28) | 45,695 | 1,500,000 | 3.0% |

The most recent data is from January 2026, with revenue from product sales of 45,695.

### Sales Growth

Sales growth can be seen in the year-by-year charts below.

**2024**
![Annual Sales Growth 2024](dashboard/Annual%20Sales%20Growth%202024.png)

**2025**
![Annual Sales Growth 2025](dashboard/Annual%20Sales%20Growth%202025.png)

**January 2026**
![Annual Sales Growth 2026](dashboard/Annual%20Sales%20Growth%202026.png)

In 2024, monthly sales ranged from about 359K to 625K. In 2025, sales grew about 2.8 times compared to 2024, rising steadily from 858K in January to a peak of 1.87M in December 2025. For January 2026, only 45,695 has been recorded so far.

### Top 10 Customers

The following customers deserve more attention, as this list is ranked by total purchase value. Jordan Turner, Maurice Shan, and Janet Munoz are the top 3 customers.

![Top 10 Customer](dashboard/Top%2010%20Customer.png)

### Top 10 Products

There is also a list of products worth watching, ranked by sales value. Mountain-200 Black size 46, Mountain-200 Black size 42, and Mountain-200 Silver size 38 are the top 3 products, with sales of about 1.4M, 1.4M, and 1.3M respectively. The top six products all come from the Mountain-200 model (1.3M–1.4M each), while the remaining four come from the Road-250 model with roughly half those sales (0.6M–0.7M).

![Top 10 Product](dashboard/top%2010%20product%20revisi%202.png)

### Budget Effectiveness

Budget effectiveness can be seen directly in the line charts comparing Sales and Budget for each year.

**2024**
![Budget vs Sales 2024](dashboard/Budget%20and%20Sales%20graph%202024.png)

**2025**
![Budget vs Sales 2025](dashboard/Budget%20and%20Sales%20graph%202025.png)

**January 2026**
![Budget vs Sales 2026](dashboard/Budget%20and%20Sales%20graph%202026.png)

- **2024:** sales did not exceed the budget by much, as the Sales line was above the Budget line in only 6 of 12 months. In total, sales beat the budget by just 192,485 (103.4%).
- **2025:** sales stayed above budget all year, with a total surplus of 3,101,550 (123.4%). The biggest gap was in **June**: sales of 1,643,178 vs a budget of 900,000.
- **January 2026:** only 3% of the monthly budget. Data only runs through January 28 and has no Bikes sales yet, so no conclusion can be drawn.

Stakeholder document (in Indonesian): [Answer for the Business Request.docx](Answer%20for%20the%20Business%20Request.docx)

---

## 5. Next Steps

1. **Add a Sales Person dimension.** The business request asks for data per sales person, but `FactInternetSales` has no employee column. Options: pull `SalesTerritoryKey` (currently commented out) and join it to `DimSalesTerritory` to map territories to sales people, or use `FactResellerSales`, which has `EmployeeKey`.
2. **Automate daily refresh.** The acceptance criteria require data to update once a day. Connect Power BI directly to SQL Server (instead of CSV), publish to the Power BI Service, and set up a **scheduled refresh** through an **on-premises data gateway**.
3. **Add a units-sold measure.** The `OrderQuantity` column has not been pulled yet, even though the Sales Manager wants to know how many items were sold. With this column, the dashboard can show both units and sales value.
4. **Add DAX KPIs.** For example YoY Growth %, MTD/YTD Sales, Budget Variance, and % Budget Achievement as KPI cards.
5. **Row-Level Security (RLS).** Once the sales person dimension is in place, each sales rep only sees their own customers and products.
6. **Complete the 2026 budget.** The budget currently only covers January 2026. Monthly budgets for the rest of 2026 need to be added so performance can be tracked throughout the year.
7. **Advanced analysis.** Customer segmentation with RFM (Recency, Frequency, Monetary) and a 2026 sales forecast to support target setting.

---

## 6. Business Recommendations

1. **Prioritize top customers.** Create a loyalty program or personalized offers for the top 10 customers (Jordan Turner, Maurice Shan, Janet Munoz, and so on). Each customer's contribution is relatively small (the top 10 make up only about 0.5% of total sales), so the best strategy is to find more customers with similar buying patterns rather than rely on a handful of them.
2. **Keep Mountain-200 in stock.** The Mountain-200 model accounts for about 7.9M, or 36% of total sales, and fills 6 of the top 10 product spots. Make sure stock is secure and make this model a promotional focus.
3. **Cross-sell accessories and clothing.** Bikes account for about 95% of sales. Accessories such as water bottles, helmets, and tire tubes are bought most often but have low value, which makes them good candidates for bundling with bike purchases to raise the value per transaction.
4. **Replicate the June 2025 pattern.** Find out what drove the June 2025 spike (promotion, seasonality, or a campaign), then apply it to the months that fell below budget in 2024 (March, May, July, September–November).
5. **Validate January 2026 data before evaluating the budget.** January 2026 sales are only 45,695 with no Bikes sales at all. Confirm whether this is due to incomplete data or a real decline before making decisions based on the 2026 budget.

---

## 7. Folder Structure

```
adventureworks-sales-analytics/
├── BusinessRequestAndPlanning/
│   ├── Business Request.pdf
│   ├── Business Demand Overview.pdf
│   └── FACT_Budget.csv
├── CleaningAndTransformation/
│   ├── AdventureWorksDW2025.bak
│   ├── AdventureWorksLT2025.bak
│   ├── Class Diagram Databases.png
│   ├── DIM_Calender.sql / .csv
│   ├── DIM_Customer.sql / .csv
│   ├── DIM_Products.sql / .csv
│   └── FACT_InternetSales.sql / .csv
├── dashboard/                  # dashboard PDF exports and visual screenshots
├── images/                     # images used in this README
├── Answer for the Business Request.docx
├── visualization.pbix
└── README.md
```
