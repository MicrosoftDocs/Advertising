---
title: "Making bulk changes to your properties"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-audience-display-video"
source_topic: "hlp_BA_PROC_HotelAds_BulkEdit"
description: "Learn how to make bulk changes in Property Center."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Making bulk changes to your properties

You can update your bids, bid multipliers, and property group associations in bulk via CSV upload. You can also make bulk changes to your property group bids in the **Property groups** page. See [below](<#BulkBids>) for more information.

## Make bulk changes using a CSV upload

1. From the navigation menu on the left, select **Tools** \> **Bulk actions** \> **Bulk uploads**.

2. Download and edit a CSV list of your campaigns, ad group, and/or property groups.

3. Prepare your spreadsheet.

4. Select **Tools** \> **Bulk actions** \> **Bulk uploads** \> **Uploads**.

5. Select **Browse** to locate your updated spreadsheet.

6. Select **Upload and preview** \> **Apply changes**.

> [!NOTE]
> When preparing your spreadsheet, the **FormatVersion** row and **Name** column should not be altered.

| I want to bulk edit... | Columns required |
| --- | --- |
| Campaign bid strategy | <p>Type, Account ID, ID, Bid strategy type</p><p>Supported Bid strategy type values are: <strong>PercentCpc</strong> or <strong>ManualCpc</strong>.</p><p>Use PercentCpc to pay a percentage of the room price, per click (in this case, you must use the <strong>Bid strategy PercentMaxCpc</strong> column to set an upper limit to your bid) or ManualCpc if you want to set a fixed bid per night, per click.</p> |
| Ad group bid multipliers | <p>Type, Account ID, ID, Parent ID, Bid adjustment; also required are one or more bid multiplier columns documented below</p><p>Use a negative ID to add a new criterion.</p><p>Parent IC is the Ad group ID.</p><p>Set type to: <strong>Ad group advance booking window criterion</strong>. Add the following columns: <strong>Min target value</strong> (e.g., 30), <strong>Max target value</strong> (e.g., 60).</p><p>Set type to: <strong>Ad group check in date criterion</strong>. Add the following columns: <strong>Min target value</strong> (e.g., 07/01/2024 00:00:00), <strong>Max target value</strong> (e.g., 07/31/2024 00:00:00).</p><p>Set type to: <strong>Ad group check in day criterion</strong>. Add the following columns: <strong>Target</strong> (Monday … Sunday).</p><p>Set type to: <strong>Ad group deviceOS criterion</strong>. Add the following columns: <strong>Target</strong> (Computers, Smartphones, Tablets).</p><p>Set type to: <strong>Ad group hotel date selection type criterion</strong>. Add the following columns: <strong>Target</strong> (DefaultSelection, UserSelection).</p><p>Set type to: <strong>Ad group length of stay criterion</strong>. Add the following columns: <strong>Min target value</strong> (e.g., 3), <strong>Max target value</strong> (e.g., 14).</p> |
| Property group bids | <p>Type, Account ID, ID, Parent ID, Sub type, Parent criterion ID, Is excluded, Bid or Percent bid, Hotel attribute, Hotel attribute value</p><p><strong>Parent ID</strong> is the <strong>Ad Group ID</strong>.</p><p><strong>Sub type</strong> accepts values <strong>Subdivision</strong> ("All properties" node) or <strong>Unit</strong> (the individual node, depending on the filter in use; for example, an individual property identified by its ID).</p><p>Set <strong>Is excluded</strong> to FALSE or TRUE, whether the Property group is enabled to excluded.</p><p>Use <strong>Bid</strong> to set a value for fixed bids or <strong>Percent bid</strong> to set a value for percentage (of room price) bids.</p><p><strong>Hotel attribute</strong> identified the filter in use (e.g., HotelID).</p><p>Leave <strong>Hotel attribute value</strong> empty for the "Everything else" node.</p> |

| Column(s) | Description |
| --- | --- |
| **Type** | <p>Defines the type of update being made.</p><p>Possible values include: Campaign, Campaign deviceOS criterion, Ad group, Ad group hotel listing group.</p> |
| **Name** | Used by the FormatVersion row only, do not edit. |
| **Account ID** | Your Microsoft Advertising account ID. |
| **ID** | <p>The ID of the entity being updated.</p><p>Use a negative ID to add new entity.</p> |
| **Parent ID** | The ID of the direct parent entity. For Ad group bid multipliers updates, this is the Ad group ID. |
| **Percent bid** | <p>Use this field to set a value for percentage bids at Hotel listing (property) group level.</p><p>Up to two decimal points of precision are supported; for example, 8.25 represents 8.25% if your bid type is percentage.</p> |
| **Bid** | <p>Use this field to set a value for fixed bids at Hotel listing (property) group level. up to two decimal points of precision are supported.</p><p>Up to two decimal points of precision are supported; for example, 8.25 if your bid type is fixed.</p> |
| **Type: **Ad group deviceOS criterion**. Add the following columns: **Target** (supported values: **Computers**, **Smartphones**, **Tablets**)** | <p>Adjust your bids based on the device the searcher is using.</p><ul><li>To increase a device's bid by 6%, you would enter 6 in the Bid adjustment column.</li><li>To decrease a device's bid by 8%, you would enter -8 in the Bid adjustment column.</li></ul> |
| **Type: **Ad group check in day criterion**. Add the following columns: **Target** (supported values: **Monday** … **Sunday**)** | <p>Adjust your bids based on the day of check in at the property.</p><ul><li>To increase a day's bid by 20%, you would enter 20 in the Bid adjustment column.</li><li>To decrease a day's bid by 15%, you would enter -15 in the Bid adjustment column.</li></ul> |
| **Type: **Ad group length of stay criterion**. Add the following columns: **Min target value** (e.g., 3), **Max target value** (e.g., 14)** | <p>Adjust your bids based on how many nights are included in the reservation. This multiplier applies to all lengths of stay greater than or equal to the one currently being specified (up to a maximum of 14).</p><p>For example, to increase bids by 10% for lengths of stay between 3 and 14 nights, you would set the Min target value to 3 and the Max target value to 14, and set the Bid adjustment to 10.</p> |
| **Type: **Ad group advance booking window criterion**. Add the following columns: **Min target value** (e.g., 30), **Max target value** (e.g., 60)** | <p>Adjust your bids based on how many days in advance the reservation is being made, also known as advanced booking window (ABW). The min days column specifies the minimum number of days in the ABW range to apply the multiplier to. The corresponding Bid adjustment column defines the multiplier factor.</p><p>For example, to increase bids by 7% for stays between 30 and 60 days in the future, you would set the Min target value to 30 and the Max target value to 60, and set the Bid Adjustment to 7.</p><p>The maximum ABW allowed is 180 days.</p> |
| **Type: **Ad group hotel date selection type criterion**. Add the following columns: **Target** (supported values: **DefaultSelection**, **UserSelection**)** | <p>Adjust your bids based on the type of date of check in at the property.</p><ul><li>To increase bid for default check in date by 10%, you would enter 10 in the Bid adjustment column and set the Target to "DefaultSelection".</li><li>To decrease bid for user check in selected date by 5%, you would enter -5 in the Bid adjustment column and set the Target to "UserSelection".</li></ul> |
| **Type: **Ad group check in date criterion**. Add the following columns: **Min target value** (e.g., 07/01/2024 00:00:00), **Max target value** (e.g., 07/31/2024 00:00:00)** | <p>Adjust your bids based on the check in and check out dates at the property.</p><ul><li>To increase bid for the selected period by 5%, you would enter 5 in the Bid adjustment column and set the Min target value to the earliest check-in date (e.g., 07/01/2024 00:00:00) and Max target value to the latest check-out date (e.g., 07/31/2024 00:00:00) for which you want to apply the multiplier.</li></ul> |

> [!NOTE]
> To delete a bid multiplier, use "delete\_value" where you normally specify the multiplier's value.

<a id="BulkBids"></a>

## Make bulk changes to property group bids

You can update your property group bids in bulk in the **Property groups** page at the account, campaign, or ad group levels:

1. From the navigation menu on the left, hover over **Campaigns** and select **Property groups**.

   **Note:** From the table, you can view property groups across your entire account, campaign, or ad group.

2. Select the checkbox next to property groups you want to update.

3. Select **Edit**.

4. Select **Change bids** or **Change bids by percent**.

5. If you selected **Change bids**, enter the new bid amount. If you selected **Change bids by percent**, choose whether you want to increase or decrease your current bids from the **Action** dropdown menu.

6. If you selected **Change bids by percent**, enter a percent.

7. Select **Save**.
