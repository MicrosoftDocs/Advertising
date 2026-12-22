---
title: "Create custom columns to show data you want"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_CONC_CustomColumns"
description: "Create custom columns to give the specific view into your data that you need in your tables or reports."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Create custom columns to show data you want

If you’re performing customized calculations with your Microsoft Advertising reporting metrics, then custom columns will save you time. By adding your unique formula as a custom column, you no longer need to manually calculate metrics on your campaign performance.

Here are some examples of custom columns you can set up:

- "Computer clicks" = **Clicks: Computer**

- "Cost per revenue" = **Spend ÷ Revenue**

- "Conv. per Dollar" = **Conv. ÷ Spend**

- "Gross Margin" = **(Revenue - Spend) ÷ Revenue**

You might also want to see how revenue or conversions relate to your ads' average position, or how phone call counts vary according to whether the customers are on computers or mobile devices. Custom columns let you create and show data meaningful to you, and make it available for any of the tables and reports you use. For example, you can create [custom columns with conversion goal segmentation](<#GoalSegmentation>).

![Shows performance metrics for your custom column with optional add, subtract, multiply, and divide operations.](<media/BA_CONC_CustomColumns.png>)

## Create a custom column

When you create custom columns, you can add them to the table just like any other column. See [Customize what data shows in the table](<hlp_BA_CONC_CustomizeData.md>)

**Custom columns are available on the **Accounts summary**, **Campaigns**, **Ad groups**, **Ads & extensions**, and **Keywords** pages.**

1. Select the page you want to add columns to. For example, **Campaigns**, **Ad groups**, or **Keywords**.

2. Above the table, select **Columns** \> **Modify columns** \> **Custom columns** \> **+ Column**.

3. Enter the column name and optional description.

4. Choose performance metrics for your custom formula. You can use the add, subtract, multiply, and divide operations.

5. Choose how you want to segment the data. For example: Device type, Network, Top vs. Other. If you want to see a ratio or sum of items, select the metric followed by the segment with no math function.

6. Choose whether to format the column values as a number, percent, or currency.

7. Select **Save**.

8. Under **Selected columns**, drag and drop the columns to put them in the order you want and then select **Apply**.

Create as many custom columns as you want. You can reuse custom columns on other page tables in your account, except for the **Accounts summary** page. Likewise, custom columns added to the **Accounts summary** page cannot be used on other pages.

## Use custom columns in trend charts

> [!NOTE]
> Not everyone has this feature yet. If you don't, don't worry—it's coming soon!

Custom columns appear with standard metrics in the chart metric picker. You can add custom columns to a trend chart to view their values over time. Trend charts and tables use the same underlying data, so their values are consistent.

<a id="GoalSegmentation"></a>

## Custom columns with conversion goal segmentation

![Show conversion goal performance metrics for your custom column.](<media/BA_CONC_CustomColumns_CreateNew.png>)

> [!IMPORTANT]
> Reporting for conversion goal segmentation is **not** currently supported for the following: Audience targeting, demographics, devices, labels, locations, Performance Max asset groups, Shopping campaign product groups, and search terms.

With conversion goal segmentation, you can understand conversion performance on a deeper level and make faster optimization decisions. This is supported at the account level.

Use it when you want to:

- Analyze conversion performance by goal with custom columns in reporting.

- Tailor reporting to your business goals with flexible segmentation.

- Optimize faster with goal-level insights.

- Expand your analysis with additional conversion metrics (e.g., All conversions, CPA, ROAS, and revenue).

![Show conversion goal performance metrics for your custom column.](<media/BA_CONC_CustomColumns_GoalName.png>)

**Add custom columns for conversion goal reporting**

1. Select the page you want to add columns to. For example, **Campaigns**, **Ad groups**, or **Keywords**.

2. Above the table, select **Columns** \> **Modify columns** \> **Custom columns** \> **+ Column**.

3. Enter the column name and optional description.

4. Select **Metric** below **Formula**.

5. Select **Conversions**.

6. Select **Conv.** or **All conv**.

7. Expand the **Goal name** section.

8. Search for the name of the conversion goal you want to add.

9. Select **Save**.

10. Under **Selected columns**, drag and drop the columns to put them in the order you want and then select **Apply**.
