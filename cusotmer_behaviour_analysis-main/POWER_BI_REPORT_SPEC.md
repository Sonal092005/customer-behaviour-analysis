# Power BI Portfolio Dashboard Spec - Customer Behaviour Analysis

Use this as the build plan for a cleaner, portfolio-style one-page Power BI report.

## Page Name

`Portfolio Overview`

## Canvas Setup

* Page size: 16:9
* Background: very light gray
* Theme: `powerbi_theme.json`
* Title area at the top with a dark navy header band
* Subtitle underneath: `Customer shopping behavior, revenue drivers, and segment performance`

## Visual Layout

### Row 1 - KPI Cards

Place four cards across the top.

* Card 1: `Total Revenue`
* Card 2: `Total Customers`
* Card 3: `Average Purchase Amount`
* Card 4: `Average Review Rating`

### Left Column - Slicers

Stack these slicers vertically.

* `Gender`
* `Category`
* `Subscription Status`
* `Discount Applied`
* `Shipping Type`
* `Season`

### Section 1 - Revenue Drivers

Use two visuals side by side.

* Clustered bar chart: `Revenue by Category`
  * Axis: `Category`
  * Values: `Total Revenue`
  * Sort: descending by revenue
* Column chart: `Revenue by Gender`
  * Axis: `Gender`
  * Values: `Total Revenue`
  * Title: `Who Contributes More Revenue?`

### Section 2 - Purchase Behaviour

Use two visuals side by side.

* Donut chart: `Discount Impact on Revenue`
  * Legend: `Discount Applied`
  * Values: `Total Revenue`
  * Title: `Do Discounts Lift Spend?`
* Bar chart: `Revenue by Shipping Type`
  * Axis: `Shipping Type`
  * Values: `Total Revenue`
  * Title: `Does Faster Shipping Earn More?`

### Section 3 - Customer Loyalty

Use two visuals side by side.

* Bar chart: `Customer Segment Count`
  * Axis: `Customer Segment`
  * Values: `Total Customers`
  * Title: `Customer Base by Purchase History`
* Bar chart: `Revenue by Subscription Status`
  * Axis: `Subscription Status`
  * Values: `Total Revenue`
  * Title: `Do Subscribers Spend More?`

### Section 4 - Product Quality and Detail

Use three visuals.

* Matrix: `Item Purchased` by `Average Review Rating`
  * Rows: `Item Purchased`
  * Values: `Average Review Rating`
  * Title: `Top and Lowest Rated Products`
* Bar chart: `Customer Segment Count`
  * Axis: `Customer Segment`
  * Values: `Total Customers`
* Table: `Top Customers`
  * Columns: `Customer ID`, `Age`, `Gender`, `Category`, `Purchase Amount (USD)`, `Subscription Status`, `Discount Applied`
  * Title: `Highest-Value Customer Records`

### Footer Insight Box

Add one compact text box at the bottom-right with 3 short takeaways:

* highest-revenue category
* effect of discounting
* strongest customer segment

## Measures

Create these measures in Power BI.

```DAX
Total Revenue = SUM('customer_behaviour_analysis'[Purchase Amount (USD)])

Total Customers = DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID])

Average Purchase Amount = AVERAGE('customer_behaviour_analysis'[Purchase Amount (USD)])

Average Review Rating = AVERAGE('customer_behaviour_analysis'[Review Rating])

Discounted Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Discount Applied] = "Yes")

Non Discounted Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Discount Applied] = "No")

Subscribed Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Subscription Status] = "Subscribed")

Non Subscribed Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Subscription Status] = "Not Subscribed")

Repeat Buyer Count = CALCULATE(DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID]), 'customer_behaviour_analysis'[Previous Purchases] > 5)

New Customer Count = CALCULATE(DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID]), 'customer_behaviour_analysis'[Previous Purchases] = 0)
```

## Customer Segment Column

Create this calculated column.

```DAX
Customer Segment =
SWITCH(
    TRUE(),
    'customer_behaviour_analysis'[Previous Purchases] = 0, "New Customer",
    'customer_behaviour_analysis'[Previous Purchases] <= 15, "Returning Customer",
    "Loyal Customer"
)
```

## Narrative Text Box

Add a short insight box near the bottom-right:

* top category by revenue
* impact of discounts on spend
* subscription and repeat buyer trends

Prefer one-line insights rather than paragraphs.

## Final Polish

* Keep titles short and consistent.
* Use gold only for emphasis.
* Avoid too many chart colors.
* Use one font family across the page.
* Turn on data labels only where they add clarity.
* Leave enough whitespace between sections so the page feels curated, not crowded.
