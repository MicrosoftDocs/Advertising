---
title: "How to prevent your ads from showing to certain people"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BAE_PROC_AddExclusions"
description: "In Microsoft Advertising Editor , prevent your ad from appearing in specific locations, on specific web sites within the search network, or from displaying to certain IP addresses. You can set exclusions on a each ad or across multiple ads at the same time."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/30/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# How to prevent your ads from showing to certain people

> [!NOTE]
> This help article is for Microsoft Advertising Editor.

If you want to prevent your ad from appearing in specific locations, on specific web sites within the search network, or prevent your ads from displaying to certain IP addresses, you can configure exclusions.

<div class="msa-expandos" data-multiple="true">

<details>
<summary>To prevent your ads from showing in specific locations</summary>

1. In the type list from left pane, click **Locations** and then select the campaigns or ad groups that you want to add location exclusions to.

2. In the **Edit the selected location target** pane:

   1. Specify the location for this entry. Click **Edit/find location** and you can specify the location by **Area targeting** (narrow your location target by country/region or city) or by **Radius targeting** (narrow your location to a single mile or kilometer, or expand it to a larger circle).

   2. Enter bid adjustment.

   3. Select the advanced location option (where you want to show your ad).

   The details you input will automatically populate the new row in the main grid.

</details>

<details>
<summary>To prevent specific websites from showing your ads</summary>

1. In the tree view from the left pane, select the campaigns or ad groups that you want to add website exclusions to.

2. In the data view, click **Advanced options**, and then click **Exclusions**.

3. Enter (or copy-and-paste) websites that you do not want to show your ads, one website per line (for example, ` www.contoso.com `). To exclude your ads from an entire domain, leave off the "www" prefix (for example, ` contoso.com `).

4. Click **OK**.

</details>

<details>
<summary>Exclude age groups</summary>

In addition to setting negative bid adjustments, you can fully exclude certain age groups from seeing your ads. This is especially useful if legal or policy restrictions apply in your target markets.\
For example, Dutch law prohibits gambling ads from being shown to individuals under 24.

1. In the Microsoft Advertising UI, select the relevant ad group.

2. From **Demographics**, select **Age**.

3. In the data table, select the checkboxes for the age groups you want to exclude.

4. Select **Edit**, then choose **Exclude** to opt out of those age groups.

</details>

</div>
