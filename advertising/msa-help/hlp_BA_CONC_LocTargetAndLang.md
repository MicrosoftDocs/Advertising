---
title: "How does ad language and location targeting affect who can see my ads?"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_CONC_LocTargetAndLang"
description: "When determining if your ads are eligible to be displayed, Microsoft Advertising uses both your ad language and location target settings. Both criteria must be met in order for an ad to display."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# How does ad language and location targeting affect who can see my ads?

> [!NOTE]
> Ad language and location targeting can only be set at the campaign level for App Ads campaigns and Performance Max campaigns.
>
> You can't change ad languages in Audience campaigns.

<!-- -->

> [!NOTE]
> Microsoft Advertising [Support](<https://go.microsoft.com/fwlink/?LinkId=2189081>) may not be available for all languages.

Microsoft Advertising's language targeting allows you to target your ads to customers based on your specified ad language. Simply select your customers' language. Microsoft Advertising uses several signals to determine whether your ad will display to a potential customer based on the ad language you set, including search query language, publisher country language, and the customer's language setting. For a list of languages your ads can serve in, see [About language options in Microsoft Advertising](<hlp_BA_CONC_AboutLanguageOptions.md>). For a list of countries/regions where your ads can display, see [Market availability for Microsoft Advertising and its features](<hlp_BA_CONC_Countries.md>)

Here are the steps you take to determine where your ads are shown:

1. **Set ad language**. Select your customers' language. Your ads will be eligible to display on search queries with keyword matching if the search query language or user language settings match your ad language (unless otherwise prohibited by market).

2. **Select location target settings**. When selecting your location targets, you can choose from:

   - All available countries/regions

   - Selected countries/regions and states/provinces

   - Selected counties within the United States

   - Selected cities, metro areas, and postal codes\*

     **\*Note:**

     - **Not all postal codes are supported for targeting exactly within their boundaries. If you target an unsupported postal code, it will be converted into a radius target (see below).**

     - **For Canadian and UK postal codes, only the first segment (for Canada, the first 3 characters; for UK, the first 2-to-4-character segment) is recognized. If you enter the second segment, you will only be able to use radius targeting.**

     - **The boundaries of some postal codes in Australia, Canada, France, Germany, and United Kingdom do not appear accurately on the map you see in Microsoft Advertising, but targeting within them will still function accurately.**

   - A specified radius around a postal code, coordinates\*, landmark, or area

     **\*Coordinates can be searched for in the format "\[latitude\], \[longitude\]" with the degrees in decimal form — for example, "44.590,-104.716".**

   - Use Microsoft Advertising Editor to manage campaign location targeting and make bulk updates. You can target locations such as countries/regions, states/provinces, cities, metro areas, and postal codes.

     To upload multiple campaign location targets from a spreadsheet:

     1. Prepare your spreadsheet.

        - Make sure the file contains only one worksheet.

        - If your workbook contains multiple worksheets, move each worksheet to a separate file.

        - Save a backup copy of the original file.

     2. Open Microsoft Advertising Editor.

     3. Select **Import** \> **Import from a file**.

     4. Browse to and select your spreadsheet file.

     5. Map the import data to the appropriate fields.

        - Verify that each column is mapped correctly.

        - Columns that don't match a field are marked as **Not importing** by default.

     6. Select **Next**.

     7. Review the default import settings and make any necessary changes.

     8. Select **Next**.

     9. In the Import Wizard, review the summary and confirm that the number of campaign location targets matches the information in your file.

     10. If a skipped items report is available, download and review it.

     11. Resolve any errors or issues identified in the skipped items report.

     12. Select **Post** to apply your changes.

     13. Verify that the import completed successfully and that all location targets were added as expected. **Note**: Review the skipped items report before posting your changes to identify and correct any issues that may prevent location targets from being imported.

   - Please note if you're using this feature in Smart mode, it's only available in United States and Canada. For more information, see [Get to know your Microsoft Advertising account modes](<hlp_BA_CONC_SmartVsExpert.md>).

   > [!IMPORTANT]
   > Microsoft Advertising will honor your location targeting settings and exclude locations you don't want to target. However, location targeting and exclusions may not always work because of factors beyond the control of Microsoft Advertising, such as a customer's device settings or the inherent limits of geolocation via GPS, IP addresses, Wi-Fi networks, and Bluetooth.

3. **Select advanced location targeting options**. In addition to selecting your location target settings, you can:

   - Show ads to people in your targeted location.

   - Show ads to people in, searching for, or viewing webpages about your targeted location.

4. **Multiple language targeting**. If you are targeting countries/regions that speak different languages, you can also target different languages. During campaign creation, in your Campaign settings you will see the option to target multiple languages. This allows you to have different ad groups in the same campaign show ads on websites in different languages. Remember that Microsoft Advertising doesn't translate your ads. It's a good idea to write your ads in the language you are targeting.

   > [!NOTE]
   > When the feature is enabled, your campaign languages will match the languages of all the ad groups in that campaign by default. For example, if a campaign has three ad groups with language set to English, German, and French, then the campaign languages will be set to English, German, and French. You can subsequently change this setting. If you want the campaign to target multiple languages, you can update the ad groups using the **Use my campaign settings** option. (Note: If all of the ad groups in a campaign are set to the same language, then enabling this feature will not affect the campaign's language setting.) You can still have an ad group level language setting if you want the ad group to target one specific language. The ad group language, if set, will override the campaign settings. If there is no ad group language, then all the campaign languages will apply to the ad groups.

Both the location targeting criteria and the language setting criteria must be met in order for an ad to be eligible for display. Of course your other targeting settings, beyond location, will also have an impact on the determining if the ad should be shown to the searcher.

For example, let's say you set your ad language to German. Because your ads are specific to a market, you decide to select your location target to Berlin, and even more specifically, show your ads only to people in your targeted location. Now, your ads will only show to searchers physically located in Berlin. For more information about targeting, see [How can I get my ads in front of my customers?](<hlp_BA_CONC_Targeting.md>)
