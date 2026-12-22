---
title: "Smart campaigns: Set up tracking tags using Shopify"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-ads-extensions"
source_topic: "hlp_BA_CONC_SmartCT_WebPlat_Shopify"
description: "If you built your website on Shopify, read this article to learn how to set up tracking tags on it."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Smart campaigns: Set up tracking tags using Shopify

> [!NOTE]
> This article shows how to set up tracking tags for Smart campaigns using Shopify. Please refer to the [Shopify Help Center](<https://go.microsoft.com/fwlink/?LinkId=2010843>) for more information.
>
> Microsoft Advertising is not responsible for Shopify's processes or documentation, nor for changes made to Shopify's processes or documentation.
>
> By installing the Microsoft Advertising app for Shopify, tracking tags are automatically created and added to every page of your website. Go to the [Install an app](<https://go.microsoft.com/fwlink/?LinkId=2109447>) page and follow the prompts to get your Microsoft Advertising app for Shopify set up.

If you created and manage your website with Shopify, you can add and manage your tracking tag there.

## Implementing tracking tags using Shopify

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaigns** \> **Campaign details** for the campaign you want to edit.

2. Select **Customer action tracking** \> **View tracking tag** and copy your tracking tag.

3. Sign in to your Shopify account.

   1. Select **Online Store** \> **Themes**.

   2. Under Current theme, select **Actions** \> **Edit code**. ![Edit code in the themes section of Shopify](<media/BA_Conc_UET_Shopify_EditCode.PNG>)

4. Install the tracking tag.

   1. Under **Layout**, select **theme.liquid**. \
      ![Select theme.liquid](<media/BA_Conc_UET_Shopify_ThemeLiquid.PNG>)

   2. Scroll down the page until you are at the **\<head\>** tag. ![Scroll to the head tag](<media/BA_Conc_UET_Shopify_HeadTag.PNG>)

   3. Paste the tracking tag directly above **{{ content\_for\_header }}**.

   4. Select **Save**. ![Paste tracking tag above content for header](<media/BA_Conc_UET_Shopify_ContentForHeader.PNG>)

5. Customize your online checkout process.

   1. From the bottom of the left menu, select **Settings**.

   2. Select **Checkout**. ![Select Settings \> Checkout](<media/BA_Conc_UET_Shopify_Checkout.PNG>)

   3. Scroll down to the **Additional scripts** field. Paste the tracking tag in **Additional scripts**. ![Paste the tracking tag in Additional scripts](<media/BA_Conc_UET_Shopify_AdditionalScripts.PNG>)

   4. Select **Save**.
