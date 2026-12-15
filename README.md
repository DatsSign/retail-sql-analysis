# Retail SQL Analytics (PostgreSQL)

**Stack:** PostgreSQL · SQL (CTEs, Window Functions, Cohort Analysis, RFM Segmentation)

End-to-end commercial analytics script suite covering profitability drivers, revenue growth dynamics, customer revenue retention (NRR), and RFM segmentation on retail transaction data.

## Modules Overview

| # | Module | Business Focus | Key SQL Techniques |
| :-: | :--- | :--- | :--- |
| 01 | **Country Margin Drivers** | Profitability & top-1 category driver per market (`>$500K` GP) | Multi-CTE, `ROW_NUMBER()`, grain alignment |
| 02 | **MoM Revenue Dynamics** | Monthly revenue growth tracking | Time-series aggregation, `LAG()` |
| 03 | **Cohort Retention (NRR)** | Revenue retention across customer lifetime (`M0`–`M12`) | `DATE_TRUNC`, conditional pivoting, `NULLIF` |
| 04 | **Customer RFM Segmentation** | Actionable buyer tiers (`111`–`555`) for CRM & retention | Dynamic snapshot date, `NTILE(5)` quintiles |

---

### 01. Country Margin Drivers (`01_country_margin_drivers`)

Denormalizes sales, product, and customer tables to calculate total orders, gross profit, and margin percentage per country (filtering key markets with Gross Profit `> $500K`), then identifies the **#1 revenue-driving product category** for each market.

<details>
<summary><b>View SQL Query</b></summary>

```sql
with flat_table as (
    -- Denormalizing to 1NF flat table for metric calculations
    select
        c."Country",
        s."Order Number",
        p."Category",
        (s."Quantity" * p."Unit Price USD") as revenue,
        (s."Quantity" * (p."Unit Price USD" - p."Unit Cost USD")) as gr_profit
    from sales s
    left join products p
        on s."ProductKey" = p."ProductKey"
    left join customers c
        on s."CustomerKey" = c."CustomerKey"
),
country_grain as (
    -- Aggregating metrics to Country grain
    select
        "Country",
        count(distinct "Order Number") as orders,
        sum(gr_profit) as gr_profit,
        sum(gr_profit) / sum(revenue) as marg_perc
    from flat_table
    group by "Country"
),
top_product as (
    -- Identifying the top-1 driver category by Gross Profit
    select
        "Country",
        "Category",
        sum(gr_profit) as cat_profit,
        row_number() over (partition by "Country" order by sum(gr_profit) desc) as prod_rank
    from flat_table
    group by "Country", "Category"
)
select
    cg."Country",
    cg.orders,
    round(cg.gr_profit, 2) as "Gross Profit",
    round(cg.marg_perc * 100, 2) as "Margin %",
    tp."Category" as "Driver category"
from country_grain cg
left join top_product tp
    on cg."Country" = tp."Country"
where cg.gr_profit > 500000
    and tp.prod_rank = 1
order by cg.gr_profit desc;
```
</details>

### 02. MoM Revenue Dynamics (`02_mom_revenue_dynamics`)

Tracks monthly business growth by aggregating daily sales to monthly grain and calculating **Month-over-Month (MoM %)** revenue shifts using `LAG()`.

<details>
<summary><b>View SQL Query</b></summary>

```sql
with month_gr as (
    -- Aggregating daily revenue to monthly grain
    select
        concat(extract(year from s."Order Date"), '-', extract(month from s."Order Date")) as "Year-month",
        (extract(year from s."Order Date") * 12) + extract(month from s."Order Date") as sort,
        sum(s."Quantity" * p."Unit Price USD") as curr_rev
    from sales s
    left join products p
        on s."ProductKey" = p."ProductKey"
    group by 1, 2
    order by 2
),
prev as (
    -- Fetching previous month's revenue
    select
        "Year-month",
        curr_rev,
        lag(curr_rev) over (order by sort) as lagged
    from month_gr
)
select
    "Year-month",
    curr_rev as "Current revenue",
    lagged as "Previous revenue",
    round(((curr_rev - lagged) / lagged) * 100, 2) as "MoM%"
from prev;
```
</details>

### 03. Cohort Retention & NRR (`03_cohort_retention_nrr`)

Builds a monthly customer acquisition cohort matrix and calculates **Net Revenue Retention (NRR %)** at `M1`, `M2`, `M3`, `M6`, and `M12` relative to each cohort's initial purchase month (`M0`).

<details>
<summary><b>View SQL Query</b></summary>

```sql
with first_activity as (
    -- Identifying the first purchase month for each customer
    select
        "CustomerKey" as cstmr_id,
        date_trunc('month', min(s."Order Date"))::date as first_prch_m
    from sales s
    group by "CustomerKey"
),
lifetime_indx as (
    -- Calculating cohort lifetime index (months since first purchase)
    select
        fc.first_prch_m as cohort_month,
        (extract(year from s."Order Date") * 12 + extract(month from s."Order Date")) -
        (extract(year from fc.first_prch_m) * 12 + extract(month from fc.first_prch_m)) as cohort_lifetime,
        sum(s."Quantity" * p."Unit Price USD") as revenue
    from sales s
    left join first_activity fc
        on s."CustomerKey" = fc.cstmr_id
    left join products p
        on s."ProductKey" = p."ProductKey"
    group by fc.first_prch_m, 2
),
absolute_matrix as (
    -- Pivoting data into a wide matrix (absolute values)
    select
        cohort_month,
        sum(case when cohort_lifetime = 0 then revenue else 0 end) as m0,
        sum(case when cohort_lifetime = 1 then revenue else 0 end) as m1,
        sum(case when cohort_lifetime = 2 then revenue else 0 end) as m2,
        sum(case when cohort_lifetime = 3 then revenue else 0 end) as m3,
        sum(case when cohort_lifetime = 6 then revenue else 0 end) as m6,
        sum(case when cohort_lifetime = 12 then revenue else 0 end) as m12
    from lifetime_indx
    group by cohort_month
    order by cohort_month
)
-- Calculating Net Retention Rate (NRR) % relative to Month 0
select
    to_char(cohort_month, 'MM-YYYY') as cohort_date,
    100.0 as "M0 %",
    round((m1 / nullif(m0, 0)) * 100, 2) as "M1 %",
    round((m2 / nullif(m0, 0)) * 100, 2) as "M2 %",
    round((m3 / nullif(m0, 0)) * 100, 2) as "M3 %",
    round((m6 / nullif(m0, 0)) * 100, 2) as "M6 %",
    round((m12 / nullif(m0, 0)) * 100, 2) as "M12 %"
from absolute_matrix
order by cohort_month;
```
</details>

### 04. Customer RFM Segmentation (`04_customer_rfm_segmentation`)

Scores each customer from **1 to 5** across **Recency**, **Frequency**, and **Monetary** value using `NTILE(5)` quintiles. Recency is anchored dynamically to the dataset's latest order date (`MAX(MAX("Order Date")) OVER ()`) to avoid hardcoded dates on historical snapshots.

| Score | Segment | Behavior | Action |
| :---: | :--- | :--- | :--- |
| **`555`** | **Champions / VIP** | Bought recently, order frequently, highest spend | Loyalty perks, early access, upsell |
| **`155`** | **At-Risk High Spenders** | High past spend & frequency, long time since last order | Targeted win-back campaign / promo |
| **`511`** | **Newcomers** | Very recent first purchase, single order so far | Onboarding series to drive 2nd order |

<details>
<summary><b>View SQL Query</b></summary>

```sql
with flatt as (
    select
        s."CustomerKey",
        s."Order Number",
        s."Order Date",
        (s."Quantity" * p."Unit Price USD") as rev
    from sales s
    left join products p
        on s."ProductKey" = p."ProductKey"
),
rfm_absolute as (
    -- Calculate raw metrics relative to dataset snapshot date
    select
        "CustomerKey",
        max(max("Order Date")) over () - max("Order Date") as date_diff,
        count(distinct "Order Number") as ord_quant,
        sum(rev) as rev
    from flatt
    group by "CustomerKey"
),
last_step as (
    -- Assign 1-5 quintile scores
    select
        "CustomerKey",
        ntile(5) over (order by date_diff desc) as r,
        ntile(5) over (order by ord_quant) as f,
        ntile(5) over (order by rev) as m
    from rfm_absolute
)
select
    "CustomerKey",
    concat(r, f, m) as "R|F|M"
from last_step
order by 2 desc;
```
</details>

## Data Source
[Maven Analytics — Global Electronics Retailer](https://app.mavenanalytics.io/datasets?tag=Retail)
