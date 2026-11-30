# Olivara: Diagnosing Flat Revenue (Acquisition vs Retention)

A case study on the public [Olist Brazilian e-commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), framed as a real business scenario. The company ("Olivara") is fictional; the data is real.

## The question

Olivara's revenue stopped growing. The Head of Growth has next quarter's budget to set and one decision to make: **spend it on acquiring new customers, or on keeping the ones we already have?** She also wants to know what caused the flattening.

Everything below works toward that one call.

## Data and tools

- **Data:** Olist Brazilian e-commerce, ~99k orders, Sept 2016 to Oct 2018. Tables used: orders, order_items, order_payments, order_reviews, customers.
- **Tools:** DuckDB (SQL run straight on the CSVs), Python, pandas, matplotlib.
- **Revenue:** sum of `payment_value` per order, at order grain.
- **Customer identity:** `customer_unique_id` (not `customer_id`, see below).
- **Time anchor:** `order_purchase_timestamp`.

## How I set up the data

I built a small, layered model so no query repeats logic. Payments are collapsed to one row per order first, then every valid order is labelled new or returning by the customer's first-ever order.

```sql
-- revenue at order grain (payments pre-aggregated to avoid fan-out)
CREATE VIEW order_revenue AS
SELECT order_id, SUM(payment_value) AS revenue
FROM order_payments
GROUP BY order_id;

-- every valid order, labelled new vs returning
CREATE VIEW orders_labelled AS
WITH valid_orders AS (
    SELECT o.order_id, c.customer_unique_id,
           o.order_purchase_timestamp AS order_date,
           MIN(o.order_purchase_timestamp)
               OVER (PARTITION BY c.customer_unique_id) AS first_order
    FROM orders o
    JOIN customers c ON o.customer_id = c.customer_id
    WHERE o.order_status NOT IN ('canceled', 'unavailable')
)
SELECT v.*, r.revenue,
       CASE WHEN date_trunc('month', v.order_date) = date_trunc('month', v.first_order)
            THEN 'new' ELSE 'returning' END AS new_vs_returning
FROM valid_orders v
JOIN order_revenue r ON v.order_id = r.order_id;
```

## Data-quality calls (the part that matters)

Three decisions shape every number that follows. I made them before analysing anything.

1. **The dataset is truncated at both ends.** Revenue looks like it craters in Sept/Oct 2018, but the order count there falls to a handful. That is missing data, not a demand collapse. I confirmed it with a count per month, then cut the window to **2017-01 to 2018-08**. 2016 is sparse ramp-up and got cut too.
2. **Grain / fan-out.** An order has many item rows and can have many payment rows. Joining those raw would double-count revenue. Revenue is computed from pre-aggregated payments, and `order_items` is never joined into a revenue query.
3. **Customer identity.** `customer_id` is one value per order. `customer_unique_id` is the actual person across orders. Using `customer_id` would make every customer look like a one-timer and break the retention analysis. I use `customer_unique_id` everywhere a customer is counted.

I also excluded `canceled` and `unavailable` orders from revenue (~1.2% of orders). In a real job I'd confirm the status-to-revenue mapping with the team.

## What I found

**1. Revenue grew through 2017, then went flat near R$1.1M/month from early 2018.**

A strict rule (month-over-month growth under 5% for 3+ months) flags April 2018, but a 3-month rolling average puts the real inflection at the start of 2018. The big swings in Nov 2017 (+53%) and Dec 2017 (-26%) are Black Friday and the holiday comedown, not real acceleration, so I read the trend off the smoothed line, not raw MoM.

![Revenue trend](images/01_revenue_trend.png)

**2. The flattening is a new-customer story.** New customers are ~97% of revenue every month, and that is the stream that went flat.

![New vs returning](images/02_new_vs_returning.png)

**3. It's a volume problem, not a value problem.** The number of new customers stopped growing, while each new customer is still worth ~R$150.

```sql
SELECT date_trunc('month', order_date) AS month,
       COUNT(order_id)                 AS new_customers,
       SUM(revenue)                    AS new_revenue,
       SUM(revenue) / COUNT(order_id)  AS revenue_per_new_customer
FROM orders_labelled
WHERE new_vs_returning = 'new'
  AND order_date >= '2017-01-01' AND order_date < '2018-09-01'
GROUP BY month
ORDER BY month;
```

![Volume vs value](images/03_volume_vs_value.png)

**4. Only 3% of customers ever come back.**

```sql
WITH per_customer AS (
    SELECT customer_unique_id, COUNT(*) AS orders
    FROM orders_labelled
    GROUP BY customer_unique_id
)
SELECT ROUND(100.0 * COUNT(*) FILTER (WHERE orders >= 2) / COUNT(*), 2) AS repeat_rate_pct
FROM per_customer;
-- 3.04
```

## Recommendation

Put next quarter's budget into **acquisition**, and run a **retention test** on the side.

- **Short term, acquisition.** It's what already works, each new customer is still worth the same, and the slowdown lines up with the marketing cut. Measure it: new-customer volume and CAC month to month.
- **Long term, retention.** At a 3% repeat rate we're pouring into a glass that leaks. It's too small to move next quarter, but even a small lift pays off across every customer we bring in. Run it as a proper test with a holdout group so the effect is measured, not guessed.

## What I can't prove

The data has no marketing-spend or channel information, so the marketing-cut link is a strong hypothesis, not a fact. The shipping-fee increase and normal seasonality overlap the same period, so this diagnoses what changed, not a clean causal why.

## Reproduce it

```bash
# 1. pull the data from Kaggle into ./olist_data (needs a Kaggle API token)
kaggle datasets download -d olistbr/brazilian-ecommerce --unzip -p ./olist_data

# 2. install deps
pip install -r requirements.txt

# 3. run the notebook
jupyter notebook analysis.ipynb
```

Raw CSVs are not committed (large, and CC BY-NC-SA 4.0). The notebook rebuilds every table, number and chart from the source.

## Repo layout

```
olivara-flat-revenue/
├── README.md
├── analysis.ipynb        # the full analysis, top to bottom
├── images/               # charts, regenerated by the notebook
├── requirements.txt
└── one-pager.pdf         # the board summary
```
