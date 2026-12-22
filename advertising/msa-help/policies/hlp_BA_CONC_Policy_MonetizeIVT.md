---
title: "Invalid Traffic — Monetize Policy & Claim Submission Process"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-policy"
source_topic: "hlp_BA_CONC_Policy_MonetizeIVT"
description: "Microsoft Advertising Network policies help advertisers and partners learn what makes a great ad, as well as what is and isn't allowed in them."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Invalid Traffic — Monetize Policy & Claim Submission Process

> [!NOTE]
> To ensure consistency worldwide, Microsoft Advertising enforces our policies across our ad network using the English version. We provide translated versions as a courtesy to our clients, though the translations are not meant to change the content or meaning of the official policy language.

<!-- -->

> [!IMPORTANT]
> This policy applies to all ad types.

<!-- -->

> [!NOTE]
> This page was last updated on Aug 5, 2026.

Invalid traffic, while low on the platform due to proactive monitoring, is a legitimate concern for buyers and sellers of digital advertising. As part of the effort to combat this, Microsoft has implemented policies that streamline the refund process for buyers who have purchased invalid traffic.

This policy outlines expectations in separate sections for:

- Sellers

- Demand Side Partners

- Buyer Members

## Seller adjustments and disputes

Microsoft does not pay sellers for invalid traffic. For purposes of this policy, “sellers” includes third-party SSPs and other supply partners. For traffic determined to be invalid, Microsoft withholds the corresponding seller payment or deducts revenue attributable to invalid traffic from seller payments. Microsoft will retain its fees associated with IVT inventory.

Adjustments related to invalid traffic will be reflected on the Seller Remittance Statement, which is sent to the seller when the associated revenue payment is released to them based on the contractual payment terms.

To obtain information on invalid traffic adjustment amounts, **the seller** can submit a Client Finance case via the Customer Portal or email the Microsoft Advertising Billing team at [XandrADV@microsoft.com](<mailto:XandrADV@microsoft.com>) after the 15th of the month following the activity period in question.

Microsoft reserves the right to determine validity based on its internal and/or third-party signals. Microsoft makes the final determination on invalid traffic discrepancy adjustments.

To dispute an invalid traffic adjustment, the seller may contact their sales representative or submit a customer portal inquiry. The seller may also provide a discrepancy report from its IVT verification partner to support the dispute. In relation to this policy, IVT verification partners must be accredited through the Media Ratings Council (MRC) to be considered valid. Upon receipt of the required details below, Microsoft will then investigate the complaint.

## Claim Submission Process for Demand Side Partners

**DSPs** who have purchased invalid traffic may submit a claim via email according to the following rules:

- Claims for a month’s activity must be submitted no later than the 15th day of the following month. For example, claims for June activity must be submitted by July 15.

- **DSPs** should submit one claim per Buyer seat covering the entire month’s activity

- Reports received after the 15th will not be processed and will be rejected.

- Microsoft may determine IVT and associated adjustments in its reasonable discretion based on internal and third-party data.

**DSPs** must submit claims by emailing the Microsoft Advertising Billing team at [MonetizeIVTRequests-3PDSPs@microsoft.com](<mailto:MonetizeIVTRequests-3PDSPs@microsoft.com>) before the 15th of the month following the activity period in question.

In the event of a conflict between an applicable agreement and this policy, the agreement governs.

Upon receipt of a DSP claim, Microsoft will review the supporting documentation and any data provided by the buyer or its third-party verification provider to determine whether sufficient evidence exists to evaluate the claim.

## Format Requirements

Reports must be delivered to the [MonetizeIVTRequests-3PDSPs@microsoft.com](<mailto:MonetizeIVTRequests-3PDSPs@microsoft.com>) alias. Submissions must include:

1. File attachment only

2. No inline data

3. For **DSPs**, we require one file per DSP per month that include all applicable claims per buyer seat.

To process a claim, the file format must meet these requirements:

| Requirement | Value |
| --- | --- |
| **File Type** | .csv (comma‑separated) |
| **Encoding** | UTF‑8 |
| **Header Row** | Required |
| **Aggregation Level** | Seller Member ID (mandatory aggregation) |
| **Decimal Format** | Period (.) only |
| **Thousands Separators** | Not allowed |
| **Currency Symbols** | Not allowed |
| **Blank Rows** | Not allowed |

Failure to use these formatting rules will result in a rejection of the claim.

## File naming format:

| Column 1 |
| --- |
| \<BidderID\>\_\<BillToMemberID\>\_\<BidderBuyerNameID\>\_IVT\_Report.csv |

**Rules**

- Underscores (\_) only as separators

- No spaces

- Case-sensitive

- Maximum filename length: 120 characters

## Required Columns (Mandatory & Exact Naming)

| Column Name | Description | Data Type | Character Limit | Notes |
| --- | --- | --- | --- | --- |
| **SellerMemberID** | Transacted seller member ID | Integer | Max 10 | Must be numeric; one row per seller |
| **IVTAmount** | IVT credit amount | Decimal (2 dp) | Max 18 | No currency symbols |
| **FraudImps** | Number of invalid impressions | Integer | Max 18 | No commas |

Column headers **must match exactly** (case‑sensitive).

Spaces in column names are **not allowed.**

## Validation tips

To avoid rejection of the claim, please note the following:

| Column 1 | Column 2 |
| --- | --- |
| **SellerMemberID** | <ul><li>Must exist in Monetize transaction logs.</li><li>Sellers without Monetize transactions for the DSP will be excluded.</li></ul> |
| **IVTAmount** | <ul><li>Must be positive.</li><li>Must reconcile to buyer-side credit totals.</li><li>Rounding limited to 2 decimal points.</li></ul> |
| **FraudImps** | <ul><li>Must be whole numbers.</li><li>No commas or formatting characters.</li></ul> |

## Character & Data Restrictions

Non‑compliant rows will cause \*\*entire file rejection\*\*, not partial processing.

| Restriction | Status |
| --- | --- |
| **Currency symbols ($, €, etc.)** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Thousands separators (,)** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Scientific notation** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Negative values** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Empty mandatory fields** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |

## Additional Columns

DSPs may include additional columns, but:

1. They may not be referenced by the ingestion pipeline.

2. They must not alter required columns or formatting. Required columns must remain unchanged in name, order, and format.

**NOTE: How to avoid a claim rejection:**

A DSP IVT report will be rejected if:

- Submitted after the deadline

- File naming convention is incorrect

- Required columns are missing or renamed

- Numeric fields contain non-numeric characters

- Data is not aggregated by Seller Member ID

- Rejected reports will **not** be reprocessed for the same billing period.

## Claim Submission Process for Buying Members

**Buyers** who have purchased invalid traffic may submit a claim via email according to the following rules:

- Claims for a month’s activity must be submitted no later than the 15th day of the following month. For example, claims for June activity must be submitted by July 15.

- **Buyer members** should submit one claim per Buyer seat covering the entire month’s activity

- Reports received after the 15th will not be processed and will be rejected.

- Microsoft may determine IVT and associated adjustments in its reasonable discretion based on internal and third-party data.

To submit a claim, **a buyer member** can login to the [Microsoft Advertising Customer Portal](<https://go.microsoft.com/fwlink/?LinkId=2189081>) and navigate to the "Client finance" Category and select "Other billing and financial requests" as the topic after the 15th of the month following the activity period in question. See below for additional details.

In the event of a conflict between an applicable agreement and this policy, the agreement governs.

Upon receipt of a buyer claim, Microsoft will review the supporting documentation and any data provided by the buyer or its third-party verification provider to determine whether sufficient evidence exists to evaluate the claim.

## Format Requirements

Reports must be delivered to the Customer Service Portal. Submissions must include:

1. File attachment only

2. No inline data

To process a claim, the file format must meet these requirements:

| Requirement | Value |
| --- | --- |
| **File Type** | .csv (comma‑separated) |
| **Encoding** | UTF‑8 |
| **Header Row** | Required |
| **Aggregation Level** | Seller Member ID (mandatory aggregation) |
| **Decimal Format** | Period (.) only |
| **Thousands Separators** | Not allowed |
| **Currency Symbols** | Not allowed |
| **Blank Rows** | Not allowed |

Failure to use these formatting rules will result in a rejection of the claim.

## File naming format:

| Column 1 |
| --- |
| \<BidderID\>\_\<BillToMemberID\>\_\<BidderBuyerNameID\>\_IVT\_Report.csv |

**Rules**

- Underscores (\_) only as separators

- No spaces

- Case-sensitive

- Maximum filename length: 120 characters

## Required Columns (Mandatory & Exact Naming)

| Column Name | Description | Data Type | Character Limit | Notes |
| --- | --- | --- | --- | --- |
| **SellerMemberID** | Transacted seller member ID | Integer | Max 10 | Must be numeric; one row per seller |
| **PublisherID** | Impacted publisher ID under seller member | Integer | N/A | Must be numeric; one row per publisher, included in seller row |
| **IVTAmount** | IVT credit amount | Decimal (2 dp) | Max 18 | No currency symbols |
| **FraudImps** | Number of invalid impressions | Integer | Max 18 | No commas |

Column headers **must match exactly** (case‑sensitive).

Spaces in column names are **not allowed.**

## Validation tips

To avoid rejection of the claim, please note the following:

| Column 1 | Column 2 |
| --- | --- |
| **SellerMemberID<br />PublisherID** | <ul><li>Must exist in Monetize transaction logs.</li></ul> |
| **IVTAmount** | <ul><li>Must be positive.</li><li>Must reconcile to buyer-side credit totals.</li><li>Rounding limited to 2 decimal points.</li></ul> |
| **FraudImps** | <ul><li>Must be whole numbers.</li><li>No commas or formatting characters.</li></ul> |

## Character & Data Restrictions

Non‑compliant rows will cause \*\*entire file rejection\*\*, not partial processing.

| Restriction | Status |
| --- | --- |
| **Currency symbols ($, €, etc.)** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Thousands separators (,)** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Scientific notation** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Negative values** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |
| **Empty mandatory fields** | ![Not allowed](<../media/Global_Icon_Xmark.png>) Not allowed |

## Additional Columns

Buyers may include additional columns, but:

1. They may not be referenced by the ingestion pipeline.

2. They must not alter required columns or formatting. Required columns must remain unchanged in name, order, and format.

**NOTE: How to avoid a claim rejection:**

A IVT report will be rejected if:

- Submitted after the deadline

- File naming convention is incorrect

- Required columns are missing or renamed

- Numeric fields contain non-numeric characters

- Data is not aggregated by Seller Member ID

- Rejected reports will **not** be reprocessed for the same billing period.
