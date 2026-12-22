---
title: "About AI Max for Search campaigns"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_AboutAIMax"
description: "Learn how AI Max uses Microsoft AI to expand the reach of your Search campaigns and create ads that better match customer intent."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# About AI Max for Search campaigns

AI Max for Search campaigns uses Microsoft AI to help you reach additional relevant search queries and create ads that better match customer intent. It expands beyond your existing keywords, selects relevant ad creative and landing pages, and works within the campaign controls you configure.

AI Max is an optimization layer for an existing Search campaign. It isn't a separate campaign type, and you can turn individual AI Max features on or off based on your campaign needs.

## How AI Max works

AI Max combines the following features:

- **Search term matching** uses information from your landing pages and assets to help your ads appear for additional relevant searches beyond your existing keywords.

- **Text customization** automatically adjusts your ad copy to better match how people search.

- **Final URL expansion** sends potential customers to a page on your website that better matches their intent when the change is likely to improve ad performance.

You keep control over how AI Max operates. Negative keywords and other features help you guide your campaign, including:

- **Text guardrails** help you shape the creative our system generates. Use term exclusions to specify words or phrases that shouldn't be used, or use messaging guidelines to provide instructions about appropriate language and positioning.

- **Brand controls** help you shape the traffic your campaigns are eligible for by including or excluding specific brands from the start.

- **URL exclusions** ensure that we use only the pages on your website that you want us to use as a destination or to inform our matching and creative tools.

> [!NOTE]
> Messaging guidelines aren't available for everyone yet. If you don't have them, they'll be available soon.

## Before you begin

To use AI Max for Search campaigns, you need:

- An active Microsoft Advertising account.

- An eligible Search campaign.

- Permission to edit campaign settings.

For best results, configure conversion tracking and relevant conversion goals. Make sure the campaign has approved ads, accessible landing pages, and sufficient budget.

> [!NOTE]
> AI Max is available for eligible Search campaigns. Feature availability can vary by market, account, or platform.

## Turn on AI Max for an existing Search campaign

1. From the navigation menu, select **Campaigns**.

2. Select the Search campaign that you want to update.

   **Note:** Make sure your campaign is using a conversion-based bid strategy.

3. Select **Settings**.

4. Find **AI Max** and turn it on.

5. Review the available AI Max features:

   - **Search term matching**

   - **Text customization**

   - **Final URL expansion**

6. Turn each feature on or off based on your campaign needs.

7. Configure the available controls found under each feature, such as **Brand inclusions**, **Brand exclusions**, **Exclude specific URLs**, **Messaging guidelines**, and **Term exclusions**.

8. Review your changes, and then select **Save**.

## Use AI Max when creating a Search campaign

1. From the navigation menu, select **Campaigns**.

2. Select **Create campaign**.

3. Choose your campaign goal.

4. Select **Search** as the campaign type.

5. Enter the required campaign details, including the campaign name, website, location, language, and other settings.

6. In the **AI Max** section, review **Enable AI Max for your campaign**. AI Max is turned on by default for most advertisers in the supplied campaign-creation experience.

7. Review the available AI Max features:

   - **Search term matching**

   - **Text customization**

   - **Final URL expansion**

   - **Page feeds**

8. Turn each feature on or off based on your campaign needs.

9. Configure the available controls, such as **Brand inclusions**, **Brand exclusions**, **Exclude specific URLs**, and **Text guardrails**.

10. Review the campaign settings, and then select **Save** or **Publish campaign**.

## Update AI Max settings in bulk

Use a bulk sheet to apply consistent AI Max settings across multiple eligible Search campaigns without editing them one at a time. You need access to Microsoft Advertising and permission to update the campaigns.

> [!NOTE]
> The **Bulk upload** option is visible only to advertisers who manage multiple accounts.
>
> To opt in, enter TRUE for columns labeled **Enabled** and FALSE for columns labeled **Opt Out**.

1. From the top menu, select **Tools** \> **Bulk actions** \> **Bulk upload**.

2. Download or prepare the bulk sheet for the campaigns you want to update.

3. For each campaign, enter the values for the settings you want to enable:

   | Column | Column name | Value to opt in |
   | --- | --- | --- |
   | BF | **RSA Auto Generated Assets Enabled** | TRUE |
   | BU | **AI Max Enabled** | TRUE |
   | BV | **AI Search Enabled** | TRUE |
   | BW | **Search Term Matching Opt Out** | FALSE |
   | RV | **URL Expansion Opt Out** | FALSE |
   | RX | **Auto Gen Text Assets Opt Out** | FALSE |
   | RY | **Auto Gen Image Assets Opt Out** | FALSE |

4. To update term exclusions across campaigns, edit column VC.

5. If your account is enrolled in the messaging restrictions pilot, edit column VD to update messaging restrictions across campaigns.

6. Upload the completed bulk sheet and apply the changes.

7. Under **Uploads**, confirm that the upload status shows **Apply changes complete**.

8. Review the **Applied changes** summary for errors. If needed, select **Download all results** for details.

9. Check a few of the updated campaigns to confirm that AI Max and the selected settings are enabled.

## How to use automation guardrails with AI Max

**Configure text guardrails**

Use text guardrails to provide instructions that keep ad copy aligned with your brand and business goals.

1. In the campaign's **AI Max** settings, turn on **Text customization**.

2. Select **Edit text guardrails**.

3. For **Term exclusions**, specify the words or phrases that shouldn't appear in AI-generated assets. You can have up to 25 exclusions, with one entry per line.

4. For **Messaging guidelines**, provide instructions about messaging to emphasize or avoid in AI-generated assets, such as themes, claims, products, offers, or topics. You can have up to 40 guidelines.

5. Select **Save**.

**Exclude specific URLs**

Use URL exclusions to prevent final URL expansion from sending customers to specified pages or sections of your website.

1. In the campaign's **AI Max** settings, turn on **Final URL expansion**.

2. Select **Exclude specific URLs**.

3. Enter or paste the URL that you want to exclude.

4. Add any other URLs or rules that you want to exclude.

5. Select **Apply**.

**Use brand controls**

Brand controls help guide how search term matching handles queries associated with specific brands.

- **Brand inclusions** help your ads appear for search queries that mention selected brands. Turn on search term matching to use brand inclusions, and make sure your campaign has enough traffic to serve.

- **Brand exclusions** prevent your ads from appearing for search queries that mention selected brands.

- You can use an [existing brand list](<hlp_BA_CONC_BrandLists.md>) or select **Create new brand list**.

## Check that AI Max is turned on

After you save the campaign, return to its **Settings** page and confirm that **AI Max for Search campaigns** is shown as on. Check that the individual AI Max features and controls match the configuration you saved.

After the campaign begins serving, use reporting to review the search terms, ads, assets, and landing pages associated with AI Max. Allow sufficient time and traffic before evaluating performance.

## Import AI Max settings from Google Ads

When you import an eligible Google Ads Search campaign, Microsoft Advertising imports supported AI Max settings and maps them to the corresponding Microsoft Advertising settings by default.

To change this behavior, update **Import settings** before you run the import. After the import finishes, review the campaign's **AI Max** settings in Microsoft Advertising and make any needed changes.

Only supported settings are imported. A setting without an equivalent in Microsoft Advertising isn't imported and might require manual configuration.

Some Google Ads AI Max settings can also work at the ad group level. If a single ad group has these features enabled in Google Ads, the entire Microsoft Advertising campaign inherits that setting. However, you can turn it off while importing.

## Frequently asked questions

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Does AI Max create a new campaign type?</summary>

No. AI Max adds an optimization layer to an eligible Search campaign. It doesn't create a separate campaign type.

</details>

<details>
<summary>Can I control individual AI Max features?</summary>

Yes. You can turn individual AI Max features on or off and configure available brand, URL, and text controls.

</details>

<details>
<summary>How does AI Max find searches beyond my keywords?</summary>

Search term matching uses information from your landing pages and assets to identify additional relevant search queries.

</details>

<details>
<summary>How does AI Max choose ad text and landing pages?</summary>

Text customization adjusts ad copy to better match how people search. Final URL expansion can direct customers to a page on your website that better matches their intent when doing so is likely to improve ad performance.

</details>

<details>
<summary>Does AI Max respect negative keywords and other campaign controls?</summary>

Yes. AI Max continues to respect applicable campaign controls, including negative keywords, brand controls, URL exclusions, and text guardrails.

</details>

<details>
<summary>Can I use brand inclusions without search term matching?</summary>

No. Search term matching must be turned on to use brand inclusions.

</details>

<details>
<summary>What should I do if AI Max uses unwanted text or a landing page?</summary>

Use controls such as **Messaging guidelines** and **Term exclusions** to shape the text that appears in your ads. Use **Exclude specific URLs** to prevent final URL expansion from selecting specified pages or sections of your website. You can also refine brand controls and applicable negative keywords.

</details>

<details>
<summary>How do I know whether AI Max is active?</summary>

Open the campaign's **Settings** page and check that **AI Max for Search campaigns** is on. Also verify that its individual features and controls match your saved configuration.

</details>

<details>
<summary>What are some of the top use cases for AI Max?</summary>

Some of the best use cases for AI Max for Search include:

- Expanding reach beyond traditional keyword lists by using AI-powered search term expansion, which uses additional advertiser-provided content, including ad creative, keywords, and landing pages, to uncover incremental conversion opportunities.

- Creating relevant and personalized creative at scale, ensuring that each user sees the most compelling message possible.

- Optimizing landing page destinations to direct users to the most relevant landing page for improved conversion outcomes.

</details>

<details>
<summary>What are some best practices I can use with AI Max?</summary>

The best practices are similar to those used for [Performance Max](<hlp_BA_PROC_PmaxBestPractices.md>):

- Make sure you have conversion tracking set up and have recorded more than 30 conversions in the last month.

- Use all three features together. Search term matching, text customization, and final URL expansion work together to drive performance.

- Make sure your budget isn't too small, so it doesn't constrain campaign performance.

- Add as many creative assets as possible to your campaign, ideally a wide variety of assets that will resonate with your audience.

</details>

<details>
<summary>Can I enable AI Max on specific campaigns, or does it need to be enabled across all campaigns within an account?</summary>

AI Max is an optional campaign-level setting for both new and existing standard Search campaigns. It doesn't need to be enabled across the account. Unlike Google Ads, all Microsoft Advertising AI Max features, including search term matching, are available only at the campaign level.

</details>

</div>
