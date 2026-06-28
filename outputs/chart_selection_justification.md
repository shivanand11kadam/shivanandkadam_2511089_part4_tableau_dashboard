# Chart Selection Justification

## Executive Dashboard Visualization Design

The dashboard was designed to present the main business metrics in a simple and interactive way. Different chart types were selected based on the type of analysis required so that users can quickly understand the information and compare business performance across different areas.

---

## 1. Monthly Sales Trend (Line Chart)

**Reason for Selection**

A line chart was used because it is the most suitable way to show how sales change over time. It helps identify trends, peaks, and declines across different months.

**Business Question**

How has sales performance changed over time?

**Fields Used**

* X-axis: Month of Order Date
* Y-axis: Sum of Sales
* Filters: Region, Category, Customer Segment

**Design Principles Applied**

* Data is displayed in chronological order.
* A single color keeps the chart simple and easy to read.
* Clear title and axis labels improve readability.
* Minimal clutter helps users focus on the trend.

**Mistake Avoided**

A bar chart or pie chart was not used because those charts are less effective for showing changes over time.

---

## 2. Regional Sales Performance (Horizontal Bar Chart)

**Reason for Selection**

A horizontal bar chart was chosen because it allows easy comparison of sales across different regions while keeping the region names readable.

**Business Question**

Which region generates the highest sales?

**Fields Used**

* Category: Region
* Measure: Sum of Sales
* Labels: Sales values
* Tooltip: Profit
* Filters: Region, Category, Customer Segment

**Design Principles Applied**

* Regions are sorted from highest to lowest sales.
* Data labels improve comparison.
* A consistent color keeps the chart clean.
* The layout is simple and easy to understand.

**Mistake Avoided**

The axis starts from zero to avoid exaggerating the differences between regions.

---

## 3. Category Profitability (Horizontal Bar Chart)

**Reason for Selection**

A horizontal bar chart was used to compare profit across categories and sub-categories because it handles long category names more effectively.

**Business Question**

Which product categories and sub-categories contribute the most profit?

**Fields Used**

* Category: Category and Sub Category
* Measure: Sum of Profit
* Filters: Region, Category, Customer Segment

**Design Principles Applied**

* Related sub-categories are grouped together.
* A consistent color theme is maintained.
* Labels are easy to read.
* The layout avoids unnecessary visual elements.

**Mistake Avoided**

Too many colors were avoided because they would make the comparison more difficult.

---

## 4. Shipping Performance by Delivery Delay (Stacked Bar Chart)

**Reason for Selection**

A stacked bar chart was selected because it shows both the number of orders and the distribution of delivery delay categories in one visualization.

**Business Question**

How are orders distributed across different shipping modes and delivery delay groups?

**Fields Used**

* Category: Ship Mode
* Measure: Count of Order ID
* Color: Delivery Delay Bucket
* Filters: Region, Category, Customer Segment

**Design Principles Applied**

* Different colors distinguish delivery delay groups.
* Shipping modes can be compared easily.
* Titles and labels are clear and consistent.

**Mistake Avoided**

Creating separate charts for each shipping mode would make comparisons more difficult, so a stacked chart was used instead.

---

## 5. Discount vs Profit Relationship (Scatter Plot)

**Reason for Selection**

A scatter plot was used because it is the best chart for examining the relationship between two numerical values.

**Business Question**

How does discount affect profit?

**Fields Used**

* X-axis: Discount
* Y-axis: Profit
* Color: Category
* Filters: Region, Category, Customer Segment

**Design Principles Applied**

* Each point represents an individual order.
* Colors help distinguish product categories.
* Default axis scales were maintained.
* Clear axis titles improve interpretation.

**Mistake Avoided**

The axis scales were not modified because changing them could create a misleading impression of the relationship between discount and profit.

---

# Overall Dashboard Design Principles

The following visualization principles were followed while designing the executive dashboard:

* Appropriate chart types were selected based on the business question being answered.
* KPI cards were placed at the top to provide a quick summary of business performance.
* A consistent color scheme was used throughout the dashboard.
* Interactive filters for Region, Category, and Customer Segment allow users to explore the data from different perspectives.
* A dashboard filter action allows users to click on a region and update the remaining visualizations.
* Charts are sorted where appropriate to improve comparison.
* Titles, labels, and axis names are simple and easy to understand.
* Default axis scales were maintained to avoid misleading interpretations.
* Unnecessary colors, decorations, and visual elements were avoided to keep the dashboard clean.
* The overall layout was designed to support quick decision-making for business users.
