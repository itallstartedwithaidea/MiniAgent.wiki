# GAQL Reference

Google Ads Query Language (GAQL) cheat sheet for MiniAgent.

## Syntax

```sql
SELECT field1, field2
FROM resource
WHERE condition
ORDER BY field [ASC|DESC]
LIMIT n
```

## Top 10 Campaigns by Spend

```sql
SELECT campaign.name, campaign.status,
       metrics.cost_micros, metrics.impressions, metrics.clicks,
       metrics.conversions, metrics.search_impression_share
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
  AND campaign.status != 'REMOVED'
ORDER BY metrics.cost_micros DESC
LIMIT 10
```

## Wasted Spend (Zero-Conversion Search Terms)

```sql
SELECT search_term_view.search_term,
       metrics.cost_micros, metrics.clicks, metrics.conversions
FROM search_term_view
WHERE segments.date DURING LAST_30_DAYS
  AND metrics.conversions = 0
  AND metrics.cost_micros > 5000000
ORDER BY metrics.cost_micros DESC
LIMIT 50
```

## Quality Score Distribution

```sql
SELECT ad_group_criterion.keyword.text,
       ad_group_criterion.quality_info.quality_score,
       metrics.impressions, metrics.cost_micros
FROM keyword_view
WHERE ad_group_criterion.quality_info.quality_score IS NOT NULL
ORDER BY metrics.cost_micros DESC
```

## Shopping Performance by Product

```sql
SELECT segments.product_item_id, segments.product_title,
       metrics.impressions, metrics.clicks, metrics.cost_micros,
       metrics.conversions
FROM shopping_performance_view
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.cost_micros DESC
LIMIT 100
```

## Competitor Analysis (Auction Insights)

```sql
SELECT segments.auction_insight_domain,
       metrics.auction_insight_search_impression_share,
       metrics.auction_insight_search_overlap_rate,
       metrics.auction_insight_search_outranking_share
FROM campaign
WHERE segments.date DURING LAST_30_DAYS
ORDER BY metrics.auction_insight_search_impression_share DESC
```

## Date Predicates

| Predicate | Meaning |
|-----------|---------|
| `LAST_7_DAYS` | Last 7 days |
| `LAST_30_DAYS` | Last 30 days |
| `THIS_MONTH` | Month to date |
| `LAST_MONTH` | Previous full month |
| `BETWEEN '2026-01-01' AND '2026-03-22'` | Custom range |

**Important:** When using date filters, `segments.date` must be in the SELECT.

## Key Resources

| Resource | What |
|----------|------|
| `campaign` | Campaign-level data |
| `ad_group` | Ad group-level |
| `keyword_view` | Keyword performance |
| `search_term_view` | Actual search queries |
| `shopping_performance_view` | Shopping product data |
| `campaign` with `segments.auction_insight_domain` | Competitor metrics (Google must approve your developer token) |

## Currency Note

`cost_micros` ÷ 1,000,000 = actual dollars. Example: 45000000 = $45.00
