---
title: HouseholdIncomePerformanceReportRequest Data Object - Reporting
ms.service: bing-ads
ms.subservice: reporting-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 11/13/2024
description: Defines a report request for campaign performance by estimated household income range.
---
# HouseholdIncomePerformanceReportRequest Data Object - Reporting
Use this report to compare campaign performance across estimated household income ranges. You can request metrics such as impressions, clicks, spend, and conversions for selected accounts or campaigns.

Household income is reported in estimated percentile ranges, not as exact dollar amounts or self-reported income. To include the range in the report, request the [HouseholdIncomeName](householdincomeperformancereportcolumn.md#householdincomename) column.

To request the report, pass this object to the [SubmitGenerateReport](submitgeneratereport.md) operation.

## Syntax

# [XML](#tab/xml)

```xml
<xs:complexType name="HouseholdIncomePerformanceReportRequest" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:complexContent mixed="false">
    <xs:extension base="tns:ReportRequest">
      <xs:sequence>
        <xs:element name="Aggregation" type="tns:ReportAggregation" />
        <xs:element name="Columns" nillable="true" type="tns:ArrayOfHouseholdIncomePerformanceReportColumn" />
        <xs:element minOccurs="0" name="Filter" nillable="true" type="tns:HouseholdIncomePerformanceReportFilter" />
        <xs:element name="Scope" nillable="true" type="tns:AccountThroughCampaignReportScope" />
        <xs:element name="Time" nillable="true" type="tns:ReportTime" />
      </xs:sequence>
    </xs:extension>
  </xs:complexContent>
</xs:complexType>
```

# [JSON](#tab/json)

```json
{
  "ExcludeColumnHeaders": "ValueHere",
  "ExcludeReportFooter": "ValueHere",
  "ExcludeReportHeader": "ValueHere",
  "Format": "ValueHere",
  "FormatVersion": "ValueHere",
  "ReportName": "ValueHere",
  "ReturnOnlyCompleteData": "ValueHere",
  "Type": "HouseholdIncomePerformanceReportRequest",
  "Aggregation": "ValueHere",
  "Columns": [
    "ValueHere"
  ],
  "Filter": {
    "AccountStatus": "ValueHere",
    "AdDistribution": "ValueHere",
    "CampaignStatus": "ValueHere"
  },
  "Scope": {
    "AccountIds": [
      "LongValueHere"
    ],
    "Campaigns": [
      {
        "AccountId": "LongValueHere",
        "CampaignId": "LongValueHere"
      }
    ]
  },
  "Time": {
    "CustomDateRangeEnd": {
      "Day": IntValueHere,
      "Month": IntValueHere,
      "Year": IntValueHere
    },
    "CustomDateRangeStart": {
      "Day": IntValueHere,
      "Month": IntValueHere,
      "Year": IntValueHere
    },
    "PredefinedTime": "ValueHere",
    "ReportTimeZone": "ValueHere"
  }
}
```

-----

## <a name="elements"></a>Elements

The [HouseholdIncomePerformanceReportRequest](householdincomeperformancereportrequest.md) object has the following elements: [Aggregation](#aggregation), [Columns](#columns), [Filter](#filter), [Scope](#scope), [Time](#time).

|Element|Description|Data Type|
|-----------|---------------|-------------|
|<a name="aggregation"></a>Aggregation|How to group the report data over time, such as by day or week or as a summary. For guidance on combining aggregation and date ranges, see [Aggregation and Time](../guides/reports.md#aggregation-time).|[ReportAggregation](reportaggregation.md)|
|<a name="columns"></a>Columns|The attributes and performance metrics to include in the report. The report returns the columns in the order you specify.|[HouseholdIncomePerformanceReportColumn](householdincomeperformancereportcolumn.md) array|
|<a name="filter"></a>Filter|Optional criteria for limiting the report by account status, ad distribution, or campaign status.|[HouseholdIncomePerformanceReportFilter](householdincomeperformancereportfilter.md)|
|<a name="scope"></a>Scope|The accounts or campaigns to include in the report.|[AccountThroughCampaignReportScope](accountthroughcampaignreportscope.md)|
|<a name="time"></a>Time|The date range for the report. Specify a custom date range or a predefined period such as *ThisWeek*.|[ReportTime](reporttime.md)|

The [HouseholdIncomePerformanceReportRequest](householdincomeperformancereportrequest.md) object has [Inherited Elements](#inheritedelements).

## <a name="inheritedelements"></a>Inherited Elements

### <a name="inheritedelementsreportrequest"></a>Inherited Elements from ReportRequest
The [HouseholdIncomePerformanceReportRequest](householdincomeperformancereportrequest.md) object derives from the [ReportRequest](reportrequest.md) object, and inherits the following elements: [ExcludeColumnHeaders](#excludecolumnheaders), [ExcludeReportFooter](#excludereportfooter), [ExcludeReportHeader](#excludereportheader), [Format](#format), [FormatVersion](#formatversion), [ReportName](#reportname), [ReturnOnlyCompleteData](#returnonlycompletedata). The descriptions below are specific to [HouseholdIncomePerformanceReportRequest](householdincomeperformancereportrequest.md), and might not apply to other objects that inherit the same elements from the [ReportRequest](reportrequest.md) object.  

|Element|Description|Data Type|
|-----------|---------------|-------------|
|<a name="excludecolumnheaders"></a>ExcludeColumnHeaders|Set to *true* to omit the column names from the downloaded report. The default is *false*.|**boolean**|
|<a name="excludereportfooter"></a>ExcludeReportFooter|Set to *true* to omit footer metadata from the downloaded report. The default is *false*.|**boolean**|
|<a name="excludereportheader"></a>ExcludeReportHeader|Set to *true* to omit header metadata, such as the report name, date range, and aggregation. The default is *false*.|**boolean**|
|<a name="format"></a>Format|The file format for the report. The default is *Csv*. Downloaded report files are ZIP compressed.|[ReportFormat](reportformat.md)|
|<a name="formatversion"></a>FormatVersion|The version of the format used for certain fields in the downloaded report. The default is *1.0*. Set to *2.0* for the latest format. For details, see [Report Format Version](../guides/reports.md#formatversion).|**string**|
|<a name="reportname"></a>ReportName|The name shown in the report header, up to 200 characters. If omitted, the service generates a name in the form *ReportType-ReportDateTime*.|**string**|
|<a name="returnonlycompletedata"></a>ReturnOnlyCompleteData|Set to *true* to require fully processed data for the requested aggregation, scope, and time. If the data isn't complete, the service returns error 2004. Don't set this property to *true* if the date range includes today. For details, see [ReportRequest](reportrequest.md#returnonlycompletedata).|**boolean**|

## Requirements
Service: [ReportingService.svc v13](https://reporting.api.bingads.microsoft.com/Api/Advertiser/Reporting/v13/ReportingService.svc)  
Namespace: https\://bingads.microsoft.com/Reporting/v13  

