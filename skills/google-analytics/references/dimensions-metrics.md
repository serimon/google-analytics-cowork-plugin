# GA4 Dimensions & Metrics Reference

## Traffic & Acquisition Dimensions

| Dimension Name | Description |
|----------------|-------------|
| `sessionDefaultChannelGroup` | Channel grouping: Organic Search, Direct, Referral, Social, Email, Paid Search, etc. |
| `sessionSource` | Traffic source (e.g. google, facebook.com) |
| `sessionMedium` | Traffic medium (e.g. organic, cpc, referral) |
| `sessionCampaignName` | UTM campaign name |
| `firstUserMedium` | Medium of user's first session |
| `firstUserSource` | Source of user's first session |
| `firstUserCampaignName` | Campaign of user's first session |

## Content & Behavior Dimensions

| Dimension Name | Description |
|----------------|-------------|
| `pagePath` | URL path (e.g. /blog/post-1) |
| `pageTitle` | Page title |
| `landingPage` | First page of a session |
| `exitPage` | Last page of a session |
| `contentGroup` | Content grouping (if configured) |

## User Dimensions

| Dimension Name | Description |
|----------------|-------------|
| `newVsReturning` | `new` or `returning` |
| `userAgeBracket` | Age bracket (e.g. 18-24, 25-34) |
| `userGender` | `male` or `female` |
| `country` | Country of user |
| `region` | Region/state of user |
| `city` | City of user |
| `language` | Browser language |

## Technology Dimensions

| Dimension Name | Description |
|----------------|-------------|
| `deviceCategory` | `desktop`, `mobile`, or `tablet` |
| `operatingSystem` | Windows, macOS, Android, iOS, etc. |
| `browser` | Chrome, Safari, Firefox, etc. |
| `screenResolution` | Screen resolution (e.g. 1920x1080) |

## Time Dimensions

| Dimension Name | Description |
|----------------|-------------|
| `date` | Date in YYYYMMDD format |
| `week` | Week number |
| `month` | Month number (1-12) |
| `year` | Year |
| `dayOfWeek` | 0=Sunday through 6=Saturday |
| `hour` | Hour 0-23 |

## Event Dimensions

| Dimension Name | Description |
|----------------|-------------|
| `eventName` | Name of the GA4 event |
| `customEvent:parameter_name` | Custom event parameter value |

---

## Traffic & Session Metrics

| Metric Name | Description |
|-------------|-------------|
| `sessions` | Total number of sessions |
| `totalUsers` | Unique users |
| `newUsers` | First-time users |
| `activeUsers` | Users who engaged (not just bounced) |
| `screenPageViews` | Total page/screen views |
| `screenPageViewsPerSession` | Pages per session |
| `averageSessionDuration` | Avg session length in seconds |
| `bounceRate` | % sessions with no engagement (0-1 decimal) |
| `engagementRate` | % sessions that were engaged (0-1 decimal) |
| `engagedSessions` | Sessions with 10+ seconds engagement |
| `sessionsPerUser` | Average sessions per user |

## Event & Conversion Metrics

| Metric Name | Description |
|-------------|-------------|
| `eventCount` | Total events fired |
| `eventCountPerUser` | Events per user |
| `conversions` | Total conversions (all conversion events) |
| `sessionConversionRate` | Conversions per session (0-1 decimal) |
| `userConversionRate` | Conversions per user (0-1 decimal) |

## E-commerce Metrics

| Metric Name | Description |
|-------------|-------------|
| `totalRevenue` | Total revenue |
| `transactions` | Number of purchases |
| `ecommercePurchases` | Purchase events |
| `purchaseRevenue` | Revenue from purchases |
| `averagePurchaseRevenue` | Avg order value |
| `itemsViewed` | Product page views |
| `itemsAddedToCart` | Add to cart events |
| `cartToViewRate` | Add to cart / product views |
| `purchaseToViewRate` | Purchases / product views |

---

## Common Combinations

| Report Type | Dimensions | Metrics |
|-------------|------------|---------|
| Traffic overview | `date` | `sessions`, `totalUsers`, `screenPageViews`, `bounceRate` |
| Top pages | `pagePath` | `screenPageViews`, `sessions`, `averageSessionDuration` |
| Acquisition | `sessionDefaultChannelGroup` | `sessions`, `totalUsers`, `conversions` |
| Geo report | `country` | `sessions`, `totalUsers` |
| Device report | `deviceCategory` | `sessions`, `totalUsers`, `bounceRate` |
| Conversion funnel | `eventName` | `eventCount`, `conversions` |
| E-commerce | `pagePath` | `totalRevenue`, `transactions`, `averagePurchaseRevenue` |
| Landing pages | `landingPage` | `sessions`, `bounceRate`, `sessionConversionRate` |
| User behavior | `newVsReturning` | `sessions`, `engagementRate`, `conversions` |
