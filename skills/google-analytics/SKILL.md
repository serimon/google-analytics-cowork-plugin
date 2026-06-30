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
  version: "0.2.0"
  requires: "google-analytics-data (pip install google-analytics-data)"
---

# Google Analytics 4 — Natural Language Query Skill

## Required Setup

Before running any query, confirm these are available:

- **Five `GA_PROPERTY_*` env vars** — see property table below
- **`GA_CREDENTIALS_PATH`** env var — absolute path to a Google Cloud service account JSON key file with Viewer access to all properties
- **`google-analytics-data` Python package** — install with `pip install google-analytics-data`

If any are missing, tell the user what's needed before attempting a query.

---

## Configured Properties

Five GA4 properties are configured. Resolve which one the user means from their message context:

| Env Var | Aliases / keywords to match |
|---------|----------------------------|
| `GA_PROPERTY_COD` | "cod", "COD" |
| `GA_PROPERTY_ANGELTAROT` | "angel tarot", "tarot", "angel" |
| `GA_PROPERTY_PASTLIFE` | "past life", "past lives", "pastlife" |
| `GA_PROPERTY_AMISH` | "amish", "AMISH" |
| `GA_PROPERTY_LOVEASTRO` | "love astro", "love astrology", "astrology", "astro" |

**If the user doesn't specify a property**, ask which one they mean before running the query. List the five options clearly.

**If the user asks for a cross-property comparison**, run the query once per relevant property and present results side-by-side.

To get the numeric property ID at runtime, read the env var value:
- Windows (PowerShell): `$env:GA_PROPERTY_COD`
- Mac/Linux: `$env:GA_PROPERTY_COD` or `echo $GA_PROPERTY_COD`

Pass the resolved numeric value as `--property-id` when running the script.

---

## Translating Natural Language to API Parameters

Map what the user says to GA4 dimensions and metrics. Consult `references/dimensions-metrics.md` for the full reference. Common mappings:

| User says | Dimensions | Metrics |
|-----------|------------|---------|
| "top pages" | `pagePath` | `screenPageViews` |
| "traffic sources" | `sessionDefaultChannelGroup` | `sessions` |
| "users by country" | `country` | `totalUsers` |
| "device breakdown" | `deviceCategory` | `sessions`, `totalUsers` |
| "conversions" | `eventName` | `conversions`, `eventCount` |
| "bounce rate" | `pagePath` | `bounceRate`, `sessions` |
| "revenue" | `pagePath` | `totalRevenue`, `transactions` |
| "new vs returning" | `newVsReturning` | `sessions`, `totalUsers` |
| "landing pages" | `landingPage` | `sessions`, `bounceRate` |
| "daily traffic" | `date` | `sessions`, `totalUsers`, `screenPageViews` |

**Date ranges** — map to GA4 date strings:
- "today" → `today` / `today`
- "yesterday" → `yesterday` / `yesterday`
- "last 7 days" / "this week" → `7daysAgo` / `today`
- "last 30 days" / "this month" → `30daysAgo` / `today`
- "last 90 days" / "this quarter" → `90daysAgo` / `today`
- Specific dates → `YYYY-MM-DD` format

---

## Running a Query

Write the following Python script to a temp file and execute it with the appropriate arguments.

**Step 1 — Get the temp directory:**
- Windows: `$env:TEMP` (typically `C:\Users\{user}\AppData\Local\Temp`)
- Mac/Linux: `/tmp`

**Step 2 — Write `ga_query.py` to temp:**

```python
#!/usr/bin/env python3
import os, sys, json, argparse

def main():
    p = argparse.ArgumentParser()
    p.add_argument('--property-id', required=True)
    p.add_argument('--dimensions', nargs='+', default=['date'])
    p.add_argument('--metrics', nargs='+', default=['sessions'])
    p.add_argument('--start-date', default='7daysAgo')
    p.add_argument('--end-date', default='today')
    p.add_argument('--limit', type=int, default=10)
    p.add_argument('--format', choices=['table','json','csv'], default='table')
    args = p.parse_args()

    creds = os.environ.get('GA_CREDENTIALS_PATH')
    if creds:
        os.environ['GOOGLE_APPLICATION_CREDENTIALS'] = creds

    try:
        from google.analytics.data_v1beta import BetaAnalyticsDataClient
        from google.analytics.data_v1beta.types import RunReportRequest, Dimension, Metric, DateRange
    except ImportError:
        print("ERROR: Run: pip install google-analytics-data"); sys.exit(1)

    client = BetaAnalyticsDataClient()
    request = RunReportRequest(
        property=f"properties/{args.property_id}",
        dimensions=[Dimension(name=d) for d in args.dimensions],
        metrics=[Metric(name=m) for m in args.metrics],
        date_ranges=[DateRange(start_date=args.start_date, end_date=args.end_date)],
        limit=args.limit,
    )
    resp = client.run_report(request)

    headers = [d.name for d in resp.dimension_headers] + [m.name for m in resp.metric_headers]
    rows = [[v.value for v in r.dimension_values] + [v.value for v in r.metric_values] for r in resp.rows]

    if args.format == 'json':
        print(json.dumps([dict(zip(headers, r)) for r in rows], indent=2))
    elif args.format == 'csv':
        print(','.join(headers))
        for r in rows: print(','.join(r))
    else:
        if not rows:
            print("No data returned."); return
        widths = [max(len(h), max(len(str(r[i])) for r in rows)) for i, h in enumerate(headers)]
        sep = '+' + '+'.join('-'*(w+2) for w in widths) + '+'
        def fmt_row(r): return '|' + '|'.join(f' {str(v):<{widths[i]}} ' for i,v in enumerate(r)) + '|'
        print(sep); print(fmt_row(headers)); print(sep)
        for r in rows: print(fmt_row(r))
        print(sep)
        print(f"\nTotal rows in dataset: {resp.row_count}")

if __name__ == '__main__':
    main()
```

**Step 3 — Resolve the property ID from the env var, then run:**

```powershell
# Windows — resolve property ID from env var, then run
$propId = $env:GA_PROPERTY_ANGELTAROT
python "$env:TEMP\ga_query.py" `
  --property-id $propId `
  --dimensions pagePath `
  --metrics screenPageViews sessions `
  --start-date 7daysAgo --end-date today `
  --limit 10
```

```bash
# Mac/Linux
python /tmp/ga_query.py \
  --property-id $GA_PROPERTY_ANGELTAROT \
  --dimensions pagePath \
  --metrics screenPageViews sessions \
  --start-date 7daysAgo --end-date today \
  --limit 10
```

**Step 4 — Interpret results:**

After displaying the table, always include:
- **Headline number** — the single most relevant figure
- **Top performer** — call out the #1 row explicitly
- **Notable pattern** — anything surprising or concentrated
- **Suggested follow-up** — one natural next question

---

## Cross-Property Comparison

When the user asks to compare properties (e.g. "which of my sites got the most traffic last month?"), run the script once per property using the same dimensions/metrics/date range, then present a combined summary table with one row per property.

---

## Error Handling

| Error | Likely cause | Fix |
|-------|-------------|-----|
| `PermissionDenied` | Service account lacks access to that property | Grant Viewer role in GA4 Admin → Property Access Management |
| `NotFound` | Wrong property ID env var value | Check the env var value matches the GA4 Property ID |
| `ImportError: google.analytics` | Package not installed | `pip install google-analytics-data` |
| `FileNotFoundError` for credentials | Wrong path in GA_CREDENTIALS_PATH | Verify path to the JSON key file |

---

## Important Notes

- GA4 property IDs are **numeric only** — the env vars already store just the number
- Maximum 9 dimensions and 10 metrics per request
- Date ranges accept: `today`, `yesterday`, `NdaysAgo`, or `YYYY-MM-DD`
- `bounceRate` and `engagementRate` return 0–1 decimals → multiply by 100 for percentage display
- `averageSessionDuration` is in seconds → convert to `Xm Ys` for display
- `totalUsers` = unique users; `sessions` = visits (one user can have multiple sessions)
