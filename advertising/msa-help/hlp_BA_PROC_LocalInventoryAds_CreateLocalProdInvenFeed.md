---
title: "How do I create local product inventory feeds?"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_PROC_LocalInventoryAds_CreateLocalProdInvenFeed"
description: "Learn about creating the local product inventory feed, which is needed for the list of products that you sell in each store specifically for your Local Inventory Ads."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# How do I create local product inventory feeds?

> [!NOTE]
> Learn more about where [Local inventory ads are available](<hlp_BA_CONC_Countries.md>).

After creating a local products feed, you need to create a local products inventory feed for your Local Inventory Ads. The local products inventory feed is needed for the list of products that you sell in each store specifically.

## What is the difference between local product inventory and local product inventory update feeds?

Because your inventory price and quantity change frequently by store, you can use local product inventory update feeds for up-to-date information of your local inventory ads.

When submitting via FTP:

- **Local product inventory feeds** include all of your inventory for all of your stores. You submit the feed on a daily basis.

- **Local product inventory update feeds** are used only for frequently changing details like the price and quantity of your items in specific stores.

## Availability

We are working with retailers who have physical stores in the United Kingdom and United States.

## How do I create a local products inventory feed?

1. Create a feed file that is tab-delimited plain text with the following extensions: TXT, ZIP, GZ, GZIP, TAR.GZ, TGZ. We only support XML files if it is an existing Google-formatted XML file.

2. Include the following attributes in your local product inventory feeds.

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Required attributes</summary>

| Field name | Description | What you need to know |
| --- | --- | --- |
| store code | A unique code for the item. <p><strong>Example:</strong> <br />1234</p><p><strong>Requirements:</strong> <br /> Alphanumeric</p> | <ul><li>Code must be unique for each store.</li></ul> |
| itemid | A unique identifier for the item. <p><strong>Example:</strong> <br />ISI1</p><p><strong>Requirements:</strong> <br /> 50-character limit</p> | <ul><li>ID must be unique for each item in your catalog.</li><li>If you have multiple feeds, IDs of items across different feeds still need to be unique.</li><li>Special ASCII characters (for example, asterisk (*), comma (,), backslash (\), ampersand (&amp;), etc. are allowed.</li></ul> |
| quantity | The number of items available in stock. <p><strong>Example:</strong> <br />20</p><p><strong>Requirements:</strong> <br /> Numeric value</p> | <ul><li>if an item is temporarily out of stock, include "0".</li></ul> |

</details>

<details>
<summary>Optional attributes</summary>

| Field name | Description | What you need to know |
| --- | --- | --- |
| price | Base price, excluding tax and shipping, submitted in local currency. <p><strong>Example:</strong> <br />23.99</p><div><strong>Requirements:</strong> <br /> Numeric <p>0.00 to 10000000.00 (10 million)</p><p>Use two decimal places and no symbols (e.g. $).</p></div> | <ul><li>The price from the landing page of your offer must be the same price as indicated in the feed.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>For the US, exclude tax in the price. For the UK, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The pricing update can take up to six hours to process.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| sale\_price | Item's sale price, excluding tax and shipping <p><strong>Example:</strong> <br />20.99</p><p><strong>Requirements:</strong> <br /> Numeric; Range is 0.00 to 10000000.00 (10 million); No symbols ($)</p> | <ul><li>For the US, exclude tax in the price. For the UK, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The pricing update can take up to six hours to process.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| sale\_price\_effective\_date | Sale's start and end date and time <p><strong>Example:</strong> <br />2013-11-05T08:15-05:00/2013-11-10T09:30-05:00</p><p><strong>Requirements:</strong> <br /> Alphanumeric; Start date must be earlier than end date. <br /> Date and time format: YYYY-MM-DD followed by the letter 'T', the time of day followed by an expression for the time zone as defined by the ISO 8601 standard.</p> | <ul><li>The end date needs to be in the same format.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>For items on sale, submit both the sale price and sale effective date attributes. If you update the sale price attribute but not the sale price effective date, the sale price will continue to be used for your item.</li></ul> |
| availability | Availability of item <p><strong>Example:</strong> <br /> in stock <br /> out of stock <br /> preorder <br /> on display to order</p><div><strong>Requirements:</strong> <br /> Valid options: in stock, out of stock, preorder, on display to order. <p>Default is "in stock."</p></div> | <ul><li>If no values are provided, the availability will be set to "in stock" by default.</li><li>Uploading an item for the first time will be pending review until the availability has been successfully reviewed. Updating the availability of an existing item will be reverted to the pending review status until it has been processed again. The update can take up to 6 hours to process.</li><li>“in stock” products are available for sale and the advertiser is accepting and fulfilling orders.</li><li>“out of stock” products are either unavailable or the advertiser wants to exclude these products from being served temporarily.</li><li>“preorder” products haven't been released yet but advertiser will accept orders and ship at the availability date.</li><li>“on display to order” products are available for viewing and ordering in-store, but they cannot be picked up on the same day. If this option is selected, the value provided for quantity attribute will be ignored.</li><li>Mapping details: <br />in stock: InStock, LimitedAvailability <br />out of stock: Discontinued, OutOfStock, SoldOut <br />preorder: PreOrder, PreSale <br /> on display to order: on display to order, on_display_to_order</li></ul> |
| weeks of supply | The estimate of how many weeks of inventory you have. <br />**Example**: <br />3.5 | <ul><li>Divide the quanitiy of the items available by the average of weekly items sold.</li></ul> |
| pick up method | Pick-up options available for the store. <br />**Example**: <br />reserve <br />**Requirements**: <br />buy, reserve, and not supported | <ul><li>buy: The purchase occurs online.</li><li>reserve: The item is reserved online but purchased in-store.</li><li>not supported: The item is available only online and not for store pick-up.</li><li>Can either be at the local feed level or the inventory feed level.</li><li>The store level values in the inventory feed will override the national level values from the local products feed.</li></ul> |
| pick up sla | The expected date that an item is available for pick-up. <br />**Example**: <br />same day <br />**Requirements**: <br />same day, next day | <ul><li>same day: The item is available for pick-up the same day it was ordered.</li><li>next day: The item is available for pick-up the day after it was ordered.</li><li>Can either be at the local feed level or the inventory feed level.</li><li>The store level values in the inventory feed will override the national level values from the local products feed.</li></ul> |

</details>

<details>
<summary>How do I submit local product feeds?</summary>

Once you created your local products feed, you must submit your product information through Microsoft Merchant Center.

1. From the navigation menu on the left, select **Tools** \> **Merchant Center** \> **Feeds**.

2. Select **Create feed**.

3. Enter the **Feed name** and then select the **Feed type**. You can select from three different feed types: local product inventory, local product inventory update, and local product feed.

4. Select the **Country of sale**.

5. Select the **Language**.

6. Select the **Input method** and then enter the feed input method details. You can opt to Automatically download file from URL, upload file using FTP/SFTP, or manually upload file.

7. Select **Save**.

</details>

</div>
