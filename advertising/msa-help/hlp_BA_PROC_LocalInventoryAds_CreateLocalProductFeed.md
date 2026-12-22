---
title: "How do I create and submit local product feeds?"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_PROC_LocalInventoryAds_CreateLocalProductFeed"
description: "Learn about creating the local products feed, which is needed for the list of all the products sold in your stores with attributes describing the products."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# How do I create and submit local product feeds?

> [!NOTE]
> Learn more about where [Local inventory ads are available](<hlp_BA_CONC_Countries.md>).

For Local Inventory Ads, you must create and submit a local products feed. A local products feed contains all the products that you sell in your stores with attributes describing the products.

## Availability

We are working with retailers who have physical stores in the United Kingdom and United States.

## How do I create a local products feed?

1. Create a feed file that is tab-delimited plain text with the following extensions: TXT, ZIP, GZ, GZIP, TAR.GZ, TGZ. We only support XML files if it is an existing Google-formatted XML file.

2. Include the following attributes in your local product inventory feeds.

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Required attributes</summary>

| Field name | Description | What you need to know |
| --- | --- | --- |
| itemid | A unique identifier for the item. <p><strong>Example:</strong> <br />ISI1</p><p><strong>Requirements:</strong> <br /> 50-character limit</p> | <ul><li>ID must be unique for each item in your catalog.</li><li>If you are already using an online products feed, we recommend matching this value to the ID value in the online products feed.</li><li>If you have multiple feeds, IDs of items across different feeds still need to be unique.</li><li>Special ASCII characters (for example, asterisk (*), comma (,), backslash (\), ampersand (&amp;), etc. are allowed.</li></ul> |
| title | Title of the item <p><strong>Example:</strong> <br />Women's shoes</p><div><strong>Requirements:</strong> <br /> Alphanumeric <p>150 character limit.</p><p>Don't enclose in quotes.</p></div> | <ul><li>Use relevant titles that match with what users are searching for with key information first in the title (for example, Women’s over the knee boots).</li><li>When applicable, we recommend you include gender, size, color, material, and pattern details in title (for example, Women’s small red wool sweater).</li><li>Include characteristics like color to differentiate from other products.</li><li>Do not use all caps (for example, WOMEN’S SHOES).</li><li>Uploading an item for the first time will be pending review until the offer title has been successfully reviewed. Updating the offer title of an existing item will be reverted to the pending review status until it has been successfully reviewed again. The review process can take up to 3 business days.</li><li>The title of the item can be slightly different, but it must be for the same item.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title.</li></ul> |

</details>

<details>
<summary>Recommended attributes</summary>

| Field name | Description | What you need to know |
| --- | --- | --- |
| description <br />(Required for local products if the data is not available in the online products feed) | Item description <p><strong>Example:</strong> <br />Bright yellow 100% cotton dress shirt</p><div><strong>Requirements:</strong> <br /> Alphanumeric <p>10000 character limit.</p><p>No HTML code. Do not enclose in quotes.</p></div> | <ul><li>The description from the landing page of your offer must be the same description as indicated in the feed.</li><li>We recommend that you include size, color, and pattern when applicable.</li><li>User relevant description with the most important data at the front.</li><li>Uploading an item for the first time will be pending review until the description has been successfully reviewed. Updating the description of an existing item will be reverted to the pending review status until it has been successfully reviewed. The review process can take up to 3 business days.</li><li>The description of the item can be slightly different, but it must be for the same item.</li></ul> |
| image\_link <br />(Required for local products if the data is not available in the online products feed) | URL of an image of the item <p><strong>Example:</strong> <br />http://www.bingshop.com/<br />images/ISI1.jpg</p><div><strong>Requirements:</strong> <br /> Alphanumeric <p>1000 character limit</p><p>Link must be HTTP or HTTPs only. Image must be: bmp, gif, exif, jpg, png, tiff and the recommended minimum size is 220px by 220px. The image size cannot exceed 3.9 MB.<br />No watermarks or free shipping text. Only one image per item.</p></div> | <ul><li>Do not include any text within your images, including promotional messaging.</li><li>Use images with a white background for a “pop” effect.</li><li>Update robots.txt file to allow Microsoft Advertising to crawl your site. Your ad cannot be served if the crawling is incomplete. <a href="https://go.microsoft.com/fwlink/?LinkId=690094">Learn more</a>.</li><li>The image link URL is case-sensitive. Changing the casing on the URL will cause the URL to be re-crawled.</li><li>Uploading an item for the first time will be pending review until the image URL has been successfully crawled. Updating the image URL of an existing item will be reverted to the pending review status until it has been successfully re-crawled. The review process can take up to 3 business days.</li></ul> |
| condition | Condition of item <p><strong>Example:</strong> <br />new</p><p><strong>Requirements:</strong> <br /> Valid options: new; used; refurbished<br />Default is "new."</p> | <ul><li>If no values are provided, the condition will be set to "new" by default.</li><li>'New' products are brand new and have never been used, with the original packaging never opened.</li><li>'Refurbished' products have been professionally restored, is free of defects, and comes with a warranty. It may or may not have the original packaging.</li><li>'Used' products are anything other than 'new' or 'refurbished,' where the products have been used previously, with the original packaging opened or missing.</li></ul> |
| product\_category | Predefined product category (equivalent to google\_product\_category) <p><strong>Example:</strong> <br />Software \| Computer Software</p><div><strong>Requirements:</strong> <br /> Alphanumeric, 255 character limit, Delimiters: greater than symbol [&gt;]. <br /> Only the greater than symbol &gt; is a valid delimiter. Any other value is treated as invalid. <br /> <strong>Full list of taxonomy values</strong>: <ul><li><a href="https://go.microsoft.com/fwlink/?LinkId=507666">English</a></li><li><a href="https://advertiseonbingstatic-gadkdmcyhjcqgbbg.b02.azurefd.net/blob/bingads/media/library/docs/bing-category-taxonomy-fr.txt">French</a></li><li><a href="https://advertiseonbingstatic-gadkdmcyhjcqgbbg.b02.azurefd.net/blob/bingads/media/library/docs/bing-category-taxonomy-de.txt">German</a></li><li><a href="https://advertiseonbingstatic-gadkdmcyhjcqgbbg.b02.azurefd.net/blob/bingads/media/library/docs/bingmerchantcenter_example_feed.txt">Example feed file</a></li></ul></div> | <ul><li>IDs, instead of string values, are now supported. View the updated taxonomy categories: Taxonomy and Taxonomy with IDs</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |

</details>

<details>
<summary>Optional attributes</summary>

| Field name | Description | What you need to know |
| --- | --- | --- |
| webitemid | Alternative ID to match items between online products feed and local products feed. | If you are unable to use the same value for itemid and id in your feeds, we recommend matching webitemid value in the local products feed with id value in the online products feed for the same item. |
| gtin <br />(Required for local products if the data is not available in the online products feed) | Global Trade Item Number. The GTIN field has a limit of 50 characters, with each GTIN value having up to 14 digits. For multiple GTIN values, separate by a comma and space. <p><strong>Example:</strong> <br />00012345600012</p><p><strong>Requirements:</strong> <br /> Numeric, 14 digits max per value, multi-value, 50 character limit</p> |  |
| brand <br />(Required for local products if the data is not available in the online products feed) | Item’s manufacturer, brand or publisher <p><strong>Example:</strong> <br />Contoso</p><div><strong>Requirements:</strong> <br /> Alphanumeric <p>70 character limit</p></div> | <ul><li>Do not add your store name as the brand unless you manufacture the product.</li><li>We recommend to keep the brand character limit to 70, but it can be up to 1000 characters.</li><li>Uploading an item for the first time will be pending review until the brand has been successfully crawled. Updating the brand of an existing item will be reverted to the pending review status until it has been successfully re-crawled. The review process can take up to 3 business days.</li></ul> |
| mpn <br />(Required for local products if the data is not available in the online products feed) | Manufacturer Part Number <p><strong>Example:</strong> <br />ADNK-5020</p><p><strong>Requirements:</strong> <br /> Alphanumeric, 70 character limit</p> | <ul><li>MPN should be specific to one unique product.</li><li>MPNs are assigned by the manufacturer.</li></ul> |
| identifier\_exists (required for new products only when gtin and brand, or mpn and brand isn't available) | Used to indicate that unique product identifiers (gtin, brand, and mpn) aren't available for a product. <p><strong>Example</strong>:<br /> FALSE<br /><br /> <strong>Requirements</strong>:<br /> Boolean: TRUE or FALSE</p> | Products that may not have an identifier\_exists attribute include custom goods, like homemade products, or products that were made before gtins were created, like antiques. |
| price | Base price, excluding tax and shipping, submitted in local currency. <p><strong>Example:</strong> <br />23.99</p><div><strong>Requirements:</strong> <br /> Numeric <p>0.00 to 10000000.00 (10 million)</p><p>Use two decimal places and no symbols (e.g. $).</p></div> | <ul><li>The price from the landing page of your offer must be the same price as indicated in the feed.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>For the US, exclude tax in the price. For the UK, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The pricing update can take up to 6 hours to process.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| sale\_price | Items’s sale price, excluding tax and shipping <p><strong>Example:</strong> <br />20.99</p><p><strong>Requirements:</strong> <br /> Numeric; Range is 0.00 to 10000000.00 (10 million); No symbols ($)</p> | <ul><li>For the US, exclude tax in the price. For the UK, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The pricing update can take up to 6 hours to process.</li><li>For mobile devices or tablets, the price can be 0, as the subsidized price with a contract is allowed. For such items, you must include the phrase "only with contract" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are allowed (US only). For such items, you must include the phrase "with installment plan" (or similar) in the title with the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| sale\_price\_effective\_date | Sale’s start and end date and time <p><strong>Example:</strong> <br />2013-11-05T08:15-05:00/2013-11-10T09:30-05:00</p><p><strong>Requirements:</strong> <br /> Alphanumeric; Start date must be earlier than end date. <br /> Date and time format: YYYY-MM-DD followed by the letter 'T', the time of day followed by an expression for the time zone as defined by the ISO 8601 standard.</p> | <ul><li>The store-level values in the inventory feed will override the national level values from the local products feed.</li><li>The end date needs to be in the same format.</li><li>For items on sale, submit both the sale price and sale effective date attributes. If you update the sale price attribute but not the sale price effective date, the sale price will continue to be used for your item.</li></ul> |
| pick up method | Pick-up options available for the store. <br />**Example**: <br />reserve <br />**Requirements**: <br />buy, reserve, and not supported | <ul><li>buy: The purchase occurs online.</li><li>reserve: The item is reserved online but purchased in-store.</li><li>not supported: The item is available only online and not for store pick-up.</li><li>Can either be at the local feed level or the inventory feed level.</li><li>The store level values in the inventory feed will override the national level values from the local products feed.</li></ul> |
| pick up sla | The expected date that an item is available for pick-up. <br />**Example**: <br />same day <br />**Requirements**: <br />same day, next day | <ul><li>same day: The item is available for pick-up the same day it was ordered.</li><li>next day: The item is available for pick-up the day after it was ordered.</li><li>Can either be at the local feed level or the inventory feed level.</li><li>The store level values in the inventory feed will override the national level values from the local products feed.</li></ul> |

</details>

<details>
<summary>Apparel item attributes</summary>

For apparel items, be sure to include the additional attributes if they are not provided in the online products feed.

| Field name | Description | What you need to know |
| --- | --- | --- |
| gender | Gender targeted by the item <p><strong>Example:</strong> <br />male</p><p><strong>Requirements:</strong> <br /> Valid options: male, female, unisex. No other option will be accepted.</p> | We recommend including gender in the title for products where it's a distinguishing attribute. |
| age\_group | Age group targeted by the item <p><strong>Example:</strong> <br />newborn</p><p><strong>Requirements:</strong> <br /> Valid Options: newborn, infant, toddler, kid, adult</p> |  |
| color | The dominant color of the item <p><strong>Example:</strong> <br />red/black/white</p><div><strong>Requirements:</strong> <br /> Text: Character limit 100 <p>Supports up to 3 values separated by a slash [/] with most dominant color first.</p><p>Color attributes, like "stainless steel" or "mahogany" are also accepted.</p></div> | We recommend adding the dominant color in the title. |
| size | Size of the item <p><strong>Example:</strong> <br />small, medium, large</p><p><strong>Requirements:</strong> <br /> Alphanumeric, Max 100 characters</p> | <ul><li>Indicate size values based on your target country.</li><li>Use consistent size values for the same items. (e.g., “small”, “medium”, and “large” and not “small,” “M,” and “Lg”).</li></ul> |

</details>

<details>
<summary>How do I submit local product feeds?</summary>

Once you created your local products feed, you must submit your product information through Microsoft Merchant Center.

1. From the navigation menu on the left, select **Tools** \> **Merchant Center** \> **Feeds**.

2. Select **Create feed**.

3. Enter the **Feed name** and then select the **Feed type**. You can select from three different feed types: Local product inventory, local product inventory update, and local product feed.

4. Select the **Country of sale**.

5. Select the **Language**.

6. Select the **Input method** and then enter the feed input method details. You can opt to Automatically download file from URL, upload file using FTP/SFTP, or manually upload file.

7. Select **Save**.

</details>

</div>
