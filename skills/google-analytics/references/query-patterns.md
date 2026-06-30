# Query Patterns — Natural Language to GA4 API

Use these patterns to translate user requests into the correct API call arguments.

---

## Traffic Reports

**"How much traffic did I get last week / this month / today?"**
```
--dimensions date
--metrics sessions totalUsers screenPageViews
--start-date 7daysAgo --end-date today
--limit 30
```

**"Show me daily sessions for the last 30 days"**
```
--dimensions date
--metrics sessions totalUsers
--start-date 30daysAgo --end-date today
--limit 30
```

**"What's my traffic trend this year?"**
```
--dimensions month year
--metrics sessions totalUsers
--start-date 365daysAgo --end-date today
--limit 12
```

---

## Content Reports

**"Top pages / most visited pages"**
```
--dimensions pagePath
--metrics screenPageViews sessions averageSessionDuration
--start-date 30daysAgo --end-date today
--limit 20
```

**"Best landing pages"**
```
--dimensions landingPage
--metrics sessions bounceRate sessionConversionRate
--start-date 30daysAgo --end-date today
--limit 20
```

**"Which pages have the highest bounce rate?"**
```
--dimensions pagePath
--metrics bounceRate sessions
--start-date 30daysAgo --end-date today
--limit 20
```

---

## Acquisition / Traffic Sources

**"Where is my traffic coming from?"**
```
--dimensions sessionDefaultChannelGroup
--metrics sessions totalUsers conversions
--start-date 30daysAgo --end-date today
--limit 10
```

**"Which sources drive the most traffic?"**
```
--dimensions sessionSource sessionMedium
--metrics sessions totalUsers
--start-date 30daysAgo --end-date today
--limit 20
```

**"How are my campaigns performing?"**
```
--dimensions sessionCampaignName sessionDefaultChannelGroup
--metrics sessions conversions totalRevenue
--start-date 30daysAgo --end-date today
--limit 20
```

---

## User Reports

**"New vs returning visitors"**
```
--dimensions newVsReturning
--metrics sessions totalUsers engagementRate conversions
--start-date 30daysAgo --end-date today
--limit 2
```

**"Users by country / geography"**
```
--dimensions country
--metrics sessions totalUsers
--start-date 30daysAgo --end-date today
--limit 20
```

---

## Device & Technology

**"Desktop vs mobile breakdown"**
```
--dimensions deviceCategory
--metrics sessions totalUsers bounceRate
--start-date 30daysAgo --end-date today
--limit 3
```

**"Which browsers do users use?"**
```
--dimensions browser
--metrics sessions totalUsers
--start-date 30daysAgo --end-date today
--limit 10
```

---

## Conversions & Events

**"How many conversions did I get?"**
```
--dimensions eventName
--metrics conversions eventCount
--start-date 30daysAgo --end-date today
--limit 20
```

**"What's my conversion rate?"**
```
--dimensions sessionDefaultChannelGroup
--metrics sessions conversions sessionConversionRate
--start-date 30daysAgo --end-date today
--limit 10
```

---

## E-commerce

**"Revenue this month"**
```
--dimensions date
--metrics totalRevenue transactions averagePurchaseRevenue
--start-date 30daysAgo --end-date today
--limit 30
```

**"Top revenue pages / products"**
```
--dimensions pagePath
--metrics totalRevenue transactions
--start-date 30daysAgo --end-date today
--limit 20
```

---

## Cross-Property Comparison

**"Which of my sites got the most traffic?"**
Run the same query for all 5 properties, collect the totals, and present as:

| Property | Sessions | Users | Pageviews |
|----------|----------|-------|-----------|
| COD | ... | ... | ... |
| Angel Tarot | ... | ... | ... |
| Past Life | ... | ... | ... |
| Amish | ... | ... | ... |
| Love Astro | ... | ... | ... |

Run sequentially: resolve each env var → run script → collect row → next property.

---

## Post-Query Interpretation Guide

After displaying the table, always include:

1. **Headline number** — the single most relevant figure ("Your top page got 4,832 views")
2. **Top performer** — call out the #1 row explicitly
3. **Notable pattern** — anything surprising, concentrated, or trending
4. **Suggested follow-up** — one natural next question the user might want to ask

### Formatting tips
- `bounceRate` and `engagementRate` are 0–1 decimals → multiply by 100 and show as `%`
- `averageSessionDuration` is in seconds → convert to `Xm Ys` format
- `totalRevenue` and `purchaseRevenue` → format as currency with 2 decimal places
- Large numbers → add commas (e.g. 12,483 not 12483)
