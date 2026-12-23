# Superstore Retail Analytics — Tableau & Dimensional Modeling

Collaborative academic case study | Retail analytics and business intelligence

## Business objective

Help retail stakeholders understand sales trends, profitability and customer distribution across product categories, years and regions. Explore how two dimensional modeling approaches can organize the same sales data for reporting.

## Project at a glance

| Area | Work documented |
| --- | --- |
| Data modeling | Conceptual star and snowflake schemas |
| Business measures | Sales, profit, quantity, discount and shipping cost |
| Analysis perspectives | Product, customer, order and geography |
| Visualization | Tableau dashboard design and business interpretation |

## Data modeling

### Star schema

The star schema connects the product sales fact table directly to four dimensions.

```mermaid
flowchart TD
  P["Product<br/>Category · Subcategory"] --> F["Product sales fact<br/>Sales · Profit · Quantity<br/>Discount · Shipping cost"]
  C["Customer<br/>Segment"] --> F
  O["Order<br/>Dates · Priority · Ship mode"] --> F
  L["Location<br/>City · State · Country · Region"] --> F
```

### Snowflake schema

The alternative design explores more normalized dimensions, including separate product category, order priority, city and country entities. The design documentation compares how related descriptive attributes can be organized rather than stored together in one dimension.

Both diagrams are conceptual coursework models, not a deployed database or a validated production warehouse.

## Dashboard design

The written Tableau dashboard justification describes four complementary views, filtered by region, category and year.

| View | Business question |
| --- | --- |
| Sales and profit by year | How has the business performed over time? |
| Profit ratio by category | Which categories are more profitable relative to sales? |
| Average sales by customer | How does customer purchasing vary across categories? |
| Customer percentage by category | Which categories account for more customers? |

### Historical Tableau dashboard screenshot

![Superstore dashboard showing sales and profit by year, category profitability, and customer analysis](images/superstore-tableau-dashboard.webp)

*Original dashboard screenshot supplied by the project author. It provides visual evidence of the analysis, rather than a live interactive workbook.*

**Quality note:** The displayed customer percentages do not sum to 100%, and the metric labelled “Profit Ratio Aggregated” is displayed as currency. These calculations and labels need validation before the charts are used as customer shares or profit-margin rates.

## Reported findings

- Tables recorded the lowest reported subcategory profit (−22,426), while copiers recorded the highest (106,752).
- Sales reached their highest level in 2014 within the 2011–2014 period discussed in the assignment.
- Office supplies had the highest reported aggregate profit ratio; technology had the highest reported average sales per customer.

These figures and comparisons come from the original written assignment. They have not been independently recalculated from a source dataset in this repository.

## Skills demonstrated

**Tableau · Dimensional modeling · Star schema · Snowflake schema · KPI design · Trend analysis · Retail profitability · Business storytelling**

## Repository status and next steps

The historical archive contains academic design and dashboard-justification documents. Its Tableau workbook entries are placeholders rather than runnable workbooks, and no live Tableau dashboard is currently available here.

The original dashboard screenshot is included above. A future update could include sanitized schema diagrams, a reproducible workbook and a permitted sample dataset. Original assessment materials should be reviewed for privacy and redistribution permissions before sharing.

This is a collaborative coursework project, not a claim of an individual production deployment.
