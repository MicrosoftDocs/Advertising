---
title: "Ad group base domain requirements: One display domain per ad group"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_OneDisplayDomainPerAdGroup"
description: "All ads and keywords in an ad group must use the same root domain to meet ad relevance and landing page quality policy requirements."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Ad group base domain requirements: One display domain per ad group

To help ensure ads are clear, relevant, and trustworthy, all ads and keywords in an ad group must use the same root domain. This supports Microsoft Advertising policies on [Ad relevance and landing page quality](<policies/hlp_BA_CONC_Policy_RelevanceAndQuality.md>).

## What this means

You can use only one root domain per ad group. If more than one root domain is used, some ads or keywords may be rejected.

Examples of violations include:

- Using **contoso.com** in an ad's final URL and **contoso.org** in a keyword landing page URL.

- Using **contoso.com** in one ad and **contoso.org** in another ad in the same ad group.

## What is a root domain?

A root domain is the main part of a website address, including the domain name and top-level domain.

**Example**

- **URL:** https://www.contoso.com/my\_first\_page

- **Root domain:** contoso.com

Subdomains use the same root domain. For example, the base domain for **blog.contoso.com** is **contoso.com**. Any base domain entered on the ad group settings page must follow this rule.

## How domain enforcement works

Each ad group has a base domain, which you can find on the ad group settings page. If an ad group doesn't have a domain yet, the base domain field is blank and can't be edited.

After a base domain is set for an ad group, all ads and keywords in that ad group must use the same root domain. The base domain is automatically set from the first domain added to the ad group. For example, the first domain can be extracted from the final URL of the first ad. Any ads or keywords that use a different root domain may be rejected.

## How to know if something is rejected

If an ad or keyword uses a different domain from the ad group's base domain, you'll see a policy violation notification. This rule applies to all ads and keywords in the ad group, including paused items.

## How to fix it

You can resolve domain violations in one of the following ways.

**Update domains**

Use this option if you checked the base domain in ad group settings and confirmed that it's correct. Edit your ad and keyword final URLs so they match the base domain. You can update them one by one, or make bulk edits from **Ads & extensions** or **Keywords**. Changes are reviewed automatically.

**Move items to a new ad group**

Use this option if some ads or keywords use a different root domain and should remain active. Move those items into a separate ad group that uses the matching base domain. For step-by-step instructions, see [Move ads to a new ad group in bulk](<#MoveAdsInBulk>).

**Update the base domain**

Use this option if you checked the base domain in ad group settings and found that it was set incorrectly. First, update the base domain to the desired root domain. Then go to **Ads & extensions** or **Keywords** and update the final URLs you want to match that base domain.

Following these steps helps your ads get automatically re-evaluated and can remove the rejection. Re-evaluation may take 30 minutes to 24 hours, depending on the volume of updates. For urgent review, submit an appeal from the rejection message or [contact Support](<https://go.microsoft.com/fwlink/?LinkId=398371>).

> [!NOTE]
> Changing the base domain multiple times in a short period can cause additional rejections. In this scenario, update the base domain before editing ad final URLs or domains. Editing final URLs first may delay delivery.

**Delete unused items**

Remove ads or keywords that are no longer needed.

<a id="MoveAdsInBulk"></a>

## Move ads to a new ad group in bulk

1. From the navigation menu on the left, select **Campaigns**.

2. Select **Ads & extensions**.

3. Filter by the display URL you want to move.

4. Select the ads.

5. Select **Edit** \> **Copy**.

6. Create a new ad group.

7. In the new ad group, go to **Ads & extensions** and select **Paste**.

8. Remove the rejected ads from the original ad group.

The new ad group will use the appropriate base domain. You can verify the base domain in ad group settings or in the base domain column on the ad groups page.

## Appeal a rejection

If you believe an ad was rejected in error, you can submit an appeal from the policy notification to request another review. For details, see [How do I challenge a disapproval?](<hlp_BA_PROC_RequestException.md>)
