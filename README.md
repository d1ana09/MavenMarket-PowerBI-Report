# 🛒 Maven Market — Power BI Report

A end-to-end Business Intelligence project built in **Microsoft Power BI Desktop** as part of the **Maven Analytics Power BI Desktop course**. The report covers the full BI workflow: connecting and shaping data, building a relational model, writing DAX measures, and designing an interactive dashboard for a multi-national grocery chain.

---

## 📌 Project Overview

**Maven Market** is a fictional multi-national grocery chain with store locations in **Canada**, **Mexico**, and the **United States**. The goal of this project is to analyse transactional and returns data across 1997–1998, track performance against targets, and surface key business insights through an interactive Power BI report.

---

## 📁 Data Sources

Seven CSV files were loaded and shaped in Power Query:

| Table | Description |
|---|---|
| `Customers` | Customer demographics |
| `Products` | Product catalogue with pricing and cost info |
| `Stores` | Store locations and remodel history |
| `Regions` | Regional hierarchy (sales district & region) |
| `Calendar` | Date dimension spanning the full data range |
| `Transaction_Data` | Sales transactions for 1997 and 1998 (combined from two files) |
| `Return_Data` | Product return records |

---

## 🔧 Part 1 — Connecting & Shaping the Data (Power Query)

Key transformations applied per table:

**Customers**
- Merged `first_name` + `last_name` into a new `full_name` column
- Extracted `birth_year` from `birthdate` (formatted as text)
- Added a conditional column `has_children` → `"Y"` / `"N"`

**Products**
- Added `discount_price` = 90% of retail price (rounded to 2 decimal places)
- Replaced nulls with `0` in `recyclable` and `low_fat` columns

**Stores**
- Added `full_address` by merging `store_city`, `store_state`, and `store_country`
- Added `area_code` by extracting characters before the `-` in `store_phone`

**Calendar**
- Added: `Start of Week`, `Day Name`, `Start of Month`, `Name of Month`, `Quarter of Year`, `Year`

**Transaction_Data**
- Combined `MavenMarket_Transactions_1997` and `MavenMarket_Transactions_1998` from a folder
- Removed the `Source.Name` column after combining
- Data spans **1/1/1997 – 12/30/1998**

> Lookup tables (all except `Transaction_Data` and `Return_Data`) have **"Include in Report Refresh"** disabled for performance.

---

## 🗂️ Part 2 — Data Model

The model follows a **star schema** (with one snowflake extension), with lookup tables sitting above data tables and all relationships as **one-to-many**, **single-direction** filters.

### Relationships

| From (lookup) | To (data) | Key |
|---|---|---|
| `Customers` | `Transaction_Data` | `customer_id` |
| `Products` | `Transaction_Data` | `product_id` |
| `Stores` | `Transaction_Data` | `store_id` |
| `Calendar` | `Transaction_Data` | `transaction_date` (active) |
| `Calendar` | `Transaction_Data` | `stock_date` (inactive) |
| `Products` | `Return_Data` | `product_id` |
| `Calendar` | `Return_Data` | `return_date` |
| `Stores` | `Return_Data` | `store_id` |
| `Stores` | `Regions` | `region_id` *(snowflake)* |

![Data Model](screenshots/data_model.jpg)

### Additional model settings
- All foreign keys in `Transaction_Data` and `Return_Data` are **hidden from Report View**
- `region_id` in `Stores` is also hidden
- Date fields formatted as `M/d/yyyy`; price/cost fields formatted as **Currency ($)**

---

## 📐 Part 3 — DAX Calculated Columns

Added directly in Table view:

**Calendar table**
```dax
-- Flags weekends
Weekend = IF('Calendar'[Day Name] IN {"Saturday","Sunday"}, "Y", "N")

-- Last date of the current month
End of Month = EOMONTH('Calendar'[date], 0)
```

**Customers table**
```dax
Current Age     = DATEDIFF(Customers[birthdate], TODAY(), YEAR)
Priority        = IF(Customers[homeowner] = "Y" && Customers[member_card] = "Golden", "High", "Standard")
Short_Country   = UPPER(LEFT(Customers[customer_country], 3))
House Number    = LEFT(Customers[customer_address], SEARCH(" ", Customers[customer_address]) - 1)
```

**Products table**
```dax
Price_Tier = IF(Products[product_retail_price] > 3, "High",
             IF(Products[product_retail_price] > 1, "Mid", "Low"))
```

**Stores table**
```dax
Years_Since_Remodel = DATEDIFF(Stores[last_remodel_date], TODAY(), YEAR)
```

---

## 📊 Part 4 — DAX Measures

All measures are stored in a dedicated **Measures Table**.

### Volume & Returns

```dax
Quantity Sold         = SUM(Transaction_Data[quantity])
Quantity Returned     = SUM(Return_Data[quantity])
Total Transactions    = COUNTROWS(Transaction_Data)
Total Returns         = COUNT(Return_Data[return_date])
Return Rate           = [Quantity Returned] / [Quantity Sold]
Weekend Transactions  = CALCULATE([Total Transactions], 'Calendar'[Weekend] = "Y")
% Weekend Transactions = [Weekend Transactions] / [Total Transactions]
Unique Products       = DISTINCTCOUNT(Products[product_name])
```

### Revenue, Cost & Profit

```dax
Total Revenue  = SUMX(Transaction_Data, Transaction_Data[quantity] * RELATED(Products[product_retail_price]))
Total Cost     = SUMX(Transaction_Data, Transaction_Data[quantity] * RELATED(Products[product_cost]))
Total Profit   = [Total Revenue] - [Total Cost]
Profit Margin  = [Total Profit] / [Total Revenue]
```

### Time Intelligence

```dax
YTD Revenue            = CALCULATE([Total Revenue], DATESYTD('Calendar'[date]))
60-Day Revenue         = CALCULATE([Total Revenue], DATESINPERIOD('Calendar'[date], MAX('Calendar'[date]), -60, DAY))
Last Month Transactions = CALCULATE([Total Transactions], DATEADD('Calendar'[date], -1, MONTH))
Last Month Revenue     = CALCULATE([Total Revenue],      DATEADD('Calendar'[date], -1, MONTH))
Last Month Profit      = CALCULATE([Total Profit],       DATEADD('Calendar'[date], -1, MONTH))
Last Month Returns     = CALCULATE([Total Returns],      DATEADD('Calendar'[date], -1, MONTH))
Revenue Target         = [Last Month Revenue] * 1.05
```

### Filter-Context Removers

```dax
All Transactions = CALCULATE([Total Transactions], ALL(Transaction_Data))
All Returns      = CALCULATE([Total Returns],      ALL(Return_Data))
```

---

## 📈 Part 5 — Report Design

### Page 1 — Topline Performance

![Topline Performance Dashboard](screenshots/topline_performance.jpg)

| Visual | Details |
|---|---|
| **Matrix** | Total Transactions, Total Profit, Profit Margin, Return Rate by Product Brand — Top 30 brands; data bars on Transactions; White→Green scale on Profit Margin; White→Red scale on Return Rate |
| **KPI Cards (×3)** | Current Month Transactions vs. Last Month; Current Month Profit vs. Last Month; Current Month Returns vs. Last Month *(Low is Good)* |
| **Map** | Total Transactions by store city |
| **Country Slicer** | Filters map & visuals by store country (Canada / Mexico / USA); vertical orientation with "Select All" enabled |
| **Treemap** | Total Transactions by store country → state → city (drill-down enabled) |
| **Column Chart** | Weekly Revenue Trending |
| **Gauge Chart** | Total Revenue vs. Revenue Target |

> The **Matrix** is set to not filter the Treemap via **Edit Interactions**.

### Page 2 — Notes

![Notes Page](screenshots/notes_page.jpg)

Contains key performance insights linked to **bookmarks**:

- 📌 **Portland** reached **1,000 sales** in December to close out the year
- 📌 **High Top** product returns doubled in Mexico (4 → 8), at a return rate of **1.2%**
- 📌 **Plato** products drove the strongest overall profit margin (**63.55%**) in 1998

Each note has a button linked to a bookmark that drills into the relevant view on the Topline Performance page.

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop**
- **Power Query** — data ingestion & transformation
- **ETL (Extract, Transform, Load)**
- **DAX (Data Analysis Expressions)** — calculated columns & measures
- **Star schema** data modelling


---

*Built as the bonus capstone project of the Maven Analytics Power BI Desktop course.*
