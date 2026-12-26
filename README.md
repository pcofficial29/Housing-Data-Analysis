# Housing-Data-Analysis
The Housing Data Analysis project focuses on analysing housing market trends, property sales performance, regional price variations, and the factors influencing property prices. Using a dataset of 100,000 housing transactions, this project applies Microsoft Excel, Google Cloud BigQuery, SQL, and Power BI to explore historical housing data and generate meaningful business insights. The analysis examines property prices across different regions and house types, compares offer prices with actual purchase prices, evaluates sales growth, and explores the relationship between housing prices and economic indicators such as inflation and interest rates. The project culminates in an interactive three-page Power BI dashboard designed to support housing market evaluation and data-driven decision-making.

**Author:** Prema Chowdhury | Data Analyst

# Project Overview

Housing Data Analysis is an end-to-end data analytics and business intelligence project developed to explore housing market trends, property sales performance, regional price variations, and the relationship between property prices and economic indicators.

The project uses Excel, Google Cloud BigQuery, SQL, and Microsoft Power BI to analyse housing transaction data and transform raw records into meaningful business insights through interactive dashboards.

The analysis focuses on understanding how property prices vary across different regions and house types, comparing offer prices with actual purchase prices, identifying sales patterns, and evaluating the influence of economic indicators such as inflation, interest rates, and mortgage credit bond yields.

The final Power BI report consists of three interactive dashboard pages: House Market Overview, Sales Performance, and House Type Analysis.

# Project Objectives

The primary objectives of this project are:

- Analyse housing transactions and identify overall market trends.
- Evaluate changes in median property sales prices across different regions.
- Compare offer prices and actual purchase prices to understand pricing differences.
- Measure total property sales, year-to-date sales, and last 12 months' sales.
- Analyse year-over-year (YOY) sales growth across different sales categories.
- Identify high-performing regions based on total property sales.
- Compare average property prices and property sizes across different house types.
- Examine the relationship between inflation, interest rates, mortgage yields, and property types.
- Develop interactive dashboards to support data exploration and business decision-making.

# Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Excel | Initial dataset inspection and validation |
| Google Cloud BigQuery | Cloud-based data storage, querying, and analytical processing |
| SQL | Data extraction, filtering, aggregation, and analysis |
| Power Query | Data cleaning and transformation |
| Power BI Desktop | Data modelling and dashboard development |
| DAX | KPI calculations and analytical measures |

# Dataset Description

The project uses a housing transaction dataset containing 100,000 records and 19 original columns.

The dataset covers housing transactions from January 1992 to October 2024 and includes information about property characteristics, transaction prices, geographical locations, sales categories, and economic indicators.

## Dataset Summary

| Attribute | Details |
|---|---|
| Dataset Name | HousingData.csv |
| Total Records | 100,000 |
| Original Columns | 19 |
| Transaction Period | 1992–2024 |
| Number of Regions | 4 |
| Number of House Types | 5 |
| Number of Sales Types | 4 |
| Number of Cities | 607 |
| Data Format | CSV |

## Dataset Columns

| Column Name | Description |
|---|---|
| date | Date of the housing transaction |
| quarter | Quarter associated with the transaction |
| house_id | Unique identifier for each property |
| house_type | Classification of the property |
| sales_type | Type of property transaction |
| year_build | Year in which the property was constructed |
| purchase_price | Actual purchase price of the property |
| %_change_between_offer_and_purchase | Percentage difference between offer price and purchase price |
| no_rooms | Number of rooms in the property |
| sqm | Property size in square metres |
| sqm_price | Price per square metre |
| address | Property address |
| zip_code | Property postal code |
| city | City where the property is located |
| area | Geographical area of the property |
| region | Region where the property is located |
| nom_interest_rate% | Nominal interest rate |
| dk_ann_infl_rate% | Annual inflation rate |
| yield_on_mortgage_credit_bonds% | Yield on mortgage credit bonds |

## Property Categories

### House Types
| House Type | Description |
|---|---|
| Farm | Farm properties |
| Apartment | Apartment properties |
| Villa | Villa properties |
| Townhouse | Townhouse properties |
| Summerhouse | Summerhouse properties |

### Sales Categories
| Sales Type | Description |
|---|---|
| Regular Sale | Standard property transactions |
| Family Sale | Property transactions within families |
| Other Sale | Other categories of property transactions |
| Auction | Properties sold through auctions |

### Geographical Regions
| Region | Description |
|---|---|
| Jutland | Geographical region in Denmark |
| Zealand | Geographical region in Denmark |
| Fyn & Islands | Funen and surrounding islands |
| Bornholm | Danish island region |

# Project Workflow

``` 
        Raw Housing Dataset
             (CSV File)
                  |
                  ▼
          Microsoft Excel
       Initial Data Inspection
                  |
                  ▼
       Google Cloud BigQuery
        Data Storage & Queries
                  |
                  ▼
             SQL Analysis
       Filtering & Aggregations
                  |
                  ▼
          Power BI Integration
                  |
                  ▼
          Power Query
       Data Cleaning & Transformation
                  |
                  ▼
           Data Modelling
                  |
                  ▼
          DAX Calculations
       KPIs & Analytical Measures
                  |
                  ▼
          Power BI Dashboard
                  |
          ┌───────┼────────┐
          ▼       ▼        ▼
        Page 1  Page 2   Page 3
  
```
# Data Preparation and Transformation
Data preparation is an important part of the project because the accuracy of the analysis depends on the quality and consistency of the underlying dataset.

The dataset was examined and prepared for analysis using the available data tools.

The key areas of data preparation included:

- Reviewing the dataset structure, column names, and data types.
- Examining transaction dates and quarterly information.
- Checking property identifiers and geographical attributes.
- Reviewing missing values in economic indicators.
- Preparing numerical fields for price and property-size calculations.
- Ensuring that the data could be used for aggregation and visualization.
- Preparing the dataset for analytical queries and Power BI reporting.

**Data quality observation:** The original CSV contains 11 missing values in the city column and 77 missing values each in the annual inflation rate and mortgage credit bond yield columns. These should be handled appropriately depending on the analysis rather than automatically replacing them with zero.

# Google Cloud BigQuery and SQL Analysis

### Retrieve Housing Transaction Records
```
SELECT
    date,
    house_id,
    house_type,
    sales_type,
    purchase_price,
    sqm,
    sqm_price,
    city,
    region
FROM `project_id.dataset_id.housing_data`
LIMIT 100;
```
### Total Sales by Region
```
SELECT
    region,
    SUM(purchase_price) AS total_sales,
    COUNT(DISTINCT house_id) AS total_properties
FROM `project_id.dataset_id.housing_data`
GROUP BY region
ORDER BY total_sales DESC;
```
**Purpose:** To identify regions contributing the highest purchase value and understand geographical sales distribution.

### Average Purchase Price by House Type
```
SELECT
    house_type,
    ROUND(AVG(purchase_price), 2) AS avg_purchase_price,
    COUNT(*) AS total_transactions
FROM `project_id.dataset_id.housing_data`
GROUP BY house_type
ORDER BY avg_purchase_price DESC;
```
**Purpose:** To compare average property prices across different house types.

### Sales Distribution by Sales Type
```
SELECT
    sales_type,
    COUNT(*) AS total_transactions,
    SUM(purchase_price) AS total_sales,
    ROUND(AVG(purchase_price), 2) AS avg_purchase_price
FROM `project_id.dataset_id.housing_data`
GROUP BY sales_type
ORDER BY total_sales DESC;
```
**Purpose:** To understand the contribution of regular sales, family sales, other sales, and auctions to the housing market.

### Average Price per Square Metre by Region
```
SELECT
    region,
    ROUND(AVG(sqm_price), 2) AS avg_price_per_sqm,
    ROUND(AVG(sqm), 2) AS avg_property_size
FROM `project_id.dataset_id.housing_data`
GROUP BY region
ORDER BY avg_price_per_sqm DESC;
```
**Purpose:** To evaluate regional property price differences while considering average property size.

# Power BI Dashboard Development
The Power BI report contains three main dashboard pages, each designed to answer different business questions.
## Page 1: House Market Overview
This page provides a high-level overview of housing market performance, regional price movements, sales growth, and overall transaction value.

![House Market Overview](https://github.com/pcofficial29/Housing-Data-Analysis/blob/main/House%20Market%20Overview.png) 

**Key Visualizations:**
| Visualization | Description | Business Purpose |
|---|---|---|
| Median Sales Price Change by Region | Compares median sales price changes across regions | Identifies regional property price movements |
| Units Sold (Latest Year & Quarter) | Displays the number of properties sold in the latest quarter | Tracks recent transaction volume |
| Last 12 Months Sales | Displays total property sales over the latest 12 months | Measures recent housing market performance |
| Offer Price vs Purchase Price | Scatter plot comparing offer prices and actual purchase prices | Evaluates property pricing differences |
| YOY Sales Growth by Sales Type | Compares annual sales growth across sales categories | Identifies changes in sales performance |

**Key Business Questions:**

- Which region has experienced the highest median sales price change?
- How many properties were sold in the latest quarter?
- What is the total purchase value over the last 12 months?
- How closely are offer prices aligned with actual purchase prices?
- Which sales category has experienced the strongest year-over-year growth?

## Page 2: Sales Performance
This page focuses on regional sales performance, purchase price drivers, sales category comparisons, and average price per square metre.

![Sales Performance](https://github.com/pcofficial29/Housing-Data-Analysis/blob/main/Sales%20Performance.png) 

**Key Visualizations:**
| Visualization | Description | Business Purpose |
|---|---|---|
| Sales by Region | Displays total purchase sales across geographical regions | Identifies the highest-performing regions |
| Key Influencers | Analyses factors associated with changes in purchase price | Identifies potential purchase price drivers |
| Transaction Details Table | Displays year, quarter, month, day, total sales, and purchase price | Provides detailed transaction-level analysis |
| Offer to SQM Ratio by Sales Type | Compares offer price per square metre across sales categories | Evaluates pricing differences across transaction types |
| Average Price SQM by Region | Compares average property prices per square metre across regions | Identifies regional property valuation differences |

**Key Business Questions:**

- Which region generates the highest total purchase sales?
- What factors influence housing purchase prices?
- Which sales category has the highest offer price per square metre?
- Which region has the highest average price per square metre?
- How does property pricing vary across different geographical locations?

## Page 3: House Type Analysis
This page analyses property characteristics, pricing patterns, and economic indicators across different house types.

![House Type Analysis](https://github.com/pcofficial29/Housing-Data-Analysis/blob/main/House%20Type%20Analysis.png) 

**Key Visualizations:**
| Visualization | Description | Business Purpose |
|---|---|---|
| Average Offer/Purchase Price by House Type | Compares average offer and purchase prices across property types | Evaluates pricing differences between house types |
| Average Inflation/Interest/Yield by House Type | Compares inflation, nominal interest rates, and mortgage yields | Examines economic indicators across property categories |
| Average SQM/SQM Price by House Type | Compares average property size and price per square metre | Identifies property types with higher average size and price |

**Interactive Filters (Slicers):**
| Filter | Function |
|---|---|
| Area Slicer | Filters housing records by geographical area |
| City Slicer | Filters property transactions by city |
| Sales Type Slicer | Filters transactions by sales category |
| Region Slicer | Filters housing records by geographical region |

**Key Business Questions:**
- Which house type has the highest average purchase price?
- How do offer prices compare with actual purchase prices?
- Which property type has the highest average size?
- Which house type has the highest average price per square metre?
- How do inflation, interest rates, and mortgage yields vary across property types?

# DAX Measures and Calculations

DAX (Data Analysis Expressions) was used to create analytical measures and KPIs for the Power BI dashboard.

### 1. Average Price per Square Metre
```
Average_Price_SQM = AVERAGE(Housing[sqm_price])
```

**Purpose:** Calculates the average price per square metre across the selected housing records.

### Offer to SQM Ratio
```
Offer to SQM Ratio = DIVIDE(SUM(Housing[Offer Price]), SUM(Housing[sqm]))
```

**Purpose:** Calculates the aggregate offer price per square metre.

### 3. Sales by Region
```
Sales_By_Region = CALCULATE(SUM(Housing[purchase_price]), ALLEXCEPT(Housing, Housing[region]))
```

**Purpose:** Calculates total purchase sales while retaining the region filter and removing other filters from the Housing table.

### 4. Total Year-to-Date Sales
```
TotalYTD_Sales = TOTALYTD(SUM(Housing[purchase_price]), Housing[date].[Date])
```

**Purpose:** Calculates cumulative purchase sales from the beginning of the year up to the selected date.

### 5. Last 12 Months Sales
```
Last_12_Months_Sales = CALCULATE(SUM(Housing[purchase_price]), DATESINPERIOD(Housing[date], MAX(Housing[date]), -12, MONTH))
```

**Purpose:** Calculates total purchase sales over the latest 12-month period relative to the maximum date in the current filter context.

### 6. Median Sales Price Change
```
Median_Sales_Price_Change = 
    Var CurrMedianPrice = MEDIANX(FILTER(Housing, YEAR(Housing[date].[Date]) = YEAR(MAX(Housing[date].[Date]))), Housing[purchase_price])

    Var PrevMedianPrice = MEDIANX(FILTER(Housing, YEAR(Housing[date].[Date]) = YEAR(MAX(Housing[date].[Date])) - 1), Housing[purchase_price])

    RETURN IF(PrevMedianPrice <> 0, (CurrMedianPrice - PrevMedianPrice) / PrevMedianPrice, BLANK())
```

**Purpose:** Compares the current year's median purchase price with the previous year's median purchase price to measure percentage change.

### 7. Units Sold in Latest Year and Quarter
```
Units_Sold_In_Latest_Year_&_Quarter = CALCULATE(DISTINCTCOUNT(Housing[house_id]), YEAR(Housing[date]) = YEAR(MAX(Housing[date])) && QUARTER(Housing[date]) = QUARTER(MAX(Housing[date])))
```

**Purpose:** Calculates the distinct number of properties sold in the latest year and quarter.

### 8. Year-over-Year Sales Growth
```
YOY_Sales_Growth = 
    var CurrYearSales = CALCULATE(SUM(Housing[purchase_price]), YEAR(Housing[date]) = YEAR(MAX(Housing[date])))

    var PrevYearSales = CALCULATE(SUM(Housing[purchase_price]), YEAR(Housing[date]) = YEAR(MAX(Housing[date])) - 1)

    RETURN IF(PrevYearSales <> 0, (CurrYearSales - PrevYearSales) / PrevYearSales, BLANK())
```

**Purpose:** Measures the percentage change in total purchase sales compared with the previous year.

# Key Business Insights
The following observations are based on the uploaded dataset and dashboard visuals.
| Analysis Area | Observation |
|---|---|
| Housing Transactions | The dataset contains 100,000 housing transaction records |
| Regional Distribution | Jutland and Zealand account for the largest numbers of records |
| Property Types | Villas represent the largest property category, with 54,214 records |
| Sales Categories | Regular sales represent the majority of transactions, with 88,232 records |
| Regional Sales | Zealand and Jutland are the leading regions by total sales value in the dashboard |
| Property Pricing | Average purchase prices vary considerably across house types |
| Property Size | Farms have the highest average property size among the five house types |
| Price per SQM | Apartments have the highest average price per square metre in the displayed dashboard |

**Business Recommendations**

Based on the analysis, the following business recommendations can be considered:

- **Regional Market Strategy:** Focus on regions with stronger sales performance to identify potential investment and expansion opportunities.
- **Property Pricing Strategy:** Compare offer prices with actual purchase prices to establish more informed property pricing strategies.
- **Property-Type Analysis:** Evaluate the demand and pricing trends of different property categories before making investment decisions.
- **Market Trend Monitoring:** Monitor year-over-year sales growth and rolling 12-month sales to identify changes in market activity.
- **Economic Indicator Analysis:** Consider inflation, interest rates, and mortgage yields when evaluating housing market conditions.
- **Geographical Segmentation:** Use city, area, and region-level analysis to identify variations in housing demand and property valuation.

# Skills Demonstrated
Through this project, I applied the following technical and analytical skills:
**Data Analysis**

- Data exploration and validation.
- Data cleaning and transformation.
- Descriptive and comparative analysis.
- Regional and category-based analysis.
- KPI development and performance monitoring.

**SQL and BigQuery**
- Data retrieval using SELECT statements.
- Filtering and sorting records.
- Aggregate functions such as SUM(), AVG(), COUNT(), and DISTINCTCOUNT equivalents in SQL.
- GROUP BY and ORDER BY operations.
- Analytical queries for regional and property-level comparisons.
- Cloud-based data querying using Google BigQuery.

**Power BI**
- Data modelling and relationships.
- Power Query transformations.
- DAX measures and calculated KPIs.
- Time-intelligence calculations.
- Interactive slicers and filters.
- Data visualization and dashboard development.
- Business performance reporting.

**Microsoft Excel**
- Data inspection.
- Spreadsheet-based analysis.
- Data validation and preliminary exploration.

# Project Outcomes
The Housing Data Analysis project successfully transformed 100,000 housing transaction records into an interactive Power BI reporting solution by integrating Excel, Google Cloud BigQuery, SQL, and Power BI.

The analysis provided a comprehensive understanding of housing market performance, regional sales distribution, property pricing patterns, and the relationship between property characteristics and economic indicators.

The key outcomes of the project include:

- **Regional Sales Performance:** Identified high-performing geographical regions by analysing total purchase sales and average property prices, helping understand regional differences in housing market performance.
- **Property Price Analysis:** Compared offer prices with actual purchase prices and evaluated median sales price changes to understand property valuation patterns and pricing differences.
- **Sales Trend Analysis:** Developed year-over-year sales growth, year-to-date sales, and rolling 12-month sales measures to monitor housing market performance over time.
- **Property Type Comparison:** Analysed five property categories to identify differences in average purchase prices, property sizes, and average prices per square metre.
- **Sales Category Analysis:** Evaluated regular sales, family sales, other sales, and auctions to understand transaction distribution and pricing variations across sales categories.
- **Economic Indicator Analysis:** Examined inflation rates, nominal interest rates, and mortgage credit bond yields across different property types to understand the economic context of housing market trends.
- **Interactive Business Intelligence Reporting:** Developed three Power BI dashboard pages with dynamic filters for area, city, sales type, and region, enabling users to explore housing data from multiple perspectives.

**Overall Outcome:** The project demonstrates the practical application of data analytics across the complete workflow, from data exploration and cloud-based querying to SQL analysis, DAX calculations, and interactive dashboard development. It converts raw housing transaction data into structured insights that can support property market evaluation, pricing analysis, regional performance monitoring, and data-driven business decisions.

# Connect

I am continuously developing my skills in Data Analytics, Business Intelligence, and Data Visualization.

Feel free to explore this project, share your feedback, or connect with me.

**LinkedIn:** [My LinkedIn Profile](www.linkedin.com/in/prema-chowdhury-aab8483a6)

**GitHub:** [My GitHub Profile](https://github.com/pcofficial29)
