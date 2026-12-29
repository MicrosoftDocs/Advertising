---
title: HouseholdIncomePerformanceReportFilter Data Object - Reporting
ms.service: bing-ads
ms.subservice: reporting-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 11/13/2024
description: Defines filters for the household income performance report.
---
# HouseholdIncomePerformanceReportFilter Data Object - Reporting
Filters household income performance data by account status, ad distribution, or campaign status.

## Syntax

# [XML](#tab/xml)

```xml
<xs:complexType name="HouseholdIncomePerformanceReportFilter" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:sequence>
    <xs:element minOccurs="0" name="AccountStatus" nillable="true" type="tns:AccountStatusReportFilter" />
    <xs:element minOccurs="0" name="AdDistribution" nillable="true" type="tns:AdDistributionReportFilter" />
    <xs:element minOccurs="0" name="CampaignStatus" nillable="true" type="tns:CampaignStatusReportFilter" />
  </xs:sequence>
</xs:complexType>
```

# [JSON](#tab/json)

```json
{
  "AccountStatus": "ValueHere",
  "AdDistribution": "ValueHere",
  "CampaignStatus": "ValueHere"
}
```

-----

## <a name="elements"></a>Elements

The [HouseholdIncomePerformanceReportFilter](householdincomeperformancereportfilter.md) object has the following elements: [AccountStatus](#accountstatus), [AdDistribution](#addistribution), [CampaignStatus](#campaignstatus).

|Element|Description|Data Type|
|-----------|---------------|-------------|
|<a name="accountstatus"></a>AccountStatus|Include data only for accounts with one of the specified statuses.|[AccountStatusReportFilter](accountstatusreportfilter.md)|
|<a name="addistribution"></a>AdDistribution|Include data only for the specified ad distribution types, such as search.|[AdDistributionReportFilter](addistributionreportfilter.md)|
|<a name="campaignstatus"></a>CampaignStatus|Include data only for campaigns with one of the specified statuses.|[CampaignStatusReportFilter](campaignstatusreportfilter.md)|

## Requirements
Service: [ReportingService.svc v13](https://reporting.api.bingads.microsoft.com/Api/Advertiser/Reporting/v13/ReportingService.svc)  
Namespace: https\://bingads.microsoft.com/Reporting/v13  

## Used By
[HouseholdIncomePerformanceReportRequest](householdincomeperformancereportrequest.md)  
