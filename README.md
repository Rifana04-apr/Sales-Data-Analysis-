# Sales-Data-Analysis

##  Project Overview

This project focuses on analysing sales data using Microsoft Power BI. The main objective is to transform raw sales data into a clean, structured dataset and create an interactive dashboard to understand sales performance, profitability, product performance and regional sales distribution.

The project involves data cleaning, data transformation, handling missing values and building visualisations to generate meaningful business insights.

##  Dataset Information

- **Dataset:** Sales Data with Issues
- **File format:** CSV
- **Total rows:** 1,020
- **Total columns:** 11
- **Tool used:** Microsoft Power BI
- **Data transformation tool:** Power Query Editor

### Columns in the Dataset

| Column | Description |
|---|---|
| OrderID | Unique order identification |
| OrderDate | Date of the order |
| CustomerName | Customer name |
| Region | Sales region |
| Product | Product name |
| Category | Product category |
| Quantity | Number of units purchased |
| UnitPrice | Price per unit |
| Sales | Total sales amount |
| Cost | Total product cost |
| Profit | Profit earned |

##  Data Cleaning and Preprocessing

Data cleaning was performed using Power Query Editor before creating the dashboard.

###  Identifying Missing Values

- Enabled Column Quality, Column Distribution and Column Profile.
- Identified NULL values in different columns.
- Used column filters to inspect missing records.
- Analysed missing values before deciding how to handle them.

###  Missing Values Identified

| Column | Missing values |
|---|---:|
| OrderDate | 2 |
| CustomerName | 42 |
| Region | 24 |
| Product | 24 |
| UnitPrice | 1 |
| Sales | 3 |
| Cost | 1 |
| Profit | 2 |

A total of 99 missing cells were identified.

###  Handling Missing Values

**Categorical columns:**

Missing values in Customer Name, Region and Product were handled by replacing NULL values with "Unknown".

**Numerical columns:**

Missing numerical values were evaluated, numerical columns are replaced with calculated values

- UnitPrice = Sales / Quantity
- Sales = Quantity × UnitPrice
- Cost = Sales − Profit
- Profit = Sales − Cost

**Date column:**

The missing OrderDate values were identified and removed. 

###  Changing Date Format

- Selected the OrderDate column.
- Used Data Type → Using Locale.
- Selected Date as the data type.
- Selected the appropriate locale for interpreting the original date values.
- Applied the required date display format.

###  Duplicate Value Checking

- Checked the dataset for duplicate records.
- Identified duplicate rows in the original dataset.
- Reviewed duplicate records to determine whether they represented accidental duplicates before removal.

###  Removing Unnecessary Columns

- Reviewed the available columns.
- Removed unnecessary columns where they were not required for the analysis.
- Retained relevant sales, product, customer and geographical information.

###  Applying Changes

After completing the transformations:

- Selected Close & Apply.
- Loaded the transformed dataset into Power BI.
- Rechecked the data for remaining errors and missing values.


## Visualizations and Insights
Overview

In this stage of the project, I created three different visualisations using Microsoft Power BI to analyse order distribution, product performance and profit trends over time.

The objective was to convert the cleaned sales dataset into meaningful visual representations and identify important business patterns.

The three visualisations provided different perspectives on the sales dataset.

The Pie Chart helped examine regional order distribution, the Column Chart highlighted the most frequently ordered products, and the Line Chart helped analyse profit trends over time.

## Pie Chart – Order Distribution Across Regions

Objective: To analyse how orders are distributed across different geographical regions.

Visualisation: Pie Chart

Fields Used:

Legend: Region

Values: Count of OrderID

Analysis:

Compared the number of orders received from different regions.

Identified the regions contributing the highest and lowest share of total orders.

Used percentage labels to understand each region's contribution to overall order distribution.

Business Insight:

This visualisation helps identify the regions generating the highest order volume and supports regional sales performance analysis.
 
## Column Chart – Top 5 Trending Products

Objective: To identify the five most frequently ordered products based on order frequency.

Visualisation: Clustered Column Chart

Fields Used:

X-axis: Product

Y-axis: Count of OrderID

Filter: Top 5 Products

Analysis:

Compared order frequency across different products.

Applied the Top N filter to display only the five products with the highest order counts.

Sorted the products in descending order to highlight the most frequently ordered product.

Business Insight:

This visualisation helps identify popular products and provides useful information for inventory planning, product promotion and sales strategies.

## Line Chart – Profit Trend Over Time

Objective: To analyse how profit changes over time.

Visualisation: Line Chart

Fields Used:

X-axis: OrderDate (Month and Year)

Y-axis: Sum of Profit

Analysis:

Examined monthly profit performance.

Identified periods of higher and lower profitability.

Observed changes and patterns in profit over time.

Business Insight:

This visualisation helps understand profit fluctuations and supports the evaluation of business profitability over different periods.


## DAX Calculations (Data Analysis Expressions)

DAX (Data Analysis Expressions) was used in Power BI to create calculated tables, calculated columns and measures to perform data analysis and generate meaningful insights from the sales dataset.

### Calculated Table – EastRegionOrders

DAX Formula:

EastRegionOrders =
FILTER(
    Sales,
    Sales[Region] = "East"
)

Used the FILTER() function to filter records from the original Sales table.

Applied the condition Sales[Region] = "East".

Created a new calculated table named EastRegionOrders.

The resulting table contains only records belonging to the East region.

## Calculated Column – Profit Cost Difference

 Calculate the difference between Profit and Cost for each row.

DAX Formula:

ProfitCostDifference =
Sales[Profit] - Sales[Cost]

Created a calculated column named ProfitCostDifference.

Subtracted the Cost value from the Profit value for each row.

Used row-level calculations to obtain the difference between the two columns.

## Calculated Measure – TotalProfit

 Calculate the total profit earned from sales.

DAX Formula:
TotalProfit =
SUM(Sales[Profit])


Used the SUM() aggregation function.

Added all values in the Profit column.

Created a measure named TotalProfit.

##  Conclusion

Through this project, I gained practical experience in handling real-world data-quality issues using Power Query Editor.

The project helped me understand the importance of missing-value treatment, duplicate checking, data-type conversion and data transformation before performing data analysis.

It also provided hands-on experience in developing interactive dashboards and presenting business insights using Power BI.

