---
title: "Track mobile app installs as conversions"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-conversions-uet"
source_topic: "hlp_BA_PROC_UETv2MobileApp"
description: "Find out how to track every time someone installs your app as a conversion."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Track mobile app installs as conversions

What happens after a customer clicks on your app install ad or app extension? When you create a conversion goal to track mobile app installs you’ll discover:

- The ad campaigns that are most effective

- The keywords that lead to better conversions

- The ROI of your advertising dollars

- The audiences that have higher conversions

- How many people install your app

With mobile app install goals, you'll use the app-specific URL that is provided by a Microsoft Advertising-certified partner. Universal Event Tracking (UET) tags are not required or supported for mobile app installs. One conversion goal is required per app platform for each app, per manager account. Keep in mind that Microsoft Advertising treats both **app URL** and **measurement URL** the same way, so even if you don’t manually set up a conversion goal, your app install ad or app extension will still be tracked.

All you have to do is create an [app extension](<hlp_BA_CONC_AdExtensionAppExtension.md>) or an [app install ad](<hlp_BA_CONC_AppInstallAds.md>), and then create a mobile app install conversion goal.

## Create a measurement URL

Microsoft Advertising partners with third-party companies to help you create tracking/measurement URLs. Each partner has a template of exactly what Microsoft Advertising expects the tracking/measurement URL to look like, and the only mandatory parameter required is the **MSCLKID**.

You’ll need one measurement URL for each respective app in the app store. Visit one of the following sites to create an app-specific measurement URL to track installs from app extensions and app install ads as conversions:

- [Adjust](<https://go.microsoft.com/fwlink/?LinkId=2299938>)

- [Airbridge](<https://go.microsoft.com/fwlink/?LinkId=2306602>)

- [AppsFlyer](<https://go.microsoft.com/fwlink/?LinkId=526951>)

- [Branch](<https://go.microsoft.com/fwlink/?LinkId=2074143>)

- [Kochava](<https://go.microsoft.com/fwlink/?LinkId=526947>)

- [Singular](<https://go.microsoft.com/fwlink/?LinkId=2006381>)

## Common mistakes

Before saving your tracking template, it must pass specific validation rules to ensure accuracy:

- **Single “?” requirement:** The URL must contain only one “?” symbol. Any additional query parameters should be appended with “&”.

- **Mandatory {lpurl} parameter:** Your tracking template must include the {lpurl} parameter, which is essential for directing users to the correct landing page.

- **Correct advertiser app ID:** Ensure the tracking template includes the correct advertiser app ID.

> [!NOTE]
> **Correct usage of ? symbol:** Use ?url={lpurl}&type=1 if the URL has no parameters. Use &url={lpurl}&type=1 if parameters already exist.
>
> **Common error:** Using ? instead of & when parameters are already present, which breaks the URL structure.
>
> **Verification tip:** Ensure the tracking template includes only one ?. All other parameters must use &.

## Recommended tracking templates for mobile measurement partners (MMP)

To ensure accurate install tracking, each MMP has a recommended tracking template format. These templates not only adhere to our validation rules, but also help ensure accurate attribution and seamless data integration. In cases where advertisers use their own templates that pass these checks, saving is allowed with a warning prompt suggesting the recommended templates below:

**Note:** Replace placeholder tokens like {PUT\_ADVERTISER\_APP\_ID} or {PUT\_APP\_CODE} with the actual values provided by your measurement partner.

| Mobile measurement partner (MMP) | Recommended tracking template |
| --- | --- |
| AppsFlyer | https://app.appsflyer.com/{PUT\_ADVERTISER\_APP\_ID}?pid=bingsearch\_int&clickid={msclkid}&af\_c\_id={OCID}&lpurl={lpurl}&clickid={msclkid} <br /><br />**OR** <br /><br />https://app.appsflyer.com/{PUT\_ADVERTISER\_APP\_ID}?pid=mssearchads\_int&af\_siteid=msa&c={Campaign}&af\_c\_id={CampaignId}&af\_ad\_id={AdId}&af\_adset={AdGroup}&af\_adset\_id={AdGroupId}&af\_channel={Network}&af\_sub1={msclkid}&af\_sub2={Device}&af\_sub3={MatchType}&af\_sub4={QueryString}&af\_sub5={OrderItemId}&af\_click\_lookback=7d&af\_keywords={keyword}&clickid={msclkid}&url={lpurl}&type=1 |
| Adjust | https://app.adjust.com/{PUT\_ADVERTISER\_APP\_ID}?campaign={Campaign}&adgroup={AdGroup}&creative={TargetId}&r={lpurl}&install\_callback=bing\_cb{msclkid} |
| Branch | https://{PUT\_ADVERTISER\_APP\_ID}.app.link/{PUT\_APP\_CODE}?%243p=a\_bing\_ads&~ad\_id={AdId}&~ad\_set\_id={AdGroupId}&~ad\_set\_name={AdGroup}&~campaign={Campaign}&~campaign\_id={CampaignId}&~click\_id={msclkid}&~keyword={keyword:default}&url={lpurl} |
| Kochava | https://control.kochava.com/v1/cpi/click?campaign\_id={REPLACE\_WITH\_CAMPAIGN}&network\_id={REPLACE\_WITH\_NETWORK}&site\_id=none-provided&device\_id=device\_id&click\_id={msclkid}&ad\_platform=m\_web |
| Singular | https://{PUT\_ADVERTISER\_APP\_ID}.sng.link/{PUT\_APP\_CODE}/{PUT\_APP2\_CODE}?\_smtype=3&aifa=ADIA&kw\_match={MatchType}&pscn={Adgroup}&pcn={CampaignId}&pcid={CampaignId}&pscid={AdgroupId}&kw={TargetId}&cl={msclkid}&url={lpurl} |

## Create a conversion goal for mobile app installs

Now that you have your measurement URL and other tracking details prepared, you can create a mobile app install goal.

1. From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**.

2. Select **Create**.

3. Select **Mobile app install**, and then select **Next**.

4. Select the **Goal Category** and the **Goal Type**.

5. Enter a name for your goal, select the **App platform**, and then enter the **App ID**.

6. Optional: You can assign a **Revenue value** to set how much each conversion is worth to your business. Note: Variable revenue is not supported.

7. Optional: You can enter a conversion period under **Conversion window** to track up to 90 days in the past.

> [!NOTE]
> App install conversion goals are created at the customer account (CID) level. Campaigns across accounts within the same CID can use these goals for optimization. <br />
> <br />
> If only certain campaigns should optimize for app installs, use campaign-level conversion goals where available. Campaign-level goals let you apply a conversion goal to specific campaigns without affecting campaigns that have different optimization objectives. <br />
> <br />
> Before you save a new conversion goal, review its scope and the campaigns that will use it to make sure it supports your intended optimization strategy. For more information, see [What are campaign level conversions?](<hlp_BA_CONC_CampaignLevelConv.md>)

1. Select **Save**.

## How a mobile app install is tracked

- Once you enter a measurement URL from the partner, Microsoft Advertising appends a parameter called **MSCLKID** to that URL during ad delivery. When someone taps on your ad to install the app, the call goes to the partner which logs the **MSCLKID** and redirects to the app store.

- After your app is installed and opened for the first time, the partner is notified and attributes the conversion.

- The partner uploads conversion goal data back to Microsoft Advertising using the **clickID** and **appID** as the keys.

- Microsoft Advertising identifies the goals associated with the **app ID**, checks if the clicks are in the conversion window, and associates the conversion with the app extension.

## Remove an app install conversion goal

When you include app installs as conversions, it will create a goal for you. If you decide to not include app installs as conversions later, keep in mind the goal must be disabled through **Tools** \> **Conversions** \> **Edit conversion goal**, and then uncheck **Include in Conversions**. If you decide not to report app installs, enter the app URL from the Windows Store, the Apple App Store, or Google Play.
