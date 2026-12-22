---
title: "What are keyword match types, and how do I use them?"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_CONC_MatchOptions"
description: "Broad, phrase, exact.... Get help figuring out which ones are available in Microsoft Advertising and which ones are right for your campaigns and ad groups."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# What are keyword match types, and how do I use them?

> [!NOTE]
> Keywords can only be added to Search campaigns. It's not possible to add keywords to other campaign types.

![Match Types](<media/BA_Conc_MatchTypesIcons.svg>)

Keyword match types help Microsoft Advertising determine how closely you want your keywords to match potential customers' search queries. Keyword match types include broad match, phrase match, and exact match. When your keywords match with search queries, your ads are considered for the ad auction.

See [below](<#NegativeKeywords>) for information about negative keyword matching.

## How keyword match types work

Based on the keyword match type you choose, your ad will surface on a wide variety of search queries (broad match) or specific search queries (exact match).

Broad match captures all the search queries of narrower match types and more. This means that a broad match keyword will match all the search queries of phrase and exact match keywords, and additional relevant search queries.

You can use [auto-bidding strategies](<hlp_BA_CONC_BidStrategy.md>) to help ensure that you're reaching the right audience at the right time and getting a good return on investment (ROI). Auto-bidding strategies work best with the broad match keyword type because it provides Microsoft AI with a wide variety of search queries that help us learn what bids are best suited for your ads.

The table below shows how the keyword “Contoso tea” would match with the different keyword match types.

| Search query | Broad match <br />Syntax: **keyword** | Phrase match <br />Syntax: "**keyword**" | Exact match <br />Syntax: \[**keyword**\] |
| --- | --- | --- | --- |
| **Where can I find the best tea** | ![Yes](<media/Global_Icon_CheckMark.png>) | ![No](<media/Global_Icon_Xmark.png>) | ![No](<media/Global_Icon_Xmark.png>) |
| **What does Contoso sell** | ![Yes](<media/Global_Icon_CheckMark.png>) | ![No](<media/Global_Icon_Xmark.png>) | ![No](<media/Global_Icon_Xmark.png>) |
| **Contoso tea reviews** | ![Yes](<media/Global_Icon_CheckMark.png>) | ![Yes](<media/Global_Icon_CheckMark.png>) | ![No](<media/Global_Icon_Xmark.png>) |
| **Contoso tea near me** | ![Yes](<media/Global_Icon_CheckMark.png>) | ![Yes](<media/Global_Icon_CheckMark.png>) | ![No](<media/Global_Icon_Xmark.png>) |
| **Contoso tea** | ![Yes](<media/Global_Icon_CheckMark.png>) | ![Yes](<media/Global_Icon_CheckMark.png>) | ![Yes](<media/Global_Icon_CheckMark.png>) |
| **Tea made by contoso** | ![Yes](<media/Global_Icon_CheckMark.png>) | ![Yes](<media/Global_Icon_CheckMark.png>) | ![Yes](<media/Global_Icon_CheckMark.png>) |

## Keyword match type options

| Broad match |
| --- |
| <p><strong>Syntax</strong>: <strong>keyword</strong></p><p><strong>What it does</strong>: Broad match is the default keyword match type that makes your ad eligible to be displayed when someone searches words <strong>related</strong> to your keyword. This can include searches that don't contain the keyword terms. Broad match will also match synonyms and other similar keywords, including those with spelling errors.</p><div><strong>Examples</strong>: <table><tbody><tr><th scope="col">Broad match keyword</th><th scope="col">Ads may show for these search queries:</th></tr><tr><th scope="row"><strong>winter vacations</strong></th><td>winter vacation<br /> vacations winter<br /> tropical winter vacations<br /> winter ski vacation<br /> ski trips</td></tr><tr><th scope="row"><strong>red flower</strong></th><td>crimson poppies<br /> buy crimson flower<br /> red roses</td></tr><tr><th scope="row"><strong>mobile phone</strong></th><td>cell phone<br /> telephone</td></tr></tbody></table></div><p><strong>Get more info</strong>: <a href="hlp_BA_CONC_BroadMatch.md">About broad match</a></p> |
| **Phrase match** |
| <p><strong>Syntax</strong>: <strong>"keyword"</strong></p><p><strong>What it does</strong>: Phrase match is the keyword match type that makes your ad eligible to be displayed when the search query has the same meaning as your keyword or a more specific meaning. With phrase match, you can reach more search queries than exact match, but fewer search queries than broad match.</p><div><strong>Examples</strong>: <table><tbody><tr><th scope="col">Phrase match keyword</th><th scope="col">Ads may show for these search queries:</th><th scope="col">Ads won't show for these search queries:</th></tr><tr><th scope="row"><strong>winter vacations</strong></th><td>ski winter vacations<br /> ski vacations winter<br /> winter vacations discount<br /> Lake Tahoe winter vacations deals</td><td>vacations abroad <br /> maui vacations</td></tr><tr><th scope="row"><strong>chocolate milk</strong></th><td>chocolate milk</td><td>milk chocolate</td></tr><tr><th scope="row"><strong>miami vacation</strong></th><td>winter vacation in miami</td><td>vacation spot outside miami</td></tr><tr><th scope="row"><strong>garden tools</strong></th><td>best gardening tools</td><td>gardening without tools</td></tr></tbody></table></div> |
| **Exact match** |
| <p><strong>Syntax</strong>: <strong>[keyword]</strong></p><p><strong>What it does</strong>: Exact match is the keyword match type that makes your ad eligible to be displayed when the exact meaning of your keyword appears in a search query. This matching option gives you the most control over who views your ad but reaches fewer searches than both phrase and broad match.</p><div><strong>Examples</strong>: <table><tbody><tr><th scope="col">Exact match keyword</th><th scope="col">Ads may show for these search queries:</th></tr><tr><th scope="row"><strong>winter vacations</strong></th><td>winter vacations<br /> winter vacation<br /> vacations winter</td></tr></tbody></table></div> |

## Which match type is used?

If you bid on the same keyword on exact and broad match, exact match will take precedence when your ad is displayed. For example, if you bid on both the exact match keyword \[red flower\] and the broad match keywords **red flower** or **flower**, a search on **red flower** will trigger the exact match and not the broad match. Additionally, exact match is preferred over exact match close variants. **Note**: If you see "(close variant)" in your search term report in the **Match type** column, this means that minor variations of your keyword (e.g., misspellings, plurals, same search intent, etc.) triggered your ad to be displayed, so you can maximize relevant matches without having to add all of these variations yourself.

To avoid duplicate reporting, all reports, such as keyword performance reports, will only report the match type that took precedence. In this example, an impression would be reported for the exact match **\[red flower\]** and **not** the broad match **flower**.

## How bids are inherited from one match type to another

Match types are on a spectrum from least restrictive (broad match) to most restrictive (exact match), in this order: **Broad match \> Phrase match \> Exact match**.

If you do not specify bids for all match types, bids are inherited from less restrictive match types. So, while bidding on broad match is convenient and easy to manage, bidding on each match type independently gives you greater control and allows performance data to be broken out by match type.

In the absence of a bid, the next less restrictive bid is inherited by the match type without a bid. This means exact match inherits the phrase match bid, and the phrase match inherits the broad match bid. If neither exact match nor phrase match bids are specified, then both match types inherit the broad match bid. This is never reversed: Exact match bids are never applied to a phrase match, and phrase match bids are never applied to a broad match.

## Choosing the right match type

When choosing a keyword match type, consider your advertising goals, the audience you're targeting, and make sure to cross-reference your keywords with your bids and budgets. We recommend you use broad match because it can help you reach the best audience for your ads. However, please consider all regulatory policies and risks before using broad match if your ads are for highly regulated industries, such as adult content, financial products and services, gambling/contests, and pharmacy and health care products and services. For all regulatory issues and region-specific policies, please check with your legal team and [review our guidelines](<policies/hlp_BA_CONC_Policy_Introduction.md>).

## Best practices for optimizing your keyword lists

- You can [run a search term report](<hlp_BA_CONC_AboutSearchQueryReport.md>) and use the results to refine your keyword list. \
  **Note**: If the majority of search terms in your report are unrelated to your ad, consider using phrase or exact match for your keyword.

- If there are specific search terms that you want to trigger your ad more often, we recommend you add them to your keyword list and pair them with phrase or exact match.

- For keywords that you don't want to trigger your ad, add them to your [negative keyword list](<hlp_BA_PROC_AddNegativeKeywords.md>).

<a id="NegativeKeywords"></a>

## Negative keywords

| Negative keywords |
| --- |
| <p><strong>Syntax</strong>: <strong>[keyword]</strong> or <strong>"keyword"</strong></p><p><strong>What it does</strong>: Negative keywords define search queries that should <strong>not</strong> trigger your ad. Negative keywords can be exact or phrase matches. For more information about the negative keyword match types and using negative keywords to reach potential customers, see <a href="hlp_BA_CONC_AboutNegativeKeywords.md">Learn about using negative keywords to get to the right customers</a>.</p><p><strong>Why use it</strong>: Negative keywords let you specify words that you want to ignore.</p><div><strong>Examples</strong>: Let's say you have a broad match bid <strong>wide shoes</strong>, and you have a negative keyword with either exact match <strong>[womens shoes]</strong> or phrase match <strong>"womens shoes"</strong>. <table><tbody><tr><th scope="col">Search term</th><th colspan="2">Is ad eligible?</th></tr><tr><td></td><td><strong>Negative EXACT</strong></td><td><strong>Negative PHRASE</strong></td></tr><tr><th scope="row">mens wide shoes</th><td><img src="media/Global_Icon_CheckMark.png" alt="Yes" /></td><td><img src="media/Global_Icon_CheckMark.png" alt="Yes" /></td></tr><tr><th scope="row">womens wide shoes</th><td><img src="media/Global_Icon_CheckMark.png" alt="Yes" /></td><td><img src="media/Global_Icon_CheckMark.png" alt="Yes" /></td></tr><tr><th scope="row">womens shoes</th><td><img src="media/Global_Icon_Xmark.png" alt="No" /></td><td><img src="media/Global_Icon_Xmark.png" alt="No" /></td></tr><tr><th scope="row">wide womens shoes</th><td><img src="media/Global_Icon_CheckMark.png" alt="Yes" /></td><td><img src="media/Global_Icon_Xmark.png" alt="No" /></td></tr></tbody></table></div><p><strong>Get more info</strong>: <a href="hlp_BA_CONC_AboutNegativeKeywords.md">Learn about using negative keywords to get to the right customers</a></p> |
