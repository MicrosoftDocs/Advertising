---
title: "Understand and use product groups"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-shopping-merchant-center"
source_topic: "hlp_BA_CONC_BSC_AboutProductGroups"
description: "Product groups are used to specify which products from your Microsoft Merchant Center catalog should be included in a particular ad group."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Understand and use product groups

## What are product groups?

Once you create a Shopping campaign, Microsoft Advertising creates a default ad group. Within this ad group is a single product group that contains all the products from your Microsoft Merchant Center feed. This product group is what you use to bid on instead of keywords, and all the products within this product group use the same bid.

> [!NOTE]
> In order to understand product groups, first make sure you are familiar with both [Product ads](<hlp_BA_CONC_AboutProductAds.md>) and [Shopping campaigns](<hlp_BA_CONC_BSC_Overview.md>).

We recommend that you break down the single product group into smaller product groups so that each product group contains closely related products. This will help you manage which ads to show and when to show them. With product groups, you can narrow down the default group into a customized list of specific products and divide up to 5 levels for each product group.

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Product group attributes</summary>

| Attribute | Description | What you need to know |
| --- | --- | --- |
| **Category** | Predefined product category <br />**Example**: Software \> Computer Software | <ul><li>You can have up to 5 categories per offer.</li><li>Full list of taxonomy values: <ul><li><a href="https://go.microsoft.com/fwlink/?LinkId=2118268">All languages</a></li><li><a href="https://advertiseonbingstatic-gadkdmcyhjcqgbbg.b02.azurefd.net/blob/bingads/media/library/docs/bingmerchantcenter_example_feed.txt">Example feed file</a></li></ul></li></ul> |
| **Brand** | Item’s manufacturer, brand, or publisher <br />**Example**: Contoso <br />**Requirements**: <br />Alphanumeric <br />70-character limit <br />10-word limit | <ul><li>Do not add your store name as the brand unless you manufacture the product.</li><li>Uploading an item for the first time will be pending review until the brand has been successfully crawled. Updating the brand of an existing item will be reverted to the pending review status until it has been successfully re-crawled. The review process can take up to 3 business days.</li></ul> |
| **Condition** | Condition of item <br />**Example**: new <br />**Requirements**: Valid options: new; used; refurbished | <ul><li>If no values are provided, the condition will be set to "new" by default.</li><li>'New' products are brand new and have never been used, with the original packaging never opened.</li><li>'Refurbished' products have been professionally restored, are free of defects, and come with a warranty. They may or may not have the original packaging.</li><li>'Used' products are anything other than 'new' or 'refurbished,' where the products have been used previously, with the original packaging opened or missing.</li></ul> |
| **Item ID** | A unique identifier for the item. <br />**Example**: ISI1 <br />**Requirements**: 50 Unicode character limit <br />**Recommended**: ASCII only: alphanumeric, underscores (\_) and dashes (-) | <ul><li>ID must be unique for each item in your catalog per market.</li><li>If you have multiple feeds, the IDs of items across different feeds still need to be unique.</li><li>Special ASCII characters (e.g., asterisk (*), comma (,), backslash (\), ampersand (&amp;), etc. are allowed.</li><li>The ID is the same as the merchant product ID (MPID).</li></ul> |
| **Product type** | Your category of the item <br />**Example**: Home \> Electronics \> DVD Player <br />**Requirements**: <br />Alphanumeric <br />750-character limit <br />Delimiters: greater than \[\>\] | You can have more than one product type if your item applies to more than one category. |
| **Custom label** | Use to identify products for ad campaign filters <br />**Example**: Best sellers, High ROAS, Winter <br />**Requirements**: <br />Alphanumeric <br />Max 200 characters <br />Single-value <br />Up to 1000 unique values for each customer label attributes (up to 5000 labels total) | <ul><li>You can use up to 5 labels per offer.</li><li>Use custom labels to add a value to the label, such as seasonal or sale items.</li></ul> |

</details>

<details>
<summary>How to create a product group</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Campaigns**.

2. From the grid, select the campaign for which you want to add a product group.

3. From the grid, select the ad group for which you want to add a product group.

4. From the grid, select the pencil icon ![pencil icon](<media/BA_icon_edit.png>) next to **All products**.

5. From the **All products** panel on the right, select every item you'd like to add to the product group.

6. Select **Save**.

</details>

<details>
<summary>How to subdivide product groups</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Product groups**.

2. Select the ad group that contains the product group you want to edit.

3. Select + next to the product group.

4. Select a category to narrow down for your new product group. You can continue to add up to 5 levels per product group.

</details>

<details>
<summary>How can I view different product groups?</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Product groups**.

2. Select the ad group that contains the product group and subdivided product groups you want to view.

3. By default, the product groups are displayed in the table in the Hierarchy view. You can see how your product groups are organized by selecting the arrow next to the product group and drilling down to the subdivided product groups. <br />
   <br />
   To view product groups in the List view, select the list icon ![list icon](<media/BA_CONC_PGG_ListIcon.png>) above the table. This view lets you see your product groups across an entire account, campaign, or ad group from the table. <br />
   <br />
   You can hover over the product group to quickly see all the products that are included in the product group.

</details>

<details>
<summary>How can I view all products in my feed file?</summary>

1. From the navigation menu on the left and hover over **Campaigns**.

2. Select **Products**.

</details>

<details>
<summary>How do I download my feed file?</summary>

1. From the navigation menu on the left, select **Merchant Center** \> **Feeds**.

2. Choose the desired feed and select **Download feed**.

</details>

<details>
<summary>How do I filter product groups?</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Product groups**.

2. Select the ad group that contains the product groups you want to filter.

3. Select **Add filter**.

4. Choose from the filter options and then select **Apply**.

5. Select **Save**, and then in the box, enter the name.

6. To apply a saved filter:

   - From the navigation menu on the left, select **Campaigns**.

   - From the page menu, select the page you want to apply saved filters to.

   - Select **Add filter** and under **Saved filters** choose the saved filter you would like to apply.

</details>

<details>
<summary>How do I make bulk changes to my product group's bids?</summary>

You can make bulk changes to your product groups at the ad group, campaign, or account level.

1. From the navigation menu on the left, hover over **Campaigns** and select **Product groups**.

2. Select the checkbox next to the product groups you want to update.

3. Select **Edit** and then **Change bids**.

4. Increase or decrease the bid by percentage, with a maximum or minimum bid option.

5. (Optional) Select **Preview** to see what will change.

6. Select **Save**.

</details>

<details>
<summary>About product group performance data</summary>

- Structural changes to product groups, like updating or deleting product groups, appear immediately in the table.

- Structural changes often necessitate the redistribution of existing performance data across the new structure. Once the data has been reprocessed and is up to date, you will no longer see the alert above the table.

</details>

<details>
<summary>How do I manage and exclude specific item IDs in Performance Max campaigns?</summary>

1. From the navigation menu on the left, select **Campaigns** and select the Performance Max campaign you want to modify.

2. Select **Asset groups**.

3. Exclude the item in the following ways:

   - In the Asset Groups column, you can exclude specific item IDs by creating or modifying your asset groups.

   - You can toggle off the products you no longer wish to promote.

   - You may need to subdivide your products down to the item ID level.

</details>

<details>
<summary>What you need to know</summary>

- There is a one to one relationship between ad groups and product groups. In other words, each ad group has one product group and vice versa.

- You can view your product groups on the **Product Group** tab within each ad group.

- When viewing your product group, if there is a small triangle to the left of an item in the **Product Group** column, that row has been divided further by some other attribute. Select the triangle to expand that row and see the more granular segments.

- Remember to "exclude" items that you don't want in your product group.

  To exclude, navigate to your campaign. Choose an ad group \> **Product groups**. From the Product group column, next to "Everything else in 'All products'," select the pencil icon ![pencil icon](<media/BA_icon_edit.png>) from the Bid column. Choose **Exclude**.

- You can narrow down a product group in your catalog feed up to 5 levels. For example, Office supplies \> Office instruments \> Writing and drawing instruments \> Pens and pencils \> Pens \> New

</details>

</div>
