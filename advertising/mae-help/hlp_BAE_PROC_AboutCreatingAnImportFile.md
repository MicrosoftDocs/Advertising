---
title: "Import data using a file"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BAE_PROC_AboutCreatingAnImportFile"
description: "You can import your campaigns from other advertising programs using a file."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/30/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Import data using a file

If you already have campaigns in other online advertising programs, you can import the data into Microsoft Advertising using a file. We provide an import template that you can manually fill out with your campaign info and then import into Microsoft Advertising.

## Few things to know about the file

- It must be a Excel or .csv (comma-separated values) file.

- It must be closed before you try to import it.

- The data must be in the correct order. If you download information from Google AdWords or another online advertising program, copy the information into the template, save it, and then import the saved file.

- We recommend that you remove duplicate keywords in the import file—for example, "Apple" and "apple" will appear as duplicates.

- We recommend that you remove keywords that are not allowed—for example, "gambling" and "firearms."

<div class="msa-expandos" data-multiple="false">

<details>
<summary>Create the file using a Microsoft Advertising template</summary>

First, you need to [export](<hlp_BAE_PROC_ExportCampaigns.md>) to get the latest template format.

1. Fill the template out with your campaign data.

2. Select **File** and then **Save as**.

3. Type a name for the import template. Use quotation marks around the name and include .csv at the end. For example, "YourFileName.csv". The quotation marks will not appear in your final file name but are used to prevent Excel from adding ".txt".

4. Select Unicode Text, and then select **Save**.

</details>

<details>
<summary>Import the file into Microsoft Advertising Editor</summary>

1. In Microsoft Advertising, select**Import Campaigns**, and then select**Import from file**.

2. If you have imported from a file in the past 90 days, you will see a table that tells you the **Date/Time** and **Uploaded file** that was imported along with:

   | Column Name | Description |
   | --- | --- |
   | **Summary** | Shows how many entities were imported successfully and how many had errors. Select the ellipsis ![ellipse](<media/BA_ScreenCap_DeliveryDetails.PNG>) to see details. |
   | **Actions** | If you had errors, you will see a link to download the error file which you can review. |

3. Select **Browse** and select the import file you've created, then **Continue**.

4. Use the drop-down lists to adjust any Microsoft Advertising column headings to match those in your import file, then select **Continue**.

5. Under **Choose Import Options**, do the following:

   - Choose the appropriate options for **What to import**, **Bids and budgets**, **Landing page URL**, **Tracking template**, **Ad extensions**, and **Microsoft Advertising**.

6. Select**Import**.

7. Review the **Import summary** to see what entities were newly added, updated or couldn't be imported (skipped).

8. If you want to review the details of the campaigns and make changes, select **View imported campaigns**.

> [!NOTE]
> Unmatched columns will not be imported.
>
> You can optionally edit destination URLs and choose to share identical sets of ad extensions between campaigns.
>
> You cannot update or delete existing ad extensions through file import.

</details>

</div>
