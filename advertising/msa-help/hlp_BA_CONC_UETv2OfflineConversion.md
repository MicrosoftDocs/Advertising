---
title: "Tracking offline conversions"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_CONC_UETv2OfflineConversion"
description: "Learn how to track when your search ads lead to a conversion offline."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Tracking offline conversions

Let’s say a customer sees your ad, clicks on it, but ends up calling you, leading to a sale that was taken offline. How can you track when your search ad leads to a conversion offline and outside of your website? You can import offline conversions, to better measure what happens after your ad was clicked.

## Why should I care about offline conversion tracking?

**Better tracking**. You can track the impact of your campaigns for both online and offline channels.

**Easy importing**. All you need are the time, date, Microsoft Click ID, and conversion goal name to get started.

**Better ROI**. You can optimize your campaigns based on the full online and offline impact of your search ads.

## Privacy for conversion tracking

When tracking offline conversions, you need to provide users with a transparency notice about the data collected through your sites, apps, and other properties. You must also obtain user consent for data collection as required by law and in accordance with [applicable terms](<https://help.ads.microsoft.com/resources/microsoft_advertising_agreement/en.pdf>) and [Microsoft Advertising policies](<policies/hlp_BA_CONC_Policy_LegalPrivacyPersonalization.md>).

<div class="msa-expandos" data-multiple="true">

<details>
<summary>How do I set up offline conversion tracking?</summary>

Before you begin, make sure that:

- **Code changes can be made for all of your web pages**. This allows you to capture the click ID in the URL that customers click from one of your ads.

- **Click IDs can be stored** with the corresponding prospect’s information that is gathered on your website.

- **Conversion windows are under 90 days**. If a conversion is uploaded more than 90 days after the last click, it will not be imported.

## Create a conversion goal

For every offline conversion you want to measure, you need to create a new offline conversion goal type. You can create as many offline conversions as you need. Also, auto-tagging of Microsoft Click ID is automatically turned on when you create your first offline conversion goal and you can [check your auto-tagging status of the click ID](<hlp_BA_PROC_MicrosoftClickID.md>) in the Account level options page.

1. From the navigation menu on the left, hover over **Conversions** and select **Conversion goals**.

2. Select **Create conversion goal** and select the **Offline conversions** type.

3. Enter a name for your goal in the **Goal name** box. When naming your goal, use a descriptive name that makes sense to you (for example, "Check-out page"). Note: You cannot use the same name for two different conversion goals.

4. Under **Sharing**, select if you want this goal to apply to all accounts or a specific account.

5. If you want to add a monetary value for each conversion, under **Revenue value**, select one of the following checkboxes: \
   **Each time it happens, the conversion action has the same value**. Then, enter the amount and select the currency, if available. This is a static revenue value that doesn't change. \
   **The value of this conversion action may vary (for instance, by purchase price)**. Then, enter the default amount and select the default currency, if available, to be used when no value is received for a conversion.

6. You can also assign a **Count** to the conversion and enter a **Conversion window** to track up to 90 days in the past.

7. Select **Save**.

After you have created a conversion goal, you’ll be prompted to upload the conversions now or later. After you create a new conversion goal, you must wait 2 hours before uploading conversions for that conversion goal. Once you have finished creating an offline conversion goal, you’ll see a dash ( - ) for **UET tag ID** and **Tracking status** in the grid, as UET tags aren’t required.

## How can I add offline conversions?

You have multiple options for importing your offline conversions into Microsoft Advertising. You can either upload a file once, create a schedule to upload a file regularly, or upload conversions through APIs. [Learn more about APIs](<hlp_BA_CONC_AboutTheAPI.md>).

> [!NOTE]
> For optimal performance, we recommend uploading offline conversions daily. Otherwise, auto-bidding performance might be impacted detrimentally.

**Prepare your data for import**

1. Download the template as an [Excel](<https://go.microsoft.com/fwlink/?LinkId=2230980>) or [.csv](<https://go.microsoft.com/fwlink/?LinkId=2230981>) file.

2. Enter the following information: \
   **Microsoft Click ID**. The MSCLKID that led to the conversion (see below for click ID information). The MSCLKID is a GUID (32 characters) that is unique for each ad click. \
   **Conversion Name**. The goal name you entered when you created the conversion goal. \
   **Conversion Time**. The date and time that the conversion occurred. The accepted time zone values can be viewed [here](<https://go.microsoft.com/fwlink/?LinkId=851028>). See below for conversion time formatting and need-to-know details. **Note**: Make sure that the conversion time is after the click time.

   | Time format | Example |
   | --- | --- |
   | MM/dd/yyyy hh:mm:ss tt | "06/01/2017 1:00:00 PM" |
   | MM dd,yyyy hh:mm:ss tt | "Jun 01, 2017 1:00:00 PM" |
   | MM/dd/yyyy HH:mm:ss | "06/01/2017 01:00:00" |
   | yyyy-MM-dd HH:mm:ss | "2017-06-01 13:00:00" |
   | yyyy-MM-ddTHH:mm:ss | "2017-06-01T13:00:00" |
   | yyyy-MM-dd HH:mm:ss+z | "2017-06-01 13:00:00+0500" |
   | yyyy-MM-ddTHH:mm:ss+z | "2017-06-01T13:00:00-0100" |
   | yyyy-MM-dd HH:mm:ss zzzz | "2017-06-01 13:00:00 EasternTimeUSCanada" |
   | yyyy-MM-ddTHH:mm:ss zzzz | "2017-06-01T13:00:00 EasternTimeUSCanada" |

   **Conversion Value** (optional). 0 to 999999999999, with 3 decimal fields and no negative numbers. You must use a period for decimals (as in 12.34), not a comma (as in 12,34). \
   **Conversion Currency** (optional). The [currency](<https://go.microsoft.com/fwlink/?LinkId=2212012>) in which the conversion value is provided. Note: If conversion value and conversion currency is not defined in the file, the value defined in the goal will be used.

3. Save the file locally to import it into Microsoft Advertising once. If you’re scheduling recurring imports, save the file to an online location.

**Import offline conversions once**

**Once your file is ready for upload:**

1. From the navigation menu on the left, select **Conversions**, then select **Offline uploads**.

2. On the **Offline Conversions** tab, select **Browse** and select the file you want to upload.

3. Select **Upload and preview**.

4. When the upload is complete, you can view the results of the changes including any errors. Download errors for troubleshooting.

5. Select **Apply changes** when you're ready.

**Schedule recurring imports of your offline conversions**

> [!NOTE]
> Scheduling recurring imports is available in the redesigned Microsoft Advertising experience only.

You can import your offline conversions in Microsoft Advertising from an online location on a regular schedule. Create an [Excel](<https://go.microsoft.com/fwlink/?LinkId=852165>) or [.csv](<https://go.microsoft.com/fwlink/?LinkId=852166>) file of your conversions data and store the file in an online location using HTTPS, HTTP, SFTP, or FTP. Make sure you update your offline conversions data before each scheduled import.

1. From the navigation menu on the left, select **Conversions**, then select **Offline uploads**.

2. Under the **Schedules** tab, select **+ Schedule**.

3. Select the type of online source you are using: HTTPS, HTTP, SFTP, or FTP.

4. Enter the **File URL** and the user name and password (if applicable) used to access the file. The URL should point to the Excel or csv file of your conversions data.

5. Select the upload frequency from the drop down. This defines how often and at what time the file should be imported automatically.

6. Select **Save and preview**. If your file is accessible, this saves the schedule. The preview will show any errors based on the file that's in your online location. Select **Download all results** or **Download errors only** to view the results.

7. Once the schedule is saved, the **Schedules** page lists all your scheduled uploads.

**Use Google Sheets file for setting up schedules**

You can also set up your offline conversions import schedule using your file from Google Sheets.

1. Open your conversions file in Google Sheets.

2. Select File and select Publish to the web.

3. Select either Comma-separated values (.csv) or Microsoft Excel (.xlsx).

4. Select Publish.

5. Copy the generated link and use the link as your File URL when you set up the schedule.

## How do I update or delete offline conversions?

> [!NOTE]
> Updating and deleting offline conversions is available in the redesigned Microsoft Advertising experience only.

You may want to update or delete offline conversions in any of the following scenarios:

- When your customers cancel purchases or orders, you may want to delete conversions which should not be counted.

- When your customer returns part of the purchases they made, you may want to reduce the value of the conversions.

- You may want to correct any mistakes that were made while uploading offline conversions to Microsoft Advertising.

> [!NOTE]
> Conversion adjustments are available for offline conversions only.

**How do conversion updates work?**

There are two ways you can make changes to your offline conversions:

- **Restate**: This lets you update the revenue value associated with the conversion. Only the **Conv. value** and **All Conv. value** columns will be affected.

- **Retract**: This lets you delete the conversion from the conversion count, changing the conversion value to 0. This affects the **Conv.**, **Conv. value**, and **All Conv. value** columns.

**How do I update offline conversions?**

To update or delete a conversion, you will need to upload a file in the right format and specify which conversions should be updated and how. You can use the following templates for the right format: [Excel](<https://go.microsoft.com/fwlink/?LinkId=852165>) or [.csv](<https://go.microsoft.com/fwlink/?LinkId=852166>).

> [!IMPORTANT]
> A maximum of 100,000 rows are allowed for each upload.
>
> Be sure to review any import errors. You have the option to **Download all results** or to **Download errors only**. The download links will be available for 180 days after the initial upload.

**Prepare your data to update offline conversions**

1. Download the template as an [Excel](<https://go.microsoft.com/fwlink/?LinkId=852165>) or [.csv](<https://go.microsoft.com/fwlink/?LinkId=852166>) file.

2. Enter the following information: \
   **Microsoft Click ID**. The MSCLKID that led to the conversion. The MSCLKID is a GUID (32 characters) that is unique for each ad click. This should be the same Click ID as the conversion that was imported previously. \
   **Conversion Name**. The offline conversion goal name for the conversions you'd like to update. It's important that you use the exact same name as you did when you uploaded the conversions that you are updating. \
   **Conversion Time**. The date and time that the conversion occurred. This should match the date and time you entered when you uploaded the conversions. **Note**: Make sure that the conversion time is after the click time. \
   **Adjustment Value** (required for Restate). 0 to 999999999999, with 3 decimal fields and no negative numbers. You must use a period for decimals (as in 12.34), not a comma (as in 12,34). \
   **Adjustment Currency** (optional). The currency of the conversion adjustment. **Note**: If the conversion value and conversion currency is not defined in the file, the value defined in the goal will be used. \
   **Adjustment Type**. This value tells Microsoft Advertising whether you’re updating the value of the conversion (Restate) or deleting it (Retract). \
   **Adjustment Time**. The date and time that the conversion value was adjusted. The time formats which are accepted are in the table below.

   | Time format | Example |
   | --- | --- |
   | MM/dd/yyyy hh:mm:ss tt | "06/01/2017 1:00:00 PM" |
   | MM dd,yyyy hh:mm:ss tt | "Jun 01, 2017 1:00:00 PM" |
   | MM/dd/yyyy HH:mm:ss | "06/01/2017 01:00:00" |
   | yyyy-MM-dd HH:mm:ss | "2017-06-01 13:00:00" |
   | yyyy-MM-ddTHH:mm:ss | "2017-06-01T13:00:00" |
   | yyyy-MM-dd HH:mm:ss+z | "2017-06-01 13:00:00+0500" |
   | yyyy-MM-ddTHH:mm:ss+z | "2017-06-01T13:00:00-0100" |
   | yyyy-MM-dd HH:mm:ss zzzz | "2017-06-01 13:00:00 EasternTimeUSCanada" |
   | yyyy-MM-ddTHH:mm:ss zzzz | "2017-06-01T13:00:00 EasternTimeUSCanada" |

3. Save the file locally to import it into Microsoft Advertising once. If you’re scheduling recurring imports, save the file to an online location.

**Import conversion adjustments**

Once your file is ready, you can upload conversion adjustments in the same way as you uploaded conversions. You can also schedule your conversion adjustments to import based on the **Schedule recurring imports of your offline conversions** process described above.

1. From the navigation menu on the left, select **Conversions**, then select **Offline uploads**.

2. Under **Upload offline conversions**, select **+ Upload**.

3. Select **Browse...** and choose your Excel or .csv file. **Note**: You will need to include the transaction ID as a parameter via the associated UET tag.

4. Select **Upload and preview**.

</details>

<details>
<summary>Time zone formatting and need-to-know details</summary>

- Set the time zone once in “Parameters” if all of your conversion times are in the same time zone.

- Add the time zone to each conversion time in the “Conversion Time" column if your conversion times are in different time zones.

- You can leave the “Parameters” row empty if you don’t enter a time zone.

- You can enter a time zone in the “Parameters” row and the “Conversion Time” row. If any conversion is missing the time zone, the “Parameters” value will be used.

- Enter your time zone from [this list](<https://go.microsoft.com/fwlink/?LinkId=851028>) to avoid errors during daylight savings time transitions.

- Enter your GMT offset by indicating + or -, followed by the 4-digit time difference (for example, New York’s offset Is -0500). If you use Greenwich Mean Time (GMT), enter +0000.

- Replace +z with the GMT offset and replace zzzz with the time zone value (for example, EasternTimeUSCanada)

- All uploads through the API need to be in Greenwich Mean Time (GMT). If you didn't convert the time, some conversions may be lost.

</details>

<details>
<summary>What I need to know about offline conversion tracking</summary>

- If you have lead generation as an objective, we recommend that you use offline conversion. Lead generation is when potential customers fill out a form or quote of interest, and then the sale is completed offline in person or over the phone (for example, car purchases, insurance quotes, mortgages, etc.).

- Auto-tagging of click ID is automatically enabled for users when creating an offline conversion goal. This allows you to import offline conversions.

- Offline conversion tracking is not to be used if you want to track customer visits to your store or customers’ in-store purchases.

- Each offline conversion needs to be associated to a single click ID. A single click ID can, however, be associated with multiple conversion goals and also be associated with the same goal multiple times, as long as the conversion time is different. Also, the same conversion can’t imported more than once. If more than one is attempted, the first instance will be used and the others will be ignored. You can update offline conversions once they have been processed.

- The value of the conversion can be included in the import file along with a custom currency. If no currency is stated, the conversion goal’s default will be used.

- After creating a conversion goal, you'll need to wait two hours before uploading the file. It can take up to six hours to view uploaded conversion data.

- After an ad click you should wait an hour before uploading offline conversions.

- No additional personal data is appended to the offline conversions.

</details>

<details>
<summary>How do I enable my website and lead tracking system to track click IDs?</summary>

Once auto-tagging of MSCLKID is enabled, when an ad is served, the MSCLKID is dynamically appended to your landing page URL.

After you’ve created one or more conversion goals, you’ll need to enable your website to be able to track conversions. Be sure to consult with your webmaster when completing this step.

1. Enable auto-tagging of MSCLKID. The MSCLKID is automatically appended to the landing page URL when a customer clicks on your ad. For example, www.contoso.com/?msclkid={msclkid}. The click ID is unique for each ad click and multiple clicks on the same ad from the same user will result in multiple click IDs.

2. Configure your website code to capture and store the MSCLKID in a cookie. This is to ensure that the MSCLKID follows customers through their session. Keep in mind that the MSCLKID is only available on the landing page URL and doesn’t get carried out when the customer navigates to another page or comes back to the page later. <br />
   <br />
   See the sample JavaScript as shown below:

   ```
    
               
                 <script type="text/javascript">
   
                 function setCookie(name, value, days){
   
                 var date = new Date();
   
                 date.setTime(date.getTime() + (days*864E5));
   
                 var expires = "; expires=" + date.toGMTString();
   
                 document.cookie = name + "=" + value + expires;
   
                 }
   
                 function getParam(p){
   
                 var match = RegExp('[?&]' + p + '=([^&]*)').exec(window.location.search);
   
                 return match && decodeURIComponent(match[1].replace(/\+/g, ' '));
   
                 }
   
                 var msclkid = getParam('msclkid');
   
                 if(msclkid){
   
                 setCookie('msclkid', msclkid, 90);
   
                 }
   
                 </script>
                 
                 
   ```

3. Configure your website code to store MSCLKID with lead data. When the customer submits a lead gen form, you will need to retrieve the MSCLKID from the cookie and send it with the rest of the customer data. This way, all the data is stored in your CRM system and you can track offline conversions for this click. A common practice is to add a hidden field in the web-to-lead gen form for MSCLKID, as shown in the JavaScript sample below:

   \<form action="" name="myForm"\>\
   Name: \<input type="text" name="name"\>\
   \<input type="hidden" id="msclkid" name="msclkid" value=""\>\
   \<input type="submit" value="Submit Form" name="btnSubmit"\>\
   \</form\>

   ```
               
                 <script>
   
                 function readCookie(name) { 
   
                 var n = name + "="; 
   
                 var cookie = document.cookie.split(';'); 
   
                 for(var i=0;i  < cookie.length;i++) {  
   
                   var c = cookie[i];
   
                   while (c.charAt(0)==' '){c = c.substring(1,c.length);}
   
                   if (c.indexOf(n) == 0){return
   
                   c.substring(n.length,c.length);}
   
                   }
   
                   return null;
   
                   }
   
                   window.onload = function() {
   
                   document.getElementById('msclkid').value =
   
                   readCookie('msclkid’);
   
                   }
   
                   </script>
   
                   
                   
   ```

</details>

<details>
<summary>How can I view the status of my upload?</summary>

Check the **Status** column in the table after your file has been uploaded. You’ll be able to see if it was uploaded successfully or if there were any errors. You can also download the results of the upload, which includes any error messages.

</details>

<details>
<summary>Why is there a discrepancy between the number of conversions in my upload with Microsoft Advertising?</summary>

There are multiple reasons why there are fewer conversions in Microsoft Advertising than what you had uploaded.

- Duplicate conversions that contain the same click ID, conversion name, and conversion time won’t be imported more than once.

- Click IDs that are too old or not associated with your account will still appear as having been uploaded successfully because the format is valid.

- Conversions are uploaded within five hours after an ad click.

</details>

<details>
<summary>Why am I not seeing any data after a successful upload?</summary>

If you don't see any data after successfully uploading your file, consider manually reviewing it for potential errors. If, after a manual review and re-upload, the data is still missing, please contact [Microsoft Advertising support](<https://go.microsoft.com/fwlink/?LinkId=2189081>) for further assistance.

</details>

<details>
<summary>How can I import my call conversion data if I'm using a third-party call-tracking system?</summary>

Advertisers using one of the following supported call-tracking providers can import their call conversion data back into Microsoft Advertising to see the full impact of their online campaigns. Please refer to these providers' documentation for details on integrating with Microsoft Advertising:

- Avanser

- CallTrackingMetrics

- Delacon

- DialogTech

- Infinity

- Invoca

- ResponseTap

- Wildjar

</details>

<details>
<summary>How do I troubleshoot offline conversion API errors?</summary>

Use Offline Conversions Error Reporting to identify errors in offline conversion data submitted through the API. Before troubleshooting, make sure that you have submitted offline conversion data and reviewed the API response.

| Unattribution reason | Description | Actionability | Recommended action |
| --- | --- | --- | --- |
| Unknown | The attribution error is unspecified or unrecognized. | Low | Review the upload result and original record. If the issue persists, contact [Microsoft Advertising support](<https://go.microsoft.com/fwlink/?LinkId=2189081>) and provide the request ID. Don't re-upload the record without identifying and correcting the issue. |
| AdjustmentOriginalNotFound | A RESTATE or RETRACT adjustment can't find the corresponding original conversion. | Medium | Verify that the Microsoft Click ID, conversion name, and conversion time exactly match the original conversion. Also confirm that the original conversion was uploaded successfully. |
| ConversionAlreadyRetracted | The conversion has already been retracted and can't be adjusted again. | Not recoverable | Don't adjust the retracted conversion again. To record another conversion, create a new record. |
| DuplicateConversionKey | A conversion with the same unique key already exists. The key includes the Microsoft Click ID, conversion name, conversion time, and personally identifiable information (PII). | High | Review the submitted data and remove duplicate records. Don't submit the same conversion again. |
| ConversionTimeExceedsMaxLookback | The conversion time is outside the 90-day historical window. | Not recoverable | Don't re-submit this record. For future records, submit the conversion within 90 days after it occurs. |
| ConversionTimeInFuture | The conversion time is later than the current time. | High | Correct the conversion time or time zone so that the conversion time isn't later than the current UTC time, and then submit the corrected record. |
| GoalNotFoundOrInactive | The conversion name is missing, the goal is inactive, or the goal doesn't belong to the current account. | High | Confirm that the conversion name matches the goal name exactly and that the goal is enabled and belongs to the current account. After creating a goal, wait at least two hours before submitting the corrected record. |
| ClickTimestampAfterConversion | The click time is later than the conversion time. | High | Correct the conversion time or time zone so that the conversion occurs after the click, and then submit the corrected record. |
| NoMatchingClickFound | No matching click was found using the Microsoft Click ID or hashed PII. | Medium or not recoverable | Verify the Microsoft Click ID and the normalization and SHA-256 hashing of email addresses or phone numbers. If the identifiers are correct but a matching click still can't be found, don't repeatedly submit the record. |
| MissingMatchIdentifiers | The Microsoft Click ID and enhanced conversion identifiers are missing, or none of the identifiers match. | High | Provide a valid Microsoft Click ID or a correctly normalized and SHA-256-hashed email address or phone number, and then submit the corrected record. |
| OutsideGoalLookbackWindow | A click was found, but the time between the click and conversion exceeds the goal's conversion window. | Medium | Verify the conversion time. If your conversion cycle is longer, increase the goal's conversion window up to 90 days. You can submit records that remain within the valid period after correcting them, but success isn't guaranteed. |
| AccountMismatch | The matched click and conversion goal belong to different accounts. | High | Verify the account, Microsoft Click ID, and conversion name. Submit the corrected record from the account that generated the click and use the corresponding goal. |
| MalformedData | The record contains malformed fields, unsupported characters, or data that can't be parsed. | High | Correct the field formats, dates, time zones, currency, characters, and hash formats according to the upload specification, and then submit the corrected record. |
| HistoricalClickDataExpired | The original click for the adjustment is outside the 90-day retention period. | Not recoverable | Don't re-submit this record. Submit future adjustments within the click-data retention period. |

After correcting an actionable error, submit the corrected record through the offline conversions API and review the response to confirm that the error no longer appears.

</details>

<details>
<summary>Where can I see offline conversion data that was sent via the API?</summary>

You can see this conversion data in the Microsoft Advertising UI.

</details>

</div>
