---
title: "About AI content labels and visible disclosures in Microsoft Advertising"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_AIContentTransparency"
description: "AI content labels help you identify display, image, and video assets that were created or edited with AI."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# About AI content labels and visible disclosures in Microsoft Advertising

AI content labels help you identify display, image, and video assets that were created or edited with AI. Microsoft Advertising can use the label you assign to determine whether an ad needs a visible AI disclosure when it serves in a regulated location.

A visible disclosure tells people that AI was used to create content in the ad. For the initial experience, eligible ads display a **Made with AI** watermark in English.

**Example (Multimedia ad):**

![Multimedia ad with a Made with AI watermark.](<media/BA_CONC_AIContentTransparency_example.png>)

## When does Microsoft Advertising show a visible AI disclosure?

Microsoft Advertising shows the visible disclosure for advertiser-labeled ads served in European Union countries or New York State. Coverage may expand based on legal guidance. Ads can serve in other geographies without a visible AI content label.

Assigning an AI content label supports disclosure, but it does not guarantee compliance with every law or policy. You are responsible for reviewing your assets and following applicable requirements. You can also add your own visible disclosure to an asset before you upload it.

## Which assets support AI content labels?

AI content labels can be applied across campaign-based products to support labels at the individual asset level or in bulk. Feed-based products support labels at the entity level (for example, a shopping feed offer), rather than on individual images. Because most feed-based ads use one image per ad, labeling the entity generally labels the associated image for disclosure purposes. For Product ads, the entity is the offer; for Vertical ads (Dynamic Data Feeds), it is the feed item; and for Hotel ads, it is the hotel entity. AI content labels aren't available for Premium Streaming video campaigns or HTML5 ads.

Placements across first-party and third-party publishers support the visible disclosure for eligible ad formats.

## What do the AI content label values mean?

| Label | When to use it | Visible disclosure |
| --- | --- | --- |
| **AI Content + Watermark** | The asset contains regulated AI content and Microsoft should apply a visible disclosure where required. | The eligible ad displays **Made with AI** in supported regulated locations. |
| **AI content** | Indicates that the content is AI-created. Selecting this value doesn't display a visible label on the ad copy in the regulated regions. | Not applicable in the current experience. |
| **No AI content** | No AI tool was used to create or edit the asset. | No AI disclosure is applied from the advertiser label. |
| **Not set** | You have not assigned an AI content label to the asset. | For current European Union and New York scenarios, disclosure isn't applied unless you label the asset or opt in. |

## Set an AI content label on one asset

You need a Microsoft Advertising account with permission to edit assets.

1. Go to **Ads Studio**.

2. Select **Library**.

3. In the upper-right corner of the page, switch to **grid view**.

4. Find the asset that you want to label.

5. For **AI content label**, choose the label that describes the asset. You can set the label directly in the grid or open the asset's **Details** and select the label there.

6. Select **Save**.

Check **AI content label** in the asset details. AI detection can show **AI detected**, **No AI detected**, or **Unknown** while an existing asset is waiting to be scanned.

## Set an AI content label on multiple assets

1. In **Ads Studio**, select the assets that you want to update.

2. Select **Edit AI content labels**.

3. Choose one **AI content label** to apply to all selected assets.

4. Select **Apply label**.

Review the selected assets to confirm that they show the expected **AI content label** value.

## Add AI content labels through APIs and feeds

You can add AI content labels through Microsoft Advertising APIs and supported feeds. For product offers, use the advertiserAILabel property in the Microsoft Merchant Center Content API or the corresponding attribute in supported file-based feeds. Hotel property feeds also support AI content declarations for listing images. For API properties, supported values, feed formats, and implementation details, see AI transparency for assets and product offers.

## What happens when I import ads from Google Ads?

When supported AI disclosure information is imported from Google Ads, Microsoft Advertising maps it to an AI content label so that you do not have to label the same content again.

## Google Ads mapping

| Google Ads signal | Microsoft Advertising label |
| --- | --- |
| Advertiser attestation is IS\_SYNTHETIC | **AI Content + Watermark** |
| Advertiser attestation is NOT\_SYNTHETIC | **No AI Content** |
| No advertiser attestation; Google-generated, advertiser-reviewed system attestation is IS\_SYNTHETIC | **AI Content + Watermark** |
| No advertiser attestation; Google-generated, advertiser-reviewed system attestation is NOT\_SYNTHETIC | **No AI Content** |
| Neither field provides an advertiser attestation | **Not set** |

For more information about what you can import from Google Ads, see [What gets imported from Google Ads](<hlp_BA_CONC_ImportWhatInfo.md>).

## What happens when I import ads from Pinterest?

## Pinterest Ads mapping

| Pinterest Ads signal | Microsoft Advertising label |
| --- | --- |
| AI\_MODIFIED | **AI Content + Watermark** |
| SYNTHETIC\_PERFORMER | **AI Content + Watermark** |

For more information about what you can import from Pinterest Ads, see [What gets imported from Pinterest Ads](<hlp_BA_CONC_Import_PI_WhatInfo.md>).

## Update AI content labels after import

After you import your product offers, you can update their AI content labels by using a supplemental feed. Labels that you explicitly change in Microsoft Advertising are kept during later imports.

For more information about using supplemental feeds, see [Creating and organizing Microsoft Shopping campaigns feed files](<hlp_BA_CONC_BMCWhatIsCatalog.md>).

## Can Microsoft determine whether an asset contains AI-generated content?

Microsoft AI detection and the label you assign are separate signals. AI detection can show **AI detected** or **No AI detected**. The value will be **Unknown** while an existing asset is waiting to be scanned. **AI content label** records your declaration.

Microsoft detection uses industry-standard C2PA and IPTC signals when provenance information is embedded directly in the image. You're responsible for validating the detection result and applying the correct label.

We check for two types of provenance information:

## C2PA Content Credentials

- We check for Content Credentials embedded in the media file and validate their digital signature and connection to the media.

- We identify AI content when the validated credentials include a recognized declaration that the content was AI-generated or AI-composited in the available history.

- Valid C2PA credentials alone don't indicate that AI was used.

- We don't retrieve remote credentials or follow links to external manifests.

## IPTC/XMP metadata

We identify AI content when the media's metadata contains any of the following:

- An IPTC Digital Source Type of:

  - trainedAlgorithmicMedia

  - compositeWithTrainedAlgorithmicMedia

  - compositeSynthetic

- The subject or keyword marker contains-synthetic-performer.

These metadata values are declarations and aren't digitally verified. The Digital Source Type names refer to their full IPTC vocabulary URIs.

> [!NOTE]
> **Important:** If we don't detect an AI marker, it doesn't mean that the content was created without AI. Missing metadata, remote-only credentials, invalid credentials, or an incomplete check may prevent us from determining the content's provenance.

## Why doesn't the same ad always show the disclosure?

A visible disclosure depends on factors that include:

- The advertiser AI content label assigned to the asset.

- Where the ad is served.

- Whether the campaign or ad type supports the disclosure.

An ad can therefore show **Made with AI** in one location but not in another. An ad without the visible disclosure might still contain AI-generated or AI-edited content.

## Frequently asked questions

<details>
<summary>Does an unlabeled ad mean that no AI was used?</summary>

No. Visible disclosures appear only under supported conditions. An ad without a visible disclosure might still contain AI-generated or AI-edited content.

</details>

<details>
<summary>Who decides whether an ad gets a label?</summary>

You can assign the **AI content label** directly or Microsoft Advertising can infer it from supported Google Ads or Pinterest imports.

</details>

<details>
<summary>Can I add my own disclosure?</summary>

Yes. You can add a visible disclosure to your creative before uploading it. Avoid placing the disclosure near corners or edges so that it remains visible if the image is cropped. This can be necessary for unsupported formats or requirements not covered by a Microsoft-applied disclosure.

</details>

<details>
<summary>Does assigning a label guarantee legal compliance?</summary>

No. AI content labels and automatic watermarking support disclosure, but they don't guarantee compliance with applicable laws, regulations, or policies. Review your content and seek appropriate guidance for your circumstances.

</details>

<details>
<summary>When is visible disclosure required?</summary>

We recommend that advertisers review applicable legal requirements in the EU and New York to determine when visible disclosure is required.

</details>

<details>
<summary>What happens to Google Merchant Center product offers when they're imported to Microsoft Advertising?</summary>

If you use the **Structured Title** attribute for your Google product offers, Microsoft Advertising uses the structured title instead of the title.

</details>

<details>
<summary>What happens to images generated using the "Image creation with AI" feature in <strong>Ads Studio</strong>?</summary>

For images generated using the **Image creation with AI** feature in **Ads Studio**, we apply C2PA and IPTC signatures and imperceptible watermarks, as required, before saving the images to the **Library**. If you want to show a visible disclosure for these images, add the relevant labels in **Ads Studio** or through the Content API.

</details>
