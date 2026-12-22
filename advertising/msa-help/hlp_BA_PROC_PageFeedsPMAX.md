---
title: "About Performance Max page feeds"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_PROC_PageFeedsPMAX"
description: "Learn all about page feeds for Performance Max."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# About Performance Max page feeds

> [!NOTE]
> You can set up and manage your page feeds with our API. [Learn more](<https://go.microsoft.com/fwlink/?LinkId=2271908>)

Page feeds let you specify which URLs your Performance Max campaigns should use with a spreadsheet. This helps ensure that we're indexing the URLs provided to enhance ad relevancy and drive performance.

After you [upload your page feed](<#UploadFeed>) and [associate it with your campaign](<#AssociateFeed>), we determine where your ads will direct customers. **Final URL expansion** and **URL rules and custom labels** control how URLs are selected:

- **Final URL expansion enabled:** This campaign setting expands the number of available URLs to use in ads to maximize performance and relevance. Ads may use any relevant URLs from your website, including those specified in your page feed.

  **Note:** When enabled, this setting may replace your Final URL with other relevant URLs on your website.

- **Final URL expansion disabled:** This campaign setting limits the number of available URLs to use in ads. Ads only use URLs from your page feed and your asset group's Final URL.

- **URL rules and custom labels:** This asset group setting allows you to target certain webpages on your website. URL rules send traffic to the most relevant pages of your website when it's likely to result in better performance. Custom labels are associated with your page feeds and allow you to focus on specific categories of pages to help generate relevant ads. See [below](<#AssociateFeed>) to learn more about how to add URL rules and custom labels.

See [below](<#AssociateFeed>) for instructions on how to enable or disable **Final URL expansion**.

Review this table to learn more about how we select URLs used in ads:

| Page feed associated | Final URL expansion enabled | URLs used in ads |
| --- | --- | --- |
| No | No | The asset group's Final URL only |
| Yes | No | Page feed URLs and the asset group's Final URL |
| Yes | Yes | Page feed URLs and other relevant pages from your website |

## Get started

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Create a page feed file</summary>

You can download the page feed template or create a CSV, TSV, XLS, or XLSX file that contains the following two columns:

| Column | What it is | What you need to know |
| --- | --- | --- |
| **Page URL** | Contains the URLs of your website to include in the feed. | Enter one URL per row. URLs must start with **https://** or **http://**. |
| **Custom label** | Labels that allow you to group the URLs within the feed. | <ul><li>Enter one or more labels per row, separated by a semicolon.</li><li>A maximum of 10 custom labels can be added per feed item (row).</li><li>This column is required in the upload but does not need to be populated.</li></ul> |

**Note**: You can have 100 feeds per account (this maximum number includes all feed types) and the maximum number of feed items (rows) per account is five million.

</details>

</div>

<a id="UploadFeed"></a>

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Upload a page feed file</summary>

1. From the navigation menu on the left, select **Tools** \> **Business data** \> **Page feeds**.

2. Select **Upload**.

3. Enter the **Name** of your feed file and choose the file to upload.

4. Select **Upload and apply**.

</details>

</div>

<a id="AssociateFeed"></a>

## Associate a page feed with your campaign

You can associate a page feed during campaign creation or in your campaign settings:

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Campaign creation</summary>

1. From the navigation menu on the left, select **Create**.

2. Choose **Drive conversions** or **Sell products** as your campaign goal.

3. Select **Performance Max**.

4. Below **Political advertising declaration**, you need to declare whether your campaign is intended for political advertising. If your campaign isn't intended for political advertising, select the checkbox next to **By selecting Continue, I confirm that this campaign is not intended for political advertising**. Otherwise, you must remove any political advertising from your campaign and then proceed. [Learn more about how we define political advertising.](<policies/hlp_BA_CONC_Policy_RestrictedPolitical.md>)

5. Select **Continue**.

6. (Optional) Select a Merchant Center store and add your product settings.

7. Add your asset group settings.

8. Under **URL rules and custom labels**, you can add URL rules and custom labels to target certain webpages on your website. URL rules send traffic to the most relevant pages of your website when it's likely to result in better performance. Custom labels are associated with your page feeds and allow you to focus on specific categories of pages to help generate relevant ads. **Note:** When a page feed is associated with your campaign and no URL rules are added, your ads will only use the URLs provided in your page feed which contain your asset group's **Final URL**. For example, if your asset group's **Final URL** is **contoso.co.dk/teahouse** and your page feed is formatted as **contoso.co.dk/tea/herbal**, we won't be able to match them and won't deliver any ads. [Learn more about adding URL rules and custom labels](<#AddingRulesLabels>).

9. Choose your **Start and end dates**.

10. Select **Save & go to next step**.

11. Choose your targeting settings.

12. Add your campaign details.

13. Under **Autogenerated assets** in your **Advanced campaign settings**, enable or disable **Final URL expansion** by selecting or clearing the checkbox.

14. Under **Page feeds**, choose the page feed you want to associate with your campaign from the dropdown menu.

15. Choose other campaign settings.

16. Select **Save & go to next step**.

17. Choose your budget settings.

18. Select **Save & go to next step**.

19. Review your campaign summary.

20. Select **Go live** or **Don't go live**.

</details>

</div>

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Campaign settings</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaign settings**.

2. Select the appropriate Performance Max campaign.

3. Under **Autogenerated assets** in your **Advanced campaign settings**, enable or disable **Final URL expansion** by selecting or clearing the checkbox.

4. Under **Page feeds**, choose the page feed you want to associate with your campaign from the dropdown menu.

5. Select **Save**.

</details>

</div>

<a id="AddingRulesLabels"></a>

## Adding URL rules and custom labels to your asset group

- **URL rules**: Use the “contains” operator to target URLs, categories, page titles, or page content that contains specific words or a specific sequence of characters. If you use the "and" condition (for example, URL contains "food" and URL contains "delivery"), make sure that you have webpages that meet all the specified conditions on your website.

- A "page title" is the text that appears at the top of a webpage in your website's code. It's the text in this area:

  ```
                    <head>
  
                      <title>This is the page title</title>
  
                    </head>
                  
  ```

- "Page content" is the visible text on a webpage in your website's code. It's the text between these tags:

  ```
                    <body></body>
                  
  ```

- **Custom labels**: Use custom labels from your page feeds to specify which categories of pages you want to target to help generate ads. Add custom labels from your page feed if you want your asset group to locate URLs from your page feed. To use custom labels, you must associate a page feed with your campaign.
