---
title: "Product attributes"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_CONC_AboutBingMerchantCenterCatalogFile"
description: "Learn the details of each field that can be in your Microsoft Merchant Center feed file."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Product attributes

This article covers all required and optional fields for your feed file:

- [Required fields](<#RequiredFields>)

- [Required (if value is assigned by the manufacturer) — Item identification](<#RequiredIf>)

- [Optional fields — Apparel products](<#OptionalApparel>)

- [Optional fields — Product variants](<#OptionalProduct>)

- [Optional fields — Other](<#OptionalOther>)

- [Optional fields — Bing attributes](<#OptionalBing>)

- [Optional fields — Sales and promotions](<#OptionalSales>)

- [Optional fields — UCP readiness](<#OptionalUCP>)

Then, you'll find [installment attributes](<#InstallmentAttributes>) and further information on [unique identifiers](<#UniqueIdentifiers>).

<a id="RequiredFields"></a>**Required fields**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **description** | Item description <p><strong>Example:</strong> <br />Bright yellow 100% cotton dress shirt</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />10000 character limit <br />No HTML code and no promotional text <br />Do not enclose in quotes</p> | <ul><li>The description from the landing page of your offer must be the same description as indicated in the feed.</li><li>We recommend that you include size, color, and pattern when applicable.</li><li>User relevant description with the most important data at the front.</li><li>Uploading an item for the first time will be pending review until the description has been successfully reviewed. Updating the description of an existing item will be reverted to the pending review status until it has been successfully reviewed. The review process can take up to 3 business days.</li><li>The description of the item can be slightly different, but it must be for the same item.</li></ul> |
| **id** | A unique identifier for the item. <p><strong>Example:</strong> <br />ISI1</p><p><strong>Requirements:</strong> <br /> 50 Unicode character limit <br /> <strong>Recommended:</strong> ASCII only: alphanumeric, underscores (_), and dashes (-)</p> | <ul><li>ID must be unique for each item in your feed per market.</li><li>If you have multiple feeds, IDs of items across different feeds still need to be unique.</li><li>Special ASCII characters (e.g., asterisk (*), comma (,), backslash (\), ampersand (&amp;), etc. are allowed.</li><li>The ID is the same as the merchant product ID (MPID).</li></ul> |
| **image\_link** | URL of an image of the item <p><strong>Example:</strong> <br />http://www.contoso.com/<br />images/ISI1.jpg</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />2000 character limit <br />Link must be HTTP or HTTPs only <br />Image must be: bmp, gif, exif, jpg, png, tiff <br />The recommended minimum size is 220px by 220px for all product categories, with the exception of Apparel &amp; Accessories &gt; Shoes and Apparel &amp; Accessories &gt; Clothing, for which the minimum acceptable size is 250px by 250px <br />The image size cannot exceed 16 MB <br />No watermarks or free shipping text <br />Only one image per item</p> | <ul><li>Do not include any text within your images, including promotional messaging.</li><li>Use images with a white background for a “pop” effect.</li><li>Update robots.txt file to allow Microsoft Advertising to crawl your site. Your ad cannot be served if the crawling is incomplete. <a href="https://go.microsoft.com/fwlink/?LinkId=690094">Learn more</a>.</li><li>The image link URL is case-sensitive. Changing the casing on the URL will cause the URL to be re-crawled.</li><li>Uploading an item for the first time will be pending review until the image URL has been successfully crawled.</li><li>Updating the image URL of an existing item will be reverted to the pending review status until it has been successfully re-crawled. The review process can take up to 3 business days.</li><li>If you have updated the image, be sure to update the image URL for the new image to be reflected in the ad.</li><li>If the images aren't displaying because the URL is missing an image or the image size is too large or small, update the URL for the offer so it can be reviewed in the next crawl.</li><li>Please note that we may automatically crop your image to make sure the product is centered and fully visible. Product ads might vary in dimension, so we crop the image to best fit the dimension of the ad format.</li></ul> |
| **link** | Direct URL of the item's page on your website <p><strong>Example:</strong> <br /> http://www.contoso.com/<br /> product.asp?pn=ISI1</p><p><strong>Requirements:</strong> <br /> 0-2000 characters <br />HTTP or HTTPs only and no redirects. For redirect URLs, use the ads_redirect field.</p> | <ul><li>Link should point to the specific product instead of your store’s home page or pages with multiple products.</li><li>The Product URL domain must match the Store URL domain.</li><li>Must be a path under your store's destination URL. For aggregators, this must be a direct link to the seller's product page. Aggregators are third party sites that consolidate items to Bing on behalf of individual merchants. In the feed that an aggregator submits, the link attribute must be a direct link to the seller's product page and the seller-name attribute is required. Adding items submitted on behalf of the merchant must comply with our policies and <a href="policies/hlp_BA_CONC_Policy_Introduction.md">Terms of Service</a>.</li><li>Uploading an item for the first time will be pending review until the product URL has been successfully reviewed. Updating the product URL of an existing item will be reverted to the pending review status until it has been successfully reviewed again. The review process can take up to 3 business days.</li><li>Use as few redirects as possible and be sure that the redirects go to the same verified store domains to avoid offer rejections.</li><li>Do not require customers to register, sign in, or take other actions to view information about your product. Make sure customers see your final landing page immediately after clicking your ad.</li></ul> |
| **price** | Base price, excluding tax and shipping, submitted in local currency. <p><strong>Example:</strong> <br />23.99 USD</p><div><strong>Requirements:</strong> <br /> Number plus currency (per ISO 4217) <br />0.00 to 10000000.00 (10 million) <p></p>Use two decimal places and no symbols (e.g.. $)</div> | <ul><li>The price from the landing page of your offer must be the same price as indicated in the feed. This information is verified and it is recommended to keep the landing page updated with the latest product information using <a href="hlp_BA_CONC_BMC_StructuredDataMarkup.md">structured data markup</a>.</li><li>For the United States, exclude tax in the price. For the United Kingdom, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The update can take up to 24 hours to process. If it doesn't pass the initial review, it'll undergo an additional review that may take up to three business days.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are provided. For such items, you must include the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li><li>Auction price is not allowed. The price must be a fixed price for the product.</li></ul> |
| **shipping** | Cost of shipping, submitted in local currency. This is a required field for Austria and Germany only.<div><p>Shipping has multiple subfields and can have the following headers:</p><ul><li>shipping(price)</li><li>shipping(country:price)</li><li>shipping(country:service:price)</li><li>shipping</li></ul><strong>Example:</strong> <br /> 12.99</div><p><strong>Requirements:</strong> <br />Numeric <br />0.01 to 10000000.00 (10 million) <br />Use two decimal places and no symbols (e.g., €) <br />Use a period for decimal places, regardless of currency (e.g., "€12.99" instead of "€12,99") <br />For free shipping, use 0</p> | <ul><li>The shipping field is required for Austria and Germany only.</li><li>Multiple shipping prices for any item is accepted. For example, DE:Standard:10, DE:Express:20, and DE:Same Day:30 can be used for the same item.</li><li>The format depends on the attribute name in the header row of the feed file and the order of the values must match the order in the attribute name. For example, shipping(country:price) must be DE:6.49 or shipping(country:service:price) must be DE:Standard:12.99</li><li>Each sub-attribute needs to be separate with a colon and each delivery attribute group needs to be separated with a comma.</li><li>If a country is not included, the shipping price will apply to the target country of the item by default.</li><li>Uploading an item's shipping for the first time will be pending review until the shipping has been successfully reviewed. This can take up to 30 hours to process. Updating the shipping of an existing item will be reverted to the pending review status until it has been processed again. The shipping update can take up to 8 hours to process.</li></ul> |
| **title** | Title of the item <p><strong>Example:</strong> <br />Women's shoes</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />150 character limit <br />Don't enclose in quotes</p> | <ul><li>Use relevant titles that match with what users are searching for with key information first in the title (e.g., Women’s over the knee boots).</li><li>When applicable, we recommend you include gender, size, color, material, and pattern details in title (e.g., Women’s small red wool sweater).</li><li>Include characteristics like color to differentiate from other products.</li><li>Do not include promotional text (e.g., Free shipping) or use all caps (e.g., WOMEN’S SHOES).</li><li>Uploading an item for the first time will be pending review until the offer title has been successfully reviewed. Updating the offer title of an existing item will be reverted to the pending review status until it has been successfully reviewed again. The review process can take up to 3 business days.</li><li>The title of the item can be slightly different, but it must be for the same item.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are provided. For such items, you must include the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |

<a id="RequiredIf"></a>**Required (if value is assigned by the manufacturer) — Item identification**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **brand** | The item’s manufacturer, brand, or publisher <p><strong>Example:</strong> <br />Contoso</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />70-character limit <br />10-word limit</p> | <ul><li>Do not add your store name as the brand unless you manufacture the product.</li><li>We recommend to keep the brand character limit to 70, but it can be up to 1000 characters.</li><li>The maximum word limit is 10.</li><li>Uploading an item for the first time will be pending review until the brand has been successfully crawled. Updating the brand of an existing item will be reverted to the pending review status until it has been successfully re-crawled. The review process can take up to 3 business days.</li></ul> |
| **gtin** | Global Trade Item Number: A unique numerical value for commercial products usually appearing under the barcode printed on retail products. <br />Up to 10 GTIN values can be provided, with a maximum of 14 digits per value. For multiple GTIN values, separate by a comma and space. <p><strong>Example:</strong> <br />00012345600012</p><p><strong>Requirements:</strong> <br /> Numeric <br />14 digits max per value <br />Multi-value</p> | The various types are: <ul><li><strong>Universal Product Code (UPC)</strong>, sometimes called GTIN-12 and UPC-A; primarily used in North America and comprised of 12 numeric digits.</li><li><strong>European Article Number (EAN)</strong>, sometimes called GTIN-13; primarily used outside of North America and comprised of 13 numeric digits but can be either eight or 14 numeric digits</li><li><strong>Japanese Article Number (JAN)</strong>, sometimes called called GTIN-13; only used in Japan and comprised of eight or 13 numeric digits.</li><li><strong>International Standard Book Number (ISBN)</strong>, used globally on barcodes of books published after 1970; ISBN-10 is comprised of 10 numeric digits and ISBN-13 (recommended) is comprised of 13 numeric digists, typically starting with 978 or 979.</li></ul> |
| **identifier\_exists (required for new products only when gtin and brand, or mpn and brand isn't available)** | Used to indicate that unique product identifiers (gtin, brand, and mpn) aren't available for a product. <p><strong>Example:</strong><br /> FALSE<br /><br /> <strong>Requirements:</strong><br /> Boolean: TRUE or FALSE</p> | <ul><li>Products that may not have an identifier_exists attribute include custom goods, like homemade products, or products that were made before gtins were created, like antiques.</li></ul> |
| **mpn** | Manufacturer Part Number: The unique number that identifies the product to its manufacturer. <p><strong>Example:</strong> <br />ADNK-5020</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br /> 70 character limit</p> | <ul><li>MPN should be specific to one unique product.</li><li>MPNs are assigned by the manufacturer.</li></ul> |

<a id="OptionalApparel"></a>**Optional fields — Apparel products**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **age\_group** | Age group targeted by the item <p><strong>Example:</strong> <br />newborn</p><p><strong>Requirements:</strong> <br /> Valid Options: newborn, infant, toddler, kids, adult</p> | <ul><li>Required for all Apparel &amp; Accessories products when targeting these countries: France, Germany, United Kingdom, and United States.</li><li>Optional for products in the following Apparel &amp; Accessories sub-categories: Pinback Buttons, Tie Clips, Cufflinks, Wristbands, Shoe Covers, Shoelaces, Spurs, Watch Bands, Keychains, Wallet Chains, Lanyards, Checkbook Covers, Badge &amp; Pass Holder, Watch Winders, Watch Stickers &amp; Decals, Handkerchiefs, and Decorative Fans.</li></ul> |
| **color** | The dominant color of the item <p><strong>Example:</strong> <br />red/black/white</p><p><strong>Requirements:</strong> <br /> Text: Character limit 100 <br />Supports up to 3 values separated by a slash [/] with most dominant color first <br />Color attributes, like "stainless steel" or "mahogany" are also accepted</p> | <ul><li>Required for all Apparel &amp; Accessories products when targeting these countries: France, Germany, United Kingdom, and United States.</li><li>We recommend adding the dominant color in the title.</li></ul> |
| **gender** | Gender targeted by the item <p><strong>Example:</strong> <br />male</p><p><strong>Requirements:</strong> <br /> Valid options: male, female, unisex. No other option will be accepted.</p> | <ul><li>Required for all Apparel &amp; Accessories products when targeting these countries: France, Germany, United Kingdom, and United States</li><li>Optional for products in the following Apparel &amp; Accessories sub-categories: Pinback Buttons, Tie Clips, Cufflinks, Wristbands, Shoe Covers, Shoelaces, Spurs, Watch Bands, Keychains, Wallet Chains, Lanyards, Checkbook Covers, Badge &amp; Pass Holder, Watch Winders, Watch Stickers &amp; Decals, Handkerchiefs, and Decorative Fans.</li><li>We recommend including gender in the title for products where it's a distinguishing attribute.</li></ul> |
| **size** | Size of the item <p><strong>Example:</strong> <br />small, medium, large</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />Max 100 characters <br />String/Unicode characters</p> | <ul><li>Required for all Apparel &amp; Accessories products when targeting these countries: France, Germany, United Kingdom, and United States</li><li>Indicate size values based on your target country.</li><li>Use consistent size values for the same items. (e.g., “small”, “medium”, and “large” and not “small,” “M,” and “Lg”).</li></ul> |
| **size\_system** | Size system of the item <p><strong>Requirements:</strong> Single value <br /> Supported values: DE, FR, AU, US, and UK</p> | <ul><li>If size_system is not provided, the item will default to the size system of the target country.</li><li>size_system is recommended when the size attribute is provided.</li></ul> |
| **size\_type** | Size type of the item <p><strong>Example:</strong> <br />regular, petite</p><p><strong>Requirements:</strong> <br /> Supported values: regular, petite, plus, big and tall, or maternity</p> | size\_type is recommended when the size attribute is provided. |

<a id="OptionalProduct"></a>**Optional fields — Product variants**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **additional\_image\_link** | The URLs of additional images <p><strong>Example:</strong> <br />http://www.contoso.com/<br />images/ISI1.jpg</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />2000 character limit <br />Link must be HTTP or HTTPs only <br />Image must be: bmp, gif, exif, jpg, png, or tiff <br />The recommended minimum size is 220px by 220px for all product categories, with the exception of Apparel &amp; Accessories &gt; Shoes and Apparel &amp; Accessories &gt; Clothing, for which the minimum acceptable size is 250px by 250px <br />The image size cannot exceed 16 MB <br />No watermarks or free shipping text</p> | <ul><li>Additional images may appear in ads, where applicable, and are commonly used to show products from different angles.</li><li>Additional images are not guaranteed to display.</li><li>Can have up to 10 images, separated by a comma (,) delimiter.</li><li>"%2C" value in the image URL should be considered as (,) and part of the image URL link (e.g., 2 image URLs that contain commas will look like: http://www.contoso.com/image2%2C3.jpg,http://<br /> contoso.com/image2%2C4.jpg).</li></ul> |
| **item\_group\_id** | Used to group items that may vary by color, material, pattern, size, age\_group, or gender <p><strong>Example:</strong> <br />XYZ123</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />Max 50 Unicode characters <br /> <strong>Recommended:</strong> <br /> ASCII only: alphanumeric, underscores (_), and dashes (-)</p> | <ul><li>This ID is different from the "ID" attribute.</li><li>Values must be different for items, unless items are variants of the same item.</li><li>At least one of the variant attributes (size, color, material, pattern, age_group, or gender) must be provided and the same variant attribute must be provided for all items within the group.</li></ul> |
| **material** | The material of the item <p><strong>Example:</strong> <br />leather/suede/silk</p><p><strong>Requirements:</strong> <br /> Alphanumeric: Max 200 characters <br />Supports up to 3 values separated by a slash [/] with most dominant material first</p> | Values may be displayed, so we recommend you use values that users can understand. |
| **pattern** | The pattern or graphic print of the item <p><strong>Example:</strong> <br />checkered</p><p><strong>Requirements:</strong> <br /> Alphanumeric: Max 100 characters</p> | Values may be displayed, so we recommend you use values that users can understand. |

<a id="OptionalOther"></a>**Optional fields — Other**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **adult** | Microsoft Advertising does not support adult products. <p><strong>Example:</strong> <br /> FALSE</p><p><strong>Requirements:</strong> <br /> Boolean:TRUE or FALSE</p> | Any adult products submitted in the feed will be rejected. |
| **advertiser\_ai\_label** | Your declaration of whether the product offer contains AI-generated or AI-modified content. <p><strong>Example:</strong> <br />AIWithVisibleWatermark</p><p><strong>Requirements:</strong> <br />Optional. Specify one of the following values:</p><ul><li>AIWithVisibleWatermark: The offer contains AI-generated or AI-modified content, and you request a visible AI watermark where supported.</li><li>AIContent: The offer contains AI-generated or AI-modified content; no visible watermark is requested.</li><li>NoAIContent: You declare that the offer doesn't contain AI-generated or AI-modified content.</li></ul> | <ul><li>This feature isn't available to everyone yet. Your store must be enabled for offer AI content labels to store the declaration.</li><li>The label applies to the product offer, not to individual images, and is separate from system-generated AI detection.</li><li>Omitting the field or leaving it empty clears the declaration. An unrecognized value produces a feed validation warning and clears the declaration.</li><li>AIWithVisibleWatermark requests a watermark; it doesn't mean the content already has one. AIContent doesn't mean the content has no existing watermark.</li><li>For more information, see <a href="hlp_BA_CONC_AIContentTransparency.md">About AI content labels and visible disclosures in Microsoft Advertising</a>.</li></ul> |
| **availability** | Availability of item <p><strong>Example:</strong> <br />in stock <br />out of stock <br />preorder</p><p><strong>Requirements:</strong> <br /> Valid options: in stock, out of stock, preorder. <br />Default is "in stock."</p> | <ul><li>If no values are provided, the availability will be set to "in stock" by default.</li><li>Uploading an item for the first time will be pending review until the availability has been successfully reviewed. Updating the availability of an existing item will be reverted to the pending review status until it has been processed again. The update can take up to 24 hours to process. If it doesn't pass the initial review, it'll undergo an additional review that may take up to three business days.</li><li>“in stock” products are available for sale and the advertiser is accepting and fulfilling orders.</li><li>“out of stock” products are either unavailable or the advertiser wants to exclude these products from being served temporarily.</li><li>“preorder” products haven’t been released yet but advertiser will accept orders and ship at the availability date.</li><li>Mapping details: <br />in stock: InStock, LimitedAvailability <br />out of stock: Discontinued, OutOfStock, SoldOut <br />preorder: PreOrder, PreSale</li><li>It can take up to 12 hours to process a product deletion. We recommend setting product availability to "out of stock" prior to deleting it.</li></ul> |
| **condition** | Condition of item <p><strong>Example:</strong> <br />new</p><p><strong>Requirements:</strong> <br />Valid options: new; used; refurbished <br />Default is "new."</p> | <ul><li>If no values are provided, the condition will be set to "new" by default.</li><li>'New' products are brand new and have never been used, with the original packaging never opened.</li><li>'Refurbished' products have been professionally restored, is free of defects, and comes with a warranty. It may or may not have the original packaging.</li><li>'Used' products are anything other than 'new' or 'refurbished,' where the products have been used previously, with the original packaging opened or missing.</li></ul> |
| **energy\_efficiency\_class<br />max\_energy\_efficiency\_class<br />min\_energy\_efficiency\_class<br />(EU and CH only. May be required by local laws or regulations.)** | The product's energy label <p><strong>Example:</strong> <br />A+</p><div><strong>Requirements:</strong> <br /> Only the values below are supported: <ul><li>G</li><li>F</li><li>E</li><li>D</li><li>C</li><li>B</li><li>A</li><li>A+</li><li>A++</li><li>A+++</li></ul></div> | <ul><li>For water heaters, include the energy efficiency class for: <br /> Conventional water heaters <br /> Solar water heaters <br /> Heat pump water heaters <br /> Water heater packages</li><li>For reversible air conditioners, include the energy efficiency class for heating during an average season.</li></ul> |
| **excluded\_destination** | The destination where you don't want your products to appear. <p><strong>Example:</strong> <br />Shopping_ads <br />Local_inventory_ads</p><p><strong>Requirements:</strong> <br /> Must use either destination used in above example.</p> | This is how you control where each individual product in your primary feed appears: <ul><li><strong>Shopping_ads</strong>: This excludes your products from serving across the Microsoft Advertising Network using Shopping or Performance Max campaigns.</li><li><strong>Local_inventory_ads</strong>: This excludes your campaign from showing Local inventory ads.</li><li>Your products must target at least one destination.</li></ul> |
| **expiration\_date** | The date the item will expire <p><strong>Example:</strong> <br />2015-01-25</p><p><strong>Requirements:</strong> <br /> ISO 8601 standard format: YYYY-MM-DD <br />Maximum supported is 30 days from date of upload. <br />The default is 30 days.</p> | If the expiration date isn't provided, items will expire after 30 days. |
| **included\_destination** | The destination where you want your products to appear. <p><strong>Example:</strong> <br />Shopping_ads <br />Local_inventory_ads</p><p><strong>Requirements:</strong> <br /> Must use either or both destinations used in above example.</p> | This is how you control where each individual product in your primary feed appears: <ul><li><strong>Shopping_ads</strong>: This enables your products to serve across the Microsoft Advertising Network using Shopping or Performance Max campaigns.</li><li><strong>Local_inventory_ads</strong>: This allows you to showcase your products and store information to nearby shoppers searching with Bing.</li></ul> |
| **installment** | The monthly installment plan for a product, displayed by the number of months <p><strong>Example:</strong> <br />12:15 USD</p><p><strong>Requirements:</strong> <br /> months: The number of installments, displayed as an integer with a range from 1 to 1000. <br /> amount: The amount paid per month, displayed as a number greater than 0 with two decimals in the local currency, with no symbols (for example, $).</p> | <ul><li>The price attribute is the up-front payment and the installment attribute is the monthly installments.</li><li>The currency used in the installment attribute must match the currency used for the price attribute.</li><li>The installment amount must be greater than 0.00 USD.</li><li>The installment attribute is available only for mobile and tablet cateogry of products. For any other categories, the installment attribute will be ignored.</li><li>If you have a single product with both full price and installment price, add two rows for the same product in the feed. <ul><li>One row will be for the full price to be submitted in the price field.</li><li>The other row will be for the installment price, with the upfront cost in the price field and the installment months and price in the installment field.</li></ul></li></ul> |
| **multipack** | Used when bundling multiple identical items into a single unit <p><strong>Example:</strong> <br />10</p><p><strong>Requirements:</strong> <br /> Integer, greater than 1</p> | When setting the price, it must be the **total** price of the multipack. |
| **product\_category** | Predefined product category (equivalent to google\_product\_category) <p><strong>Example:</strong> <br />Software &gt; Computer Software</p><div><strong>Requirements:</strong> <br /> Alphanumeric <br />255 character limit <br />Delimiters: greater than symbol [&gt;]. <br /> Only the greater than symbol &gt; is a valid delimiter. Any other value is treated as invalid. <br /> <strong>Full list of taxonomy values</strong>: <ul><li><a href="https://go.microsoft.com/fwlink/?LinkId=2118268">All languages</a></li><li><a href="https://advertiseonbingstatic-gadkdmcyhjcqgbbg.b02.azurefd.net/blob/bingads/media/library/docs/bingmerchantcenter_example_feed.txt">Example feed file</a></li></ul></div> | <ul><li>IDs, instead of string values, are now supported. View the updated taxonomy categories: Taxonomy and Taxonomy with IDs.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are provided. For such items, you must include the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| **product\_type** | Your category of the item <p><strong>Example:</strong> <br />Home &gt; Electronics &gt; DVD Player</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />750 character limit <br />Delimiters: greater than [&gt;]</p> | You can have more than one product type if your item applies to more than one category. |
| **shopping\_ads\_excluded\_country** | <p>String, 2 characters. Must be an <a href="https://go.microsoft.com/fwlink/?LinkId=2168598">ISO-3166-1 Alpha 2</a> country code.</p><p>Multiple, comma separated values. Can have up to 100 country codes.</p> | Use this when you want to exclude countries you don't want to serve your products in. This should be used in conjunction with the additional country feed setting. |
| **unit\_pricing\_base\_measure** | The product’s base measure for pricing (e.g., 100ml means the price is calculated based on a 100ml unit). <p><strong>Example:</strong> <br />100 g</p><div><strong>Requirements:</strong> <br /> Numeric, plus unit <br /> <strong>Supported units:</strong> <ul><li>Weight: oz, lb, mg, g, kg</li><li>Volume (US imperial): floz, pt, qt, gal</li><li>Volume: ml, cl, l, cbm</li><li>Length: in, ft, yd, cm, m</li><li>Area: sqft, sqm</li><li>Per unit: ct</li></ul></div> | <ul><li>This attribute is optional when you submit unit_pricing_measure.</li><li>Use the same unit of measure for both unit_pricing_measure and unit_pricing_base_measure attributes.</li><li>The price is used to calculate the unit price of the product. For example, if the price is 3 USD, unit_pricing_measure is 150ml, and unit_pricing_base_measure is 100ml, the unit price is 2 USD per 100ml.</li></ul> |
| **unit\_pricing\_measure** | The measure and dimension of product as it is sold. <p><strong>Example:</strong> <br />1.5 kg</p><div><strong>Requirements:</strong> <br /> Numeric, plus unit <br /> <strong>Supported units:</strong> <ul><li>Weight: oz, lb, mg, g, kg</li><li>Volume (US imperial): floz, pt, qt, gal</li><li>Volume: ml, cl, l, cbm</li><li>Length: in, ft, yd, cm, m</li><li>Area: sqft, sqm</li><li>Per unit: ct</li></ul></div> | <ul><li>Use the measure or dimension of the product without the packaging.</li><li>Use positive numbers only.</li></ul> |

<a id="OptionalBing"></a>**Optional fields — Bing attributes**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **ads\_redirect** | Redirect URL that overrides the URL given in the "link" attribute. Ensure that this URL will redirect to the same URL as given in the "link" attribute. <p><strong>Example:</strong> <br />http://www.contoso.com/shoe/</p><p><strong>Requirements:</strong> <br /> Max 2000 characters <br /> HTTP, HTTPs, or Google-formatted XML only <br /> Must redirect to a landing page <br /> See <a href="hlp_BA_CONC_BMCWhatIsCatalog.md">accepted symbols</a> in feed files</p> | <ul><li>Uploading an item for the first time will be pending review until the ads redirect URL has been successfully crawled. Updating the ads redirect URL of an existing item will be reverted to the pending review status until it has been successfully re-crawled. The review process can take up to 3 business days.</li><li>Use as few redirects as possible and be sure that the redirects go to the same verified store domains to avoid offer rejections.</li><li>Use a value that will resolve into a valid URL after any parameters or tracking templates are replaced with their final values.</li><li>seller_name and ads_redirect attributes are accepted via Google-formatted XML feed files.</li><li>"bingads_redirect" is an accepted header.</li></ul> |
| **custom\_label\_0 <br />custom\_label\_1 <br />custom\_label\_2 <br />custom\_label\_3 <br />custom\_label\_4** | Use to identify products for ad campaign filters <p><strong>Example:</strong> <br /> Best sellers, High ROAS, Winter</p><p><strong>Requirements:</strong> <br />Alphanumeric <br />Max 100 characters <br />Single-value <br />Up to 1000 unique values for each custom label attribute (up to 5000 labels total)</p> | Use custom labels to add a value to the label, such as seasonal or sale items. |
| **link\_template** | Direct URL of the item's page on your merchant-hosted local shop front <p><strong>Example:</strong> <br />http://www.contoso.com/1234?store={store_code}</p><p><strong>Requirements:</strong> <br /> 0-2000 characters <br />HTTP or HTTPs only and no redirects. For redirect URLs, use the ads_redirect field. <br />Include the shop code {store_code} parameter.</p> | <ul><li>When customers click your local listing, they'll be sent to the product's landing page on your website. The URL for landing page on the merchant-hosted local shop front should be set with the link template attribute.</li><li>The link template should point to the specific product, rather than your store's home page or pages with multiple products.</li><li>The link template domain must match the Store URL domain.</li><li>It must be a path under your store's destination URL. For aggregators, this must be a direct link to the seller's product page. (Aggregators are third party sites that consolidate items to Bing on behalf of individual merchants.) In the feed that an aggregator submits, the link attribute must be a direct link to the seller's product page and the seller-name attribute is required. Adding items submitted on behalf of the merchant must comply with our policies and <a href="policies/hlp_BA_CONC_Policy_Introduction.md">Terms of Service</a>.</li><li>Uploading an item for the first time will show pending review until the product URL has been successfully reviewed. Updating the product URL of an existing item will be reverted to the pending review status until it has been successfully reviewed again. The review process can take up to three business days.</li><li>Use as few redirects as possible and be sure that the redirects go to the same verified store domains to avoid offer rejections.</li><li>Don't require customers to register, sign in, or take other actions to view information about your product. Make sure customers see your final landing page immediately after clicking your ad.</li></ul> |
| **seller\_name** | Merchant/Store that provides this item <p><strong>Example:</strong> <br />Contoso Shoes</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br />255 character limit <br />Only required for aggregators - not applicable for direct merchants</p> | <ul><li>For aggregators, the direct merchant name as SellerName must be sent per Microsoft policy. For direct merchants, this attribute is optional. Aggregators are third party sites that consolidate items to Bing on behalf of individual merchants. In the feed that an aggregator submits, the link attribute must be a direct link to the seller's product page and the seller-name attribute is required. Adding items submitted on behaf of the merchant must comply with our policies and <a href="policies/hlp_BA_CONC_Policy_Introduction.md">Terms of Service</a>.</li><li>seller_name and ads_redirect attributes are accepted via Google-formatted XML feed files.</li></ul> |

<a id="OptionalSales"></a>**Optional fields — Sales and promotions**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **promotion\_ID** | Used to group items by promotion <p><strong>Requirements:</strong> <br /> Alphanumeric <br /> Only underscore (_) and dash (-) symbols allowed <br /> Max 60 character limit per promotion, with a total of 10 promotions accepted <br /> Up to 10 promotion IDs can be mapped to an item and must be separated by commas</p> | <ul><li>If the promotion doesn't apply to a product, you can leave this field blank.</li><li>If the promotion doesn't apply to all products, be sure to map the promotion ID to the correct set of products in the master feed.</li><li>The promotion's date and time is based on your local time zone. Keep this in mind if you want to have the promotion in any other time zone.</li></ul> |
| **sale\_price** | Items’s sale price, excluding tax and shipping <p><strong>Example:</strong> <br />20.99</p><p><strong>Requirements:</strong> <br /> Numeric <br />Range is 0.00 to 10000000.00 (10 million) <br />No symbols (e.g., $)</p> | <ul><li>For the United States, exclude tax in the price. For the United Kingdom, include any value added tax (VAT) in the price. See <a href="hlp_BA_CONC_BMCTax.md">Microsoft Merchant Center feed tax policy</a> for more details.</li><li>Uploading an item for the first time will be pending review until the price has been successfully reviewed. Updating the price of an existing item will be reverted to the pending review status until it has been processed again. The update can take up to 24 hours to process. If it doesn't pass the initial review, it'll undergo an additional review that may take up to three business days.</li><li>For mobile devices or tablets, the price can be 0 when payment options with multiple installments are provided. For such items, you must include the product_category value of "Electronics &gt; Communications &gt; Telephony &gt; Mobile Phones" (267) for mobile devices or "Electronics &gt; Computers &gt; Tablet Computers" (4745) for tablets.</li></ul> |
| **sale\_price\_effective\_date** | Sale’s start and end date and time <p><strong>Example:</strong> <br />2013-11-05T08:15-05:00/2013-11-10T09:30-05:00</p><p><strong>Requirements:</strong> <br /> Alphanumeric <br /> Start date must be earlier than end date. <br /> Date and time format: YYYY-MM-DD followed by the letter 'T', the time of day followed by an expression for the time zone as defined by the ISO 8601 standard.</p> | <ul><li>The end date needs to be in the same format.</li><li>For items on sale, submit both the sale price and sale effective date attributes. If you update the sale price attribute but not the sale price effective date, the sale price will continue to be used for your item.</li></ul> |

<a id="OptionalUCP"></a>**Optional fields — UCP readiness**

| Field name | Description | What you need to know |
| --- | --- | --- |
| **Exception policy** | If some products follow different return rules, you can define one exception policy. <p><strong>Requirements:</strong> <br /> Maximum 50 characters per string</p> | <ul><li>This is a store-level return policy that's is required for UCP.</li><li>This information may be shown to customers during checkout.</li></ul>**Note:** Make sure the field name is precisely "return\_policy\_labels". |
| **consumer\_message\_type** | This is the category of warning (for example, safety, legal, health, or environmental) <p><strong>Requirements:</strong> <br />Enum (e.g., legal_disclaimer, safety_warning, prop_65)</p> | <ul><li>Some products require legal disclosures or safety notices. These warnings are shown to customers before purchase.</li></ul> |
| **consumer\_message\_content** | This is warning text shown to customers. <p></p><div><strong>Requirements:</strong> <ul><li>Max of 1,000 characters per string</li><li>Accepted HTML tags: &lt;b&gt;, &lt;br&gt;, &lt;i&gt;, and &lt;a href&gt;</li></ul></div> | <ul><li>Some products require legal disclosures or safety notices. These warnings are shown to customers before purchase.</li></ul> |

<a id="InstallmentAttributes"></a>

## Installment attributes

The installment attribute for Product ads is the monthly installment plan for a product, displayed by the number of months. You can include the installment pricing with or without a down payment for relevant offers, to display the most accurate pricing options for your products.

**Why use installment pricing?**

- **Increased traffic volume**. Displaying your most accurate pricing in your ads help to grow ad engagement boost your potential click-through rate.

- **More informed shoppers**. Providing installment pricing and any down payment costs to potential customers provides them with more information before purchasing.

- **Improved market share**. Displaying a more accurate pricing option can encourage customers to click your ad instead of your competitors’ ads.

<div class="msa-expandos" data-multiple="true">

### Installment attribute requirements

- This attribute can only be applied to mobile and tablet product categories. The installment field will be ignored for all other categories.

- The price attribute will be treated as the down payment and the installment amount will account for the remaining monthly installments.

- For mobile devices or tablets, the price can be 0 when payment options with multiple installments are provided. For such items, you must include the product\_category values:

  - 4745 - Electronics \> Computers \> Tablet Computers

  - 267 - Electronics \> Communications \> Telephony \> Mobile Phones

  - Electronics \> Communications \> Telephony \> Mobile Phones \> Feature Phones

  - Electronics \> Communications \> Telephony \> Mobile Phones \> Smartphones

  - Electronics \> Communications \> Telephony \> Mobile Phones \> Watch Phones

### Installment attribute format

- **Months**: The number of installments, displayed as an integer with a range from 1 to 1000.

- **Amount**: The amount paid per month, displayed as a number greater than 0 with two decimals in the local currency, with no symbols (for example, $).

If you have a single product with both full price and installment price, add two rows for the same product in the feed.

- One row will be for the full price to be submitted in the price field.

- The other row will be for the installment price, with the upfront cost in the price field and the installment months and price in the installment field.

For example, let’s say the full price for the product is $900 and the installment cost is $0. For installment pricing, the upfront cost is $0 and the installment price is $30 for 30 months.

### What file formats support the installment attribute?

- Text feeds

- XML feeds

- Google import

- CAPI: XML, JSON

### Why was my offer containing the installment attribute rejected?

Here are some possible reasons why the installment attribute was rejected:

- The installment doesn’t contain the **months** attribute.

- **Months** is not an integer.

- **Amount** is the same format as the price attribute.

- **Installment** is provided but **months** is 0.

- **Price** is 0 but the **installment** is not provided.

- **Price** is 0 but the **amount** is not present or is 0.

- **Months** is less than 1 or greater than 100.

- The account currency is different from the price currency.

### What I need to know

- The price attribute is the up-front payment and the installment attribute is the monthly installments.

- The currency used in the installment attribute must match the currency used for the price attribute.

- The installment amount must be greater than 0.00 USD.

- The installment attribute is available only for mobile and tablet category of products. For any other categories, the installment attribute will be ignored.

</div>

<a id="UniqueIdentifiers"></a>

## Which unique product identifiers are needed and they'll be enforced

We recommend that you tag all three attributes for all your items, as they help to define your products in a global marketplace. Take a look at the policies for using product identifiers in the feed below.

- **New products:** Submit all three attributes for new products that have GTINs:

  1. **gtin** assigned by manufacturer

  2. **brand**

  3. **mpn** assigned by manufacturer

- **Products without GTINs:** For products that don't have a GTIN, submit **brand** and **mpn**. Examples of products without GTINs include store brand products, antique products, replacement parts, custom-made products, etc.

- **Products without a brand:** Submit the **brand** attribute only if the product has a clear brand or manufacturer associated.

- **Products without a GTIN, brand, or mpn:** For products that don't have all three identifiers, submit **identifier\_exists** with the value set to **FALSE**. Examples of products without unique identifiers include custom handmade products, vintage products, etc.

**Troubleshooting GTIN issues**

<div class="msa-expandos" data-multiple="true">

### Where can I find the unique product identifiers?

Each product has a specific GTIN assigned by the manufacturer, so make sure you always use the exact values. To find unique product identifiers, you can:

- Check the packaging of the product. GTINs appear below the barcode on the product's packaging.

- Contact the manufacturer.

- Check on ISBNdb.com.

### How do I know if my GTIN is correct?

Here are some ways you can check to see if your GTIN is correct:

- **Check the number of digits**. Each GTIN has a specific number of digits (refer to the table above), so make sure you have the correct number of digits.

- **Use only numbers**.

- **Check the check digit or letter for ISBN-10**. The last digit in the GTIN is a computer check digit to ensure that the unique identifier is correct. Use the [GS1 Check Digit Calculator](<https://go.microsoft.com/fwlink/?LinkId=849051>) to calculate the check digit.

- **Check the restricted range numbers**. Restricted ranges (prefixes of 2, 02, and 04) and coupon ranges (05, 981, 982, and 983) should not be included in GTINs.

Download the [GS1 GTIN validation guide](<https://go.microsoft.com/fwlink/?LinkId=849052>) for additional information.

</div>
