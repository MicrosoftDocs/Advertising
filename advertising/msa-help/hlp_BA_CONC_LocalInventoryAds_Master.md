---
title: "Setting up Local inventory ads"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_LocalInventoryAds_Master"
description: "This is your one-stop shop to get set up with Local inventory ads."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Setting up Local inventory ads

> [!NOTE]
> Learn more about where [Local inventory ads are available](<hlp_BA_CONC_Countries.md>).

We'll show you how set up Local inventory ads, walking you through the steps you must take in order.

Need a refresher on Local inventory ads? Check out [What are Local Inventory Ads?](<hlp_BA_CONC_LocalInventoryAds_Intro.md>)

# [1. Provide store location data](#tab/tabone)

You must import store location data from your Google Business Profile account to Microsoft Advertising. This is currently the only way to get your store location data set up Local inventory ads. You can set up an automated feed for your location data by linking your Microsoft Advertising account to your Google Business Profile account.

<div class="msa-expandos" data-multiple="true">

<details>
<summary>How do I connect my Google My Business account?</summary>

Before you get started, here are a couple of things to keep in mind:

- The automated feed can only be set up in Microsoft Advertising. The grid in **Tools** \> **Business locations** will only display location feed items that have been imported into Microsoft Advertising from Google Business Profile. If the location is deleted in Google Business Profile, it will be deleted in Microsoft Advertising as well.

- Entries that were deleted in Microsoft Advertising will still be displayed. To see only the active business locations, you can filter the list to display **All but removed**.

- Once the automated business data feed is set up, the data is refreshed every 24 hours.

1. From the navigation menu on the left, select **Tools** \> **Business locations**.

2. Select **Choose import options** and sign in to your Google Business Profile account.

3. Select the account you want to import and select **Continue**.

4. Optional: Filter import details. When you add a filter, only locations that meet the conditions will be imported to Microsoft Advertising.

5. Select **Import**.

</details>

<details>
<summary>What are the required Google My Business fields that I will need?</summary>

- Country code

- Business name

- Address line 1

- City

- Province name

- State or province code

- Postal code

- StoreCode

- Store hours

  - SundayHours

  - MondayHours

  - TuesdayHours

  - WednesdayHours

  - ThursdayHours

  - FridayHours

  - SaturdayHours

</details>

</div>

# [2. Submit local products information](#tab/tabthree)

For Local inventory ads, you must [create and submit a primary feed](<hlp_BA_CONC_BMCWhatIsCatalog.md>) and enable Local inventory ads under the **Destinations** setting. A primary feed contains all the products that you sell in your stores with attributes describing the products. For a list of required attributes, see [Product attributes](<hlp_BA_CONC_AboutBingMerchantCenterCatalogFile.md>).

## How do I submit local products?

Once you've created your local products feed, you must submit your product information through Microsoft Merchant Center.

1. From the navigation menu on the left, select **Tools** \> **Merchant Center**.

2. From the page menu, select **Feeds**.

3. Select **Create feed**.

4. Enter the **Feed information**. Enter the **Feed name**, select the **Location**, and select **Local product** or **Local product inventory** from the **Feed type**.

5. Choose **Local inventory ads** as your **Destination**. This enables you to show products to potential customers who are searching on the web near a brick-and-mortar location.

6. Select the **Input Method**. You can manually upload, upload via FTP, or automatically download from a URL.

7. Select **Create feed**.

# [3. Upload inventory information](#tab/tabfour)

After creating a local products feed, you need to create a local products inventory feed for your Local inventory ads. The local products inventory feed is needed for the list of products that you sell in each store specifically.

## What is the difference between local product inventory and local product inventory update feeds?

Because your inventory price and quantity change frequently by store, you can use local product inventory update feeds for up-to-date information of your local inventory ads.

When submitting via FTP:

- **Local product inventory feeds** include all of your inventory for all of your stores. You can submit the feed on a daily basis.

- **Local product inventory update feeds** are used only for frequently changing details like the price and quantity of your items in specific stores.

## How do I create a local products inventory feed?

1. Create a feed file that is tab-delimited plain text with the following extensions: TXT, ZIP, GZ, GZIP, TAR.GZ, TGZ. We only support XML files if it is an existing Google-formatted XML file.

2. Include the following attributes in your local product inventory feeds.

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Required attributes</summary>

| Field name | Description | What you need to know |
| --- | --- | --- |
| **store code** | A unique code for the item. <p><strong>Example:</strong> <br />1234</p><p><strong>Requirements:</strong> <br /> Alphanumeric</p> | <ul><li>Code must be unique for each store.</li></ul> |
| **itemid** | A unique identifier for the item. <p><strong>Example:</strong> <br />ISI1</p><p><strong>Requirements:</strong> <br /> 50-character limit</p> | <ul><li>ID must be unique for each item in your catalog.</li><li>If you have multiple feeds, IDs of items across different feeds still need to be unique.</li><li>Special ASCII characters (for example, asterisk (*), comma (,), backslash (\), ampersand (&amp;), etc. are allowed.</li></ul> |
| **quantity** | The number of items available in stock. <p><strong>Example:</strong> <br />20</p><p><strong>Requirements:</strong> <br /> Numeric (whole number, no decimals)</p> | <ul><li>if an item is temporarily out of stock, include "0".</li></ul> |

</details>

<details>
<summary>Optional attributes</summary>

| Field name | Description | What you need to know |
| --- | --- | --- |
| **price** | Base price, excluding tax and shipping, submitted in local currency. <p><strong>Example:</strong> <br />23.99</p><div><strong>Requirements:</strong> <br /> Numeric <p>0.00 to 10000000.00 (10 million)</p><p>Use two decimal places and no symbols (e.g. $).</p></div> | <ul><li>The price from the landing page of your offer must be the same price as indicated in the feed.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>For the US, exclude tax in the price. For the UK, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The pricing update can take up to 6 hours to process.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| **sale\_price** | Item's sale price, excluding tax and shipping <p><strong>Example:</strong> <br />20.99</p><p><strong>Requirements:</strong> <br /> Numeric; Range is 0.00 to 10000000.00 (10 million); No symbols ($)</p> | <ul><li>For the US, exclude tax in the price. For the UK, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The pricing update can take up to 6 hours to process.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| **sale\_price\_effective\_date** | Sale's start and end date and time <p><strong>Example:</strong> <br />2013-11-05T08:15-05:00/2013-11-10T09:30-05:00</p><p><strong>Requirements:</strong> <br /> Alphanumeric; Start date must be earlier than end date. <br /> Date and time format: YYYY-MM-DD followed by the letter 'T', the time of day followed by an expression for the time zone as defined by the ISO 8601 standard.</p> | <ul><li>The end date needs to be in the same format.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>For items on sale, submit both the sale price and sale effective date attributes. If you update the sale price attribute but not the sale price effective date, the sale price will continue to be used for your item.</li></ul> |
| **availability** | Availability of item <p><strong>Example:</strong> <br /> in stock <br /> out of stock <br /> preorder <br /> on display to order</p><div><strong>Requirements:</strong> <br /> Valid options: in stock, out of stock, preorder, on display to order. <p>Default is "in stock."</p></div> | <ul><li>If no values are provided, the availability will be set to "in stock" by default.</li><li>Uploading an item for the first time will be pending review until the availability has been successfully reviewed. Updating the availability of an existing item will be reverted to the pending review status until it has been processed again. The update can take up to 6 hours to process.</li><li>“in stock” products are available for sale and the advertiser is accepting and fulfilling orders.</li><li>“out of stock” products are either unavailable or the advertiser wants to exclude these products from being served temporarily.</li><li>“preorder” products haven't been released yet but advertiser will accept orders and ship at the availability date.</li><li>“on display to order” products are available for viewing and ordering in-store, but they cannot be picked up on the same day. If this option is selected, the value provided for quantity attribute will be ignored.</li><li>Mapping details: <br />in stock: InStock, LimitedAvailability <br />out of stock: Discontinued, OutOfStock, SoldOut <br />preorder: PreOrder, PreSale <br />on display to order: On display to order, on_display_to_order</li></ul> |
| **weeks of supply** | The estimate of how many weeks of inventory you have. <br />**Example**: <br />3.5 | <ul><li>Divide the quanitiy of the items available by the average of weekly items sold.</li></ul> |
| **pick up method** | Pick-up options available for the store. <br />**Example**: <br />reserve <br />**Requirements**: <br />buy, reserve, and not supported | <ul><li>buy: The purchase occurs online.</li><li>reserve: The item is reserved online but purchased in-store.</li><li>not supported: The item is available only online and not for store pick-up.</li><li>Can either be at the local feed level or the inventory feed level.</li><li>The store level values in the inventory feed will override the national level values from the local products feed.</li></ul> |
| **pick up sla** | The expected date that an item is available for pick-up. <br />**Example**: <br />same day <br />**Requirements**: <br />same day, next day | <ul><li>same day: The item is available for pick-up the same day it was ordered.</li><li>next day: The item is available for pick-up the day after it was ordered.</li><li>Can either be at the local feed level or the inventory feed level.</li><li>The store level values in the inventory feed will override the national level values from the local products feed.</li></ul> |

</details>

</div>

## How do I submit local product feeds?

Once you created your local products feed, you must submit your product information through Microsoft Merchant Center.

1. From the navigation menu on the left, select **Tools** \> **Merchant Center**.

2. From the page menu, select **Feeds**.

3. Select **Create feed**.

4. Enter the **Feed information**. Enter the **Feed name**, select the **Location**, and select **Local product** or **Local product inventory**from the **Feed type**.

5. Select the **Input Method**. You can manually upload, upload via FTP, or automatically download from a URL.

6. Select **Create feed**.

# [4. Enable Shopping campaigns into Local inventory ads](#tab/tabfive)

After you sign in to your Microsoft Advertising account:

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaigns**.

2. Select the Shopping campaign you want to use for Local inventory ads.

3. Select on the **Settings** tab.

4. Under **Shopping settings**, check the **Enable local inventory ads** box.

5. Select **Save**.

## Click types

Now that Local inventory ads are enabled for your Shopping campaign, you can set filters by click types.

- **Shopping ad**: A click on your ad, showing an online product.

- **Shopping ad—local**: A click on your ad, showing a local product.

- **Shopping ad—multichannel local**: A click on the local section of your ad that has two links—one click to the local product and another click to the online product.

- **Shopping ad—multichannel online**: A click on the in-store decoration will result in the multichannel local click reporting. A click on the main ad with the in-store decoration will result in the multichannel online click.

You can show products sold only in local stores but not online by setting the filters to “Click type”: “Shopping ad—Local”

---
