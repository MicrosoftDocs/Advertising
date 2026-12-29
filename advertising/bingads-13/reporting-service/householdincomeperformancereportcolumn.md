---
title: HouseholdIncomePerformanceReportColumn Value Set - Reporting
ms.service: bing-ads
ms.subservice: reporting-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 11/13/2024
description: Defines the attributes and performance metrics for the household income performance report.
---
# HouseholdIncomePerformanceReportColumn Value Set - Reporting
Defines the attributes and performance metrics you can include in the [HouseholdIncomePerformanceReportRequest](householdincomeperformancereportrequest.md). Include [HouseholdIncomeName](#householdincomename) to compare campaign performance by estimated household income range.

## Syntax
```xml
<xs:simpleType name="HouseholdIncomePerformanceReportColumn" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:restriction base="xs:string">
    <xs:enumeration value="AccountName" />
    <xs:enumeration value="AccountNumber" />
    <xs:enumeration value="AccountId" />
    <xs:enumeration value="TimePeriod" />
    <xs:enumeration value="CampaignName" />
    <xs:enumeration value="CampaignId" />
    <xs:enumeration value="AdDistribution" />
    <xs:enumeration value="HouseholdIncomeId" />
    <xs:enumeration value="HouseholdIncomeName" />
    <xs:enumeration value="Impressions" />
    <xs:enumeration value="Clicks" />
    <xs:enumeration value="Ctr" />
    <xs:enumeration value="AverageCpc" />
    <xs:enumeration value="AverageCpm" />
    <xs:enumeration value="Spend" />
    <xs:enumeration value="Conversions" />
    <xs:enumeration value="ConversionRate" />
    <xs:enumeration value="CostPerConversion" />
    <xs:enumeration value="Revenue" />
    <xs:enumeration value="ReturnOnAdSpend" />
    <xs:enumeration value="RevenuePerConversion" />
    <xs:enumeration value="AccountStatus" />
    <xs:enumeration value="CampaignStatus" />
    <xs:enumeration value="BaseCampaignId" />
    <xs:enumeration value="AllConversions" />
    <xs:enumeration value="AllRevenue" />
    <xs:enumeration value="AllConversionRate" />
    <xs:enumeration value="AllCostPerConversion" />
    <xs:enumeration value="AllReturnOnAdSpend" />
    <xs:enumeration value="AllRevenuePerConversion" />
    <xs:enumeration value="ViewThroughConversions" />
    <xs:enumeration value="ViewThroughConversionRate" />
    <xs:enumeration value="ViewThroughCostPerConversion" />
    <xs:enumeration value="ViewThroughReturnOnAdSpend" />
    <xs:enumeration value="Goal" />
    <xs:enumeration value="GoalType" />
    <xs:enumeration value="AbsoluteTopImpressionRatePercent" />
    <xs:enumeration value="TopImpressionRatePercent" />
    <xs:enumeration value="ConversionsQualified" />
    <xs:enumeration value="AllConversionsQualified" />
    <xs:enumeration value="ViewThroughConversionsQualified" />
    <xs:enumeration value="ViewThroughRevenue" />
    <xs:enumeration value="VideoViews" />
    <xs:enumeration value="ViewThroughRate" />
    <xs:enumeration value="AverageCPV" />
    <xs:enumeration value="VideoViewsAt25Percent" />
    <xs:enumeration value="VideoViewsAt50Percent" />
    <xs:enumeration value="VideoViewsAt75Percent" />
    <xs:enumeration value="CompletedVideoViews" />
    <xs:enumeration value="VideoCompletionRate" />
    <xs:enumeration value="TotalWatchTimeInMS" />
    <xs:enumeration value="AverageWatchTimePerVideoView" />
    <xs:enumeration value="AverageWatchTimePerImpression" />
    <xs:enumeration value="CampaignType" />
    <xs:enumeration value="MarketingObjective" />
    <xs:enumeration value="Channel" />
    <xs:enumeration value="SubChannel" />
    <xs:enumeration value="UniqueReach" />
  </xs:restriction>
</xs:simpleType>
```

## <a name="values"></a>Values

The [HouseholdIncomePerformanceReportColumn](householdincomeperformancereportcolumn.md) value set has the following values: [AbsoluteTopImpressionRatePercent](#absolutetopimpressionratepercent), [AccountId](#accountid), [AccountName](#accountname), [AccountNumber](#accountnumber), [AccountStatus](#accountstatus), [AdDistribution](#addistribution), [AllConversionRate](#allconversionrate), [AllConversions](#allconversions), [AllConversionsQualified](#allconversionsqualified), [AllCostPerConversion](#allcostperconversion), [AllReturnOnAdSpend](#allreturnonadspend), [AllRevenue](#allrevenue), [AllRevenuePerConversion](#allrevenueperconversion), [AverageCpc](#averagecpc), [AverageCpm](#averagecpm), [AverageCPV](#averagecpv), [AverageWatchTimePerImpression](#averagewatchtimeperimpression), [AverageWatchTimePerVideoView](#averagewatchtimepervideoview), [BaseCampaignId](#basecampaignid), [CampaignId](#campaignid), [CampaignName](#campaignname), [CampaignStatus](#campaignstatus), [CampaignType](#campaigntype), [Channel](#channel), [Clicks](#clicks), [CompletedVideoViews](#completedvideoviews), [ConversionRate](#conversionrate), [Conversions](#conversions), [ConversionsQualified](#conversionsqualified), [CostPerConversion](#costperconversion), [Ctr](#ctr), [Goal](#goal), [GoalType](#goaltype), [HouseholdIncomeId](#householdincomeid), [HouseholdIncomeName](#householdincomename), [Impressions](#impressions), [MarketingObjective](#marketingobjective), [ReturnOnAdSpend](#returnonadspend), [Revenue](#revenue), [RevenuePerConversion](#revenueperconversion), [Spend](#spend), [SubChannel](#subchannel), [TimePeriod](#timeperiod), [TopImpressionRatePercent](#topimpressionratepercent), [TotalWatchTimeInMS](#totalwatchtimeinms), [UniqueReach](#uniquereach), [VideoCompletionRate](#videocompletionrate), [VideoViews](#videoviews), [VideoViewsAt25Percent](#videoviewsat25percent), [VideoViewsAt50Percent](#videoviewsat50percent), [VideoViewsAt75Percent](#videoviewsat75percent), [ViewThroughConversionRate](#viewthroughconversionrate), [ViewThroughConversions](#viewthroughconversions), [ViewThroughConversionsQualified](#viewthroughconversionsqualified), [ViewThroughCostPerConversion](#viewthroughcostperconversion), [ViewThroughRate](#viewthroughrate), [ViewThroughReturnOnAdSpend](#viewthroughreturnonadspend), [ViewThroughRevenue](#viewthroughrevenue).

|Value|Description|
|-----------|---------------|
|<a name="absolutetopimpressionratepercent"></a>AbsoluteTopImpressionRatePercent|The percentage of your impressions that appeared in the first ad position above organic search results.|
|<a name="accountid"></a>AccountId|The identifier Microsoft Advertising assigns to the account.|
|<a name="accountname"></a>AccountName|The account name.|
|<a name="accountnumber"></a>AccountNumber|The account number Microsoft Advertising assigns to the account.|
|<a name="accountstatus"></a>AccountStatus|The account status.|
|<a name="addistribution"></a>AdDistribution|The ad distribution type, such as search.|
|<a name="allconversionrate"></a>AllConversionRate|The percentage of clicks that resulted in a conversion, including goals excluded from bidding.|
|<a name="allconversions"></a>AllConversions|Deprecated. Use [AllConversionsQualified](#allconversionsqualified) for conversions across all goals.|
|<a name="allconversionsqualified"></a>AllConversionsQualified|The number of conversions across all goals, including goals excluded from bidding. The value can include fractional conversion credit.|
|<a name="allcostperconversion"></a>AllCostPerConversion|Spend divided by the number of conversions across all goals, including goals excluded from bidding.|
|<a name="allreturnonadspend"></a>AllReturnOnAdSpend|Revenue from all conversion goals divided by spend.|
|<a name="allrevenue"></a>AllRevenue|The revenue reported for all conversion goals, including goals excluded from bidding.|
|<a name="allrevenueperconversion"></a>AllRevenuePerConversion|Revenue divided by the number of conversions across all goals, including goals excluded from bidding.|
|<a name="averagecpc"></a>AverageCpc|The average cost per click: spend divided by clicks.|
|<a name="averagecpm"></a>AverageCpm|The average cost per thousand impressions.|
|<a name="averagecpv"></a>AverageCPV|The average cost per video view: spend divided by video views.|
|<a name="averagewatchtimeperimpression"></a>AverageWatchTimePerImpression|Total video watch time in milliseconds divided by impressions.|
|<a name="averagewatchtimepervideoview"></a>AverageWatchTimePerVideoView|Total video watch time in milliseconds divided by video views.|
|<a name="basecampaignid"></a>BaseCampaignId|The identifier of the base campaign. For a campaign that isn't an experiment, it matches [CampaignId](#campaignid).|
|<a name="campaignid"></a>CampaignId|The identifier Microsoft Advertising assigns to the campaign.|
|<a name="campaignname"></a>CampaignName|The campaign name.|
|<a name="campaignstatus"></a>CampaignStatus|The campaign status.|
|<a name="campaigntype"></a>CampaignType|The campaign type.|
|<a name="channel"></a>Channel|The campaign's ad delivery channel.|
|<a name="clicks"></a>Clicks|The number of times users clicked the ad.|
|<a name="completedvideoviews"></a>CompletedVideoViews|The number of times viewers watched the entire video.|
|<a name="conversionrate"></a>ConversionRate|The percentage of clicks that resulted in a conversion, excluding goals excluded from bidding.|
|<a name="conversions"></a>Conversions|Deprecated. Use [ConversionsQualified](#conversionsqualified) for conversions from goals included in bidding.|
|<a name="conversionsqualified"></a>ConversionsQualified|The number of conversions from goals included in bidding. The value can include fractional conversion credit.|
|<a name="costperconversion"></a>CostPerConversion|Spend divided by the number of conversions from goals included in bidding.|
|<a name="ctr"></a>Ctr|The click-through rate: clicks divided by impressions, expressed as a percentage.|
|<a name="goal"></a>Goal|The name of the conversion goal.|
|<a name="goaltype"></a>GoalType|The type of conversion goal, such as an event or an app install.|
|<a name="householdincomeid"></a>HouseholdIncomeId|The identifier of the estimated household income range shown in [HouseholdIncomeName](#householdincomename).|
|<a name="householdincomename"></a>HouseholdIncomeName|The label for the estimated household income range: Top 10%, 11-20%, 21-30%, 31-40%, 41-50%, or Lower 50%. *Unknown* means an income range couldn't be assigned. These ranges are estimates, not actual household income amounts.|
|<a name="impressions"></a>Impressions|The number of times the ad was shown.|
|<a name="marketingobjective"></a>MarketingObjective|The campaign objective, such as brand awareness, sales, or leads.|
|<a name="returnonadspend"></a>ReturnOnAdSpend|Revenue from conversion goals included in bidding divided by spend.|
|<a name="revenue"></a>Revenue|The revenue reported for conversion goals included in bidding.|
|<a name="revenueperconversion"></a>RevenuePerConversion|Revenue divided by the number of conversions from goals included in bidding.|
|<a name="spend"></a>Spend|The total advertising cost.|
|<a name="subchannel"></a>SubChannel|The more specific ad delivery category within the channel.|
|<a name="timeperiod"></a>TimePeriod|The time period represented by the row. Its format depends on the report aggregation. For details, see [Time Period Column](../guides/reports.md#timeperiod).|
|<a name="topimpressionratepercent"></a>TopImpressionRatePercent|The percentage of your impressions that appeared above organic search results.|
|<a name="totalwatchtimeinms"></a>TotalWatchTimeInMS|The total time viewers spent watching the video, in milliseconds.|
|<a name="uniquereach"></a>UniqueReach|The number of distinct people who saw the ad.|
|<a name="videocompletionrate"></a>VideoCompletionRate|Completed video views divided by impressions, expressed as a percentage.|
|<a name="videoviews"></a>VideoViews|The number of times the video played for at least two continuous seconds with more than 50% in view.|
|<a name="videoviewsat25percent"></a>VideoViewsAt25Percent|The number of times viewers watched at least 25% of the video.|
|<a name="videoviewsat50percent"></a>VideoViewsAt50Percent|The number of times viewers watched at least 50% of the video.|
|<a name="videoviewsat75percent"></a>VideoViewsAt75Percent|The number of times viewers watched at least 75% of the video.|
|<a name="viewthroughconversionrate"></a>ViewThroughConversionRate|The rate at which ad impressions led to conversions without an associated ad click.|
|<a name="viewthroughconversions"></a>ViewThroughConversions|Deprecated. Use [ViewThroughConversionsQualified](#viewthroughconversionsqualified) for conversions attributed to an ad impression without an associated click.|
|<a name="viewthroughconversionsqualified"></a>ViewThroughConversionsQualified|The number of conversions attributed to an ad impression without an associated click within the conversion window. The value can include fractional conversion credit.|
|<a name="viewthroughcostperconversion"></a>ViewThroughCostPerConversion|The average cost per view-through conversion.|
|<a name="viewthroughrate"></a>ViewThroughRate|Video views divided by impressions.|
|<a name="viewthroughreturnonadspend"></a>ViewThroughReturnOnAdSpend|Revenue attributed to view-through conversions divided by spend.|
|<a name="viewthroughrevenue"></a>ViewThroughRevenue|The revenue reported for view-through conversions.|

## Requirements
Service: [ReportingService.svc v13](https://reporting.api.bingads.microsoft.com/Api/Advertiser/Reporting/v13/ReportingService.svc)  
Namespace: https\://bingads.microsoft.com/Reporting/v13  

## Used By
[HouseholdIncomePerformanceReportRequest](householdincomeperformancereportrequest.md)  
