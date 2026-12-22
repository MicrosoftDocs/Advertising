---
title: "Customer match: Use your own data to find customers"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-audience-display-video"
source_topic: "hlp_BA_CONC_Audiences_CustomerMatch"
description: "Learn how to upload your own customer match lists to Microsoft Advertising and then target this audience."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Customer match: Use your own data to find customers

> [!NOTE]
> Not everyone has this feature yet. If you don't, don't worry—it's coming soon!

With customer match, you can use the email addresses your customers have shared with you to reengage with them across the [Microsoft Advertising Network](<hlp_BA_CONC_AboutAdvertisingNetwork.md>) through both search and Audience ads. You can [link Zapier to your Microsoft Advertising account](<#Zapier>) to automate your customer match lists across the applications you use for your business. This makes it easy to create lists and add or remove contacts all in one place.

- **Boosted performance**. Use your complete user understanding, including offline data, to target customers who are more likely to convert.

- **Full control and flexibility over the customer data that's uploaded**. You decide how to use your own first-party data - build and modify any number of lists to help you reach your business goals.

- **Streamlined management**. Use your existing segmentation and customer match lists by uploading them to your Microsoft Advertising account.

Use your customer match lists to grow brand awareness, increase conversions by reengaging with them, or tailor messaging to upsell or cross-sell other products and services. You can also use your lists as exclusions to ensure you're only engaging with potential new customers. Some example customer match list use cases include:

- Loyalty programs

- Credit card holders

- Rewards club members

- Newsletter subscribers

- Greatest lifetime value

- Recent purchasers

- Highest spend potential

Please note that customer match is not allowed for sensitive content categories, products, or services. Additional information about our remarketing policy can be found on the [remarketing policy page](<https://go.microsoft.com/fwlink/?LinkId=852540>).

Third-party user data cannot be used for customer match. If you are currently working with a supported data management provider (DMP) and would like to use that data in your Microsoft Advertising campaigns, check out [custom audiences](<hlp_BA_CONC_Audiences_CustomAudience.md>). If your DMP is not supported, you can export the data and then upload it as a customer match list.

## Upload customer match lists to Microsoft Advertising or connect your customer data platform

- **Directly upload customer lists to Microsoft Advertising.** Upload a file of your custom email addresses into your Microsoft Advertising acccount to create a customer match audience for targeting. Only direct advertisers and authorized representatives can upload customer email addresses to create a Customer Match list. Microsoft Advertising doesn't upload customer data on your behalf.

- **Upload customer lists to your customer data platform.** Upload your customer email addresses to your preferred platform, then connect it to your Microsoft Advertising account.

Microsoft Advertising is currently partnered with the following platforms, and we are constantly adding new partners:

- ActionIQ

- Adobe Advertising Cloud

- Adobe Real Time CDP

- Amperity

- Amplitude

- BlueConic

- Braze

- Databricks

- Emarsys (SAP)

- Eulerian

- FiveTran (Census)

- Freshpaint

- Hightouch

- LiveRamp

- Lytics

- Neustar

- PulsePoint

- Segment/Twilio

- Simprosys

- Skai

- Switch Growth

- Tealium

- TransUnion

- Treasure Data

- Zapier

- Zeotap

> [!NOTE]
> If you are interested in leveraging one of our partners for customer match, please reach out to your account team or your account team at the partner.

## Preparing customer match lists for upload in Microsoft Advertising or API

To get started with customer match, you must first prepare your customer list. A customer list is the contact information that you have compiled to enable customer match. The requirements for the list are:

- Files must be in a .csv format. A template file is available during customer match list setup.

- Each email address per user must be contained within its own cell (row and column)

- Set the column header (the first line in the file) to "Email," and then provide email addresses in the lines below.

- The list should have at least 300 active email users if being used for targeting across the [Microsoft Advertising Network](<hlp_BA_CONC_AboutAdvertisingNetwork.md>).

- Each customer list file can contain up to 4 million entries per upload. To apply more than 4 million email addresses to one customer match list, you must upload multiple files.

## Format and hash the data

**Format the data.** To protect privacy, the email addresses in your file must be encrypted or hashed. For this to work correctly, format the email addresses before hashing.

For email addresses:

- Remove whitespaces from the beginning and end of the email address.

- Make sure the text is in lower case.

- Remove everything between "+" and "@" (for example, name+withplus@outlook.com becomes name@outlook.com).

- Remove any periods that come before "@" (for example, ex.ample@outlook.com becomes example@outlook.com).

- Make sure the email address contains an "@" sign.

- Remove any spaces.

- Make sure there is a period after "@", such as ".com".

- Make sure the email address doesn't start or end with a period.

- Remove any accents (for example, à).

**Hash the data.** Hash the data using the SHA-256 algorithm, which is a hashing function that uses a 256-bit key to take a piece of data and convert it into a new, unrecognizable data string of a fixed length.

<a id="CreateAudience"></a>

## Create an audience with your customer match list

Once you have your customer list in a file, you can create a new audience for targeting.

1. From the navigation menu on the left, select **Tools** \> **Audiences**.

2. Select **Create**.

3. Give this audience a unique name.

4. For **Type**, select **Customer match list**.

5. Select **Next**.

6. Choose **Plain text** or **Hashed file**.

7. Select the checkbox confirming that you will comply with the listed policies and terms.

8. Choose the membership duration and description (optional).

9. Under **Sharing**, select the accounts you want the customer match list to apply to. You can either share it across all accounts or on a specific account.

10. Select **Next**.

11. Preview the changes and then select **Apply changes** to start the upload.

Customer match lists are ready to be associated with campaigns and ad groups 48 hours after upload.

## Associate the audience with campaigns and ad groups

Customer lists are just one of our [audience targeting options](<hlp_BA_CONC_Audiences_Options.md>). Once you have created or selected an audience, you need to associate it with an ad group or campaign, or with multiple ad groups or campaigns. The association can increase bids for, target, or exclude the people included in your audience.

[Learn more about associating audiences with ad groups or campaigns](<hlp_BA_CONC_Audiences_AssociateAdGroup.md>).

<a id="Zapier"></a>

## Link Zapier to your Microsoft Advertising account

Streamline your customer match lists by integrating Zapier with your Microsoft Advertising account. Zapier is a third-party partner that automates data transfers and updates between the applications you use for your business, such as Salesforce, HubSpot, and Microsoft Excel. Zapier applies those updates to your Microsoft Advertising account.

We currently support creating customer match lists and adding/removing contacts with Zapier. For more information, see [Zapier's Microsoft Advertising integration templates](<https://go.microsoft.com/fwlink/?LinkId=2245480>).

> [!IMPORTANT]
> Advertisers **must not** hash any personal customer data sent through Zapier to Microsoft Advertising. We handle the hashing process, ensuring you're adequately protecting customer privacy and that no raw data is uploaded against our APIs.

**Link Zapier to Microsoft Advertising**

> [!NOTE]
> Accept the **Customer Match Terms** before linking your Microsoft Advertising account with Zapier. For instructions, see [above](<#CreateAudience>).

1. [Log in](<https://go.microsoft.com/fwlink/?LinkId=2245480>) to Zapier.

2. Select **Create Zap**.

3. Connect the app of your choice with Microsoft Advertising.

4. Select a trigger from the dropdown menu.

5. Select an action from the dropdown menu.

6. Set up your trigger. For more information about triggers, see [Zapier's Microsoft Advertising integration templates](<https://go.microsoft.com/fwlink/?LinkId=2245480>).

7. Choose the Microsoft Advertising account you want to link to Zapier.

8. Select **Accept** to allow Zapier to access your information.

**Unlink Zapier and Microsoft Advertising**

1. Go to [Manage apps & services](<https://go.microsoft.com/fwlink/?LinkId=2245380>).

2. Log in with your Microsoft Advertising account's email.

3. Select **Edit** below the ZapierApp.

4. Select **Remove these permissions**.

## Related links

[What are my options for audiences?](<hlp_BA_CONC_Audiences_Options.md>)

[Predictive targeting](<hlp_BA_CONC_PredictiveTargeting.md>)

[Combined lists: Mix and match audiences to reach just the right customers](<hlp_BA_CONC_Audiences_CustomCombo.md>)
