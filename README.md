# Maven Fuzzy Factory: E-Commerce Growth & Performance Dashboard

An interactive 4-page Power BI dashboard that analyzes website traffic, conversion, marketing channels and revenue for **Maven Fuzzy Factory**, a fictional online toy store. The data comes from the free **Toy Store E-Commerce Database** by [Maven Analytics](https://www.mavenanalytics.io/) and covers April 2012 to early 2015.

> This is a portfolio project built on a public sample dataset.

## Business Questions

1. What is the trend in website sessions and order volume?
2. What is the session-to-order conversion rate? How has it trended?
3. Which marketing channels have been most successful?
4. How has revenue per order evolved? What about revenue per session?

## Dashboard Pages

Every page has **Year** and **Device Type** slicers, KPI cards, a navigation menu and a Key Takeaway box.

### 1. Traffic & Orders
**KPIs:** 473K sessions · 32K orders · 6.83% conversion rate · $1.94M gross revenue
- Sessions and orders grew steadily from 2012 to 2015, with a peak every November and December.
- Yearly sessions rose from 62,470 (2012) to 112,781 (2013, +80.5%) to 233,422 (2014, +107.0%).
- Quarterly orders grew from about 0.1K (2012 Q1) to about 5.9K (2014 Q4).
- 2015 covers only the first months of the year, so its totals are partial.

### 2. Conversion Rate
**KPIs:** 473K sessions · 32K orders · 6.83% conversion rate
- Conversion rate rose from about 3% to about 8.7%.
- Desktop converts at 8.50%, mobile at 3.09%.
- Yearly conversion: 4.14% (2012), 6.60% (2013), 7.22% (2014), 8.44% (2015, partial year).

### 3. Marketing Channels
- **Gsearch Nonbrand** brings about 60% of sessions and 58% of revenue ($1.12M).
- **Bsearch Brand** converts best (8.86%) but has little volume (7,914 sessions).
- **Paid Social** is the weakest channel (3.21% conversion).

| Channel | Sessions | Orders | Conv. Rate | Gross Revenue |
|---|---:|---:|---:|---:|
| Gsearch Nonbrand | 282,706 | 18,822 | 6.66% | $1,124,414 |
| Bsearch Nonbrand | 54,909 | 3,818 | 6.95% | $225,563 |
| Organic Search | 43,411 | 3,262 | 7.51% | $196,809 |
| Direct Type-In | 39,917 | 2,856 | 7.15% | $174,624 |
| Gsearch Brand | 33,329 | 2,511 | 7.53% | $151,731 |
| Bsearch Brand | 7,914 | 701 | 8.86% | $43,109 |

### 4. Revenue per Order
**KPIs:** $1.94M gross revenue · $59.99 revenue per order · $4.10 revenue per session · 4.40% refund rate
- Revenue per order rose from about $50 to about $65.
- Items per order grew from 1.0 to about 1.35, which helped lift order value.
- Revenue per session grew from about $1.30 to nearly $5.
- **The Original Mr. Fuzzy** is the top product at about $1.2M.

## Key Insights & Recommendations

| Insight | Recommendation |
|---|---|
| Mobile converts at 3.09% vs. 8.50% on desktop | Improve the mobile experience and checkout |
| Gsearch Nonbrand drives most traffic and revenue | Protect it, but avoid depending on a single channel |
| Brand search converts best, Paid Social converts worst | Grow brand search and review Paid Social spend and targeting |
| Traffic peaks every Nov/Dec | Plan campaigns and inventory around the holiday season |
| Items per order increased | Keep promoting bundles and cross-sells |

*The dataset has no cost or ad spend data, so channel recommendations should be checked against cost per acquisition.*

## Key Metrics

- **Conversion Rate** = Orders ÷ Sessions
- **Revenue per Order** = Gross Revenue ÷ Orders
- **Revenue per Session** = Gross Revenue ÷ Sessions
- **Items per Order** = Items sold ÷ Orders
- **Refund Rate** = Refunded items ÷ Items sold

## Tools & Skills

Power BI Desktop · Power Query · DAX · Data Modeling · Dashboard Design · Data Storytelling

## Screenshots

![Traffic & Orders](screenshots/01_traffic_orders.png)
![Conversion Rate](screenshots/02_conversion_rate.png)
![Marketing Channels](screenshots/03_marketing_channels.png)
![Revenue per Order](screenshots/04_revenue_per_order.png)

## Repository Contents

```
├── Maven_Fuzzy_Factory_Dashboard.pbix
├── README.md
└── screenshots/
```

## Author

**Mohammad Asrafuzzaman Yazdani Razu**
M.A. International Management & Information Systems, South Westphalia University of Applied Sciences
LinkedIn: *add your link* · GitHub: *add your link*
