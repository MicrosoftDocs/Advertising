---
title: "What Google feed file attributes can I use?"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_CONC_BMCGoogleAttributes"
description: "Learn about what Google feed file attributes can be used."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# What Google feed file attributes can I use?

In the tables below, all Google's attributes are listed, and under the column Used by Bing are marked with:

- **Yes**: for attributes that are accepted and used in describing product offers.

- **Not Used**: for attributes that are accepted but ignored.

Make it even easier to import your Google feed files to Microsoft Merchant Center by using the Google Merchant Center import tool. [Learn more](<hlp_BA_CONC_BMC_GMCImportIntro.md>)

<div class="msa-expandos" data-multiple="true">

### Basic Product Information

| Google Attribute | Used by Bing? | Notes |
| --- | --- | --- |
| **id** | Yes |  |
| **title** | Yes | When you import products from Google Merchant Center, an existing title value takes priority and isn't overwritten. If it is missing, empty, or contains only spaces, the importer uses the text from structured\_title. Only text is copied, not source metadata, and no new text is generated. If neither field contains usable text, the imported title remains empty and normal validation applies. See [Import Shopping campaigns from Google Ads](<hlp_BA_CONC_MapMMCStoreToGoogleMCStore.md>). |
| **description** | Yes | When you import products from Google Merchant Center, an existing description value takes priority and isn't overwritten. If it is missing, empty, or contains only spaces, the importer uses the text from structured\_description. Only text is copied, not source metadata, and no new text is generated. If neither field contains usable text, the imported description remains empty and normal validation applies. See [Import Shopping campaigns from Google Ads](<hlp_BA_CONC_MapMMCStoreToGoogleMCStore.md>). |
| **google\_product\_category** | Yes |  |
| **product\_type** | Yes | Google accepts multiple values here. <br />Bing accepts a singular value here and treats the comma-separated values as a single value. <br />This means when setting auto-targets in Microsoft Advertising, you have to exact-match the comma-separated string. |
| **link** | Yes |  |
| **image\_link** | Yes | Google's minimum resolution of 250x250 is accepted by Bing |
| **additional\_image\_link** | Yes |  |
| **condition** | Yes | Google's values are ‘new’, ‘used’, ‘refurbished’. <br />Bing accepts all these values. |

<details>
<summary>Availability and Price</summary>

| Google Attribute | Used by Bing? | Notes |
| --- | --- | --- |
| **availability** | Yes | Google's values are ‘in stock’, ‘out of stock’, ‘preorder’. <br />Bing accepts all these values. <br />The English version of the valid options (in stock, out of stock, and preorder) is also accepted for other languages. |
| **price** | Yes | For the United Kingdom, France, Germany, and Australia, taxes such as VAT must be included in the price. |
| **sale\_price** | Yes |  |
| **sale\_price\_effective\_date** | Yes |  |

</details>

<details>
<summary>Unique Product Identifiers</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **brand** | Yes |
| **gtin** | Yes |
| **mpn** | Yes |
| **identifier\_exists** | Yes |

</details>

<details>
<summary>Apparel Products</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **gender** | Yes |
| **age\_group** | Yes |
| **color** | Yes |
| **size** | Yes |

</details>

<details>
<summary>Product Variants</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **item\_group\_id** | Yes |
| **color** | Yes |
| **material** | Yes |
| **pattern** | Yes |
| **size** | Yes |

</details>

<details>
<summary>Tax and Shipping (attributes ignored)</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **tax** | Not Used |
| **shipping** | Not Used |
| **shipping\_weight** | Not Used |

</details>

<details>
<summary>Tax and Shipping (attributes ignored)</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **tax** | Not Used |
| **shipping** | Not Used |
| **shipping\_weight** | Not Used |

</details>

<details>
<summary>Tax and Shipping (Germany only)</summary>

| Google Attribute | Used by Bing? | Notes |
| --- | --- | --- |
| **shipping** | Yes | Shipping field is required for Germany only. |
| **shipping\_weight** | Yes | Shipping field is required for Germany only. |

</details>

<details>
<summary>Merchant Defined Multipacks</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **multipack** | Yes |

</details>

<details>
<summary>Adult Products</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **adult** | Yes |

</details>

<details>
<summary>Google Ads Attributes</summary>

| Google Attribute | Used by Bing? | Notes |
| --- | --- | --- |
| **adwords\_grouping** | Yes |  |
| **adwords\_labels** | Yes | Google and Bing treat this as a multi-value field composed of comma-separated values.<br />However, when setting auto-targets in Microsoft Advertising, the merchant has to exact-match the entire comma-separated string. |
| **adwords\_redirect** | Yes |  |

</details>

<details>
<summary>Custom label attributes for Shopping campaigns</summary>

| Google Attribute | Used by Microsoft Shopping campaigns? |
| --- | --- |
| **custom\_label\_0** | Yes |
| **custom\_label\_1** | Yes |
| **custom\_label\_2** | Yes |
| **custom\_label\_4** | Yes |

</details>

<details>
<summary>Unit Prices (attributes ignored)</summary>

| Google Attribute | Used by Bing? | Notes |
| --- | --- | --- |
| **unit\_pricing\_measure** | Yes |  |
| **unit\_pricing\_base\_measure** | Yes | This attribute is optional when you submit unit\_pricing measure. |

</details>

<details>
<summary>Energy Labels</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **energy\_efficiency\_class** | Yes |
| **max\_energy\_efficiency\_class** | Yes |
| **min\_energy\_efficiency\_class** | Yes |

</details>

<details>
<summary>Loyalty Points (attributes ignored)</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **loyalty\_points** | Not Used |

</details>

<details>
<summary>Multiple Installments (attributes ignored)</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **installment** | Not Used |

</details>

<details>
<summary>Additional Attributes</summary>

| Google Attribute | Used by Bing? |
| --- | --- |
| **excluded\_destination** | Not Used |
| **expiration\_date** | Yes |

</details>

</div>
