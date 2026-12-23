# Sales-Data-Analysis

## 1. Project Overview

This project focuses on analysing sales data using Microsoft Power BI. The main objective is to transform raw sales data into a clean, structured dataset and create an interactive dashboard to understand sales performance, profitability, product performance and regional sales distribution.

The project involves data cleaning, data transformation, handling missing values and building visualisations to generate meaningful business insights.

## 2. Dataset Information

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

## 3. Data Cleaning and Preprocessing

Data cleaning was performed using Power Query Editor before creating the dashboard.

### 3.1 Identifying Missing Values

- Enabled Column Quality, Column Distribution and Column Profile.
- Identified NULL values in different columns.
- Used column filters to inspect missing records.
- Analysed missing values before deciding how to handle them.

### 3.2 Missing Values Identified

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

### 3.3 Handling Missing Values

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

### 3.4 Changing Date Format

- Selected the OrderDate column.
- Used Data Type → Using Locale.
- Selected Date as the data type.
- Selected the appropriate locale for interpreting the original date values.
- Applied the required date display format.

### 3.5 Duplicate Value Checking

- Checked the dataset for duplicate records.
- Identified duplicate rows in the original dataset.
- Reviewed duplicate records to determine whether they represented accidental duplicates before removal.

### 3.6 Removing Unnecessary Columns

- Reviewed the available columns.
- Removed unnecessary columns where they were not required for the analysis.
- Retained relevant sales, product, customer and geographical information.

### 3.7 Applying Changes

After completing the transformations:

- Selected Close & Apply.
- Loaded the transformed dataset into Power BI.
- Rechecked the data for remaining errors and missing values.


## Visualizations and Insights
- Pie Chart: Analysed regional order distribution to understand the contribution of each region.
- Column Chart: Identified the top five trending products based on order frequency.
- Line Chart: Analysed monthly profit trends to understand changes in business profitability.



## 9. Conclusion

Through this project, I gained practical experience in handling real-world data-quality issues using Power Query Editor.

The project helped me understand the importance of missing-value treatment, duplicate checking, data-type conversion and data transformation before performing data analysis.

It also provided hands-on experience in developing interactive dashboards and presenting business insights using Power BI.

