---
title: "Why am I not recording conversions or tracked revenue?"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-conversions-uet"
source_topic: "hlp_BA_CONC_UET_TroubleshootCT"
description: "Not seeing conversions after setting up conversion tracking? Troubleshoot issues here."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Why am I not recording conversions or tracked revenue?

> [!IMPORTANT]
> Ensure proper consent transmission for users visiting from the European Economic Area (EEA), the United Kingdom, and Switzerland by implementing [Consent Mode](<hlp_BA_CONC_UET_Consent.md>) or the [Transparency and Consent Framework (TCF)](<hlp_BA_CONC_UET_TCF.md>) with your UET tags to avoid any negative impact on conversion attribution and remarketing segments. This policy reflects the requirements of the EU ePrivacy Directive and the General Data Protection Regulation (GDPR). [Learn more](<hlp_BA_CONC_UET_ConsentFAQ.md>)

If you have [conversion tracking](<hlp_BA_CONC_UETv2WhatIsCT.md>) set up, but you aren't finding conversions or tracked revenue in Microsoft Advertising, follow this troubleshooter.

## Before anything else, check these two things

- **Has it been more than 24 hours since you set up this UET tag or this conversion goal?** \
  It can take up to 24 hours for Microsoft Advertising to receive data from a new UET tag or conversion goal. Wait until 24 hours have passed and check again.

- **What is your conversion goal's tracking status?** \

  From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**.

  and check the **Tracking status** column for this conversion goal.

  - Tracking status is **"Unverified"** or **"Tag inactive"**: Follow the steps in next section of this article.

  - Tracking status is **"No recent conversions"**: Follow the steps in [this section](<#NoRecentConvs>) of the article.

## Tracking status is "Unverified" or "Tag inactive"

| Have you added the UET tag to your website's code? | Next steps |
| --- | --- |
| **No** | Your UET tag must be inserted into the code of each page of your website for conversion tracking to work. For instructions, refer to the "Add the tag to your website" section of [this article](<hlp_BA_CONC_UET_Setup_Master.md>). |
| **Yes** | There are three likely scenarios: <ul><li>You didn't add the UET tag to every page of your website.</li><li>You didn't add the UET tag correctly.</li><li>You added the wrong UET tag.</li></ul><div>To investigate, use the UET Tag Helper browser extension: <div class="msa-alert msa-important"><p><strong>Important</strong></p> UET Tag Helper doesn't capture custom events for code-free conversions. </div><ol><li>Install the browser extension following the instructions in <a href="hlp_BA_CONC_UET_TagHelper.md">this article</a>.</li><li>In Microsoft Edge or Google Chrome, go to a webpage that features a conversion event for your goal, and then select the UET Tag Helper icon.</li><li>In UET Tag Helper, flip the switch to <strong>On</strong>, refresh the browser page, and then select the UET Tag Helper icon again.</li><li>Review the UET Tag Helper icon status. The number shows how many times there was a UET tag request from the webpage and the number's surrounding color shows the status. <table><tbody><tr><td><img src="media/BA_ScreenCap_UEtTagManagerNoTags.PNG" alt="UET Tag Helper icon showing no tags on webpage" /></td><td>If no number appears, either there is no UET tag in the webpage's code or there is an incorrectly installed UET tag. Review your webpage's code and make sure your UET tag is installed properly.</td></tr><tr><td><img src="media/BA_ScreenCap_UETTagManagerGoodTags.PNG" alt="UET Tag Helper icon showing number of valid tags" /></td><td>If you see a green number, there is a functioning UET tag on the page, but it may be the wrong UET tag. Select the browser extension and check the <strong>Tag ID</strong>. If it doesn't match the UET tag ID you're expecting, update the ID in either your conversion goal or the UET tag in your website's code.</td></tr><tr><td><img src="media/BA_ScreenCap_UETTagHelperYellowTag.PNG" alt="UET Tag Helper icon showing number of tags with issues" /> <img src="media/BA_ScreenCap_UETTagHelperRedTag.PNG" alt="UET Tag Helper icon showing number of tags that are not valid" /></td><td>If you see a yellow or red number, there are issues with the UET tag. Select the browser extension, verify that the <strong>Tag ID</strong> matches the UET tag ID you're expecting to be used, and then follow the instructions in the helper.</td></tr></tbody></table></li></ol></div> |

<a id="NoRecentConvs"></a>

## Tracking status is "No recent conversions"

| First, check your conversion goal settings |
| --- |
| <div class="msa-expandos" data-multiple="true">

<details>
<summary>Where to find conversion goal settings</summary>

1. From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**.

2. Select the conversion goal you want to check.

3. Select **Edit** \> **Edit goal**.

4. Select **Next** to get to the **Goal details** page.

</details>

</div>

<ul><li><strong>Is the goal scoped to the correct account?</strong><br /> For <strong>Scope</strong>, verify that this conversion goal is scoped to the account in which you're expecting to see conversions.</li><li><strong>Is the goal's conversion window constraining you?</strong><br /> For <strong>Conversion window</strong>, verify that your window is wide enough to reasonably expect conversions. (Keep your conversion window setting in mind as you go on to the next step.)</li><li><strong>Is your conversion goal enabled?</strong> <br /> <p>From the navigation menu on the left, hover over <strong>Conversions</strong> and select <strong>Conversion goals</strong>.</p> and check the <strong>Status</strong> column for this conversion goal. If its status is <strong>Paused</strong>, change it to <strong>Enabled</strong>.</li></ul> |
| **Second, verify you're getting enough clicks** |
| <ol><li><p>From the navigation menu on the left, hover over <strong>Campaigns</strong> and select <strong>Overview</strong>.</p></li><li>In the <strong>Performance</strong> tile, check how many clicks you've received in your goal's conversion window.</li><li>Consider: Are you getting enough clicks to reasonably expect conversions? <ol><li>If you're not, try improving your ads, building up your keyword lists, or widening your targeting. Learn more about <a href="hlp_BA_CONC_AboutWritingEffectiveAds.md">creating effective ads</a> and <a href="hlp_BA_CONC_NewAd_BuildCampaign_Keywords.md">improving keyword lists</a>.</li><li>If you are, continue to the next step.</li></ol></li></ol> |
| **Third, test your conversion goal with UET Tag Helper** |
| <div><div class="msa-alert msa-important"><p><strong>Important</strong></p> UET Tag Helper doesn't capture custom events for code-free conversions. </div></div> UET Tag Helper can now test your conversion goals. Show it which conversion you want to test and then navigate your website, and it will tell you what conversion events it records and what problems it encounters. <div><ol><li>Make sure you have UET Tag Helper installed. If not, follow the instructions in <a href="hlp_BA_CONC_UET_TagHelper.md">this article</a>.</li><li><p>From the navigation menu on the left, hover over <strong>Conversions</strong> and select <strong>Conversion goals</strong>.</p></li><li>Hover over the <strong>Tracking status</strong> for this conversion goal and select <strong>Test this conversion goal</strong>.</li><li>Select the UET Tag Helper icon in your browser's extension menu.</li><li>Enter your landing page URL in the helper and select <strong>Start test</strong>.</li><li>Navigate through your website and attempt to trigger your conversion goal event.</li><li>When you see either <strong>Conversion found</strong> or <strong>Problem encountered</strong>, select <strong>View report</strong> for a summary of what was passed back to Microsoft Advertising.</li><li>For the <strong>Problems encountered</strong>, follow the instructions in the report to fix the issues.</li><li>Wait at least 24 hours and then check to see if you're recording conversions and variable revenue accurately.</li></ol></div> |
