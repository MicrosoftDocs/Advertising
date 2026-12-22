---
title: "Cruise ads' dynamic data feeds"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-shopping-merchant-center"
source_topic: "hlp_BA_CONC_FeedsAttributes_Cruises"
description: "Get details about required, recommended, and optional Cruise ads feed attributes."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Cruise ads' dynamic data feeds

A dynamic feed file is a spreadsheet that contains attributes. This file tells Microsoft Advertising the information you want inserted in your ads and under which condition each attribute should be inserted. Some attributes will be featured in the ad itself.

**Upload a feed file**

1. From the navigation menu on the left, select **Tools** \> **Business data** \> **Dynamic data feeds**.

2. Select **Upload** \> **Cruises**.

3. Enter the **Name** and select the feed file to upload.

4. You can **Upload and preview** to view your changes or **Upload and apply** to create your feed.

**Schedule your feed file**

1. From the navigation menu on the left, select **Tools** \> **Business data** \> **Dynamic data feeds**.

2. Select the feed file you want to create a schedule for.

3. Select the **Schedules** tab.

4. Select **Schedule feed uploads** and enter the scheduling information and URL for your feed.

5. Select **Save**.

## Dynamic feed file attributes

Your dynamic feed file is a spreadsheet comprised of attributes, which we use to generate your ads. Below is a list of required, recommended, and optional attributes for [Cruise ads'](<hlp_BA_CONC_Feeds_Cruises.md>) feed files.

Your feed file should be tab-delimited plain text saved as any of the following file types: CSV, TSV, XLSX, or ZIP. We recommend you use UTF-8 encoding.

## Required attributes

Your dynamic data feed file must include the following attributes:

| Attribute | Description | Example |
| --- | --- | --- |
| Cruise brand | <p>The brand that operates the cruise.</p><p>This will not be shown in the ad.</p> | Contoso cruises |
| Cruise region | <p>The region the cruise travels to.</p><p>This will not be shown in the ad.</p> | Caribbean |
| Departure port city | The city the cruise departs from. | Fort Lauderdale |
| Destination port city | The cruise's destination port city. | Barbados |
| Final URL | <p>The same domain as your website. Must begin with http:// or https://.</p><p>This will not be shown in the ad.</p> | http://www.cruiseexample.com/caribbeanluxury/id |
| ID | <p>Unique ID of the item comprised of any sequence of letters and digits.</p><p>This will not be shown in the ad.</p> | AB1234 |
| Image URLs | <p>The URLs for the image used in your ad, which must not be redirected.</p><p>URLs cannot exceed 2,048 characters and must begin with http:// or https://. Any commas must be encoded.</p><p>If you are listing multiple Image URLs, use a semicolon (;) as delimiter.</p><p>We support PNG, BMP, GIF, JPEG, ICO, and MS-DDS, all of which must be saved in RGB color code with an ICC profile.</p><p>The recommended aspect ratios are: 4:3, 1.5:1, or 16:9.</p><p>The recommended resolution is: minimum 640x360 pixels and maximum 1920x1080 pixels.</p><p>Images shouldn't be blurry or contain people, borders, animation, watermarks, or promotional text. Placeholder images will be disapproved.</p> | http://www.contoso.com/image1.png |
| Itinerary days | <p>The number of days included in the cruise offering.</p><p>Either "Nights onboard" or "Itinerary days" is required. If both are provided, "Nights onboard" will be selected.</p> | 9 |
| Nights onboard | <p>The number of nights included in the cruise offering.</p><p>Either "Nights onboard" or "Itinerary days" is required. If both are provided, "Nights onboard" will be selected.</p> | 8 |
| Starting price | Starting price for the item. Numeric value followed by currency code (ISO 4217 standard). Use "." as the decimal mark regardless of the local currency. | 900 USD |
| Target ad group | <p>The name of the targeted Cruise ad group.</p><p>If you don't specify a target ad group, we will apply this feed to all ad groups in your targeted campaign. See Target campaign above.</p><p>This will not be shown in the ad.</p> | Cruises-Ads-placement\_AdGroup1 |
| Target campaign | <p>The name of the targeted Cruise ads campaign.</p><p>In addition to targeting a campaign, you can also target a specific ad group within the campaign. See Target ad group below.</p><p>This will not be shown in the ad.</p> | EMBD\_Cruises\_ |
| Title | The title of the cruise offering. | 9 Day Southern Caribbean Cruise |

## Recommended attributes

Your dynamic data feed file may include any of the following attributes, which we highly recommend:

| Attribute | Description | Example |
| --- | --- | --- |
| Inclusions | A list of amenities, separated by ";". | Drinks included; Free Wi-Fi; Flight packages available |
| Itinerary URL | The URL of the cruise itinerary. Begin with http:// or https://. | http://cruiseexample.com/caribbeanluxury/itinerary |
| Ports | <p>A list of ports the cruise stops in, separated by ";".</p><p>This will not be shown in the ad.</p> | Saint Lucia; Saint Maarten; Saint Kitts |
| Ratings | The rating for the item on a scale of 0-5. | 4.5 |
| Reviews | The number of reviews for the item in numerical value. | 2370 |
| Reviews URL | The URL for the cruise's ratings. | http://www.examplecruise.com/caribbeanluxury/ratings |

## Optional attributes

Your dynamic data feed file may include any of the following optional attributes:

| Attribute | Description | Example |
| --- | --- | --- |
| Advertiser AI Label | <div class="msa-alert msa-note"><p><strong>Note</strong></p> Not everyone has this feature yet. If you don't, don't worry—it's coming soon! </div><p>Indicates whether the images and videos in this feed item were created or edited with AI, and whether they have a watermark indicating their provenance.</p><p>Possible values:</p><ul><li>AIWithVisibleWatermark</li><li>AIContent</li><li>NoAIContent</li></ul> | AIContent |
| Book now URL | <p>The booking landing page.</p><p>This will not be shown in the ad.</p> | http://cruiseexample.com/caribbeanluxury/booknow |
| Cancellation policy text | <p>The cancellation policy for the cruise booking.</p><p>This will not be shown in the ad.</p> | Free cancellation until 7 days before departure |
| Contextual keywords | <p>Specific cruise details used to power relevancy matching, separated by ";". If provided, the information in this column will help the Microsoft AI create more relevant ads for your campaign.</p><p>This will not be shown in the ad.</p> | FL cruises; Caribbean cruises |
| Cruise name | <p>The name of the cruise.</p><p>This will not be shown in the ad.</p> | Southern Caribbean Getaway |
| Custom parameter | <p>Include up to three key and value pairs, which automatically fill up in the click URL.</p><p>List the key and value pairs within braces. Each term should be set in quotation marks. Separate each phrase of the pair with a colon and separate key and value pairs with commas and without any spaces.</p><p>The maximum limit is 16 characters or 200 bytes.</p><p>This will not be shown in the ad.</p> | {"region" : "caribbean", "destination port" : "ft lauderdale"} |
| Departure date | The date that the cruise begins from its departure port in yyyy/mm/dd format. <p>This will not be shown in the ad.</p> | 2022/07/30 |
| Departure port country | <p>The country/region that the cruise departs from (ISO 3166-1 standards or full country name).</p><p>This will not be shown in the ad.</p> | US |
| Departure port state | <p>The state or province the cruise departs from.</p><p>This will not be shown in the ad.</p> | Florida |
| Description | <p>A short description of the cruise offering.</p><p>This will not be shown in the ad.</p> | 9-day cruise looping around the gorgeous Southern Caribbean islands, where you can explore relaxing beaches while having the comfort of a luxurious cruise to return to. |
| Excursions | <p>A list of excursions for the cruise offering, separated by ";".</p><p>This will not be shown in the ad.</p> | Authentic tastes of the Caribbean; Scuba diving |
| Final mobile URL | <p>The item's mobile-optimized landing page when you have a different URL for mobile and computer traffic.</p><p>This will not be shown in the ad.</p> | http://www.m.contoso.com/asp/sp.asp?id=abc123 |
| Free cancellation | <p>Whether free cancellation is allowed. True or False is supported.</p><p>This will not be shown in the ad.</p> | TRUE |
| Number of countries | <p>The number of countries the cruise travels through.</p><p>This will not be shown in the ad.</p> | 5 |
| Promotions | <p>Any offered promotions can be listed here.</p><p>This will not be shown in the ad.</p> | Summer special 20% off |
| Safety procedure | <p>Use this to mark whether cruise has COVID and/or other safety precautions and requirements. True or False is supported.</p><p>This will not be shown in the ad.</p> | TRUE |
| Safety procedure URL | <p>The URL of the page where your cruise's COVID safety procedures are outlined.</p><p>This will not be shown in the ad.</p> | http://cruiseexample.com/safetyprocedures |
| Ship name | <p>The name of the cruise ship.</p><p>This will not be shown in the ad.</p> | Celebrity Reflection |
| Tracking template | <p>Include any tracking parameters, custom parameters, or tracking redirects for your item URL.</p><p>This will not be shown in the ad.</p> | http://www.trackingtool.com/?source=Microsoft&pcategory={\_pcategory}&city={\_city} |
| Video URLs | <p>The URL for the video used in your ad. Must begin with http:// or https://.</p><p>We support MPG, MP4, AVI, etc.</p><p><strong>Note:</strong> We'll leverage this in the future.</p> | http://www.contoso.com/video1.mpg |
| Wheelchair accessible | <p>Whether the cruise is wheelchair accessible. True or False is supported.</p><p>This will not be shown in the ad.</p> | TRUE |
