---
title: MCP Server Tools
ms.service: bing-ads
ms.subservice: guides-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 12/03/2026
description: Explore read-only Microsoft Advertising MCP tools for retrieving entities, creative asset performance, and account change history.
---
# Microsoft Advertising MCP Entity Tools

The Microsoft Advertising MCP server provides a set of read-only tools that enable AI agents and MCP clients to retrieve Microsoft Advertising data. Request and response models vary by tool, as described in this article.

## Overview

Entity tools retrieve Microsoft Advertising objects such as campaigns, ad groups, ads, keywords, asset groups, audiences, and accounts. Most entity tools support:

- Filtering
- Sorting
- Pagination
- Optional performance reporting
- Read-only access

The tools never modify account data. They only return information from Microsoft Advertising.

## Available Entity Tools

| Tool | Description |
|--------|-------------|
| GetAccounts | Retrieve advertiser accounts |
| GetCampaigns | Retrieve campaigns |
| GetAdGroups | Retrieve ad groups |
| GetAds | Retrieve ads |
| GetKeywords | Retrieve keywords |
| GetAssetGroups | Retrieve Performance Max asset groups |
| GetAssets | Retrieve reusable creative assets and usage context |
| GetPolicyReviews | Retrieve current policy review status and violation details for entities |
| GetAudienceAssociations | Retrieve audience targeting associations |
| GetTargetingCriteria | Retrieve targeting settings applied to campaigns and ad groups |
| GetUetTags | Retrieve UET tags |
| GetConversionGoals | Retrieve conversion goals |
| GetChangeHistory | Retrieve account change history |
| GetPerformanceTrend | Retrieve aggregated performance metrics over time |

---

## Shared request model

This request model applies to `GetCampaigns`, `GetAdGroups`, `GetAds`, `GetKeywords`, `GetAssetGroups`, `GetAssets`, `GetAudienceAssociations`, and `GetConversionGoals`. See each tool's section for its supported filters and additional parameters.

```json
{
  "request": {
    "CustomerId": 1234567,
    "AccountId": 7654321,
    "Filter": {},
    "Sorting": {},
    "PerformanceDateRange": {},
    "PageSize": 20
  }
}
```

### Request Properties

| Property | Description |
|-----------|-------------|
| CustomerId | Microsoft Advertising customer ID |
| AccountId | Microsoft Advertising account ID |
| Filter | Entity-specific filters |
| Sorting | Sort configuration |
| PerformanceDateRange | Enables performance metrics |
| PageSize | Number of results returned |

These tools require both `CustomerId` and `AccountId`.

---

## Shared response model

`GetAccounts`, `GetCampaigns`, `GetAdGroups`, `GetAds`, `GetKeywords`, `GetAssetGroups`, `GetAssets`, `GetAudienceAssociations`, `GetUetTags`, `GetConversionGoals`, and `GetChangeHistory` return the following response structure.

```json
{
  "Entities": [],
  "TotalCount": 0,
  "NextPageToken": null
}
```

### Response Properties

| Property | Description |
|-----------|-------------|
| Entities | Matching entities |
| TotalCount | Total matching records |
| NextPageToken | Token for retrieving the next page |

Use `NextPageToken` when additional pages are available.

---

## GetAccounts

Retrieves advertiser accounts.

Supports `Filter`, `Sorting`, `PerformanceDateRange`, and `PageSize`. `CustomerId` is optional and defaults to your current customer; `AccountId` isn't supported.

### When to use

- List accessible accounts
- Retrieve account numbers
- Retrieve billing information
- View account ownership details

### Returned Data

- Account ID
- Account Name
- Account Number
- Currency
- Billing Customer
- Parent Customer
- Owner

#### Example

```json
{
  "name": "get_accounts",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "Filter": {
        "Currency": {
          "IsEqualTo": "USD"
        }
      }
    }
  }
}
```

---

## GetCampaigns

Retrieves campaigns within an account.

### When to use

- List active campaigns
- Find campaigns by type
- Rank campaigns by spend or conversions
- Diagnose delivery issues

### Supported Filters

- Campaign ID
- Name
- Campaign Type
- Budget Amount
- Status
- Bidding Strategy
- Delivery Status
- Performance Metrics

#### Example

```json
{
  "name": "get_campaigns",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "Filter": {
        "Status": {
          "IsEqualToAny": ["Active"]
        }
      },
      "Sorting": {
        "SortBy": "Spend",
        "Descending": true
      },
      "PerformanceDateRange": {
        "Preset": "LastThirtyDays"
      }
    }
  }
}
```

#### Campaign Properties

Returned campaign data may include:

- Id
- Name
- DailyBudget
- BudgetType
- CampaignType
- Status
- DeliveryStatus
- BiddingScheme
- StartDate
- EndDate

---

## GetAdGroups

Retrieves ad groups.

### When to use

- List ad groups within a campaign
- Find active ad groups
- Compare ad-group performance
- Review bid settings

### Supported Filters

- Ad Group ID
- Campaign ID
- Name
- Campaign Name
- Status
- Campaign Type
- Performance Metrics

#### Example

```json
{
  "name": "get_ad_groups",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "Filter": {
        "CampaignId": {
          "IsEqualTo": 123456789
        }
      }
    }
  }
}
```

---

## GetAds

Retrieves ads across campaigns and ad groups.

### When to use

- Review ad creative
- Retrieve responsive search ads
- Find ads by type
- Audit ad status

### Supported Ad Types

| Ad Type |
|----------|
| Text |
| Product |
| AppInstall |
| DynamicSearch |
| ExpandedText |
| Hotel |
| ResponsiveSearch |
| ResponsiveAd |

### Supported Filters

- Ad ID
- Ad Type
- Campaign ID
- Campaign Name
- Ad Group ID
- Ad Group Name
- Status
- Performance Metrics

#### Example

```json
{
  "name": "get_ads",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "Filter": {
        "AdGroupId": {
          "IsEqualTo": 987654321
        }
      }
    }
  }
}
```

---

## GetKeywords

Retrieves keywords and keyword targeting settings.

### When to use

- Review keyword inventory
- Analyze keyword performance
- Retrieve bids
- Filter by match type

### Supported Match Types

| Match Type |
|------------|
| Exact |
| Phrase |
| Broad |
| AIOptimized |

### Supported Filters

- Keyword ID
- Keyword Text
- Match Type
- Campaign ID
- Campaign Name
- Ad Group ID
- Ad Group Name
- Status
- Performance Metrics

#### Example

```json
{
  "name": "get_keywords",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "Filter": {
        "MatchType": {
          "IsEqualToAny": [
            "Exact",
            "Phrase"
          ]
        }
      }
    }
  }
}
```

---

## GetAssetGroups

Retrieves Performance Max asset groups.

### When to use

- Review Performance Max assets
- Analyze creative assets
- Inspect search themes
- Review asset group delivery

### Required Parameters

`CampaignId` is required.

### Returned Data

- Headlines
- Long Headlines
- Descriptions
- Images
- Videos
- Search Themes
- Landing URLs
- Delivery Status

#### Example

```json
{
  "name": "get_asset_groups",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "CampaignId": 111222333,
      "Filter": {
        "Status": {
          "IsEqualToAny": ["Active"]
        }
      }
    }
  }
}
```

---

## GetAssets

Retrieves reusable creative assets and their performance for each association. If `PerformanceDateRange` is omitted, results default to the last 30 days.

### When to use

- Find text, image, and video assets
- Review asset usage and pinned-position counts
- Analyze performance within an account, campaign, or ad group

### Supported Asset Types

| Type |
|------|
| TextAsset |
| ImageAsset |
| VideoAsset |

### Supported Filters

- Asset ID
- Asset Text
- Performance Metrics

Revenue can be returned, but it can't be used for filtering or sorting. CPA and conversion rate aren't supported.

### Required Parameters

`CustomerId` and `AccountId` are required. `CampaignId` is optional. `AdGroupId` is optional and requires `CampaignId`. These IDs define the measurement scope; Performance Max asset group IDs aren't supported as an ad-group scope.

### Returned Data

- Asset ID and type, with text for text assets
- Image and video subtype, URL, crop, and thumbnail details where applicable
- Association type, usage counts, and pinned-position counts
- Performance metrics for each association usage, including revenue when available

Rows are returned per asset and association type, and each row's performance applies only to that usage. The same asset ID can appear more than once, and `TotalCount` counts rows rather than distinct assets. Don't add performance across rows that share an asset ID.

#### Example

```json
{
  "name": "get_assets",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "PerformanceDateRange": {
        "Preset": "LastThirtyDays"
      }
    }
  }
}
```

---

## GetPolicyReviews

Retrieves the current policy (editorial) review status and violation details for one account and one entity type.

### When to use

- Find disapproved ads or keywords that need policy attention
- Identify the text, image, or other component involved in an asset disapproval
- Check policy reasons, appeal eligibility, and whether an appeal is pending

### Supported entity types

Specify exactly one of `Ad`, `Keyword`, `TextAsset`, `ImageAsset`, `AssetGroup`, or `AdExtension`. To review several types, call the tool once per type.

### Parameters

| Parameter | Required | Description |
|-----------|----------|-------------|
| `CustomerId` | Yes | Microsoft Advertising customer ID |
| `AccountId` | Yes | Account to review |
| `EntityType` | Yes | One of the supported entity types listed above |
| `ReviewStatuses` | No | `Approved`, `Disapproved`, `Pending`, or `ApprovedLimited`. If omitted or empty, defaults to `Disapproved`, `Pending`, and `ApprovedLimited`. Asset groups reported as `Approved` can contain disapproved assets. Include `Approved` to return those groups, and query `TextAsset` or `ImageAsset` for individual asset violations. |
| `CampaignId` | No | Limit results to a campaign |
| `AdGroupId` | No | Limit results to an ad group |
| `EntityIds` | No | IDs matching the selected entity type |
| `PageSize` | No | Maximum number of items per page. Defaults to 20 and accepts 1 through 100. |

Text and image assets include links from ads and Performance Max asset groups. Specifying `AdGroupId` limits these results to assets linked to ads. `AssetGroup` doesn't support `AdGroupId`.

### Returned data

- Entity ID, type, display name, and campaign and ad group context
- Current review status
- Policy category, reason code, explanation, and affected component
- Offending term and publisher countries, when reported
- Appeal eligibility and submission state
- Parent entity and association details for asset links and ad extensions

For text and image assets, `EntityId=0` indicates a failed inventory lookup, not an asset match; `ParentEntityId` identifies the owning ad. For these error items, `ReviewStatus` is null and `Violations` is empty. This doesn't mean the asset passed review. Check each item's `Error`.

The response contains `Items`, `TotalCount` (which can be null), `NextPageToken`, and `IsScanComplete`.

#### Example

Find disapproved ads in an account:

```json
{
  "name": "get_policy_reviews",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "EntityType": "Ad",
      "ReviewStatuses": ["Disapproved"],
      "PageSize": 20
    },
    "nextPageToken": null
  }
}
```

---

## GetAudienceAssociations

Retrieves audience targeting associations.

### When to use

- Review audience targeting
- View audience bid adjustments
- Retrieve campaign audiences
- Retrieve ad-group audiences

### Supported Filters

- Audience ID
- Audience Name
- Audience Type
- Level
- Campaign ID
- Campaign Name
- Ad Group ID
- Ad Group Name
- Status
- Performance Metrics

#### Example

```json
{
  "name": "get_audience_associations",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "Filter": {
        "Level": {
          "IsEqualToAny": ["Campaign"]
        }
      }
    }
  }
}
```

---

## GetUetTags

Retrieves customer-level Universal Event Tracking (UET) tags used to measure conversions and build remarketing audiences.

### When to use

- Find UET tags by ID, name, or tracking status
- Review tag ownership, sharing, and usage
- Check optional recent activity to determine whether a tag is firing

### Supported filters

- `Id`
- `Name`
- `TrackingStatus`

### Required parameters

`CustomerId` and `AccountId` are required. UET tags belong to the customer, so results include all of the customer's UET tags regardless of `AccountId`.

This tool doesn't support `PerformanceDateRange` and doesn't return performance metrics.

Set `IncludeActivity` to `true` to include the events each tag received over the last 180 days. This window can't be changed. When `IncludeActivity` is `true`, each page returns at most 20 tags.

### Returned data

- UET tag details, including ID, name, description, tracking status, industry, and tracking code
- Microsoft Clarity status
- Owner, sharing, and usage details
- Recent tag activity when requested

#### Example

```json
{
  "name": "get_uet_tags",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "IncludeActivity": true,
      "Filter": {
        "TrackingStatus": {
          "IsEqualToAny": ["Active", "Inactive"]
        }
      },
      "PageSize": 20
    }
  }
}
```

---

## GetConversionGoals

Retrieves conversion goals that define the advertiser actions counted as conversions.

### When to use

- Find conversion goals by ID, name, UET tag ID, type, status, or tracking status
- Review goal settings, rules, and attached UET tags
- Analyze goal metrics for a specified account and date range

### Supported filters

- `Id`, `Name`, and `TagId`
- `Type`
- `Status`
- `TrackingStatus`
- Goal performance metrics

Goal metrics describe recorded conversions for each goal, not the ad delivery metrics returned by other performance tools. They don't report spend, clicks, or impressions.

### Required parameters

`CustomerId` and `AccountId` are required. Paused goals are included.

### Returned data

- Conversion goal settings, including ID, name, type, status, tracking status, tag ID, scope, count type, conversion windows, attribution, and revenue
- Goal rules for URL, duration, pages-viewed, event, app install, and app download goals
- Goal source
- Diagnostics that recommend a fix for a goal that isn't recording conversions, returned only when the request doesn't ask for metrics
- `GoalPerformanceData` when a date range, metric filter, or metric sort requests metrics

#### Example

```json
{
  "name": "get_conversion_goals",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "PerformanceDateRange": {
        "Preset": "LastThirtyDays"
      },
      "Filter": {
        "TagId": {
          "IsEqualTo": 11223344
        },
        "Status": {
          "IsEqualToAny": ["Active", "Paused"]
        }
      },
      "Sorting": {
        "SortBy": "Conversions",
        "Descending": true
      },
      "PageSize": 20
    }
  }
}
```

---

## GetChangeHistory

Retrieves change history for one account as paged rows, newest first. Each row represents one changed attribute, so one edit can produce several rows.

### When to use

- Review recent changes within an account or campaign
- Find who changed a budget, bid, or status
- Compare previous and new values, or find added and removed items

### Supported Filters

- `CampaignId`, `CampaignName`, `AdGroupId`, and `AdGroupName`
- `ChangedBy`, `EntityName`, and `EntityId`
- `ItemChanged`, `AttributeChanged`, and `HowChanged`
- `OldValue`, `NewValue`, `AdTitle`, `AdDescription`, `DisplayUrl`, and `Keyword`

Use the per-field `Filter` object, for example `CampaignId: { IsEqualTo: 9876543 }` or `ItemChanged: { IsEqualToAny: ["Ad group"] }`.

- ID and category fields support `IsEqualTo`, `IsNotEqualTo`, `IsEqualToAny`, and `IsNotEqualToAny`.
- `CampaignId`, `AdGroupId`, and `EntityId` also support `IsGreaterThan`, `IsGreaterThanOrEqualTo`, `IsLessThan`, and `IsLessThanOrEqualTo`, each with one threshold.
- Text fields also support `Contains`, `StartsWith`, and `EndsWith`.

IDs and thresholds are non-negative JSON integers. All predicates are AND-combined, including both bounds of a range such as `EntityId: { IsGreaterThan: 12345, IsLessThanOrEqualTo: 67890 }`. `IsEqualToAny` matches any listed value; `IsNotEqualToAny` excludes every listed value. Text equality is case-sensitive; other text predicates ignore case. `DateTime` and `ChangeSource` aren't filterable.

`ItemChanged` filters support only Account, Campaign, Ad group, Ad, and Keyword. AdGroup is also accepted for Ad group; matching is case-insensitive. Other returned categories, such as Asset Group or Responsive search ad, cannot be used as `ItemChanged` filter values. Use the returned property label for `AttributeChanged`, such as Pause status. `HowChanged` accepts Added, Removed, or Changed.

Rows without a campaign or ad group are filtered as if their `CampaignId` or `AdGroupId` were 0, so upper-bound or exclusion filters can include them. To exclude those rows, add `IsGreaterThan: 0` or `IsNotEqualTo: 0` on the same ID field.

### Required Parameters

`CustomerId` and `AccountId` are required. This tool uses `DateRange` instead of `PerformanceDateRange` and doesn't support `Sorting`.

`DateRange` defaults to the last 30 days. Specify either a `Preset`, such as `LastSevenDays`, or both inclusive `StartDate` and `EndDate` in YYYY-MM-DD format. Custom dates must fall entirely between 180 days before today and today in UTC; unavailable ranges are rejected, not clipped.

`ReportTimeZone` controls relative preset boundaries and defaults to `PacificTimeUSCanadaTijuana`. It doesn't change explicit custom dates or convert returned `DateTime` values, whose timezone is unspecified.

### Returned Data

- `DateTime`, `CampaignName`, and `AdGroupName`
- `ChangedBy` and `ChangeSource`
- `ItemChanged`, `EntityName`, and `EntityId`
- `AttributeChanged`, `HowChanged`, `OldValue`, and `NewValue`

`ChangedBy` can identify a user, application, or system actor. `ChangeSource` is a coarse tool or source category, not proof of a human actor. Previous values may be absent or blank.

The response contains `Entities`, `TotalCount`, and `NextPageToken`. `TotalCount` counts matching attribute-change rows, not distinct edits. `PageSize` defaults to 20 and accepts 10 through 100. To continue, resend the unchanged request with `nextPageToken` as a separate argument until `NextPageToken` is null. Paging is best-effort; don't use timestamps as unique identifiers or assume a stable order for rows with equal timestamps.

#### Example

```json
{
  "name": "get_change_history",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "DateRange": {
        "Preset": "LastSevenDays"
      },
      "Filter": {
        "CampaignId": {
          "IsEqualTo": 9876543
        },
        "ItemChanged": {
          "IsEqualToAny": ["Ad group"]
        }
      },
      "PageSize": 20
    }
  }
}
```

---

## GetPerformanceTrend

Retrieves performance metrics as time series. Each series represents one metric aggregated across all entities of the selected `Level` within the requested scope, not a separate series for each entity.

### When to use

- Chart daily, weekly, or monthly clicks, spend, conversions, and other metrics
- Identify when aggregate performance spiked or dropped, or review seasonality
- Compare a trend with an earlier period or view a daily moving-average curve

For period totals, KPI summaries, or lists and rankings of individual entities, use `GetAccounts`, `GetCampaigns`, `GetAdGroups`, `GetAds`, or `GetKeywords` instead. To compare totals, call the appropriate entity tool once per period. A trend can show when performance changed, but it can't identify which entities caused the change.

### Supported levels

`Level` defaults to `Campaign`. The supported levels and optional ID scopes are:

| Level | Scope |
|-------|-------|
| `Campaign`, `Image`, `PortfolioBidStrategy` | `AccountId` only; `CampaignId` and `AdGroupId` aren't supported |
| `AdGroup`, `AssetGroup`, `CampaignCriterion` | `AccountId`, optionally narrowed by `CampaignId` |
| `Ad`, `Keyword`, `ProductGroup`, `HotelListingGroup`, `DsaTarget`, `AdGroupCriterion`, `AudienceCriterion` | `AccountId`, optionally narrowed by `CampaignId`, or by `CampaignId` and `AdGroupId` together |
| `Account` | All accounts under `CustomerId`; omit `AccountId`, `CampaignId`, and `AdGroupId` |

Different levels can produce different totals because they aggregate different entity populations. Ad extensions and individual creative assets aren't supported.

### Supported filters

`Filter` is an optional expression string, not the per-field object used by entity tools. It restricts which entities are aggregated, not the time window. Use `StartDate` and `EndDate` to select the time window.

Describe status restrictions in plain language, such as "chart daily clicks for active keywords" or "show daily spend for paused campaigns." Supported statuses depend on the selected `Level`. The assistant uses the tool description to construct the filter; users don't need to provide an expression. MCP clients should refer to the tool description for the exact supported syntax.

### Required parameters

`CustomerId`, `StartDate`, and `EndDate` are required. `AccountId` is required for every level except `Account`, where it must be omitted. Dates are inclusive YYYY-MM-DD values, and `EndDate` must be on or after `StartDate`. Resolve relative requests such as "last 7 days" to explicit dates; `PerformanceDateRange` and its presets aren't supported.

`Granularity` accepts `Day` (default), `Hour`, `Week`, `Month`, or `Quarter`. `Hour` requires a single-day primary window and, if requested, a single-day comparison window. `Year` isn't supported.

### Metrics and comparison options

- `Metrics` defaults to `Clicks` and `Impressions`. Other choices include `Spend`, `ConversionsCredit`, `ClickThroughRate`, `AverageCostPerClick`, `AverageCostPerThousandImpressions`, `CPA`, `ClickConversionRate`, `Revenue`, `ReturnOnAdSpend`, and `AuctionWonPercent` (impression share). Use the metric names exposed by this tool, not reporting abbreviations such as CTR or ROAS.
- `ConversionsCredit` matches the Conversions value shown in Microsoft Advertising and entity-tool `PerformanceData`. `Conversions` counts whole conversions only and can differ. `CPA` and `ClickConversionRate` also use whole conversions.
- `AllMetrics=true` requests every supported metric and can't be combined with `Metrics` or `CustomColumnIds`. Prefer a short `Metrics` list to keep the response small.
- `CustomColumnIds` is supported only at `Level=Campaign`. Each successful column is returned as a series named `CustomColumn<id>`.
- Explicit `PhoneCalls` requests are supported only at `Level=Campaign` or `Level=PortfolioBidStrategy`. `AllMetrics` is exempt from this restriction. Other metrics not measured at the selected level can return zeros.
- `ComparisonPeriod` accepts `PreviousPeriod` (the equally long window ending before `StartDate`), `SamePeriodLastMonth`, or `SamePeriodLastYear`. The service derives the dates; month-end and leap-day endpoints are limited to valid calendar dates. For explicit comparison dates, provide both `ComparisonStartDate` and `ComparisonEndDate` instead, with the end on or after the start. Don't combine the two comparison modes.
- Comparisons aren't supported for `ProductGroup` or `HotelListingGroup`. Request each window separately at those levels.
- `MovingAverage=true` adds a computed curve alongside the raw points. It defaults to `false`, requires `Granularity=Day`, and can't be combined with any comparison window.

### Returned data

- `Series`, with one entry per returned metric identified by `MetricName`
- `DataPoints` containing `DateTime` and `Value`, oldest first, for each time bucket
- `ComparisonDataPoints` when a comparison is requested, otherwise null
- `MovingAverageDataPoints` when moving-average mode is requested, otherwise null; `DataPoints` remains the raw curve
- `Level`, `Granularity`, `DateRange`, the resolved `ComparisonDateRange` (or null), and `MovingAverage`
- `CustomColumnErrors`, with `Id` and `ErrorCode` for each failed column; failed column series are absent, while other series remain usable

Identify each series by `MetricName`; requested metrics can be absent. Primary and comparison series are independently dated and can have different bucket counts. Use `DateTime`, the resolved date ranges, and `Granularity` to establish corresponding periods, not array indexes or padded buckets.

`DateTime` is a bucket label without a UTC offset, in the account's reporting time zone. A zero value is preserved; null means no value was reported for that bucket. Recent buckets can still be incomplete because reporting data arrives with a delay, so a trailing zero isn't proof of a performance drop.

This tool doesn't return entity rows or paging tokens and doesn't support `Sorting` or `PageSize`. Narrow the date range, request fewer metrics, or use coarser `Granularity` if a query is too large or times out.

#### Example

```json
{
  "name": "get_performance_trend",
  "arguments": {
    "request": {
      "CustomerId": 1234567,
      "AccountId": 7654321,
      "Level": "Campaign",
      "StartDate": "2026-09-01",
      "EndDate": "2026-09-07",
      "Granularity": "Day",
      "Metrics": ["Spend", "ConversionsCredit"],
      "ComparisonPeriod": "PreviousPeriod"
    }
  }
}
```

---

## Performance Metrics

The `PerformanceDateRange` model and presets below apply to entity tools that support performance reporting. `GetPolicyReviews` returns current policy state, not performance metrics. `GetPerformanceTrend` always returns time-series metrics for explicit `StartDate` and `EndDate` values and doesn't accept these presets. See its section for metric selection and naming.

For most entity tools, performance metrics are returned only when a `PerformanceDateRange` is provided. `GetAssets` defaults to the last 30 days when this property is omitted; its metric limitations are described above. `GetChangeHistory` returns change records, not performance metrics.

### Supported Metrics

- Spend
- Impressions
- Clicks
- ClickThroughRate
- AverageCostPerClick
- AverageCostPerThousandImpressions
- Conversions
- ClickConversionRate
- Revenue
- ReturnOnAdSpend
- TopImpressionRate
- AbsoluteTopImpressionRate
- CPA
- CostPerInstall

### Date Range Presets

```json
{
  "Preset": "LastThirtyDays"
}
```

Supported presets:

- Today
- Yesterday
- LastSevenDays
- LastFourteenDays
- LastThirtyDays
- ThisMonth
- LastMonth
- ThisWeekFromMon
- LastWeekStartingMon

---

## Filtering

The per-field filters below apply to entity tools and `GetChangeHistory`. `GetPolicyReviews` instead uses its direct request properties, including `ReviewStatuses` and `EntityIds`. `GetPerformanceTrend` accepts a single filter expression string as described in its section.

### String Filters

```json
{
  "Contains": "Brand"
}
```

Supported operators:

- IsEqualTo
- IsNotEqualTo
- Contains
- StartsWith

### Number Filters

```json
{
  "IsGreaterThan": 100
}
```

Supported operators:

- IsEqualTo
- IsNotEqualTo
- IsGreaterThan
- IsGreaterThanOrEqualTo
- IsLessThan
- IsLessThanOrEqualTo
- IsEqualToAny

### Enum Filters

```json
{
  "IsEqualToAny": [
    "Active",
    "Paused"
  ]
}
```

Supported operators:

- IsEqualTo
- IsEqualToAny

---

## Sorting

For tools that support sorting, sort results using an entity field or a performance metric. `GetPolicyReviews` doesn't support `Sorting`.

```json
{
  "Sorting": {
    "SortBy": "Spend",
    "Descending": true
  }
}
```

---

## Pagination

Entity tools, `GetChangeHistory`, and `GetPolicyReviews` support paging. `GetPerformanceTrend` returns time series without pagination; don't send `PageSize` or `nextPageToken` to that tool.

### Request

```json
{
  "request": {
    "PageSize": 100
  }
}
```

### Response

```json
{
  "NextPageToken": "..."
}
```

Pass the returned `NextPageToken` into the next request to retrieve additional records.

For `GetPolicyReviews`, an empty `Items` page with `IsScanComplete=false` means the scan is still in progress. Resend the unchanged `request` with the token as the separate `nextPageToken` argument until `IsScanComplete=true` and `NextPageToken` is null.

---

## Next Steps

Use MCP tools to retrieve Microsoft Advertising account structure, campaign hierarchy, performance metrics, creatives, keywords, audiences, Performance Max assets, conversion tracking setup, policy reviews, change history, and performance trends. Use the request and response model described for each tool.
