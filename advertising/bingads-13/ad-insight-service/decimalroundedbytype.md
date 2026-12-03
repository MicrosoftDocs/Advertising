---
title: DecimalRoundedByType Data Object - Ad Insight
ms.service: bing-ads
ms.subservice: ad-insight-api
ms.topic: article
author: jonmeyers
ms.author: jonmeyers
ms.date: 11/13/2024
description: Defines the decimal rounded by type data object.
---
# DecimalRoundedByType Data Object - Ad Insight
Defines the decimal rounded by type data object.

## Syntax

# [XML](#tab/xml)

```xml
<xs:complexType name="DecimalRoundedByType" xmlns:xs="http://www.w3.org/2001/XMLSchema">
  <xs:sequence>
    <xs:element minOccurs="0" name="AdType" nillable="true" type="xs:int" />
    <xs:element minOccurs="0" name="Result" nillable="true" type="tns:DecimalRoundedResult" />
  </xs:sequence>
</xs:complexType>
```

# [JSON](#tab/json)

```json
{
  "AdType": IntValueHere,
  "Result": {
    "Unit": "ValueHere",
    "Value": DoubleValueHere
  }
}
```

-----

## <a name="elements"></a>Elements

The [DecimalRoundedByType](decimalroundedbytype.md) object has the following elements: [AdType](#adtype), [Result](#result).

|Element|Description|Data Type|
|-----------|---------------|-------------|
|<a name="adtype"></a>AdType|Reserved.|**int**|
|<a name="result"></a>Result|Reserved.|[DecimalRoundedResult](decimalroundedresult.md)|

## Requirements
Service: [AdInsightService.svc v13](https://adinsight.api.bingads.microsoft.com/Api/Advertiser/AdInsight/v13/AdInsightService.svc)  
Namespace: https\://bingads.microsoft.com/AdInsight/v13  

## Used By
[GetAudienceFullEstimation](getaudiencefullestimation.md)  
