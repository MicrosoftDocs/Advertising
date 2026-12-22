---
title: "Connect Microsoft Advertising to HubSpot"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_PROC_ConnectHubSpot"
description: "Connect your Microsoft Advertising accounts to HubSpot to track ad engagement, analyze CRM results, sync audiences, and follow up with leads."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Connect Microsoft Advertising to HubSpot

Connect your Microsoft Advertising accounts to HubSpot to track ad engagement, see which ads drive your customer relationship management (CRM) pipelines, create and sync audiences from HubSpot contacts, and follow up with leads automatically using your HubSpot workflows.

> [!IMPORTANT]
> You can't create Microsoft Advertising campaigns in HubSpot. Create campaigns in Microsoft Advertising before analyzing and managing their results in HubSpot.

## Before you begin

In HubSpot:

- You need **Publish** access to the HubSpot ads tool.

- Make sure your HubSpot subscription allows additional ad account connections.

- Turn off browser ad-blocking extensions while you connect an account and use the ads tool.

In Microsoft Advertising:

- You need **Super Admin** access to each account that you connect.

- The account must be active. Canceled or suspended accounts can't be connected.

- If you want to create a new Microsoft Advertising account during setup, you need a working email address.

- For conversion tracking, [create a Universal Event Tracking (UET) tag](<hlp_BA_PROC_UETv2CreateTag.md>) in Microsoft Advertising before you add it as a pixel in HubSpot.

> [!NOTE]
> New customers can sign up for Microsoft Advertising with a Gmail address, but don't select **Sign up with Google**. Enter the email address and create a password instead.
>
> If you signed up for Microsoft Advertising using your Google account, create a new sign-in account in Microsoft Advertising and assign it the **Super Admin** role for your existing advertising account before connecting to HubSpot.

## Connect an existing Microsoft Advertising account

1. In HubSpot, go to **Marketing** \> **Ads**.

2. In the upper right, select the **Settings** icon.

3. Select **Connect account**.

4. Select **Microsoft Advertising**.

5. When prompted, enter your Microsoft Advertising credentials.

6. Select **Log in**.

7. Complete the Microsoft Advertising authorization prompts.

8. Select **Connect**.

9. In HubSpot, under **Choose Microsoft ad accounts**, select each account that you want to connect.

10. Turn on **Auto Tracking** for each account that you want HubSpot to track.

11. Select **Connect accounts**.

12. Confirm that the selected accounts and their campaigns appear in HubSpot.

> [!NOTE]
> Connect each individual Microsoft Advertising account separately. You can't connect a manager account directly.

## Create a Microsoft Advertising account during setup

1. In HubSpot, go to **Marketing** \> **Ads**.

2. In the upper right, select the **Settings** icon.

3. Select **Connect account**.

4. Select **Microsoft Advertising**.

5. Select **Create a new Microsoft ad account**.

6. Enter your email address.

7. Follow the prompts to verify your email.

8. Complete your profile, business details, and ad account setup. HubSpot needs your email, time zone, and currency. You can't change the currency later.

9. After the account is created, use the link HubSpot provides to add billing information in Microsoft Advertising.

10. Return to HubSpot and select the confirmation button.

## Add a UET tag as a HubSpot pixel

Create a UET tag in Microsoft Advertising, then deploy it as a pixel in HubSpot so Microsoft Advertising can measure events on your website and you can see which ads drive CRM pipeline and revenue.

1. [Create a UET tag](<hlp_BA_PROC_UETv2CreateTag.md>) in Microsoft Advertising if you don't already have one.

2. In HubSpot, go to **Marketing** \> **Ads**.

3. In the upper right, select the **Settings** icon, and then select the **Pixels** tab.

4. Select **Add pixel**, select the network, and choose the pixel from the **Pixel** dropdown.

## Track and analyze Microsoft Advertising campaigns in HubSpot

In HubSpot, you can track your Microsoft Advertising campaigns, ad groups, and ads. When you connect your Microsoft Advertising account, you can turn on **Auto Tracking** to automatically apply UTM parameters to all supported ad types. HubSpot adds them through an account-level **Final URL Suffix** in Microsoft Advertising and enables Microsoft click ID (msclkid) auto-tagging.

> [!IMPORTANT]
> Don't override the account-level **Final URL Suffix**, because HubSpot uses it to add tracking parameters. If you use a URL shortener or third-party tracking template, make sure it preserves query parameters when it redirects to the landing page.

## UTM parameters

HubSpot adds the following URL parameters to each Microsoft ad through the account-level **Final URL Suffix**:

```
utm_term={keyword}
utm_source=bing
utm_medium=cpc
utm_campaign={CampaignName}
utm_id={CampaignId}

hsa_acc={AccountId}
hsa_cam={CampaignId}
hsa_grp={AdGroupId}
hsa_ad={AdId}
hsa_kw={keyword}
hsa_mt={MatchType}
hsa_src={Network}
hsa_tgt={TargetId}
hsa_net=bing
hsa_ver=3
```

Separately from UTM tracking, you can use the campaign table, filters, and reporting metrics in HubSpot to review Microsoft Advertising results alongside CRM outcomes in one dashboard. Available metrics include impressions, clicks, contacts captured, customers converted, amount spent, and return on investment. Reporting may be delayed by up to 48 hours.

To review your results in HubSpot:

1. Go to **Marketing** \> **Ads**.

2. Select a Microsoft Advertising campaign.

3. Review and select the contacts generated from the campaign ads.

4. Open a contact to review advertising and CRM activities.

## Supported ad types

Tracking and reporting support varies by campaign type because of API limitations. The following table shows what each campaign type supports. Learn more about the [differences between ad tracking and reporting](<https://knowledge.hubspot.com/ads/ads-faq#what-is-the-difference-between-ad-tracking-and-reporting>) in HubSpot.

| Campaign type | Tracking | Reporting |
| --- | --- | --- |
| **Search** | Yes | Yes |
| **Shopping** | Yes | Yes |
| **Audience** | No | Yes |
| **Hotel** | Yes | Yes |
| **App** | Yes | Yes |
| **Performance Max** | Yes | Yes, at the campaign and asset group levels. Reporting at the individual asset level isn't supported. |

To learn more about tracking and analyzing ad performance in HubSpot, see the [HubSpot knowledge base](<https://knowledge.hubspot.com/track-and-report-on-your-microsoft-ads-in-hubspot>).

## Create audiences from HubSpot contacts by lifecycle stage

In HubSpot, use a contact segment to create a Microsoft Advertising audience. For example, use contacts in a specific lifecycle stage, such as marketing qualified lead (MQL) or sales qualified lead (SQL). You can then reach and reengage these contacts in Microsoft Advertising to nurture them while they work, browse, search, or play across the Microsoft ecosystem.

When you create a contact-segment audience, confirm that you have the rights and permissions required to use the selected contacts for advertising and that your use complies with applicable laws and advertising policies.

HubSpot data isn't shared with Microsoft Advertising unless you configure and permit the sharing.

## Send lifecycle-stage conversion events to Microsoft Advertising

In HubSpot, set up ad conversion events to send conversion data to your advertising account. Lifecycle stage changes, such as a prospect becoming a customer, act as triggers that send a conversion event to Microsoft Advertising. This enables Microsoft Advertising to evaluate conversion metrics and refine ad targeting for audience members interacting with your campaigns.

Before creating a conversion event, make sure each contact you plan to share with Microsoft Advertising has given permission for their data to be shared and that your contact records have the relevant lifecycle stage values populated. Only lifecycle stage changes that occur after you create the conversion event are counted and used to optimize your ads. Only contacts who meet the event's contact-sharing criteria and data-sharing requirements are synced.

The number of ad conversion events you can create depends on your HubSpot subscription. Review the latest limits in the [HubSpot Products & Services Catalog](<https://legal.hubspot.com/hubspot-product-and-services-catalog>).

> [!NOTE]
> Microsoft Advertising may calculate conversions differently from HubSpot, so conversion totals in Microsoft Advertising may not match the corresponding data in HubSpot.

1. In HubSpot, go to **Marketing** \> **Ads**.

2. In the upper right, select **Create**, and then select **Conversion event**.

3. Select **Sync lifecycle stage changes**.

4. Select your connected Microsoft Advertising account from the **Ad account** dropdown.

5. Select an existing Microsoft pixel for your event. If you don't have one yet, add your UET tag as a HubSpot pixel first.

6. Select **Next: Conversion event details**.

7. Select the event details:

   - **Lifecycle stage**: Select the lifecycle stage change you want to send to Microsoft Advertising as a conversion signal.

   - **Microsoft Advertising conversion event**: Select the Microsoft conversion event you want to use for reporting.

   - **Value**: Enter the monetary value of the conversion.

   - **Event name**: Enter a name for the conversion event.

8. Select **Next: Match contacts**.

9. In the **Match contacts to Microsoft Advertising** dialog box, configure contact matching settings:

   - **Consent property**: Choose which contacts have given consent to share their data with Microsoft Advertising.

   - **Contact data to share with Microsoft Advertising**: Select contact data, such as email, phone, or name, to send to Microsoft for matching. More data fields improve match rates.

   - **Contacts to share with Microsoft Advertising**: Choose whether to share all contacts or only contacts who interact with ads after they move to the selected lifecycle stage.

10. Select **Create conversion event**.

HubSpot automatically syncs qualifying conversions to Microsoft going forward. You can monitor the number of events synced from the **Conversion Events** tab on the **Ads** page.

To manage conversion events in HubSpot, go to **Marketing** \> **Ads** \> **Conversion Events**. From there, you can monitor synced events, pause or resume syncing using the toggle in the **Status** column, or select an event to review its details. To delete an event, select its name, and then select **Delete** in the right pane.

To review conversion events in Microsoft Advertising, sign in and open [conversion goals](<hlp_BA_PROC_UETv2ViewGoals.md>). Find the event created or mapped from HubSpot to review its status and conversion data. Events may appear inactive or unverified until Microsoft Advertising receives conversion data from HubSpot.

To learn more about creating and syncing ad conversion events, see the [HubSpot knowledge base](<https://knowledge.hubspot.com/create-and-sync-ad-conversion-events-for-your-microsoft-advertising-account>).

## Troubleshoot account connections

## The connection displays "Need admin approval"

If your organization uses Microsoft Entra ID, your Microsoft Entra administrator may first need to register the Microsoft Advertising app in the tenant and grant admin consent. Ask your administrator to complete these steps:

1. Register the Microsoft Advertising app in the tenant by creating a service principal for app ID d42ffc93-c136-491d-b4fd-6f18168c68fd. Use Microsoft Graph API or PowerShell. For Microsoft Graph API, use this request:

   ```
   POST https://graph.microsoft.com/v1.0/servicePrincipals
   {"appId": "d42ffc93-c136-491d-b4fd-6f18168c68fd"}
   ```

2. Sign in to the Microsoft Entra admin center.

3. Go to **Entra ID** \> **Enterprise apps** \> **All applications**.

4. Select **HubSpot Ads Production App**.

5. Go to **Security** \> **Permissions**.

6. Select **Grant admin consent**.

You can also grant admin consent through the admin consent URL with the tenant ID. To learn more about registering an application with Microsoft Entra ID, see the [Microsoft Advertising documentation](<../bingads-13/guides/authentication-oauth-register.md#application-behavior>).

## Google sign-in doesn't work

The integration doesn't support one-click Google sign-in. To use a Gmail address, enter it as the username and create a password instead of selecting **Sign up with Google**. If you signed up using Google sign-in, create a new sign-in account in Microsoft Advertising and assign it the **Super Admin** role for your existing ad account before connecting to HubSpot.

## Parts of the connection flow are missing

Turn off browser ad-blocking extensions while you connect the Microsoft Advertising account and use the HubSpot ads tool. These extensions can prevent parts of the flow from appearing.

## An account won't connect

Confirm the following:

- The account is an individual Microsoft Advertising account, not a manager account.

- The account is active and hasn't been canceled or suspended.

- You have **Super Admin** access to the Microsoft Advertising account.

- You have **Publish** access to the HubSpot ads tool.

- You accepted all requested permissions during the connection flow.

If the account still won't connect, remove Microsoft Advertising from the connected apps in HubSpot, and then connect it again.

If a connected Microsoft Advertising account is canceled, HubSpot disconnects it and displays an error next to the account. Reactivate the account in Microsoft Advertising before reconnecting it.

## Confirm the integration is working

Confirm that:

- Your Microsoft Advertising account and campaigns appear in HubSpot.

- **Auto Tracking** is turned on for the intended accounts.

- In HubSpot, campaign reporting includes advertising and CRM results.

- Your UET pixel is installed through the HubSpot tracking code without a duplicate website installation.

- Contacts who convert on your website after selecting a tracked Microsoft ad are attributed to that ad in the HubSpot ads tool.

- Audiences created from HubSpot are available for targeting or exclusion in Microsoft Advertising.

## Frequently asked questions

## Can I connect more than one Microsoft Advertising account?

Yes. You can connect multiple individual accounts and track their campaigns in HubSpot. Connect each account separately because manager accounts can't be connected directly. The number of ad accounts you can connect depends on your HubSpot subscription.

## Can I create Microsoft Advertising campaigns in HubSpot?

No. Create or import your campaigns in Microsoft Advertising. Use HubSpot to connect accounts, analyze results, manage audiences, and follow up with contacts.

## Do I need to add tracking parameters manually?

No. When **Auto Tracking** is turned on, HubSpot automatically adds tracking parameters so you can see which ads contacts select and convert from.

## How are Microsoft Advertising leads tracked in HubSpot?

Contacts who convert on your website after selecting a tracked Microsoft ad are attributed to that ad in the HubSpot ads tool. You can use these new contacts in HubSpot lists and workflows to segment, route, email, or nurture leads.

## Related resources

- [Microsoft Advertising UET help](<hlp_BA_CONC_UET_Setup_Master.md>)

- [Microsoft Advertising audience targeting](<hlp_BA_CONC_Audiences_WhatIs.md>)

- [Connect your Microsoft Ads account to HubSpot](<https://knowledge.hubspot.com/connect-your-microsoft-ads-account-to-hubspot>)

- [Create and sync ad conversion events for your Microsoft Advertising account](<https://knowledge.hubspot.com/create-and-sync-ad-conversion-events-for-your-microsoft-advertising-account>)

- [Track your Microsoft Advertising ads in HubSpot](<https://knowledge.hubspot.com/track-and-report-on-your-microsoft-ads-in-hubspot>)

- [Register an application with Microsoft Entra ID](<../bingads-13/guides/authentication-oauth-register.md#application-behavior>)

- [Microsoft Advertising support](<https://about.ads.microsoft.com/en/support>)

- [Contact a Microsoft Advertising expert](<https://about.ads.microsoft.com/en/get-started/contact-expert>)
