---
title: "About using negative keywords to reach the right customers"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BAE_CONC_AboutNegativeKeywords"
description: "Negative keywords help prevent your ads from showing when a search includes terms that are irrelevant to your business. Use them to refine your targeting and improve ad performance. Negative keywords are words or phrases that prevent your ad from appearing when a search includes those terms."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/30/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# About using negative keywords to reach the right customers

Negative keywords help prevent your ads from showing when a search includes terms that are irrelevant to your business. Use them to refine your targeting and improve ad performance. Negative keywords are words or phrases that prevent your ad from appearing when a search includes those terms.

**Example:** If you sell tennis shoes, you might want to exclude searches for tennis courts. Adding ` courts ` as a negative keyword ensures your ad won’t show for that query.

The following diagram is an example. On the left are several queries. Now we filter those queries through your negative keyword list. In this case we use just one negative keyword entry: ` women's shoes `. The table shows the result of setting that keyword to either a negative phrase match or an exact match. Using negative phrase match for your negative keyword has a more significant impact on your potential ad displays, with only two of the original four queries being eligible to trigger a display.

## Example

**Keyword (broad match):** wide shoes

**Negative keyword:** women's shoes

| Search query | Negative EXACT | Negative PHRASE |
| --- | --- | --- |
| men's wide shoes | ![Yes, Picture](<media/Global_Icon_CheckMark.png>) | ![Yes, Picture](<media/Global_Icon_CheckMark.png>) |
| women's wide shoes | ![Yes, Picture](<media/Global_Icon_CheckMark.png>) | ![Yes, Picture](<media/Global_Icon_CheckMark.png>) |
| women's shoes | ![No, Picture](<media/Global_Icon_Xmark.png>) | ![No, Picture](<media/Global_Icon_Xmark.png>) |
| wide women's shoes | ![Yes, Picture](<media/Global_Icon_CheckMark.png>) | ![No, Picture](<media/Global_Icon_Xmark.png>) |

![Yes, Picture](<media/Global_Icon_CheckMark.png>) = Ad eligible to display

![No, Picture](<media/Global_Icon_Xmark.png>) = Ad will not display

## Negative keyword match types

There are two negative keyword match types:

- **Negative phrase match:** Your ad won’t show if the search query contains the exact phrase, in the same order, even if other words are included.

- **Negative exact match:** Your ad won’t show if the search query matches the exact phrase, with no extra words or characters. Please note that your ads may still appear for search queries that include additional words or characters.

## Where to add negative keywords

![Negative keyword options](<media/BA_CONC_AboutNegativeKeywords_NegKeywords.png>)

You can apply negative keywords at different levels:

- **Accounts:** Applies to Search, Shopping, and Performance Max campaigns associated with your account and supplements the keywords you add to individual campaigns and ad groups. This means that negative keywords added at the account level will be used in addition to any negative keywords you set at the campaign and ad group level. You can create one list at the account level that contains up to 1,000 negative keywords.

- **Campaigns:** Applies to all keywords in a campaign. Be aware that negative keywords assigned at the campaign level will also be applied at the ad group level (in addition to any ad group-specific negative keywords). Each campaign can contain thousands of negative keywords.

- **Ad groups:** These negative keywords will be applied to the ad group in addition to any negative keywords set up at the campaign level. Each ad group can contain thousands of negative keywords.

- **Negative keyword list:** Create a reusable list and apply it to multiple campaigns.

## How to add a negative keyword

1. Select the campaign or ad group from the tree view in the left pane.

2. Select **Negative keywords** under **Keywords and targeting**.

3. In the data view, select **Add negative keyword**.

4. Choose **Add ad group negative keyword** or **Add campaign negative keyword**.

5. Type your keyword and select a match type.

**Note:** It’s important that you don’t type a minus sign (-) before negative keywords.

## How to add multiple negative keywords

1. Select the campaign or ad group from the tree view.

2. Select **Negative keywords** under **Keywords and targeting**.

3. In the data view, select **Make multiple changes**.

4. Choose one of the following: - Add/update multiple ad group negative keywords - Add/update multiple campaign negative keywords

5. In the dialog box: - If your list includes campaign and ad group names, check **My negative keyword data includes campaign and ad group names**. - If not, leave it unchecked.

6. Under **Select location**, choose the campaigns or ad groups to update.

7. Select **Insert headings**.

8. Enter one keyword per line in the text box.

9. Select **Next**, map the columns, and select **Import**.

10. Review your changes and select **Close**.

## How to add account-level negative keywords

1. From the **Shared Library**, select **Account negative keywords**.

2. In the data view, select **Add account negative keyword**.

3. Enter a keyword.

4. Select a match type.

## Will my ad show up?

Think of the negative keyword process as two steps:

1. **Match keywords to the search query** If you bid on a keyword and you have a match (broad, phrase or exact) with the customer's search query or other input, it means your ads are eligible to be displayed and you move to step 2. If there is not a match, stop here. Your ads are not eligible to be displayed.

2. **Filter using negative keywords** Microsoft Advertising now takes a look at the search query or other input and compares it to your negative keywords. If there's a match (phrase or exact - depending on what you set up for your negative keywords), that particular keyword is filtered out and your ad will not be eligible for display.

> [!NOTE]
> You can import negative keywords from an Excel file or a .csv file.
>
> Microsoft Advertising does not support keyword-level negative keywords. If you're using third-party or custom applications to add negative keywords, those applications might allow you to enter keyword-level negative keywords. However, Microsoft Advertising will not use them when filtering queries. It is therefore important that you avoid using keyword-level negative keywords and instead add those negative keywords to the ad group or campaign level.
>
> You cannot use the following characters and character combinations in your negative keywords: ` , ` (comma), ` \n `, ` \t `, ` \r `.
