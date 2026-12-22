---
title: "FAQ: UET and user consent"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-conversions-uet"
source_topic: "hlp_BA_CONC_UET_ConsentFAQ"
description: "Microsoft Advertising requires advertisers using our Universal Event Tag (UET) to provide user consent signals, by implementing either Consent Mode for UET or the IAB's Transparency and Consent Framework (TCF) on their websites."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# FAQ: UET and user consent

> [!NOTE]
> Per the terms of the [Microsoft Advertising Agreement](<policies/hlp_BA_CONC_Policy_AgreementPDF.md>): In the European Economic Area and United Kingdom or other jurisdictions where data privacy laws require consent as a lawful basis for processing personal data and/or for activating the UET tag, you must obtain consent in the manner dictated by applicable data privacy laws before activating the UET tag on your properties and/or disclosing any personal data to Microsoft.

## Overview

<div class="msa-expandos" data-multiple="true">

<details>
<summary>What is Microsoft Advertising asking us to do?</summary>

Microsoft Advertising requires advertisers using our Universal Event Tag (UET) to provide user consent signals, by implementing either Consent Mode for UET or the IAB's Transparency and Consent Framework (TCF) on their websites. This ensures that Microsoft Advertising will only collect and process end users' data through UET in line with their wishes, i.e., when they have given their consent. This also ensures compliance with the applicable terms of service, regulations and industry best practices.

If you implement Consent Mode for UET or the TCF, you will maintain accurate conversion tracking, retargeting, and other essential campaign features, preventing potential disruptions to campaign performance as Microsoft begins enforcing these requirements.

</details>

<details>
<summary>What are the consequences if we do not implement Consent Mode or TCF for UET?</summary>

If you are using UET, but have not implemented Consent Mode or the TCF, then we will stop tracking your UET-based conversions and populating your remarketing lists.

This will negatively impact the performance of your campaigns, as critical tracking and targeting capabilities will be lost, as will other features that rely on UET data. Therefore, it's essential to comply with these requirements to avoid disruption to your Microsoft Advertising strategy and ensure your campaigns continue to perform effectively.

Implementing Consent Mode or TCF will enable us to continue tracking conversions, retargeting, and other features via UET although you may observe a drop in these volumes depending on user cookie consent choices.

</details>

<details>
<summary>Should I use Consent Mode, TCF or both?</summary>

Either Consent Mode or TCF can be used with Microsoft Advertising, but you should never use both simultaneously. Choose the option that best aligns with your compliance needs and technical setup.

</details>

</div>

## Consent Mode

<div class="msa-expandos" data-multiple="true">

<details>
<summary>What is Consent Mode?</summary>

Consent Mode allows you to adjust how Microsoft tags behave based on the consent status of users to maintain accurate conversion tracking.

</details>

<details>
<summary>How can I use Consent Mode with Microsoft Advertising?</summary>

Consent Mode can be integrated with Microsoft Advertising through UET by following the directions on [this page](<hlp_BA_CONC_UET_Consent.md>). You should always ensure that consent signals are passed to Microsoft to track conversions properly.

</details>

<details>
<summary>Does this mean I only need to send the value <strong>ad_storage</strong>, or do I need to send additional values like <strong>ad_user_data</strong> or <strong>ad_personalization</strong>?</summary>

Currently, we are only planning to enforce consent based on the **ad\_storage** value. However, you can choose to send additional values such as **ad\_user\_data** and **ad\_personalization** depending on your specific needs and compliance requirements.

</details>

<details>
<summary>Where should the UET Consent Mode script be placed on the website?</summary>

Ideally, the UET Consent Mode script should be placed as high as possible within the head section of the webpage. The default needs to be set before the page is fully loaded.

</details>

<details>
<summary>Should UET be loaded before a user has interacted with the banner and given consent?</summary>

Yes, UET must be loaded before the user interacts with the consent banner, but the default setting for Consent Mode must be set to **Denied** to prevent processing information without consent. Once the user gives consent, this setting should be updated to **Granted.** If consent is not given, the **Denied** setting will remain as is.

</details>

<details>
<summary>Can I simply use Consent Mode from Google Tag Manager (GTM)?</summary>

Google provides an API for retrieving Consent Mode information, and we are in the process of supporting Google Consent Mode through the official UET template. It will then work automatically when the advertiser uses the UET GTM template and the CMP is integrated with Google Consent Mode.

Additionally, we have created a [GTM guide](<hlp_BA_CONC_UET_DynamicConsentGTM.md>) to assist with custom implementation.

</details>

<details>
<summary>How does Microsoft Advertising handle consent signals received through UET for Consent Mode?</summary>

If Microsoft Advertising receives a consent signal, as described in [Setting up UET for consent mode](<hlp_BA_CONC_UET_Consent.md>), Microsoft Advertising will honor that signal.

</details>

<details>
<summary>Which configuration is preferred for advertisers implementing Consent Mode, Basic or Advanced?</summary>

Microsoft Advertising recommends Advanced Consent Mode as the technical best practice for advertisers. Advanced Consent Mode is designed to maximize campaign performance by enabling enhanced data modeling, while supporting compliance with privacy laws through respect for user preferences.

| Attribute | Basic Consent Mode | Advanced Consent Mode |
| --- | --- | --- |
| Tag Loading | Blocked until the user grants consent | Loads immediately with consent state set to denied by default (or can be implemented otherwise) |
| Data Collection | No data is sent before a user grants consent | If consent is denied, only anonymized data is collected and later aggregated prior to modeling. |
| Consent Status | Set after user grants consent | Defaults to denied (or can be implemented otherwise), updates based on user choice |
| Data Modeling | Generic modeling | More precise modeling tailored to the advertiser |

</details>

</div>

## Transparency and Consent Framework (TCF)

<div class="msa-expandos" data-multiple="true">

<details>
<summary>What is the Transparency and Consent Framework (TCF)?</summary>

TCF is a standard framework developed by IAB Europe that allows websites to obtain, manage, and share user consent signals in a way that complies with GDPR and other privacy regulations.

</details>

<details>
<summary>How can I use TCF with Microsoft Advertising?</summary>

TCF can be integrated with Microsoft Advertising, ensuring that user choices about how Microsoft Advertising may use their data are properly recorded and shared with Microsoft. To fully implement TCF with Microsoft Advertising, follow these steps:

- Implement a TCF-Compliant Consent Banner: Ensure your website uses a TCF-compliant consent management platform (CMP) to display a consent banner. This banner must clearly inform users about data processing activities and request their consent for these activities.

- Add Microsoft and Xandr as Vendors: Within your TCF-compliant CMP, add Microsoft (Vendor ID 1126) and Xandr (Vendor ID 32) as authorized vendors. This ensures that the consent banner will ask users for their consent to Microsoft's and Xandr's processing of their data.

- Ensure Consent for Specific Purposes: Make sure that the consent banner requests user consent for the following TCF purposes:

  - Purpose 1: Store and/or access information on a device

  - Purpose 2: Select basic ads

  - Purpose 3: Create a personalized ads profile

  - Purpose 4: Select personalized ads

  - Purpose 7: Measure ad performance

  - Purpose 9: Apply market research to generate audience insights

  - Purpose 10: Develop and improve products

By following these steps, you ensure that Microsoft Advertising will receive signals indicating whether or not a user has given their consent to each of these purposes. Where they have consented, it means that Microsoft Advertising can process user data in compliance with the TCF documentation, allowing you to maintain accurate tracking and reporting while adhering to privacy regulations.

</details>

</div>

<a id="ConsentVerification"></a>

## Consent verification

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Why is my site performance impacted?</summary>

A UET tag associated with your site has violated the applicable [Microsoft Advertising terms](<policies/hlp_BA_CONC_Policy_AgreementPDF.md>) and [policies](<policies/hlp_BA_CONC_Policy_LegalPrivacyPersonalization.md>) by utilizing Microsoft device identifiers on end-user devices without proper consent.

</details>

<details>
<summary>Which cookies are you referring to specifically?</summary>

One or more of the following cookies were set without the appropriate user consent: **MUID**, **\_uetvid**, **\_uetsid**, **\_uetsid\_exp**, **\_uetvid\_exp**, and/or **MSPTC**.

</details>

<details>
<summary>In what instances will Microsoft stop tracking my UET-based conversions and populating my remarketing list?</summary>

We review various criteria, including but not limited to the following:

- One or more Microsoft cookies are set before interaction with the cookie banner.

- One or more Microsoft cookies are set after the user clicks on **Refuse**.

</details>

<details>
<summary>What happens if my site is incorrectly instrumenting consent signals?</summary>

If your site is incorrectly instrumenting consent signals, then Microsoft device identifiers will neither be set nor read on end-user devices visiting your site. This will impact your conversion tracking, remarketing/retargeting, and thereby impacting advertising performance.

</details>

<details>
<summary>How can I resolve the non-compliance issue?</summary>

To resolve this issue, please ensure your site has an appropriate consent banner and provides a consent signal either through [TCF](<hlp_BA_CONC_UET_TCF.md>) or [UET Consent Mode](<hlp_BA_CONC_UET_Consent.md>).

</details>

</div>

## Other questions

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Will Microsoft Advertising use modeled conversions to help estimate the performance of campaigns?</summary>

Yes, we plan to release modeled conversions soon. This feature will help estimate campaign performance when full conversion tracking isn't possible due to user consent choices or data limitations. Modeled conversions will use aggregated data to provide a fuller picture of campaign effectiveness. We'll share more details as the release date approaches.

</details>

<details>
<summary>How can we measure the impact of modeled conversions?</summary>

We will provide an uplift report which will indicate the conversion uplift gained from Consent Mode implementation.

</details>

<details>
<summary>Is there a list of certified Consent Management Platforms (CMPs) supported by UET?</summary>

Yes, use one of the following CMPs with support for UET Consent Mode integrated into these solutions:

- [Acceptrics](<https://go.microsoft.com/fwlink/?LinkId=2374998>)

- [Complianz](<https://go.microsoft.com/fwlink/?LinkId=2310085>)

- [Consent Manager](<https://go.microsoft.com/fwlink/?LinkId=2310273>)

- [ConsentBit](<https://go.microsoft.com/fwlink/?LinkId=2383506>)

- [Consentik](<https://go.microsoft.com/fwlink/?LinkId=2331918>)

- [Consentmo](<https://go.microsoft.com/fwlink/?LinkId=2327309>)

- [Cookiebot](<https://go.microsoft.com/fwlink/?LinkId=2310271>)

- [CookieFirst](<https://go.microsoft.com/fwlink/?LinkId=2325024>)

- [CookieHub](<https://go.microsoft.com/fwlink/?LinkId=2320157>)

- [Cookie Information](<https://go.microsoft.com/fwlink/?LinkId=2339738>)

- [CookieTractor](<https://go.microsoft.com/fwlink/?LinkId=2345512>)

- [CookieYes](<https://go.microsoft.com/fwlink/?LinkId=2320004>)

- [CookieZen](<https://go.microsoft.com/fwlink/?LinkId=2370727>)

- [Didomi](<https://go.microsoft.com/fwlink/?LinkId=2310183>)

- [Iubenda](<https://go.microsoft.com/fwlink/?LinkId=2310184>)

- [My Agile Privacy](<https://go.microsoft.com/fwlink/?LinkId=2325023>)

- [OneTrust](<https://go.microsoft.com/fwlink/?LinkId=2311700>)

- [Okito](<https://go.microsoft.com/fwlink/?LinkId=2378962>)

- [Pandectes](<https://go.microsoft.com/fwlink/?LinkId=2320444>)

- [Seers AI](<https://go.microsoft.com/fwlink/?LinkId=2326790>)

- [Tealium](<https://go.microsoft.com/fwlink/?LinkId=2339821>)

- [TrustArc](<https://go.microsoft.com/fwlink/?LinkId=2326883>)

- [UniConsent](<https://go.microsoft.com/fwlink/?LinkId=2368459>)

- [UserCentrics](<https://go.microsoft.com/fwlink/?LinkId=2310272>)

- [WebToffee](<https://go.microsoft.com/fwlink/?LinkId=2324610>)

- [Google Tag Manager](<hlp_BA_CONC_UET_DynamicConsentGTM.md>)

> [!NOTE]
> Although Google Tag Manager (GTM) is not a Consent Management Platform (CMP), it integrates with most CMPs to get consent signals. Follow the instructions provided in our [GTM UET official template"](<hlp_BA_CONC_UET_DynamicConsentGTM.md>) to configure sending consent signals.

</details>

<details>
<summary>How can I verify that I have implemented UET Consent Mode or TCF correctly?</summary>

The following checks can be made on your website to verify that your implementation is working correctly when the UET tag is fired.

1. UET Tag Helper

   - Documentation: [Setting up UET for Consent Mode](<hlp_BA_CONC_UET_Consent.md>)

   - Consent Mode: To validate your UET Consent Mode implementation via the UET Tag Helper, check the asc parameter in the Page Load event once the UET tag is fired. This should be set to “G” when consent is granted and “D” when consent has been denied

   - TCF: To validate your UET TCF implementation via the UET Tag Helper, check the TCF parameter in the Page Load event - if consent is granted, you will see “&ms=G”

2. Web Browser Checks - Developer Tools:

   - The following code snippets can be executed in the Browser Developer Tools Console:

     - For TCF: window.uetq.uetConfig.tcf.enabled (will return “true” if the UET TCF code has been implemented correctly)

     - For UET Consent Mode:

       - window.uetq.uetConfig.consent.adStorageAllowed (will return “true” when cookie consent has been granted, “false” when cookie consent has been denied or before cookie consent is accepted)

       - window.uetq.uetConfig.consent.enabled (will return “true” if the UET Consent Mode is correctly implemented and enabled)

       - window.uetq.uetConfig.consent.enforced (will return “false” after accepting/denying cookies)

       - For instructions on how to open and use Developer Tools go [here](<https://go.microsoft.com/fwlink/?LinkId=2337701>).

</details>

<details>
<summary>Why am I being impacted by consent enforcement when the official date to adopt Consent Mode is/was May 5, 2025?</summary>

Our internal review has identified a violation of Section 9. b. of the [Microsoft Advertising Agreement](<policies/hlp_BA_CONC_Policy_AgreementPDF.md>) concerning your deployment of the UET tag on your website, which appears to be activated without securing user consent. Given this violation, you must adopt Consent Mode as soon as possible. Starting May 5, we will be enforcing all clients with end-users in the EEA, UK, and Switzerland to send Consent Mode, regardless of whether or not they are in violation.

</details>

</div>
