# Google Analytics Plugin for Claude Cowork

Query any of your GA4 properties with natural language — no dashboards needed.

## Configured properties

| Property | Env Var |
|----------|---------|
| COD | `GA_PROPERTY_COD` |
| Angel Tarot | `GA_PROPERTY_ANGELTAROT` |
| Past Life | `GA_PROPERTY_PASTLIFE` |
| Amish | `GA_PROPERTY_AMISH` |
| Love Astro | `GA_PROPERTY_LOVEASTRO` |

## What you can ask

- "What were my top pages on Angel Tarot last week?"
- "Compare traffic across all my sites this month"
- "Show me conversions for Past Life in June"
- "Which property had the best engagement rate last 30 days?"
- "Desktop vs mobile breakdown for Love Astro"
- "Where is traffic coming from for Amish?"

## One-time setup

### 1. Install the Python dependency

```bash
pip install google-analytics-data
```

### 2. Create a Google Cloud service account

1. Go to [Google Cloud Console](https://console.cloud.google.com/) → IAM & Admin → Service Accounts
2. Create a new service account (e.g. `claude-analytics-reader`)
3. Click the account → Keys → Add Key → JSON → download the `.json` file
4. Save it somewhere permanent, e.g. `C:\Users\morit\.google\ga-credentials.json`

### 3. Grant the service account access to all 5 properties

Repeat for each GA4 property:
1. Open [Google Analytics](https://analytics.google.com/) → Admin → Property Access Management
2. Add the service account email with the **Viewer** role

### 4. Set environment variables

Add to your system environment variables (Windows: search "Edit environment variables"):

| Variable | Value |
|----------|-------|
| `GA_CREDENTIALS_PATH` | `C:\Users\morit\.google\ga-credentials.json` |
| `GA_PROPERTY_COD` | `387196238` |
| `GA_PROPERTY_ANGELTAROT` | `348415257` |
| `GA_PROPERTY_PASTLIFE` | `516288649` |
| `GA_PROPERTY_AMISH` | `437374323` |
| `GA_PROPERTY_LOVEASTRO` | `466648345` |

## That's it

Once the env vars are set, just ask Claude about any of your properties in plain language. If you don't mention which property, Claude will ask you to clarify.
