---
title: RangeResultByTypeOfdouble Data Object - Ad Insight
ms.service: bing-ads
ms.subservice: ad-insight-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 11/13/2024
description: Defines the range result by type of double data object.
---
# RangeResultByTypeOfdouble Data Object - Ad Insight
Defines the range result by type of double data object.

## Syntax

# [XML](#tab/xml)

```xml
<xs:complexType name="RangeResultByTypeOfdouble" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:annotation>
    <xs:appinfo>
      <GenericType Name="RangeResultByTypeOf{0}" Namespace="https://bingads.microsoft.com/AdInsight/v13" xmlns="http://schemas.microsoft.com/2003/10/Serialization/">
        <GenericParameter Name="double" Namespace="http://www.w3.org/2001/XMLSchema" />
      </GenericType>
    </xs:appinfo>
  </xs:annotation>
  <xs:sequence>
    <xs:element minOccurs="0" name="AdType" nillable="true" type="xs:int" />
    <xs:element minOccurs="0" name="RangeResult" nillable="true" type="tns:RangeResultOfdouble" />
  </xs:sequence>
</xs:complexType>
```

# [JSON](#tab/json)

```json
{
  "AdType": IntValueHere,
  "RangeResult": {
    "High": DoubleValueHere,
    "Low": DoubleValueHere
  }
}
```

-----

## <a name="elements"></a>Elements

The [RangeResultByTypeOfdouble](rangeresultbytypeofdouble.md) object has the following elements: [AdType](#adtype), [RangeResult](#rangeresult).

|Element|Description|Data Type|
|-----------|---------------|-------------|
|<a name="adtype"></a>AdType|Reserved.|**int**|
|<a name="rangeresult"></a>RangeResult|Reserved.|[RangeResultOfdouble](rangeresultofdouble.md)|

## Requirements
Service: [AdInsightService.svc v13](https://adinsight.api.bingads.microsoft.com/Api/Advertiser/AdInsight/v13/AdInsightService.svc)  
Namespace: https\://bingads.microsoft.com/AdInsight/v13  

## Used By
[GetAudienceFullEstimation](getaudiencefullestimation.md)  
