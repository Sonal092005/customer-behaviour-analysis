# Customer Behaviour Analysis - Single Power BI Dashboard

This project can be turned into one clean, one-page Power BI report that answers the main business questions already explored in the SQL file.

## Dashboard Goal

Show at a glance:

* how much revenue the business makes
* which categories and products perform best
* whether discounts and subscriptions affect spending
* which customer segments are most valuable
* how shipping, gender, and ratings relate to purchase behaviour

## Recommended Page Layout

Use one report page only.

### Top Row: KPI Cards

Place 4 cards across the top:

1. Total Revenue
2. Total Customers
3. Average Purchase Amount
4. Average Review Rating

### Left Panel: Slicers

Add slicers for:

* Gender
* Category
* Subscription Status
* Discount Applied
* Shipping Type
* Season

### Middle Section: Core Charts

Add these visuals:

* Clustered bar chart: Revenue by Category
* Column chart: Revenue by Gender
* Donut or stacked bar chart: Discount Applied vs No Discount
* Line chart or area chart: Purchase Amount by Season

### Bottom Section: Deep-Dive Visuals

Add these visuals:

* Matrix: Item Purchased vs Average Review Rating
* Bar chart: Revenue by Shipping Type
* Bar chart: Customer Segment Count
* Table: Top 10 customers by purchase amount

## Best Measures to Create in Power BI

Use these DAX measures:

```DAX
Total Revenue = SUM('customer_behaviour_analysis'[Purchase Amount (USD)])

Total Customers = DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID])

Average Purchase Amount = AVERAGE('customer_behaviour_analysis'[Purchase Amount (USD)])

Average Review Rating = AVERAGE('customer_behaviour_analysis'[Review Rating])

Discounted Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Discount Applied] = "Yes")

Non Discounted Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Discount Applied] = "No")

Subscribed Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Subscription Status] = "Subscribed")

Non Subscribed Revenue = CALCULATE([Total Revenue], 'customer_behaviour_analysis'[Subscription Status] = "Not Subscribed")

Repeat Buyer Count =
CALCULATE(
    DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID]),
    'customer_behaviour_analysis'[Previous Purchases] > 5
)

New Customer Count =
CALCULATE(
    DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID]),
    'customer_behaviour_analysis'[Previous Purchases] = 0
)
```

## Customer Segment Column

Create this calculated column to match your SQL logic:

```DAX
Customer Segment =
SWITCH(
    TRUE(),
    'customer_behaviour_analysis'[Previous Purchases] = 0, "New Customer",
    'customer_behaviour_analysis'[Previous Purchases] <= 15, "Returning Customer",
    "Loyal Customer"
)
```

Then use it in a bar chart or pie chart for customer segmentation.

## Suggested Colors

Use a simple business palette:

* Dark navy for headers
* Gold or orange for highlights
* Light gray background
* Blue for revenue visuals
* Green for positive metrics
* Red only for warning or low performance

## Recommended Title

Customer Behaviour Analysis Dashboard

## What This Dashboard Answers

This one page covers your SQL insights in a visual form:

* highest revenue category
* discount impact on purchase value
* male vs female revenue contribution
* top-rated and low-rated products
* shipping type comparison
* subscription impact
* discount-heavy products
* customer segmentation
* top products within each category

## How To Build It Fast

1. Load `customer_shopping_behavior.csv` into Power BI Desktop.
2. Open Power Query and make sure numeric fields are set correctly.
3. Create the measures above.
4. Add one report page.
5. Place the KPI cards at the top, slicers on the left, charts in the center, and detail table at the bottom.
6. Publish the report to Power BI Service if you want a sharable dashboard.

## If You Want a Stronger Portfolio Version

Add one short insight box on the page with text such as:

* Category X drives the most revenue.
* Discounted orders increase volume but may reduce value.
* Loyal customers and subscribed customers are the most valuable segments.

## Exact Visual Mapping

Use this mapping while building the report page.

### Header

* Title: `Customer Behaviour Analysis Portfolio Dashboard`
* Subtitle: `Revenue, loyalty, discount impact, and product performance`

### KPI Cards

* `Total Revenue` -> Card visual using `Total Revenue`
* `Total Customers` -> Card visual using `Total Customers`
* `Average Purchase Amount` -> Card visual using `Average Purchase Amount`
* `Average Review Rating` -> Card visual using `Average Review Rating`

### Slicers

* `Gender` -> slicer field `Gender`
* `Category` -> slicer field `Category`
* `Subscription Status` -> slicer field `Subscription Status`
* `Discount Applied` -> slicer field `Discount Applied`
* `Shipping Type` -> slicer field `Shipping Type`
* `Season` -> slicer field `Season`

### Revenue Drivers

* `Revenue by Category` -> clustered bar chart
    * Axis: `Category`
    * Values: `Total Revenue`
    * Sort: descending by `Total Revenue`
* `Who Contributes More Revenue?` -> column chart
    * Axis: `Gender`
    * Values: `Total Revenue`

### Purchase Behaviour

* `Do Discounts Lift Spend?` -> donut chart
    * Legend: `Discount Applied`
    * Values: `Total Revenue`
* `Does Faster Shipping Earn More?` -> bar chart
    * Axis: `Shipping Type`
    * Values: `Total Revenue`

### Customer Loyalty

* `Customer Base by Purchase History` -> bar chart
    * Axis: `Customer Segment`
    * Values: `Total Customers`
* `Do Subscribers Spend More?` -> bar chart
    * Axis: `Subscription Status`
    * Values: `Total Revenue`

### Product Quality and Detail

* `Top and Lowest Rated Products` -> matrix
    * Rows: `Item Purchased`
    * Values: `Average Review Rating`
    * Optional sort: ascending or descending by `Average Review Rating`
* `Highest-Value Customer Records` -> table
    * Columns: `Customer ID`, `Age`, `Gender`, `Category`, `Purchase Amount (USD)`, `Subscription Status`, `Discount Applied`
    * Apply top N filter by `Purchase Amount (USD)` if you want only premium customers

## Final DAX Pack

Create these measures and one calculated column.

```DAX
Total Revenue = SUM('customer_behaviour_analysis'[Purchase Amount (USD)])

Total Customers = DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID])

Average Purchase Amount = AVERAGE('customer_behaviour_analysis'[Purchase Amount (USD)])

Average Review Rating = AVERAGE('customer_behaviour_analysis'[Review Rating])

Revenue with Discount =
CALCULATE(
        [Total Revenue],
        'customer_behaviour_analysis'[Discount Applied] = "Yes"
)

Revenue without Discount =
CALCULATE(
        [Total Revenue],
        'customer_behaviour_analysis'[Discount Applied] = "No"
)

Discount Revenue % =
DIVIDE([Revenue with Discount], [Total Revenue])

Subscribed Revenue =
CALCULATE(
        [Total Revenue],
        'customer_behaviour_analysis'[Subscription Status] = "Subscribed"
)

Unsubscribed Revenue =
CALCULATE(
        [Total Revenue],
        'customer_behaviour_analysis'[Subscription Status] = "Not Subscribed"
)

Repeat Buyer Count =
CALCULATE(
        DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID]),
        'customer_behaviour_analysis'[Previous Purchases] > 5
)

New Customer Count =
CALCULATE(
        DISTINCTCOUNT('customer_behaviour_analysis'[Customer ID]),
        'customer_behaviour_analysis'[Previous Purchases] = 0
)
```

```DAX
Customer Segment =
SWITCH(
        TRUE(),
        'customer_behaviour_analysis'[Previous Purchases] = 0, "New Customer",
        'customer_behaviour_analysis'[Previous Purchases] <= 15, "Returning Customer",
        "Loyal Customer"
)
```

## Suggested Build Order

1. Load the CSV and verify data types.
2. Create the measures and customer segment column.
3. Add the four KPI cards.
4. Place slicers in the left column.
5. Build the revenue and behavior visuals.
6. Add the loyalty and product quality visuals.
7. Finish with the insight box and align spacing.

## 10-Minute Power BI Build Checklist

Use this if you want to build the dashboard quickly.

1. Open Power BI Desktop and load `customer_shopping_behavior.csv`.
2. Check data types for `Purchase Amount (USD)`, `Review Rating`, `Age`, and `Previous Purchases`.
3. Create the measures from the DAX section.
4. Create the `Customer Segment` calculated column.
5. Add a new page and name it `Portfolio Overview`.
6. Add the title `Customer Behaviour Analysis Portfolio Dashboard`.
7. Add the subtitle `Revenue, loyalty, discount impact, and product performance`.
8. Add the four KPI cards across the top.
9. Add slicers for `Gender`, `Category`, `Subscription Status`, `Discount Applied`, `Shipping Type`, and `Season`.
10. Add the revenue visuals first: category, gender, discount, and shipping.
11. Add the loyalty visuals: customer segment and subscription status.
12. Add the matrix for product ratings and the top customer table.
13. Add the small insight box at the bottom-right.
14. Apply the `powerbi_theme.json` theme.
15. Align spacing so the page feels clean and premium.

## Final Dashboard Titles

Use these exact titles for a cleaner presentation:

* `Total Revenue`
* `Total Customers`
* `Average Purchase Amount`
* `Average Review Rating`
* `Revenue by Category`
* `Who Contributes More Revenue?`
* `Do Discounts Lift Spend?`
* `Does Faster Shipping Earn More?`
* `Customer Base by Purchase History`
* `Do Subscribers Spend More?`
* `Top and Lowest Rated Products`
* `Highest-Value Customer Records`

## One-Page Wireframe

Use this top-to-bottom layout for the page.

```text
--------------------------------------------------------------
| Customer Behaviour Analysis Portfolio Dashboard             |
| Revenue, loyalty, discount impact, and product performance  |
--------------------------------------------------------------
| KPI 1 | KPI 2 | KPI 3 | KPI 4 |  SLICER PANEL               |
| Rev   | Cust  | Avg   | Rating|  Gender                    |
|       |       | Spend |       |  Category                  |
|       |       |       |       |  Subscription Status       |
|       |       |       |       |  Discount Applied          |
|       |       |       |       |  Shipping Type             |
|       |       |       |       |  Season                    |
--------------------------------------------------------------
| Revenue by Category       | Who Contributes More Revenue?   |
| (clustered bar chart)      | (column chart)                 |
--------------------------------------------------------------
| Do Discounts Lift Spend?   | Does Faster Shipping Earn More? |
| (donut chart)              | (bar chart)                    |
--------------------------------------------------------------
| Customer Base by Purchase History | Do Subscribers Spend More?|
| (bar chart)                       | (bar chart)               |
--------------------------------------------------------------
| Top and Lowest Rated Products     | Highest-Value Customer    |
| (matrix)                          | Records (table)           |
--------------------------------------------------------------
| Insight box: 3 short takeaways about revenue, discounting,   |
| and customer loyalty                                          |
--------------------------------------------------------------
```

### Placement Notes

* Keep slicers in a single left-side block so filtering feels easy.
* Keep the revenue visuals near the top because they are the most important story.
* Put loyalty and subscription visuals in the middle to show customer quality after revenue.
* Put the matrix and customer table at the bottom because they are supporting detail.
* Leave visible spacing between rows so the page looks premium and readable.

## Copy-Ready Build Sequence

Follow this exact order in Power BI Desktop:

1. Load `customer_shopping_behavior.csv`.
2. Set data types for `Purchase Amount (USD)`, `Review Rating`, `Age`, and `Previous Purchases`.
3. Create the DAX measures in the Final DAX Pack.
4. Create the `Customer Segment` calculated column.
5. Apply the `powerbi_theme.json` theme.
6. Rename the page to `Portfolio Overview`.
7. Add the title and subtitle.
8. Place the 4 KPI cards in the top row.
9. Add the slicers in the left-side panel.
10. Add `Revenue by Category` and `Who Contributes More Revenue?` in the first chart row.
11. Add `Do Discounts Lift Spend?` and `Does Faster Shipping Earn More?` in the second chart row.
12. Add `Customer Base by Purchase History` and `Do Subscribers Spend More?` in the third chart row.
13. Add `Top and Lowest Rated Products` and `Highest-Value Customer Records` in the bottom row.
14. Add the insight box at the bottom-right.
15. Align spacing and reduce clutter until the page feels balanced.

## Final Presentation Rule

If a visual does not support one of these three themes, remove it:

* revenue drivers
* customer loyalty
* product quality
