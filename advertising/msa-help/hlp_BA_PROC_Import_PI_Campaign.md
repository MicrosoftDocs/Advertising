---
title: "Import campaigns directly from Pinterest Ads"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-bulk-import"
source_topic: "hlp_BA_PROC_Import_PI_Campaign"
description: "You can import entire campaigns into Microsoft Advertising from Pinterest Ads."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Import campaigns directly from Pinterest Ads

> [!NOTE]
> While Pinterest Ads import is available globally, we'll only import Audience campaigns where they're available. [Learn more](<hlp_BA_PROC_CreateAudienceCampaign.md>)

![Directional arrow from left to right](<media/BA_Conc_Import.svg>)

If you're already using Pinterest Ads to advertise on Pinterest, you can import your campaigns into Microsoft Advertising so that you can run the same ads on the [Microsoft Advertising Network](<hlp_BA_CONC_AboutAdvertisingNetwork.md>). This is an easy way to expand your online advertising reach.

- You can import one Pinterest Ads account at a time.

- Some items and settings require special attention during import. Make sure to review [What gets imported from Pinterest Ads](<hlp_BA_CONC_Import_PI_WhatInfo.md>).

1. From the navigation menu on the left, hover over **Import** and select **Import from Pinterest Ads**.

2. Select **Sign in to Pinterest** and follow the prompts to give Microsoft Advertising permission to import campaigns from your Pinterest Ads account.

3. Under **Choose accounts**, select the account(s) that you want to import.

4. Select **Next**.

5. Choose your import options.

   **Note:** You can select **Advanced import** for more import options.

6. Select **Start import**.

7. On the Import Summary page, you can select **View import schedule** to set import schedules or access import logs.

> [!NOTE]
> On the **Import schedule & history** page, you can run the import again, modify the import schedule, and review logs to see which entities were newly added, updated, or couldn't be imported.
>
> From the navigation menu on the left, hover over **Import** and select **Scheduled**.

## AI content labels

> [!NOTE]
> Not everyone has this feature yet. If you don't, don't worry—it's coming soon!

When you import supported image and video assets from Pinterest Ads, Microsoft Advertising uses the Pin's ai\_disclosures field to set each asset's **Advertiser AI Label**. The ad itself doesn't have AI-specific fields. Text assets aren't covered, and the import steps haven't changed.

| Pin's ai\_disclosures value | Microsoft Advertising label |
| --- | --- |
| AI\_MODIFIED | **AI Content (Not Watermarked)** |
| SYNTHETIC\_PERFORMER | **AI Content + Watermark** |
| UNKNOWN | **Not set** |

On later imports, including scheduled imports, a valid explicit value from Pinterest Ads replaces the existing label in Microsoft Advertising. If the field is absent during an update, the existing label is kept.

If an imported AI label value isn't supported, the asset still imports. Its label is treated as **Not set**, and the unsupported value is reported in your import error file.

Only assets labeled **AI Content + Watermark** are eligible for an automatically applied visible watermark, and only when the ad serves in the European Union or New York State. **AI Content (Not Watermarked)** doesn't apply a visible watermark. Both AI content labels can contribute to an AI disclosure on the ad card. Microsoft Advertising also runs its own AI detection checks; a positive detection signal can contribute to an ad card disclosure, but it doesn't apply a visible watermark.

After import, review the mapped value in the **AI Content** column in **Ads Studio**. To change it, open the asset's **Details** and change **Advertiser AI Label**. A later import can replace your change if Pinterest Ads provides a valid explicit value. On the **Import schedule & history** page, review the import logs for changed assets and assets with warnings.
