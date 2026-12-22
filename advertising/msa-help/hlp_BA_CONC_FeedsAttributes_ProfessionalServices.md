---
title: "Professional Services ads' dynamic data feeds"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-shopping-merchant-center"
source_topic: "hlp_BA_CONC_FeedsAttributes_ProfessionalServices"
description: "Get details about required, recommended, and optional Professional Services ads feed attributes."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Professional Services ads' dynamic data feeds

A dynamic feed file is a spreadsheet that contains attributes. This file tells Microsoft Advertising the information you want inserted in your ads and under which condition each attribute should be inserted. Some attributes will be featured in the ad itself.

**Upload a feed file**

1. From the navigation menu on the left, select **Tools** \> **Business data** \> **Dynamic data feeds**.

2. Select **Upload** \> **Professional Services**.

3. Enter the **Name** and select the feed file to upload.

4. You can **Upload and preview** to view your changes or **Upload and apply** to create your feed.

**Schedule your feed file**

1. From the navigation menu on the left, select **Tools** \> **Business data** \> **Dynamic data feeds**.

2. Select the feed file you want to create a schedule for.

3. Select the **Schedules** tab.

4. Select **Schedule feed uploads** and enter the scheduling information and URL for your feed.

5. Select **Save**.

## Dynamic feed file attributes

Your dynamic feed file is a spreadsheet comprised of attributes, which we use to generate your ads. Below is a list of required, recommended, and optional attributes for [Professional Services ads'](<hlp_BA_CONC_Feeds_ProfessionalServices.md>) feed files.

Your feed file should be tab-delimited plain text saved as any of the following file types: CSV, TSV, XLSX, or ZIP. We recommend you use UTF-8 encoding.

> [!NOTE]
> In order for your Professional Services ads to serve, your feed file needs to designate a profession from the specified list below.
>
> **Note:** The following examples are for a real estate professional.

## Required attributes

Your dynamic data feed file must include the following attributes:

| Attribute | Description | Example |
| --- | --- | --- |
| Description | A short description of the company or professional. | Luxury real estate company |
| Final URL | <p>The same domain as your website. Must begin with http:// or https://.</p><p>This will not be shown in the ad.</p> | http://www.contoso.com/seattle/id |
| ID | <p>Unique ID of the item comprised of any sequence of letters and digits.</p><p>This will not be shown in the ad.</p> | AB1234 |
| Image URLs | <p>The URLs for the image used in your ad. Must begin with http:// or https://.</p><p>We support PNG (recommended), BMP, GIF, JPG, or TIFF, all of which must be saved in RGB color code with an ICC profile. SVG is not supported.</p><p>If you are listing multiple Image URLs, use a semicolon (;) as delimiter.</p><p>The recommended aspect ratio: 0.8:1.</p><p>The minimum image size: 100 x 125 pixels. The maximum image size is 3.9MB. We recommend that you upload the largest possible image.</p> | http://www.contoso.com/image1.png |
| Name | <p>The name of the company or professional.</p><p>If it's a professional, put first name + last name.</p> | David Johnson |
| Profession | <p>The type of profession.</p><p>This will not be shown in the ad. Instead, we'll use this to match ads with terms people search for.</p><p><strong>Note:</strong> You must choose one of the following examples for your ad to serve.</p> | <p>Doctors and clinics (available in Australia, Canada, France, Germany, India, United Kingdom, and United States)</p><p>Home services</p><p>Insurance</p><p>Lawyers and legal services</p><p>Real estate</p><p>Tax services (available in Canada and United States)</p> |
| Target ad group | <p>The name of the targeted Professional Services ad group.</p><p>This will not be shown in the ad.</p> | Real-Estate-Placement-AdGroup |
| Target campaign | <p>The name of the targeted Professional Services ads campaign.</p><p>This will not be shown in the ad.</p> | Real\_Estate |

## Recommended attributes

Your dynamic data feed file may include any of the following attributes, which we highly recommend:

| Attribute | Description | Example |
| --- | --- | --- |
| City | The city of the office or anchoring city for the designated market areas (DMA). | Bellevue |
| In business since | <p>The year the company or professional started in the profession.</p><p>Fill out this attribute or Years of experience below.</p> | 2007 |
| Languages | Languages the professional speaks. | Hebrew; Spanish |
| Num of reviews | The number of reviews for the company or professional. | 12500 |
| Phone number | The company's or professional's phone number. Follows ITU E.123 format. | +1 800 378 7262 |
| Rating | The rating for the company or professional on a scale of 0-5. | 4.8 |
| Service cities | Cities for which a real estate company or agent provide services, separated by “;”. | Bellevue; Seattle |
| Services | Types of services provided, separated by “;”. | Buyer service; Seller service |
| Service subcategory | Subcategories of the services, separated by “;”. | Full service; Self-serve |
| Years of experience | <p>The number of years in business.</p><p>Fill out this attribute or In business since above.</p> | 15 |

## Optional attributes

Your dynamic data feed file may include any of the following optional attributes:

| Attribute | Description | Example |
| --- | --- | --- |
| Accepting new clients | Use true or false to indicate whether or not the professional is accepting new clients. If true, "Accepting new clients" will be displayed as a badge on the ad copy. | TRUE |
| Address | <p>Either provide the first line of the street address or the full address. If only the street address is provided, fill in the city, state, and zip as other attributes.</p><p>This will not be shown in the ad.</p> | 123 Boulevard Street |
| Advertiser AI Label | <div class="msa-alert msa-note"><p><strong>Note</strong></p> Not everyone has this feature yet. If you don't, don't worry—it's coming soon! </div><p>Indicates whether the images and videos in this feed item were created or edited with AI, and whether they have a watermark indicating their provenance.</p><p>Possible values:</p><ul><li>AIWithVisibleWatermark</li><li>AIContent</li><li>NoAIContent</li></ul> | AIContent |
| Affiliation | The affiliated company or organization. | Local Boutique Seattle; RE/MAX |
| Contextual keywords | <p>Specific professional services details used to power relevancy matching, separated by ";". If provided, the information in this column will help the Microsoft AI create more relevant ads for your campaign.</p><p>This will not be shown in the ad.</p> | Real estate; townhouse; townhouse for sale |
| Country | <p>The country or countries the company or professional service (ISO 3166-1 standards or full country name), separated by “;”.</p><p>This will not be shown in the ad.</p> | US |
| County | <p>The county or counties the company or professional service, separated by “;”.</p><p>This will not be shown in the ad.</p> | King County |
| Custom parameter | <p>Include key and value pairs, which automatically fill up in the click URL.</p><p>List the key and value pairs within braces. Each term should be set in quotation marks. Separate each phrase of the pair with a colon and separate key and value pairs with commas and without any spaces.</p><p>This will not be shown in the ad.</p> | {“pcategory”:“real estate”} |
| Degree & certifications | The professional's degrees or certifications. | CRS |
| District | <p>The district(s) the company or professional serves.</p><p>This will not be shown in the ad.</p> | Queen Anne |
| Email | The company's or professional's email address. | ramram@contoso.com |
| Final mobile URL | The item's mobile-optimized landing page when you have a different URL for mobile and computer traffic. | http://www.m.contoso.com/asp/sp.asp?id=abc123 |
| Gender | The professional's gender. | Male |
| LinkedIn URL | LinkedIn profile URL. | linkedin.com/DavidJohnson |
| Price unit | Used in tandem with the Starting price (see below), this helps form the price. For instance, these examples come together as 78 USD per hour. | Hour |
| Sale price | The starting sale price for the item or rate of services. Numeric value followed by currency code (ISO 4216 standard). Use “.” As the decimal mark regardless of the local currency. | 50 USD |
| Service areas | Neighborhoods for which a real estate company or agent provides services, separated by “;”. | Ballard; South Lake Union |
| Specialties | Any specialties, such as types or home, price ranges, etc. | Townhouses; Condominiums |
| Starting price | <p>The starting price for the product or rate of services. Numeric value followed by currency code (ISO 4217 standard). Use “.” As the decimal mark regardless of local currency</p><p>See Price unit (above).</p> | 78 USD |
| State | <p>The state or states the company or professional services, separated by “;”.</p><p>This will not be shown in the ad.</p> | Washington; Oregon; California |
| Tracking template | <p>Include any tracking parameters, custom parameters, or tracking redirects for your item URL.</p><p>This will not be shown in the ad.</p> | http://www.trackingtool.com/?source=Microsoft&pcategory={\_pcategory}&city={\_city} |
| Video URLs | <p>The URL for the video used in your ad. Must begin with http:// or https://.</p><p>We support MPG, MP4, AVI, etc.</p><p><strong>Note:</strong> We'll leverage this in the future.</p> | http://www.contoso.com/video1.mpg |
| Monday hours | Hours of operation in local time or a closed specification. If the business doesn't have closing hours, use "24/7". | 9:00-17:00 |
| Tuesday hours | Hours of operation in local time or a closed specification. If the business doesn't have closing hours, use "24/7". | 9:00-17:00 |
| Wednesday hours | Hours of operation in local time or a closed specification. If the business doesn't have closing hours, use "24/7". | 9:00-17:00 |
| Thursday hours | Hours of operation in local time or a closed specification. If the business doesn't have closing hours, use "24/7". | 9:00-17:00 |
| Friday hours | Hours of operation in local time or a closed specification. If the business doesn't have closing hours, use "24/7". | Closed |
| Saturday hours | Hours of operation in local time or a closed specification. | Closed |
| Sunday hours | Hours of operation in local time or a closed specification. If the business doesn't have closing hours, use "24/7". | 9:00-17:00 |
