---
title: "How do I create and submit local product inventory update feeds?"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_PROC_LocalInventoryAds_CreateLocalProdInvenUpdateFeed"
description: "Make updates easily to frequently updated product inventory attributes with local product inventory update feeds."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# How do I create and submit local product inventory update feeds?

> [!NOTE]
> Learn more about where [Local inventory ads are available](<hlp_BA_CONC_Countries.md>).

For product inventory attributes that are updated frequently, like price and quantity, you can easily make updates using local product inventory update feeds.

## When should I use the local product inventory update feed?

We recommend that you submit your full local product inventory feed once a day. But when you want to update only the price and quantity attributes that have already been submitted in your main local product inventory feed file, you can do so without having to update the entire feed.

## Availability

We are working with retailers who have physical stores in the United Kingdom and United States.

## Upload feed file via FTP (Files under 1GB)

You can use this option if the feed file is smaller than 1GB. This is the recommended option if the feed file is larger than 4MB.

When submitting via FTP:

- The file name must be in the following format: inventoryfeed\_{market}.txt (for example, inventoryfeed\_enus.txt).

- The supported market values are enus, enuk, dede, frfr, enau, enca, and enin.

- The file name is case sensitive.

- If you send the file with a zip file, both the zip file name and the file name must follow the naming format above.

**FTP server requirements**

The recommended FTP upload mechanism is via an FTP program. It is however possible to do so via the command line or custom scripts (such as Python's ftplib.FTP module). The FileZilla FTP client is recommended for all platforms.

Use the following settings for file transfer with your FTP client:

- Host: ftps://feeds.adcenter.microsoft.com

- Username: Your store's FTP user name. Your user name must be 6 - 64 characters and cannot include any special characters. Use only a - z, A- Z, and 0 - 9.

- Password: Your store's FTP password

- Transfer Mode: Passive

Learn more about [FTP uploads](<hlp_BA_CONC_BMCFTPRequirements.md>).

The feed contains the following attributes, as detailed below:

| Field name | Description | What you need to know |
| --- | --- | --- |
| store code | A unique code for the item. <p><strong>Example:</strong> <br />1234</p><p><strong>Requirements:</strong> <br /> Alphanumeric</p> | <ul><li>Code must be unique for each store.</li></ul> |
| itemid | A unique identifier for the item. <p><strong>Example:</strong> <br />ISI1</p><p><strong>Requirements:</strong> <br /> 50-character limit</p> | <ul><li>ID must be unique for each item in your catalog.</li><li>If you have multiple feeds, IDs of items across different feeds still need to be unique.</li><li>Special ASCII characters (for example, asterisk (*), comma (,), backslash (\), ampersand (&amp;), etc. are allowed.</li></ul> |
| quantity | The number of items available in stock. <p><strong>Example:</strong> <br />20</p><p><strong>Requirements:</strong> <br /> Numeric value</p> | <ul><li>If an item is temporarily out of stock, include "0".</li></ul> |
| price (optional) | Base price, excluding tax and shipping, submitted in local currency. <p><strong>Example:</strong> <br />23.99</p><div><strong>Requirements:</strong> <br /> Numeric <p>0.00 to 10000000.00 (10 million)</p><p>Use two decimal places and no symbols (e.g. $).</p></div> | <ul><li>The price from the landing page of your offer must be the same price as indicated in the feed.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>For the US, exclude tax in the price. For the UK, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The pricing update can take up to 6 hours to process.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Upload feed file</summary>

You can use this option if the feed file is smaller than 4MB.

1. From the navigation menu on the left, select **Tools** \> **Merchant Center** \> **Feeds**.

2. Select **Create feed**.

3. Enter the **Feed name** and then select the **Feed type**. You can select from three different feed types: local product inventory, local product inventory update, and local product feed.

4. Select the **Country of sale**.

5. Select the **Language**.

6. Select the **Input method** and then enter the feed input method details. You can opt to Automatically download file from URL, upload file using FTP/SFTP, or manually upload file.

7. Select **Save**.

</details>

<details>
<summary>File format requirements</summary>

- File must be tab delimited plain text with extensions: TXT, ZIP, GZ, GZIP, TAR.GZ, TGZ. XML files are also accepted (if Google-formatted).

- The file name must be in the following format: inventoryfeed\_{market}.txt (for example, inventoryfeed\_enus.txt).

- If uploading via FTP, the file name of TXT or XML files have to match the file name specified for a catalog’s settings. \
  In the case of compressed text format, the compressed TXT file inside the archive (ZIP, GZ, GZIP, TAR.GZ, TGZ) must have the matching file name.

- File must start with a single header row

- Each product offer has to be on a separate line of the file

- Do not include HTML in the text files

- Do not include trailing tabs at the end of lines

- Do not include tabs or line breaks in the middle of offer attributes

- Special/Invalid characters will cause processing problems. Learn more about Accepted Symbols in Feed Files next

</details>

<details>
<summary>Accepted symbols in feed files</summary>

Here are the symbols/special characters and what attribute they are accepted in.

| Symbols | Where you can use |
| --- | --- |
| Period \[.\] | Prices, URLs |
| Colon \[:\] <br />Question \[?\] <br />Forward-slash \[/\] <br />Equal \[=\] | URLs |
| Hyphen \[-\] | Offer Identifiers where this is valid (eg: ISBN, MPN) |
| Pipe \[\|\] <br />Comma \[,\] <br />Greater \[\>\] | Multi-value fields (MerchantCategory, B\_Category, ads\_label) |
| Any Unicode symbol | Brand, Title, Description |

</details>

</div>
