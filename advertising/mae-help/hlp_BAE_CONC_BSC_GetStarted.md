---
title: "Get started with Shopping campaigns"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BAE_CONC_BSC_GetStarted"
description: "Learn about what you need to do to get started with Shopping campaigns."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/30/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Get started with Shopping campaigns

## Background

To fully understand Shopping campaigns, first make sure you understand [Product ads](<https://help.ads.microsoft.com/#apex/ads/en/51082/1>) and [Microsoft Merchant Center](<https://help.ads.microsoft.com/#apex/ads/en/51083/1>) feeds. Products ads are created from products in your feed and include custom images, promotional text, pricing, and seller details.

## Get started

If you've never used Microsoft Advertising Product ads or Google Shopping campaigns, you'll need to create a Shopping campaign from scratch. If you've already used Product ads, either in Microsoft Advertising or Google Ads, you have two options for getting started with Microsoft Editor Shopping campaigns:

## Import your Shopping campaign from Google Ads in Microsoft Advertising

Import your Google Ads Shopping campaigns just as you would a standard Search campaign. [Here's more information on the import process.](<hlp_BAE_PROC_Import.md>)

> [!IMPORTANT]
> Prior to importing, make sure your feed file is compatible with Microsoft Shopping campaigns. Not all of Google’s feed attributes are supported by Microsoft Advertising. [Here's a list of differences.](<https://go.microsoft.com/fwlink/?LinkId=823411>)

## Create new Microsoft Shopping campaigns to run in parallel with your existing product ad campaign

If you already have Product ads set up in Microsoft Advertising, you can create new Microsoft Shopping campaigns that use your existing feed file(s). Any new Shopping campaign will not replace your existing product ad campaigns, but will instead exist as a new campaign that runs alongside them. Here are the steps you need to follow:

1. First update your feed as necessary:

   - Consider adding custom labels. For more information on custom labels, see [How is the feed organized](<https://go.microsoft.com/fwlink/?LinkId=823412>). If you are using Microsoft Advertising Labels and Microsoft Advertising groups for your product ad campaigns, you will need to switch these to custom labels in your Shopping campaign.

   - Consider using the improved Bing and product categories. [Here’s the full list of categories](<https://go.microsoft.com/fwlink/?LinkId=620783>).

2. Next, follow the steps for creating a Shopping campaign.

   1. In the data view, select **Add campaign**.

   2. In the edit pane, for **Campaign type**, select **Shopping**.

   3. Select the **Shopping settings** tab.

   4. Enter the **Store ID** and select the **Country of Sale** and **Campaign priority**.

   Pay particular attention to the following settings in your new campaign:

   - **Store ID**: As you set up your Shopping campaign, you will be asked to link your campaign to an existing store. Make sure to link your campaign to the correct store, because you will not be able to change the store once you save your campaign. After that, the only way to link to a new store is to delete the campaign and start over.

   - **Campaign priority**: Campaign priority handles cases where the same product ad could be displayed from multiple campaigns, such as from your existing product ad campaign and your new Shopping campaign. The ad from the campaign with the highest priority will take precedence over the same ads from other campaigns, regardless of bids. Generally, you want to ensure your Shopping campaign has a higher priority than your Product ads campaign.

     Campaign priority can also be useful if you want to create campaigns around specific events, such as sales or promotions, without changing bids across the campaigns.

3. Once your Shopping campaign is created, your final step is to [create one or more product groups](<hlp_BAE_CONC_BSC_AboutProductGroups.md>).
