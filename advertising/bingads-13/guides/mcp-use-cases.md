---
title: MCP Server Use Cases
ms.service: bing-ads
ms.subservice: guides-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 12/03/2026
description: Use natural language with the Microsoft Advertising MCP Server to analyze performance, review creative assets, and explore account change history.
---
# Microsoft Advertising MCP Server Use Cases

The Microsoft Advertising MCP Server enables AI assistants and applications to access Microsoft Advertising account data using natural language. Users can retrieve performance insights, investigate campaigns, review available ad assets and creative content, compare reported asset performance, review change history, analyze audience and keyword data, identify anomalies, and generate exportable outputs without manually creating reports.

## Supported Scenarios

The MCP Server supports:

- Reporting and campaign insights, including performance totals, entity rankings, and time-series trend analysis
- Campaign, ad group, asset group, ad, keyword, and audience analysis
- Entity discovery and lookup
- Asset inventory and reported performance for headlines, descriptions, images, and videos
- Exportable reporting outputs
- Anomaly and threshold detection, delivery diagnostics, and investigation of spend and conversion changes
- Change history
- Cross-platform comparison between Microsoft Advertising and Google Ads, with integrations for both platforms
- Audience associations and targeting configuration, including configured languages
- Conversion goals, recorded conversions and revenue, Universal Event Tracking (UET) tag tracking statuses, and available tag activity
- Current editorial review statuses and policy reasons for ads and keywords

---

## Reporting and Campaign Insights

Use natural language prompts to analyze advertising performance across your account.

### Account Performance Summaries

Generate KPI summaries across all active campaigns for a selected time range.

#### Supported metrics

- Impressions
- Clicks
- Click-through rate (CTR)
- Conversions
- Cost per acquisition (CPA)
- Return on ad spend (ROAS)
- Spend

#### Example prompts

```text
Give me a performance summary for the account for the last 7 days.

How did performance compare this week versus last week?

Summarize all active campaigns for last month and identify the strongest and weakest performers.
```

---

### Campaign Analysis

Analyze a specific campaign and identify factors affecting performance.

#### Example prompts

```text
Break down the "Summer Sale" campaign for the first half of the month.

Show which ad groups are reducing performance in the "Brand Search" campaign.

How has "General Cord Reels" changed over the last 30 days compared to the previous period?
```

---

### Ad Group and Asset Group Reporting

Compare ad groups and asset groups using performance metrics.

#### Example prompts

```text
Compare ad groups in my "Brand Search" campaign by CTR and CPA.

Which asset groups in my shopping campaign are performing best this month?

List ad groups with zero conversions and more than $50 in spend.
```

---

### Ad Performance Analysis

Review ad performance and identify top-performing and underperforming ads.

#### Example prompts

```text
Rank ads in the "Shoes - Exact" ad group by conversions.

Which responsive search ads are performing best?

Show the best and worst ads by CTR for last week.
```

---

### Keyword Analysis

Analyze keyword effectiveness across accounts, campaigns, and ad groups.

### Example prompts

```text
Show the top 20 keywords by spend in "Brand Search" this month.

Identify keywords with spend but no conversions in the last 30 days.

Compare exact and phrase match keyword performance.
```

---

### Audience Analysis

Evaluate performance by audience segment, demographic group, or geographic location.

### Example prompts

```text
Break down account performance by audience over the last 30 days.

Which audience segments are underperforming?

Which locations generate the most conversions?
```

---

### Entity Lookup and Filtering

Retrieve lists of entities based on attributes or performance thresholds.

#### Supported entities

- Campaigns
- Ad groups
- Ads
- Keywords
- Audiences
- Assets

#### Example prompts

```text
Show all active Performance Max campaigns.

List paused ad groups.

Which campaigns have a daily budget greater than $500?
```

---

### Assets

Review available headlines, descriptions, images, and videos. Check editorial status and pinned positions where available.

#### Example prompts

```text
Show the image and video assets in the active asset groups of my "PMax - Shopping US" Performance Max campaign, with each asset group's name and editorial status.

Which active asset groups in my "PMax - Shopping US" Performance Max campaign contain disapproved image or video assets? Show the affected assets and their editorial status.

Show the headlines and descriptions in my "Holiday Promotion Search" responsive search ads, with their editorial status and pinned positions.
```

---

### Asset Performance

Compare reported performance for headlines, descriptions, images, and videos over a selected period.

#### Example prompts

```text
Which headline and description assets in my "Holiday Promotion Search" campaign have the most reported clicks this month? Rank headlines and descriptions separately.

Rank image assets in the "PMax - Shopping US" campaign by reported conversions last month.

Which video assets received impressions but no clicks in the last seven days?
```

---

### Exportable Outputs

Generate reports in formats appropriate for analysis, dashboards, and presentations.

#### Supported output formats

- Structured tables
- Excel-ready datasets
- Power BI-ready datasets
- Executive summaries
- Presentation talking points

#### Example prompts

```text
Generate a Power BI-ready table for this month's account summary.

Create an Excel export containing impressions, clicks, spend, and ROAS.

Summarize quarter-to-date performance as presentation talking points.
```

---

### Anomaly Detection

Identify significant performance changes and determine which entities contributed to them.

#### Example prompts

```text
Did account spend change significantly yesterday?

Flag campaigns with conversions down more than 30%.

Show impression trends and identify anomalies.
```

---

## Change History

Ask about changes to a specific campaign or keyword, budget or bid changes, or changes made on a particular date. See what changed, when it changed, and who made the change. Newly added items have no previous value. Change history is available for the last 180 days.

### Example prompts

```text
What changed within the "Summer Sale" campaign in the last seven days, and who made each change?

Show budget and bid changes across my account this month, including previous and new values where available.

Who paused the "Holiday Promotion Search" campaign itself, and when, within the available change history?
```

---

## Cross-Platform Comparison

> [!IMPORTANT]
> Cross-platform comparison scenarios require integrations with both Microsoft Advertising and Google Ads.

Compare account structure, settings, performance, keywords, audiences, and asset groups across platforms.

---

### Account Structure Comparison

Compare campaign and entity coverage between platforms.

#### Example prompts

```text
Compare campaign, ad group, keyword, and audience coverage between Google and Microsoft.

Which campaigns exist in Google Ads but not Microsoft Advertising?

Generate a side-by-side account structure summary.
```

---

### Campaign Settings Comparison

Compare configuration settings for equivalent campaigns.

#### Settings that can be compared

- Bidding strategy
- Budget
- Network targeting
- Geographic targeting
- Language targeting
- Campaign status

#### Example prompts

```text
Compare bidding strategies and budgets for "Brand Search".

Show differences in campaign settings between platforms.

Compare network, geography, and language settings.
```

---

### Performance Comparison

Compare performance metrics across equivalent campaigns or entities.

#### Example prompts

```text
Compare conversions and ROAS for "Brand Search" this month.

Which platform delivers a lower CPA?

Show CTR and CPA side by side for the last 30 days.
```

---

### Keyword Comparison

Compare keyword coverage and match types between platforms.

### Example prompts

```text
Compare keywords and match types for "Brand Search".

Which keywords exist in Google Ads but not Microsoft Advertising?

Show match-type differences for equivalent keywords.
```

---

### Asset Group Comparison

Compare Performance Max and Shopping asset groups across platforms.

### Example prompts

```text
Compare Performance Max asset groups across platforms.

Which asset groups exist in Google Ads but not Microsoft Advertising?

Show a side-by-side asset group comparison.
```

---

### Audience Comparison

Compare audiences and audience assignments across platforms.

### Example prompts

```text
Compare audiences across platforms.

Which audiences exist in Google Ads but not Microsoft Advertising?

Show audience associations for the Retargeting campaign.
```

---

## Delivery and performance diagnostics

Identify spend changes, flag campaigns with falling conversions, and investigate impression trends using performance data.

### Example prompts

```text
Did this account's spend change significantly yesterday compared with the day before?

Show daily spend for this account over the last 30 completed days and highlight unusual spikes or drops.

Find the campaign with the largest conversion drop between September 14-20 and September 21-27, 2026, then show which of its ad groups contributed most to the drop.
```

---

## Performance reporting and trend analysis

Retrieve performance totals, rank entities, and show performance over time. Period totals come from entity tools; time series come from the performance-trend tool.

### Example prompts

```text
Which five campaigns spent the most during September 21-27, 2026?

Show clicks, CTR, and conversions for each ad group in "Summer Sale" during September 21-27, 2026.

Show the top 10 keywords by spend in "Back to School" for September 2026.
```

---

## Audience and targeting configuration

Review configured targeting and audience associations. This read-only scenario shows configured settings and associations, not audience performance or reach forecasts, and doesn't change targeting.

### Example prompts

```text
Show the campaign-level audience associations for my "Holiday Promotion" campaign.

Which languages are configured for "Brand Search"?
```

---

## Conversion entities and tracking diagnostics

Inspect supported goals, recorded conversions, and UET tags. Goal performance is scoped to the account; UET tags are scoped to the customer. Tag activity is retrieved separately for a fixed 180-day window.

### Example prompts

```text
How many conversions and how much revenue were recorded for my "Purchases" goal in this account during September 21-27, 2026?

List this customer's UET tags and their tracking statuses.

For my "Form submissions" goal with no conversions recorded last week, show its goal settings and check whether its linked UET tag received events during the available 180-day window.
```

---

## Editorial and policy review entities

Review current statuses and policy reasons for a specified entity type. This read-only scenario doesn't provide review history, submit appeals, or edit creative content.

### Example prompts

```text
Which ads in "Winter Sale" are still pending review?

Which keywords in "Winter Sale" are disapproved?

For disapproved ads in "Winter Sale", show the affected ad text or URL alongside the reported policy reason.
```

---

## Next Steps

These examples are intended as starting points. You can refine prompts by specifying:

- Time ranges
- Campaigns
- Ad groups
- Performance metrics
- Audience segments
- Geographic dimensions
- Output formats

The MCP Server supports iterative exploration using natural language queries against connected advertising account data.
