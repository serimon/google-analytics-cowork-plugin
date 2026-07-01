---
name: google-analytics
description: >
  Use this skill when the user asks about their website analytics, traffic, users, sessions,
  pageviews, conversions, bounce rate, revenue, engagement, or Google Analytics data.
  Triggered by phrases like "show me my traffic", "top pages last week", "how many users
  visited", "conversion rate this month", "where is traffic coming from", "GA report",
  "analytics data", "what's my bounce rate", or any natural language question about
  website performance metrics — for any of the configured properties (COD, Angel Tarot,
  Past Life, Amish, Love Astro).
metadata:
  version: "0.3.0"
---

# Google Analytics 4 — Natural Language Query Skill

## IMPORTANT: How this skill executes

This skill runs inside Cowork's Linux sandbox, which **cannot** reach `googleapis.com`
and **cannot** read Windows environment variables or `C:\Users\...` paths.

**The correct workflow is always:**
1. Translate the user's question into the right dimensions/metrics/dates
2. Generate a PowerShell snippet the user runs locally on their Windows machine
3. Ask the user to paste the CSV output back
4. Interpret the results and answer their question

Never attempt to run `ga_query.py` or call the GA API directly from the sandbox — it will always fail with a network or credentials error.

---

## Configured Properties

Use these IDs directly — do not rely on env vars (they are not visible in the sandbox).

| Property | ID | Aliases |
|----------|----|---------|
| COD | `387196238` | "cod", "call of destiny" |
| Angel Tarot | `348415257` | "angel tarot", "tarot", "angel" |
| Past Life | `516288649` | "past life", "past lives" |
| Amish | `437374323` | "amish" |
| Love Astro | `466648345` | "love astro", "love astrology", "astrology" |

If the user doesn't specify a property, ask which one before proceeding.

---

## Step 1 — Translate the request

Map natural language to GA4 parameters. See `references/dimensions-metrics.md` for the full list.

| User says | Dimensions | Metrics |
|-----------|------------|---------|
| "top pages" | `hostName pagePath` | `sessions totalUsers screenPageViews` |
| "traffic sources" | `sessionDefaultChannelGroup` | `sessions totalUsers` |
| "funnel / page flow" | `hostName pagePath` | `sessions totalUsers screenPageViews` |
| "users by country" | `country` | `totalUsers sessions` |
| "device breakdown" | `deviceCategory` | `sessions totalUsers bounceRate` |
| "conversions" | `eventName` | `conversions eventCount` |
| "landing pages" | `landingPage` | `sessions bounceRate sessionConversionRate` |
| "daily traffic" | `date` | `sessions totalUsers screenPageViews` |
| "new vs returning" | `newVsReturning` | `sessions totalUsers engagementRate` |
| "revenue" | `pagePath` | `totalRevenue transactions` |

Date ranges: `today`, `yesterday`, `7daysAgo`, `30daysAgo`, `90daysAgo`, or `YYYY-MM-DD`.

---

## Step 2 — Generate the PowerShell command

Build the command with the correct `--property-id`, dimensions, metrics, and dates.
Present it clearly and ask the user to run it in PowerShell and paste the output back.

**Template:**

```powershell
$py = @'
import os, sys
from google.analytics.data_v1beta import BetaAnalyticsDataClient
from google.analytics.data_v1beta.types import RunReportRequest, Dimension, Metric, DateRange
import argparse
p=argparse.ArgumentParser()
p.add_argument('--property-id',required=True); p.add_argument('--dimensions',nargs='+')
p.add_argument('--metrics',nargs='+'); p.add_argument('--start-date'); p.add_argument('--end-date')
p.add_argument('--limit',type=int,default=100)
a=p.parse_args()
os.environ['GOOGLE_APPLICATION_CREDENTIALS']=os.environ['GA_CREDENTIALS_PATH']
c=BetaAnalyticsDataClient()
r=c.run_report(RunReportRequest(property=f"properties/{a.property_id}",
  dimensions=[Dimension(name=d) for d in a.dimensions],
  metrics=[Metric(name=m) for m in a.metrics],
  date_ranges=[DateRange(start_date=a.start_date,end_date=a.end_date)],limit=a.limit))
h=[d.name for d in r.dimension_headers]+[m.name for m in r.metric_headers]
print(','.join(h))
for row in r.rows:
    print(','.join([v.value for v in row.dimension_values]+[v.value for v in row.metric_values]))
'@
$py | Out-File -Encoding utf8 "$env:TEMP\ga_query.py"
python "$env:TEMP\ga_query.py" `
  --property-id {PROPERTY_ID} `
  --dimensions {DIMENSIONS} `
  --metrics {METRICS} `
  --start-date {START_DATE} `
  --end-date {END_DATE} `
  --limit {LIMIT}
```

Replace `{PROPERTY_ID}`, `{DIMENSIONS}`, `{METRICS}`, `{START_DATE}`, `{END_DATE}`, `{LIMIT}` with the values for the current query.

**Example** — top pages for COD, last 30 days:

```powershell
$py = @'
import os, sys
from google.analytics.data_v1beta import BetaAnalyticsDataClient
from google.analytics.data_v1beta.types import RunReportRequest, Dimension, Metric, DateRange
import argparse
p=argparse.ArgumentParser()
p.add_argument('--property-id',required=True); p.add_argument('--dimensions',nargs='+')
p.add_argument('--metrics',nargs='+'); p.add_argument('--start-date'); p.add_argument('--end-date')
p.add_argument('--limit',type=int,default=100)
a=p.parse_args()
os.environ['GOOGLE_APPLICATION_CREDENTIALS']=os.environ['GA_CREDENTIALS_PATH']
c=BetaAnalyticsDataClient()
r=c.run_report(RunReportRequest(property=f"properties/{a.property_id}",
  dimensions=[Dimension(name=d) for d in a.dimensions],
  metrics=[Metric(name=m) for m in a.metrics],
  date_ranges=[DateRange(start_date=a.start_date,end_date=a.end_date)],limit=a.limit))
h=[d.name for d in r.dimension_headers]+[m.name for m in r.metric_headers]
print(','.join(h))
for row in r.rows:
    print(','.join([v.value for v in row.dimension_values]+[v.value for v in row.metric_values]))
'@
$py | Out-File -Encoding utf8 "$env:TEMP\ga_query.py"
python "$env:TEMP\ga_query.py" `
  --property-id 387196238 `
  --dimensions hostName pagePath `
  --metrics sessions totalUsers screenPageViews `
  --start-date 30daysAgo `
  --end-date today `
  --limit 100
```

---

## Step 3 — Interpret the CSV output

Once the user pastes the CSV back, parse and present the results clearly:

1. **Headline number** — the single most relevant figure
2. **Top performer** — call out the #1 row explicitly
3. **Notable pattern** — traffic concentration, drop-offs, surprises
4. **Suggested follow-up** — one natural next question

### Formatting
- `bounceRate` / `engagementRate` → multiply by 100, display as `%`
- `averageSessionDuration` → convert seconds to `Xm Ys`
- Large numbers → add comma separators
- Revenue → 2 decimal places with currency symbol

### Funnel analysis from page data
When doing funnel analysis with `hostName pagePath` + `sessions`:
- Sort rows by sessions descending
- Identify the entry point (highest sessions), intermediate steps, and exit/conversion page
- Calculate drop-off rate between each adjacent step: `(step_N - step_N+1) / step_N * 100`
- Flag the biggest drop-off as the primary leak

---

## Cross-property comparison

When comparing multiple properties, generate one PowerShell command per property,
present them sequentially, and ask the user to run each and paste back.
Summarise results in a combined table once all data is in.

---

## Error guidance

| Error | Cause | Fix |
|-------|-------|-----|
| `GA_CREDENTIALS_PATH` not found | Env var not set on Windows | Run: `$env:GA_CREDENTIALS_PATH = "C:\Users\morit\.google\ga-credentials.json"` |
| `PermissionDenied` | Service account lacks access to that property | Add Viewer role in GA4 → Admin → Property Access Management |
| `ImportError` | Package missing | Run: `pip install google-analytics-data` |
