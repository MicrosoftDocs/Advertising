---
title: DecimalRoundedRangeResultByType Data Object - Ad Insight
ms.service: bing-ads
ms.subservice: ad-insight-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 11/13/2024
description: Defines the decimal rounded range result by type data object.
---
# DecimalRoundedRangeResultByType Data Object - Ad Insight
Defines the decimal rounded range result by type data object.

## Syntax

# [XML](#tab/xml)

```xml
<xs:complexType name="DecimalRoundedRangeResultByType" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:sequence>
    <xs:element minOccurs="0" name="AdType" nillable="true" type="xs:int" />
    <xs:element minOccurs="0" name="RangeResult" nillable="true" type="tns:RangeResultOfDecimalRoundedResult" />
  </xs:sequence>
</xs:complexType>
```

# [JSON](#tab/json)

```json
{
  "AdType": IntValueHere,
  "RangeResult": {
    "High": {
      "Unit": "ValueHere",
      "Value": DoubleValueHere
    },
    "Low": {
      "Unit": "ValueHere",
      "Value": DoubleValueHere
    }
  }
}
```

-----

## <a name="elements"></a>Elements

The [DecimalRoundedRangeResultByType](decimalroundedrangeresultbytype.md) object has the following elements: [AdType](#adtype), [RangeResult](#rangeresult).

|Element|Description|Data Type|
|-----------|---------------|-------------|
|<a name="adtype"></a>AdType|Reserved.|**int**|
|<a name="rangeresult"></a>RangeResult|Reserved.|[RangeResultOfDecimalRoundedResult](rangeresultofdecimalroundedresult.md)|

## Requirements
Service: [AdInsightService.svc v13](https://adinsight.api.bingads.microsoft.com/Api/Advertiser/AdInsight/v13/AdInsightService.svc)  
Namespace: https\://bingads.microsoft.com/AdInsight/v13  

## Used By
[GetAudienceFullEstimation](getaudiencefullestimation.md)  
