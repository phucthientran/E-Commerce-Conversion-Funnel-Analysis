# E-commerce Sales Funnel Analysis

## Project Overview

This SQL portfolio project analyzes an e-commerce customer journey from **page view** to **purchase**. The dataset was loaded from CSV into **Google BigQuery**, and all analysis was performed with **BigQuery Standard SQL**.

The project focuses on identifying funnel drop-offs, comparing traffic-source performance, measuring conversion time, and evaluating revenue efficiency.

## Business Questions

1. How many users reached each stage of the sales funnel?
2. At which stage did the largest customer drop-off occur?
3. Which traffic sources generated the most purchases and the highest conversion rates?
4. How long did converted users take to complete their journey?
5. How much revenue did the funnel generate?

## Dataset

The dataset contains event-level activity from an e-commerce website.

- **Source file:** `user_events.csv`
- **BigQuery table:** `sql-learning-485709.sql_practice.user_events`
- **Dataset size:** 9,381 event records
- **Unique users:** 5,000
- **Unique products:** 6
- **Analysis period:** 4 January 2026 to 3 February 2026
- **Grain:** One row per user event

### Data Dictionary

| Column | Description |
|---|---|
| `event_id` | Unique identifier for each event |
| `user_id` | Unique identifier for each user |
| `event_type` | Funnel event such as page view, add to cart, checkout, payment, or purchase |
| `event_date` | Timestamp when the event occurred |
| `product_id` | Identifier of the product associated with the event |
| `amount` | Purchase amount; populated for purchase events |
| `traffic_source` | Acquisition source such as organic, paid ads, email, or social |

## Tools and Technologies

- **Google BigQuery** — data storage and SQL analysis
- **BigQuery Standard SQL** — querying and metric calculation
- **GitHub** — project documentation and version control

## Analysis Approach

The analysis was divided into five sections:

1. Count distinct users at each funnel stage.
2. Calculate stage-to-stage and overall conversion rates.
3. Compare funnel performance across traffic sources.
4. Measure average time from page view to cart and purchase.
5. Calculate revenue, average order value, and revenue efficiency metrics.

## Key Results

### 1. Funnel Performance

| Funnel Stage | Users | Stage Conversion Rate | Drop-off Users |
|---|---:|---:|---:|
| Page View | 4,291 | 100.0% | — |
| Add to Cart | 1,338 | 31.2% | 2,953 |
| Checkout Started | 954 | 71.3% | 384 |
| Payment Information | 770 | 80.7% | 184 |
| Purchase | 709 | 92.1% | 61 |

The overall visitor-to-purchase conversion rate was **16.5%**.

The largest drop-off occurred between **page view and add to cart**, where **68.8% of visitors** left without adding a product to their cart.

![Funnel conversion results](images/funnel_conversion_rates.png)

### 2. Traffic Source Performance

| Traffic Source | Visitors | Carts | Purchases | Cart Conversion Rate | Purchase Conversion Rate |
|---|---:|---:|---:|---:|---:|
| Organic | 1,757 | 578 | 300 | 32.9% | 17.1% |
| Paid Ads | 824 | 306 | 173 | 37.1% | 21.0% |
| Email | 449 | 283 | 152 | 63.0% | 33.9% |
| Social | 1,261 | 171 | 84 | 13.6% | 6.7% |

- **Email** was the most efficient channel, with the highest purchase conversion rate at **33.9%**.
- **Organic** generated the largest purchase volume, with **300 purchases**.
- **Social** attracted 1,261 visitors but produced the lowest purchase conversion rate at **6.7%**.

![Traffic source results](images/traffic_source_performance.png)

### 3. Conversion Time and Revenue

| Metric | Result |
|---|---:|
| Converted Users | 709 |
| Average View-to-Cart Time | 11.21 minutes |
| Average Cart-to-Purchase Time | 13.35 minutes |
| Average Total Journey Time | 24.56 minutes |
| Total Revenue | $76,191.82 |
| Total Orders | 709 |
| Average Order Value | $107.46 |
| Revenue per Buyer | $107.46 |
| Revenue per Visitor | $17.76 |

Converted users completed the full purchase journey in approximately **24.56 minutes on average**.

## Key Findings

1. **The top of the funnel is the main performance issue.**  
   Only 31.2% of visitors added a product to their cart, making this the largest source of customer loss.

2. **Lower-funnel conversion is relatively strong.**  
   Once users entered payment information, 92.1% completed their purchase.

3. **Email is the most efficient acquisition source.**  
   Although email generated fewer visitors than organic or social, it achieved the highest purchase conversion rate.

4. **Organic provides the largest purchase volume.**  
   Organic traffic produced 300 purchases, the highest number among all channels.

5. **Social traffic requires further review.**  
   Social generated substantial traffic but converted only 6.7% of visitors into buyers.

## Business Recommendations

### Improve the product-to-cart experience

Review product-page content, pricing visibility, product images, promotional messaging, and add-to-cart calls to action. This stage should receive the highest optimization priority.

### Expand high-performing email campaigns

Use personalized product recommendations, abandoned-cart reminders, and targeted promotional offers to increase traffic from the most efficient channel.

### Continue investing in organic acquisition

Maintain SEO and content initiatives because organic traffic generated the highest number of completed purchases.

### Review social campaign quality

Evaluate audience targeting, campaign messaging, and landing-page relevance before increasing social-media investment.

### Monitor funnel performance over time

Track conversion rates by channel, campaign, product, customer segment, and device to determine whether optimization efforts improve business performance.

## SQL Techniques Used

- Common table expressions (`WITH`)
- Conditional aggregation with `CASE WHEN`
- `COUNT(DISTINCT ...)`
- `COUNTIF`
- `SAFE_DIVIDE`
- `TIMESTAMP_DIFF`
- `MIN`
- `AVG`
- `SUM`
- `ROUND`
- Grouping and sorting

## Repository Structure

```text
ecommerce-sales-funnel-analysis/
│
├── README.md
├── data/
│   └── user_events.csv
├── sql/
│   └── sales_funnel_analysis.sql
└── images/
    ├── funnel_stage_counts.png
    ├── funnel_conversion_rates.png
    ├── traffic_source_performance.png
    ├── conversion_time.png
    └── revenue_metrics.png
```

## How to Run the Project in BigQuery

1. Create a BigQuery dataset.
2. Upload `data/user_events.csv` as a BigQuery table.
3. Confirm that `event_date` uses the `TIMESTAMP` data type.
4. Open `sql/sales_funnel_analysis.sql`.
5. Replace the table path with your own Google Cloud project, dataset, and table name when necessary.
6. Run the script in the BigQuery SQL workspace.

Example table reference:

```sql
FROM `your-project.your_dataset.user_events`
```

## Limitations

- Funnel stages are calculated from distinct users who generated each event type. A production funnel should also validate strict event order at the session or user-journey level.
- The dataset does not include device, campaign cost, customer segment, or session identifiers.
- The analysis is descriptive and does not prove that a specific channel or page characteristic caused conversion behavior.
- Revenue per buyer equals average order value in this dataset because each converted buyer placed one recorded order during the analysis period.

## Conclusion

The analysis found that the largest opportunity lies at the beginning of the funnel, particularly between page view and add to cart. Email delivered the strongest conversion efficiency, organic generated the most purchases, and social produced weak commercial results despite its traffic volume.

Improving product-page engagement and reallocating acquisition efforts toward higher-performing channels could increase both overall conversion and revenue.
