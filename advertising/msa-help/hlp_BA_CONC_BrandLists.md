---
title: "About brand lists"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_BrandLists"
description: "Learn all about brand lists."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# About brand lists

> [!NOTE]
> This feature is available for [Performance Max campaigns](<hlp_BA_PROC_AboutPmax.md>) and [Search campaigns](<hlp_BA_PROC_Create1stAd.md>) with AI Max opted in.

Brand lists allow greater control over brand image and ad visibility, including the brands you don't want your ads to be associated with. Apply brand lists to your campaigns to help ensure that traffic (ad impressions, clicks, and conversions) on search queries for specified brands aligns with your advertising needs.

Brand exclusion lists are only available for Performance Max campaigns and Search campaigns with AI Max opted in. Brand exclusions only apply to ads serving in [Search placements](<hlp_BA_CONC_SearchNetContentNet.md>) and do not apply to ads serving in [Audience placements](<hlp_BA_CONC_NativeAds.md>). Brand exclusion indicates which branded search queries you **don't** want your ads to serve on.

## What is a brand?

A brand is a company or product that people can easily recognize and distinguish from others. A brand is shaped by elements such as its visual identity, packaging, and marketing, which together create a clear and consistent impression.

To be considered a brand, it should have at least one of the following identifiers:

- **Logo**

- **Trademark**

- **Domain name** (including a domain that redirects to a parent company's website)

- **Product name** that is prominent on the packaging or website

- **Business name** (for small to medium businesses that may not yet have a widely recognized brand)

## The benefits of using brand lists

- **Mitigate risks associated with the brands your ads appear alongside.** By choosing brand exclusion, you can determine how you want your ads to appear on the Microsoft Advertising Network.

- **Display your ads with relevant content.** Ensure that your target audience sees your ads in a context that's appropriate for your brand.

- **Optimize your return on ad spend (ROAS).** Maximize your budget by managing the contexts and placements where your ads appear to suit your brand needs.

- **Cover for misspellings.** Brand lists take into account potential brand misspellings, so you only need to provide the correct brand name. We'll identify potential brand misspellings which might occur within search queries that trigger the ad.

## Get started with brand lists

First, you create your brand list. Then, you can search for specific brands to add to it from the predefined list or request specific brands to be added to it.

1. From the navigation menu on the left, select **Tools** \> **Brand lists**.

2. Select **Create list**.

   **Note:** You can create up to 20 brand lists.

3. Enter the **List name**.

4. Below **Brands**, choose which brands you want to add to your list. Each brand list can have 100 brands within it. You may also **Request a brand**. If you request a brand:

   1. Enter the **Brand name**.

      **Note:** If punctuation is a standard part of the brand name (i.e., **Trader Joe's**, **H&M**, and **e.l.f.**), then you must include the correct punctuation.

   2. Enter the **Brand URL**. **Note:** Must start with http:// or https://

   3. Enter the **Brand category**.

   4. Below **Please tell us why you're requesting this brand**, provide detailed information about why you're requesting this brand to help with the review process.

   5. Select **Submit**.

      **Note:** It takes about one week to review a brand request.

5. Select **Save**.

> [!NOTE]
> Before the requested brands are added to your list, they'll first undergo our [editorial review](<#EditorialReview>). If your request is disapproved, the brand won't be added to your list. If your request is approved, it'll be automatically added to the brand list. Once the brand is approved, you can apply brand exclusion to it.

**Applying brand exclusion**

1. From the navigation menu on the left, select **Tools** \> **Brand lists**.

2. Select the checkbox next to the appropriate brand list.

3. Select **Apply brand exclusion**.

**Note:** If your brand name is **Nike**, related searches like **Nike shoes** or **Nike running** will be blocked. Additionally, common misspellings will be blocked. For example, if your brand is **Amazon**, related searches like **Amaazon** or **Amzon** will be blocked. No actions are required on your end unless a new variation of the misspelling is identified, and then you can [submit a Support request](<https://go.microsoft.com/fwlink/?LinkId=398371>). Lastly, brand matching within a website domain will be blocked. For example, if your brand name is **AirFrance**, then **www.airfrance.fr** should also be excluded.

**Add a brand to an existing list**

1. From the navigation menu on the left, select **Tools** \> **Brand lists**.

2. Select **Add brand**.

3. Below **Brands**, choose which brands you want to add to your list. You may also **Request a brand**. If you request a brand:

   1. Enter the **Brand name**.

      **Note:** If punctuation is a standard part of the brand name (i.e., **Trader Joe's**, **H&M**, and **e.l.f.**), then you must include the correct punctuation.

   2. Enter the **Brand URL**.

   3. Enter the **Brand category**.

   4. Below **Please tell us why you're requesting this brand**, provide detailed information about why you're requesting this brand to help with the review process.

   5. Select **Submit**.

      **Note:** It takes about one week to review a brand request.

4. Select **Save**.

<a id="EditorialReview"></a>

## About the editorial review

Once you request a brand, it takes about one week to review your request. If approved, it'll be added to your brand list. See [below](<#ReviewStatus>) for instructions on viewing your brand request status.

There are three status types:

- **Disapproved:** The brand you requested wasn't approved.

- **Eligible:** The brand you requested has been approved and will be automatically added to the brand list.

- **Pending editorial review:** Your brand request is under review. Please note that you can only apply brand exclusion to a brand once it's approved.

<a id="ReviewStatus"></a>**Review your brand request status**

1. From the navigation menu on the left, select **Tools** \> **Brand lists**.

2. Review the **Status** column.

## Brand name variants

When you add or exclude a brand, we automatically associate it with related brand variants. These variants are included to ensure comprehensive coverage. Review the list below to understand which variants are automatically mapped when a brand is added or excluded.

| Variant | Meaning | Examples |
| --- | --- | --- |
| Misspellings and typos | Incorrect spellings of a brand name, such as keyboard proximity errors, letter transpositions, and missing or extra letters. | <ul><li>Microsft = Microsoft</li><li>Philllips = Philips</li><li>Amazn = Amazon</li><li>Famlymart = FamilyMart</li><li>aple phone = Apple iPhone</li></ul> |
| Plural and singular forms | Changing a brand name from singular to plural (or vice versa). | <ul><li>iPhones = iPhone</li><li>AirPod = AirPods</li></ul> |
| Common stylizations and shortened forms | Informal, shortened, or stylistic versions of brand names. | <ul><li>BA Airlines = British Airways</li><li>AMZN = Amazon</li><li>att = AT&amp;T</li><li>tmobile = T-Mobile</li></ul> |
| Transliterations | Brand names written phonetically or translated into local scripts. | Examples of transliterations include: <ul><li>Phonetic spellings in local scripts</li><li>Literal translations into another language (where applicable)</li></ul> |
| Mixed-script brand names | Brand names written using a mix of English and another language. | <ul><li>Apple telefono = Apple</li></ul> |
| Acronyms and full forms | Acronyms or expanded names, if they are common ways people recognize the brand. These are validated through official branding, websites, or corporate communications. | <ul><li>International Business Machines = IBM</li><li>WSA = WS Audiology</li></ul> |
| Conceptual or colloquial associations | Nicknames, slang, or commonly derived names associated with the brand. | **Associated with the brand** <ul><li>Coke = Coca-Cola</li></ul>**Derived from common usage** <ul><li>Beemer = BMW</li><li>Merc = Mercedes-Benz</li><li>Mickey D's = McDonald's</li></ul> |
| Domains and URLs | Using a brand's website or domain instead of its name. | <ul><li>maps.google.com, google.com/maps = Google Maps</li><li>amazon.com, amazon.co.jp = Amazon</li></ul> |
| Local entities or regional variants | Regional or country-specific versions of a brand. | <ul><li>Microsoft India = Microsoft</li><li>Apple Canada = Apple</li></ul> |
