# Hi, I'm Vartika Yadav

**Third-year BBA student (Digital Marketing) at JECRC University, Jaipur, building a Business Analyst portfolio.**

I turn messy data into clear decisions. Each project below uses real or realistic data, SQL for the analysis, Power BI for the dashboard, and BRD/FRD/SRS documents for the requirements.

## Projects

| Project | What I did | Tools |
|---|---|---|
| [**Price vs Volume: HUL and Britannia**](https://github.com/tortootech/price-vs-volume-hul-britannia) | 18 quarters of reported results. Britannia's volume grew about 1% when its price/mix gap was 6+ points, against about 6.7% otherwise. HUL showed no such penalty. | PostgreSQL, Excel, Agile |
| [**Quick-Commerce Profitability: Blinkit vs Zepto vs Instamart**](https://github.com/tortootech/quickcommerce-blinkit-zepto-profitability) | 450,000 synthetic orders, per-order unit economics and a 5-page dashboard. Blinkit's EBITDA per order is about -Rs 3 vs -Rs 79 for Zepto. | PostgreSQL, Power BI, Excel |
| [**NovaCart Recommendation Engine**](https://github.com/tortootech/novacart-recommendation-engine-ba) | 21-page BA report: BRD, A/B testing requirements, KPI definitions, DPDP Act compliance, plus a Power BI dashboard. | Power BI, DAX, BRD |

## Dashboards
**NovaCart (Power BI):** AOV 159.33 BRL, repeat purchase rate 3.12%, revenue by month, category and state.

![NovaCart dashboard](https://raw.githubusercontent.com/tortootech/novacart-recommendation-engine-ba/main/dashboard/novacart_dashboard.png)

**Quick-Commerce Profitability (Power BI, 5 pages):** EBITDA trend, FY26 per-order P&L, delivery radius, discount intensity and annual burn. [Open the file](https://github.com/tortootech/quickcommerce-blinkit-zepto-profitability/blob/main/QuickCommerce_Dashboard.pbix).

## SQL
A query from the quick-commerce project: discount intensity by company and year, with the year-on-year change using `LAG()`.

```sql
WITH d AS (
  SELECT company, fiscal_year,
         100.0 * SUM(discount_rs) / SUM(aov_rs) AS disc_pct
  FROM fact_orders
  GROUP BY company, fiscal_year
)
SELECT company, fiscal_year,
       ROUND(disc_pct, 2) AS discount_pct_of_aov,
       ROUND(disc_pct - LAG(disc_pct) OVER (PARTITION BY company ORDER BY fiscal_year), 2) AS yoy_pts
FROM d
ORDER BY company, fiscal_year;
```
More: [all quick-commerce queries](https://github.com/tortootech/quickcommerce-blinkit-zepto-profitability/blob/main/sql/quickcommerce_analysis.sql) and [price-vs-volume queries](https://github.com/tortootech/price-vs-volume-hul-britannia/tree/main/sql) (window functions, correlation, two-year growth).

## Skills
**Business analysis:** Requirements gathering, BRD/FRD/SRS, user stories, stakeholder analysis, traceability, KPI definition
**Data and tools:** SQL (PostgreSQL), Power BI (DAX), Excel (pivot tables, XLOOKUP, SUMIFS)
**Methods:** Agile, Scrum, product backlog, sprint planning, A/B testing

## Background
SEO executive intern (organic traffic +30%), co-founder of ALCERA, and a member of the JECRC Incubation Centre student core team.

## Find me
[LinkedIn](https://www.linkedin.com/in/vartika-yadav-b39a23314) | [Portfolio](https://tortootech.github.io/vartika/) | vartikay415@gmail.com

*Open to Business Analyst internships and campus placements.*
