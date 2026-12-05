# Power BI – Practical Tasks & Concepts

This repository contains my hands-on practice, assignments, DAX exercises, data transformation tasks, data modelling, and report development using Microsoft Power BI.

The purpose of this repository is to document the Power BI concepts, functions, and practical operations covered during my Data Analytics learning.

---

## 1. Power BI Desktop Interface

- Understanding Power BI Desktop interface
- Exploring Report View, Table View, and Model View
- Understanding Fields/Data pane, Visualizations pane, and Filters pane
- Working with multiple report pages
- Importing and managing datasets
- Creating and saving Power BI reports
- Understanding Data View and Model View operations

## 2. Data Sources & Data Connectivity

- Connecting Excel workbooks
- Importing CSV and text files
- Connecting to SQL databases
- Using Get Data functionality
- Understanding Import and DirectQuery modes
- Selecting tables and sheets from data sources
- Loading data into Power BI
- Managing data source settings

## 3. Power Query Editor

### Data Cleaning

- Removing duplicate records
- Handling null and blank values
- Removing errors
- Replacing missing or incorrect values
- Removing unnecessary rows and columns
- Filtering and sorting records
- Changing column names
- Changing data types
- Promoting headers

### Data Transformation

- Split Column by delimiter and character count
- Merge Columns
- Extract text before, after, and between delimiters
- Trim and Clean text
- Uppercase, Lowercase, and Capitalize Each Word
- Fill Down and Fill Up
- Add Index Column
- Add Conditional Column
- Add Custom Column
- Group By operations
- Pivot Columns
- Unpivot Columns
- Transpose data
- Replace Values

### Query Operations

- Merge Queries
- Append Queries
- Duplicate Queries
- Reference Queries
- Manage Parameters
- Enable and Disable Load
- Understanding Applied Steps
- Using Formula Bar
- Exploring Advanced Editor
- Understanding Power Query M language
- Understanding Query Folding

## 4. Data Modelling

### Tables

- Creating and managing tables
- Identifying Fact Tables and Dimension Tables
- Understanding Primary Keys and Foreign Keys
- Managing column properties
- Setting data categories
- Hiding unnecessary columns
- Sorting columns by another column

### Relationships

- Creating relationships between tables
- Editing and deleting relationships
- One-to-One (1:1)
- One-to-Many (1:*)
- Many-to-One (*:1)
- Many-to-Many (*:*)
- Active and Inactive Relationships
- Single and Both Cross-Filter Directions
- Understanding Relationship Cardinality

### Data Modelling Schemas

- Star Schema
- Snowflake Schema
- Fact Table structure
- Dimension Table structure
- Creating a Date Table
- Understanding model layout and table connectivity

## 5. DAX (Data Analysis Expressions)

### Basic DAX Operations

- Creating New Measures
- Creating Calculated Columns
- Creating Calculated Tables
- Using Variables (VAR and RETURN)
- Understanding Row Context
- Understanding Filter Context
- Understanding Context Transition
- Working with DAX Operators
- Applying DAX calculations in visuals

### Aggregation Functions

- SUM()
- AVERAGE()
- MIN()
- MAX()
- COUNT()
- COUNTA()
- COUNTROWS()
- COUNTBLANK()
- DISTINCTCOUNT()
- DISTINCTCOUNTNOBLANK()
- MEDIAN()
- PRODUCT()
- GEOMEAN()
- STDEV.P()
- STDEV.S()
- VAR.P()
- VAR.S()

### Mathematical Functions

- ABS()
- ROUND()
- ROUNDUP()
- ROUNDDOWN()
- INT()
- TRUNC()
- MOD()
- QUOTIENT()
- POWER()
- SQRT()
- EXP()
- LN()
- LOG()
- SIGN()
- CEILING()
- FLOOR()
- DIVIDE()

### Logical Functions

- IF()
- IFERROR()
- AND()
- OR()
- NOT()
- SWITCH()
- TRUE()
- FALSE()
- COALESCE()

### Filter Functions

- CALCULATE()
- CALCULATETABLE()
- FILTER()
- ALL()
- ALLEXCEPT()
- ALLSELECTED()
- REMOVEFILTERS()
- KEEPFILTERS()
- VALUES()
- SELECTEDVALUE()
- HASONEVALUE()
- ISFILTERED()
- ISCROSSFILTERED()
- USERELATIONSHIP()
- CROSSFILTER()

### Iterator Functions

- SUMX()
- AVERAGEX()
- MINX()
- MAXX()
- COUNTX()
- COUNTAX()
- PRODUCTX()
- RANKX()
- CONCATENATEX()

### Text Functions

- LEFT()
- RIGHT()
- MID()
- LEN()
- TRIM()
- UPPER()
- LOWER()
- FORMAT()
- CONCATENATE()
- COMBINEVALUES()
- SUBSTITUTE()
- REPLACE()
- SEARCH()
- FIND()
- CONTAINSSTRING()
- UNICHAR()
- UNICODE()

### Date & Time Functions

- DATE()
- YEAR()
- MONTH()
- DAY()
- QUARTER()
- WEEKDAY()
- WEEKNUM()
- TODAY()
- NOW()
- HOUR()
- MINUTE()
- SECOND()
- EOMONTH()
- EDATE()
- DATEDIFF()
- DATEVALUE()
- TIME()

### Time Intelligence Functions

- TOTALYTD()
- TOTALQTD()
- TOTALMTD()
- DATESYTD()
- DATESQTD()
- DATESMTD()
- SAMEPERIODLASTYEAR()
- DATEADD()
- PREVIOUSYEAR()
- PREVIOUSQUARTER()
- PREVIOUSMONTH()
- NEXTYEAR()
- NEXTQUARTER()
- NEXTMONTH()
- PARALLELPERIOD()
- DATESBETWEEN()
- DATESINPERIOD()
- FIRSTDATE()
- LASTDATE()
- STARTOFYEAR()
- ENDOFYEAR()
- STARTOFMONTH()
- ENDOFMONTH()

### Table Functions

- SUMMARIZE()
- SUMMARIZECOLUMNS()
- ADDCOLUMNS()
- SELECTCOLUMNS()
- FILTER()
- CROSSJOIN()
- UNION()
- INTERSECT()
- EXCEPT()
- DISTINCT()
- VALUES()
- TOPN()
- GENERATESERIES()
- CALENDAR()
- CALENDARAUTO()
- ROW()
- DATATABLE()

### Relationship Functions

- RELATED()
- RELATEDTABLE()
- LOOKUPVALUE()
- USERELATIONSHIP()
- CROSSFILTER()
- TREATAS()

### Ranking Functions

- RANKX()
- Dense Ranking
- Skip Ranking
- Ascending Ranking
- Descending Ranking
- Ranking within Categories
- Ranking Regions and Products

## 6. Practical DAX Exercises

The following calculations and analytical questions were practiced using DAX.

### Sales Analysis

- Calculate Total Sales
- Calculate Average Sales
- Calculate Total Profit
- Calculate Average Profit
- Calculate Total Quantity
- Calculate Total Orders
- Calculate Average Order Value
- Calculate Profit Margin
- Calculate Minimum and Maximum Sales

### Category & Product Analysis

- Calculate Total Sales by Category
- Calculate Product-wise Sales
- Calculate Product Contribution Percentage
- Calculate Each Product's Share within its Category
- Calculate Category-wise Sales Percentage
- Rank Products within their Categories
- Rank Categories by Total Sales
- Identify Top-N Products
- Identify Highest and Lowest Selling Products

### Regional Analysis

- Calculate Total Sales by Region
- Calculate Region-wise Profit
- Rank Regions by Total Sales
- Calculate Percentage Contribution of Each Region
- Compare Regional Performance
- Calculate Selected Region Sales

### Advanced DAX Practice

- Use CALCULATE() with multiple filters
- Apply ALLEXCEPT() for category-level calculations
- Use ALL() to remove filters
- Use ALLSELECTED() for visual totals
- Apply SELECTEDVALUE() with slicers
- Create dynamic titles using measures
- Use SUMX() for row-wise calculations
- Calculate percentage contribution
- Apply RANKX() for ranking
- Use variables in DAX calculations
- Calculate YTD and MTD sales
- Calculate Previous Year Sales
- Calculate Year-over-Year Growth

## 7. Data Visualization

### Comparison Visuals

- Clustered Bar Chart
- Clustered Column Chart
- Stacked Bar Chart
- Stacked Column Chart
- 100% Stacked Bar Chart
- 100% Stacked Column Chart

### Trend Visuals

- Line Chart
- Area Chart
- Stacked Area Chart
- Line and Clustered Column Chart
- Line and Stacked Column Chart

### Distribution & Composition Visuals

- Pie Chart
- Donut Chart
- Treemap
- Funnel Chart
- Waterfall Chart
- Ribbon Chart

### Analytical Visuals

- Scatter Chart
- Decomposition Tree
- Key Influencers
- KPI Visual
- Gauge Chart
- Card Visual
- Multi-row Card

### Data Display Visuals

- Table
- Matrix
- Slicer
- Map
- Filled Map
- Azure Maps

## 8. Filters & Slicers

### Filter Types

- Visual-Level Filters
- Page-Level Filters
- Report-Level Filters
- Drillthrough Filters

### Slicer Operations

- List Slicer
- Dropdown Slicer
- Date Slicer
- Between Slicer
- Relative Date Slicer
- Numeric Range Slicer
- Single Selection
- Multiple Selection
- Select All
- Search in Slicer
- Slicer Formatting
- Sync Slicers across pages

### Visual Interactions

- Filter Interaction
- Highlight Interaction
- None Interaction
- Edit Interactions between visuals

## 9. Report Development & Formatting

- Creating multiple report pages
- Designing report layouts
- Creating KPI Cards
- Adding chart titles and subtitles
- Formatting backgrounds and borders
- Customizing visual colors
- Formatting axes and legends
- Enabling and disabling data labels
- Applying conditional formatting
- Using data bars and color scales
- Creating report navigation
- Adding buttons
- Creating bookmarks
- Using page navigation
- Configuring drill-down
- Implementing drillthrough
- Creating report tooltips
- Designing interactive reports
- Using dynamic titles with DAX measures

## 10. Dashboard & Report Development

- Creating analytical reports
- Designing interactive dashboards
- Adding KPI indicators
- Creating sales performance dashboards
- Analysing category-wise performance
- Analysing region-wise performance
- Analysing product-wise performance
- Creating trend analysis reports
- Applying slicers to multiple visuals
- Organizing visuals for better readability
- Validating report calculations

## 11. Power BI Service

- Publishing reports from Power BI Desktop
- Creating and managing workspaces
- Understanding Reports and Dashboards
- Creating and sharing dashboard tiles
- Managing workspace permissions
- Understanding workspace roles
- Sharing reports with users
- Exporting reports
- Creating subscriptions
- Understanding scheduled refresh
- Working with semantic models
- Understanding Power BI Gateway
- Understanding Row-Level Security (RLS)

## 12. Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Report and dashboard development |
| Power Query Editor | Data cleaning and transformation |
| DAX | Data analysis and calculations |
| Power BI Service | Publishing and sharing reports |
| Microsoft Excel | Data source and preparation |
| Power Query M | Data transformation language |

## 13. Learning Resources

- [Microsoft Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/)
- [DAX Function Reference](https://learn.microsoft.com/en-us/dax/)
- [Power Query M Reference](https://learn.microsoft.com/en-us/powerquery-m/)

---

## Repository Objective

This repository serves as a record of my practical Power BI learning, including data cleaning, transformation, data modelling, DAX calculations, data visualization, and interactive report development.

It demonstrates my hands-on practice with Power BI concepts and analytical techniques used in Data Analytics.
