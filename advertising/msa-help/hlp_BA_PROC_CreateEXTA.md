---
title: "How to create or edit expanded text ads"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_PROC_CreateEXTA"
description: "Expanded text ads are displayed on the Microsoft Search Network on computers, tablets, and smartphones. To help make editing text ads easier, you can make changes to multiple text ads at the same time."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# How to create or edit expanded text ads

> [!IMPORTANT]
> **Advertisers can no longer create new or edit existing Expanded Text ads or Standard Text ads.**
>
> Existing Expanded Text ads continue to serve, and you can still view reports on their performance. You can still pause, enable, or remove your expanded text ads.
>
> Standard Text ads stopped serving in February 2025.
>
> We recommend upgrading your Expanded Text ads and Standard Text ads to Responsive Search ads. [Learn more](<hlp_BA_CONC_ResponsiveSearchAds.md>)

Expanded text ads contain three fundamental visual elements: the ad title (which can have up to three segments), the [display URL](<reference/glossary.md#display_URL>), and the ad text.

![An example of an expanded text ad.](<media/BA_Misc_ExpandedTextAd.jpg>)

You can further enhance your expanded text ad with [ad extensions](<hlp_BA_CONC_AboutAdExtensions.md>) and [Automated Extensions](<hlp_BA_CONC_AutomatedExtensions.md>).

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Create a new expanded text ad</summary>

> [!NOTE]
> Before you submit an ad, make sure it meets Microsoft Advertising policies, so it can be active and made available online as quickly as possible. To learn more, see [Introduction to Microsoft Advertising Network Policies](<policies/hlp_BA_CONC_Policy_Introduction.md>).

1. From the navigation menu on the left, hover over **Campaigns** and select **Ads & extensions** \> **Ads**.

2. Select **Create ad**.

3. Choose an **Ad group** from the dropdown list.

4. For **Ad type**, select **Expanded text ad**.

5. Enter your landing page URL in the **Final URL** box. **Note**: Your final URL — including prefix (e.g., "www."), suffix (e.g., ".com"), and any [tracking templates](<hlp_BA_CONC_GoogleAnalytics.md>) — must be no longer than 2,048 characters. However, your final URL **domain** (everything in your final URL before the first slash or tracking template) must be no longer than 67 characters.

6. Enter three parts of your ad title, each up to 30 characters long. The third title is optional.

7. Similarly, you can also enter two parts of the URL path customers will see in your ad, each up to 15 characters long.

8. Enter the ad text to appear below the path, up to 180 characters long (up to two 90-character descriptions). The second description is optional.

9. Select **Save**.

> [!NOTE]
> The combined ad title and ad text must be at least three words long.
>
> These character limits include spaces and any default [dynamic text](<reference/glossary.md#dynamic_text>). [Learn more about dynamic text](<hlp_BA_CONC_AboutParameters.md>)
>
> If your final URL includes "http://", these characters do not count against the character limit. However, if it includes "https://", these characters **do** count against the character limit.
>
> Keep in mind that double-width characters — such as Chinese characters — count as two characters each.
>
> Ad titles, paths, and ad text cannot contain scripts, HTML, or other markup language.

</details>

<details>
<summary>Change an existing expanded text ad</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Ads & extensions** \> **Ads**.

2. In the table,  select the pencil icon ![pencil icon](<media/BA_icon_edit.png>)  next to the ad you would like to change.

3. Enter your changes.

4. Select **Save**.

</details>

<details>
<summary>Edit multiple expanded text ads at once</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Ads & extensions** \> **Ads**.

2. In the table, select the checkbox next to the ads you want to edit and select **Edit** \> **Change ads**.

3. To replace text in multiple ads:

   1. In the **Action** list, select **Find and replace text**, and then select the field in which you would like to replace the text.

   2. In the **Find** box, enter the text you want to replace.

   3. In the **Replace with** box, enter the new text you want to use.

   4. Select **Save**.

4. To append text:

   1. In the **Action** list, choose **Append text**.

   2. Choose the field in which you want to append the text.

   3. In the **Append text** box, enter the text you want to add.

   4. Choose whether to add the text before or after existing text.

   5. Select **Save**.

5. To change the case:

   1. In the **Action** list, choose **Change case**.

   2. Choose the field in which you want to change the case of the text.

   3. Choose whether you want the text to be title case, sentence case, or lowercase.

   4. Select **Save**.

6. To change current ad text to entirely new ad text:

   1. In the **Action** list, choose **Set text**.

   2. Enter the new text you want to use for your ads.

   3. Select **Save**.

</details>

<details>
<summary>Create expanded text ads using Microsoft Advertising recommendations</summary>

If you have one or more ad groups that don't contain any active ads, you may receive an email or a notification letting you know we have recommendations for automatically created expanded text ads. The automatically created ads can be based on high-performing ads elsewhere in the campaign, paused ads in the ad group, or other factors. [See if you have any recommendations.](<hlp_BA_CONC_Recommendations.md>)

> [!NOTE]
> By using recommendations, you will create basic expanded text ads and have the chance to customize their ad copy. If you want to set up [tracking or URL parameters](<hlp_BA_PROC_UETv2MobileApp.md>) for these ads, you will need to edit them in your **Ads** tab.
>
> Newly-created ads in this ad group will not start running immediately, as they will go through our standard review process. Most reviews are completed within a day.

</details>

</div>

To get more tips to make your ads more relevant to what users are looking for, see [About improving ad relevance](<hlp_BA_CONC_AboutIncreasingAdRelevance.md>). Improving your ads' relevance not only can increase your customer traffic (that all-important [click-through rate](<reference/glossary.md#clickthrough_rate>)), but can also improve their [position](<reference/glossary.md#position>) on the Bing, AOL, and Yahoo search results pages and even improve your quality score.

> [!NOTE]
> You can also [copy expanded text ads from one ad group or campaign to another](<hlp_BA_PROC_CopyPaste.md>).

For more information on expanded text ads, see our [expanded text ads FAQ](<hlp_BA_CONC_EXTA_FAQ.md>).
