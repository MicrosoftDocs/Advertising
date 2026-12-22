---
title: "Smart campaigns: Set up tracking tags using WordPress.com"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-ads-extensions"
source_topic: "hlp_BA_CONC_SmartCT_WebPlat_WordPress"
description: "If you built your website on WordPress.com, read this article to learn how to set up tracking tags on it."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Smart campaigns: Set up tracking tags using WordPress.com

If you created and manage your website with WordPress.com, you can add and manage your tracking tag there.

## Implementing UET using WordPress.com

Before completing the following steps at WordPress.com copy your Microsoft Advertising Universal Event Tracking (UET) tag ID. Select **Customer action tracking** \> **View tracking tag** and copy the tag ID.

1. Download the official Microsoft Advertising [UET plugin from WordPress.com](<https://go.microsoft.com/fwlink/?LinkId=2158781>) as a zip file and upload it to your website within WordPress. Otherwise you can install the plugin directly from the WordPress plugins store.

2. Add a new plugin in your WordPress account.

   > [!NOTE]
   > Make sure you open a new tab and are signed in to your WordPress account.

   1. From the left menu, select **Dasboard** to go to your **Dashboard**.

   2. From the left menu, select **Plugins** \> **Add New**. ![Add the UET plugin in Wordpress](<media/BA_Conc_UET_Wordpress_AddPlugin.PNG>)

3. Install the plugin.

   1. Select **Upload Plugin**.

   2. Select **Choose file** and select **Microsft-Advertising-UET-TagID.zip**

   3. Select **Install Now**. ![Install the UET plugin in Wordpress](<media/BA_Conc_UET_Wordpress_InstallPlugin.PNG>)

4. Activate the UET plugin in Wordpress

   1. Once the plugin is installed, select **Activate plugin** and follow the configuration instructions. ![Activate the UET plugin in Wordpress](<media/BA_Conc_UET_Wordpress_ActivatePlugin.PNG>)

5. Paste your UET Tag ID in the Microsoft Advertising UET Tag settings page in WordPress and select **Save**.

> [!NOTE]
> To validate that your Microsoft Advertising Universal Event Tracking (UET) tag is working in WordPress.com, download and install [UET Tag Helper](<hlp_BA_CONC_UET_TagHelper.md>). Go to your WordPress.com website and verify that a UET event is received and that the **Tag ID** matches the tag ID that you copied from Microsoft Advertising.
