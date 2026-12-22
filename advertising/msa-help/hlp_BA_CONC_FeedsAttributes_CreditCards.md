---
title: "Credit Card ads' dynamic data feeds"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-shopping-merchant-center"
source_topic: "hlp_BA_CONC_FeedsAttributes_CreditCards"
description: "Get details about required, recommended, and optional Credit Card ads feed attributes."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Credit Card ads' dynamic data feeds

A dynamic feed file is a spreadsheet that contains attributes. This file tells Microsoft Advertising the information you want inserted in your ads and under which condition each attribute should be inserted. Some attributes will be featured in the ad itself.

**Upload a feed file**

1. From the navigation menu on the left, select **Tools** \> **Business data** \> **Dynamic data feeds**.

2. Select **Upload** \> **Credit cards**.

3. Enter the **Name** and select the feed file to upload.

4. You can **Upload and preview** to view your changes or **Upload and apply** to create your feed.

**Schedule your feed file**

1. From the navigation menu on the left, select **Tools** \> **Business data** \> **Dynamic data feeds**.

2. Select the feed file you want to create a schedule for.

3. Select the **Schedules** tab.

4. Select **Schedule feed uploads** and enter the scheduling information and URL for your feed.

5. Select **Save**.

## Dynamic feed file attributes

Your dynamic feed file is a spreadsheet comprised of attributes, which we use to generate your ads. Below is a list of required, recommended, and optional attributes for [Credit Card ads'](<hlp_BA_CONC_Feeds_CreditCards.md>) feed files.

Your feed file should be tab-delimited plain text saved as any of the following file types: CSV, TSV, XLSX, or ZIP. We recommend you use UTF-8 encoding.

## Required attributes

Your dynamic data feed file must include the following attributes:

| Attribute | Description | Example |
| --- | --- | --- |
| Card issuer | The issuer of the credit card. | Contoso Bank |
| Card network | The credit card network. | VISA |
| Card title | The full title of the card type. | Citi Simplicity Card |
| Final URL | <p>The same domain as your website. Must begin with http:// or https://.</p><p>This will not be shown in the ad.</p> | http://www.contoso.com/seattle/id |
| ID | <p>Unique ID of the item comprised of any sequence of letters and digits.</p><p>This will not be shown in the ad.</p> | AB1234 |
| Image URLs | <p>The URLs for the image used in your ad. Must begin with http:// or https://.</p><p>If you are listing multiple Image URLs, use a semicolon (;) as delimiter.</p><p>We support BMP, GIF, JPG, or PNG (recommended), all of which must be saved in RGB color code with an ICC profile.</p><p>The recommended aspect ratio: 1.59:1.</p><p>The minimum image size: 476 x 249 pixels. We recommend that you upload the largest possible image.</p> | http://www.contoso.com/image1.png |
| Target ad group | <p>The name of the targeted ad group.</p><p>If you don't specify a target ad group, we will apply this feed to all ad groups in your targeted campaign. See Target campaign above.</p><p>This will not be shown in the ad.</p> | Credit-Cards-Placement-AdGroup1 |
| Target campaign | <p>The name of the targeted Credit Card ads campaign.</p><p>In addition to targeting a campaign, you can also target a specific ad group within the campaign. See Target ad group below.</p><p>This will not be shown in the ad.</p> | Contoso\_Card |

## Recommended attributes

Your dynamic data feed file may include any of the following attributes, which we highly recommend:

| Attribute | Description | Example |
| --- | --- | --- |
| Annual fee | The annual fee for the card. | 0 USD |
| Card callout | Can be used to call out special attributes about the product. | Earn cash back TWICE. Earn 2% on purchases with 1% cash back when you buy, plus an additional 1% as you pay for those purchases. |
| Card category | List of categories for the item (if applicable), separated by “;”. | Rewards; Cash back |
| Card description | The overall description of the card. | Build your own credit with responsible use. Refundable deposit of $49 required. |
| Cash back percent | Percent of cash back offered for the credit card. | 3% in the category of your choice |
| Credit level needed | The necessary credit level. | Excellent |
| Intro balance transfer APR | Introduction balance transfer APR. | 0.1099 |
| Intro balance transfer APR months | Months that have intro balance transfer APR. | 14 |
| Intro purchase APR | Introduction purchase APR. | 0% |
| Intro purchase APR months | The number of months that have introduction purchase APR. | 12 |
| Regular balance transfer APR | Balance transfer APR. | 0.1099 |
| Regular purchase APR | A range of regular purchase APR depending on credit level. | 15.99%-24.99% variable APR |
| Rewards | An explanation of the rewards. | Earn double ThankYou® Points at supermarkets and gas stations for the first $6,000 per year—and earn a 10% bonus on the first 100,000 ThankYou® Points you redeem each year. |
| Sign up bonus | A description of the benefits of signing up for the credit card offers. | 15,000 bonus points after qualifying purchase |

## Optional attributes

Your dynamic data feed file may include any of the following optional attributes:

| Attribute | Description | Example |
| --- | --- | --- |
| Advertiser AI Label | <div class="msa-alert msa-note"><p><strong>Note</strong></p> Not everyone has this feature yet. If you don't, don't worry—it's coming soon! </div><p>Indicates whether the images and videos in this feed item were created or edited with AI, and whether they have a watermark indicating their provenance.</p><p>Possible values:</p><ul><li>AIWithVisibleWatermark</li><li>AIContent</li><li>NoAIContent</li></ul> | AIContent |
| Contextual keywords | Specific credit card details used to power relevancy matching, separated by ";". If provided, the information in this column will help the Microsoft AI create more relevant ads for your campaign. | Contoso card; Contoso travel credit card; Travel credit card |
| Custom parameters | <p>Include up to three key and value pairs, which automatically fill up in the click URL.</p><p>List the key and value pairs within braces. Each term should be set in quotation marks. Separate each phrase of the pair with a colon and separate key and value pairs with commas and without any spaces.</p><p>The maximum limit is 16 characters or 200 bytes.</p><p>This will not be shown in the ad.</p> | {“pcategory”:”cashback”} |
| Description | A short description of the item that appears in the ad. | Contoso card |
| Final mobile URL | <p>The item’s mobile-optimized landing page when you have a different URL for mobile and computer traffic.</p><p>This will not be shown in the ad.</p> | http://www.m.contoso.com/asp/sp.asp?id=abc123 |
| Min credit | <p>The minimum credit limit for the card.</p><p>This will not be shown in the ad.</p> | 500 |
| Max credit | <p>The maximum credit limit for the card.</p><p>This will not be shown in the ad.</p> | 850 |
| Num of reviews | The number of reviews for the item in numerical value. | 12500 |
| Rating | The rating for the item on a scale of 0-5. | 4.5 |
| Tracking template | <p>Include any tracking parameters, custom parameters, or tracking redirects for your item URL.</p><p>This will not be shown in the ad.</p> | http://www.trackingtool.com/?source=Microsoft&pcategory={\_pcategory}&city={\_city} |
| Video URLs | <p>The URL for the video used in your ad. Must begin with http:// or https://.</p><p>We support: MPG, MP4, AVI, etc.</p><p><strong>Note:</strong> We'll leverage this in the future.</p> | http://www.contoso.com/video1.mpg |
