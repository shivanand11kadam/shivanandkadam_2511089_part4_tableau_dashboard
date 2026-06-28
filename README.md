# Tableau Executive Dashboard & Data Storytelling

## Business Scenario

This project develops an executive Tableau dashboard for a retail leadership team to monitor business performance and support data-driven decision-making. The dashboard combines key business metrics with interactive visualizations to help users analyze sales trends, regional performance, product profitability, shipping performance, discount impact, and return patterns.

---

# Dataset

The dataset (`dashboard_sales_data.xlsx`) contains **4,200 retail order records** with information related to customers, products, sales, profit, discounts, shipping, returns, customer ratings, and campaign channels.

---

# Task 1: Data Connection and Inspection

The dataset was connected directly to Tableau using the **dashboard_sales_data** worksheet. The **data_dictionary** worksheet was retained for reference and was not used for analysis.

## Field Types Verified

### Date Fields

* Order Date
* Ship Date

### Geographic Fields

* State
* City

### Categorical Fields

* Order ID
* Customer ID
* Customer Segment
* Region
* Category
* Sub Category
* Product Name
* Ship Mode
* Campaign Channel

### Numerical Measures

* Sales
* Profit
* Quantity
* Discount
* Delivery Days
* Customer Rating

### Binary Field

* Return Flag (binary field where **1** represents a returned order and **0** represents a non-returned order)

## Assumptions

* The dataset was imported into Tableau without modification.
* The **dashboard_sales_data** worksheet was used for analysis.
* The **data_dictionary** worksheet was retained as documentation.
* Geographic roles for State and City were automatically recognized by Tableau.
* Return Flag was initially inspected as a binary field and later used as a measure where required for return analysis.

---

# Task 2: Calculated Fields

The following calculated fields were created to support business analysis and dashboard visualizations.

| Calculated Field      | Formula                                                                                     | Purpose                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Profit Margin         | `SUM([Profit]) / SUM([Sales])`                                                              | Measures profitability relative to sales.                                                       |
| Cost                  | `SUM([Sales]) - SUM([Profit])`                                                              | Estimates the cost associated with each sale.                                                   |
| Average Order Value   | `SUM([Sales]) / COUNTD([Order Id])`                                                         | Calculates the average revenue generated per order.                                             |
| Return Rate           | `SUM([Return Flag]) / COUNT([Order Id])`                                                    | Calculates the proportion of returned orders.                                                   |
| Shipping Delay Bucket | Categorizes delivery days into Fast (0–2 Days), Standard (3–5 Days), and Delayed (6+ Days). | Simplifies shipping performance analysis by grouping delivery times into meaningful categories. |

---

# Task 3: Tableau Workbook Description

The Tableau workbook contains multiple worksheets that support analysis and the final executive dashboard.

| Worksheet                   | Purpose                                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Sales Trend View            | Displays sales trends over time using a line chart.                                                          |
| Regional Performance View   | Compares total sales across business regions using a horizontal bar chart with profit available in tooltips. |
| Category Profitability View | Evaluates profit across product categories and sub-categories.                                               |
| Customer Segment Worksheet  | Created to analyze sales across customer segments and support business insights.                             |
| Shipping Performance View   | Shows the distribution of orders by shipping mode and delivery delay buckets using a stacked bar chart.      |
| Discount vs Profit View     | Uses a scatter plot to visualize the relationship between discount and profit.                               |
| Return Analysis View        | Displays returned orders by category using `SUM(Return Flag)` for return analysis.                           |

## Dashboard Design Approach

The dashboard was designed using a combination of line charts, horizontal bar charts, stacked bar charts, and scatter plots to present business insights in a simple and executive-friendly format. Tooltips were added where appropriate to provide additional information while keeping the dashboard clean and easy to read.

---

# Task 4: Chart Selection

The dashboard uses chart types that are appropriate for the business questions being answered.

| Business Question                                                     | Chart Used           | Reason                                                                                          |
| --------------------------------------------------------------------- | -------------------- | ----------------------------------------------------------------------------------------------- |
| How are sales changing over time?                                     | Line Chart           | Best suited for showing trends over time.                                                       |
| Which region generates the highest sales?                             | Horizontal Bar Chart | Makes comparison between regions simple and easy to read.                                       |
| Which categories contribute the most profit?                          | Horizontal Bar Chart | Clearly compares profit across categories and sub-categories.                                   |
| How are orders distributed across shipping modes and delivery delays? | Stacked Bar Chart    | Displays both shipping mode and delivery delay distribution in a single view.                   |
| How does discount affect profit?                                      | Scatter Plot         | Shows the relationship between two numerical variables and helps identify patterns or outliers. |

### Chart Selection Principles

The following visualization principles were followed while selecting chart types:

* Each chart was chosen based on the business question being answered.
* Simple and commonly accepted chart types were used for better readability.
* Default axis scales were maintained to avoid misleading comparisons.
* Charts were sorted where appropriate to improve comparison.
* Colors were used consistently throughout the dashboard.
* Unnecessary visual elements were avoided to maintain a clean and professional layout.

---

# Task 5: Executive Dashboard

An executive dashboard was created in Tableau to provide a consolidated view of retail business performance. The dashboard combines key performance indicators, interactive visualizations, and filtering capabilities to support business monitoring and decision-making.

## Dashboard Components

### KPI Cards

The dashboard includes the following KPI cards:

* Total Sales
* Total Profit
* Return Rate

### Dashboard Visualizations

| Visualization                          | Purpose                                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------- |
| Monthly Sales Trend                    | Displays sales performance over time using a line chart.                                  |
| Regional Sales Performance             | Compares total sales across business regions.                                             |
| Category Profitability                 | Highlights profit generated by product categories and sub-categories.                     |
| Shipping Performance by Delivery Delay | Shows order distribution across shipping modes and delivery delay buckets.                |
| Discount vs Profit Relationship        | Examines the relationship between discount levels and profitability using a scatter plot. |

## Filters and Interactions

### Interactive Filters

The dashboard includes the following filters:

* Region
* Category
* Customer Segment

### Dashboard Interaction

An action filter was configured on the **Regional Sales Performance** chart. Selecting a region automatically filters the remaining dashboard views, allowing users to focus on the selected region.

## Dashboard Design Principles

The dashboard was designed using the following principles:

* Clear executive dashboard title
* Business-friendly layout
* Minimal visual clutter
* Consistent color usage
* Clear chart titles and labels
* Appropriate chart selection
* Interactive filtering for data exploration
* KPI cards positioned at the top for quick performance monitoring

---

# Key Business Insights

The completed dashboard highlights several important business findings.

* Sales remained relatively stable throughout the reporting period with a few noticeable peaks.
* The South region generated the highest sales among all regions.
* Technology products contributed the highest overall profit.
* Home Office customers recorded the highest sales among customer segments.
* Higher discounts were generally associated with lower profitability.
* Standard Class handled the highest number of orders.
* Furniture recorded the highest number of returned orders.
* The business has opportunities to improve profitability by reducing unnecessary discounts and lowering return rates.

---

# Dashboard Story Summary

The dashboard provides a single view of overall business performance for leadership. Sales and profit remain strong, with the South region and Technology category contributing significantly to business performance. At the same time, the dashboard identifies areas that require attention, including higher Furniture returns and the effect of larger discounts on profit. Interactive filters and dashboard actions allow users to explore performance by region, category, and customer segment to support better business decisions.

---

# Assumptions and Limitations

## Assumptions

* The provided dataset accurately represents historical retail transactions.
* All calculated fields were created using Tableau calculations.
* Geographic fields were correctly recognized by Tableau.
* Delivery Days accurately represent shipping performance.

## Limitations

* The dashboard summarizes historical data and does not provide future sales forecasts.
* External factors such as competitor activity, pricing strategy, and marketing campaigns are not included.
* Return reasons are not available in the dataset, limiting root cause analysis.
* The dashboard provides summary-level insights and should be supported with detailed analysis when making business decisions.

---

# Screenshots Included

The repository includes the following screenshots:

* `full_dashboard.png`
* `sales_trend_view.png`
* `regional_performance_view.png`
* `category_profitability_view.png`
* `filter_interaction_view.png`

These screenshots demonstrate the completed dashboard, individual visualizations, and dashboard interaction.

---

# Repository Contents

```text
README.md
dashboard/
outputs/
screenshots/
```

The **outputs** folder contains:

* `business_insights.md`
* `dashboard_story.md`
* `chart_selection_justification.md`

