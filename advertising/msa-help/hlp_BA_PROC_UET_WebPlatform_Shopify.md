---
title: "Set up UET tags using Shopify"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-conversions-uet"
source_topic: "hlp_BA_PROC_UET_WebPlatform_Shopify"
description: "If you built your website on Shopify, read this article to learn how to set up UET tags on it."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Set up UET tags using Shopify

> [!NOTE]
> Not everyone has this feature yet. If you don't, don't worry—it's coming soon!

<!-- -->

> [!NOTE]
> This article explains how to set up a UET tag and conversion goals for your Shopify website.
>
> When you set up conversion tracking, Microsoft Advertising may detect that your website is built with Shopify and recommend using the Microsoft Channel app.
>
> You can also set up UET manually through Shopify by following the Shopify-specific instructions in this article. For more information, see the [Shopify Help Center](<https://go.microsoft.com/fwlink/?LinkId=2010843>).
>
> Microsoft Advertising isn't responsible for Shopify processes, documentation, or any changes Shopify makes to its processes or documentation.

## Overview

If your website is built with Shopify, Microsoft Advertising may recommend setting up your UET tag through Shopify. This can reduce manual setup and allow Microsoft Advertising to use supported Shopify events to help configure and track conversion goals.

You can use the recommended Shopify setup or choose manual setup if you prefer to configure your tag and goals yourself.

## Choose your UET setup method

| Setup method | Best for | What happens |
| --- | --- | --- |
| **Recommended: Microsoft Channel app on Shopify** | Advertisers using Shopify who want a simpler setup experience | Sign in to Shopify, complete Microsoft Channel app setup, verify your UET tag, and create Shopify-supported conversion goals. |
| **Manual setup on Shopify** | Advertisers who prefer a custom setup or can't use the recommended option | Copy your UET tag ID, add it to Shopify Customer Events as a custom pixel, and create conversion goals manually. |

## Recommended: Set up UET and conversion goals through the Microsoft Channel app on Shopify

Use this option when Microsoft Advertising detects that your website is built with Shopify and recommends the Shopify setup experience.

1. In Microsoft Advertising, start creating a conversion goal.

2. Enter or select the website you want to track.

3. If Microsoft Advertising detects Shopify, select the recommended Shopify setup option.

4. Sign in to Shopify and complete the Microsoft Channel app setup.

5. Return to Microsoft Advertising and confirm the setup if prompted.

6. Test the UET tag. If a signal is received, continue with conversion goal setup.

   - Verification may take longer for Shopify-installed tags than for other setup methods.

   - If no signal is received, try testing again.

   - If the tag still can't be verified, use another setup method or follow the manual setup instructions.

7. After your UET tag is verified, continue to conversion goal setup. Microsoft Advertising highlights recommended conversion goal categories based on supported Shopify events. You can use these categories or create a goal in another category, although unsupported categories may require additional manual setup.

Supported categories include:

- Purchase

- Add to cart

- Begin checkout

- Page view

## Helpful information about Shopify-supported goals

- Shopify-supported goals use Shopify event data for tracking, so some goal settings may differ from manually configured goals. If you need more control over the goal definition, create the goal manually instead.

## Troubleshooting

| Issue | What to do |
| --- | --- |
| **I don't see the Shopify setup option** | The Shopify setup option appears only when Microsoft Advertising detects that your website uses Shopify and the setup experience is supported for your store. Use manual setup instead. |
| **I'm signed in to the wrong Shopify store** | Sign out of Shopify or switch stores, and then try again. |
| **I don't have permission to install the app** | Ask a Shopify store administrator to complete the setup or grant the required permissions. You can also use manual setup if appropriate. |
| **Tag verification failed** | Try testing again. If the tag still can't be verified, use manual setup or another available setup method. |
| **My goal category isn't available** | Create the goal manually. |
| **I already created this Shopify goal** | Microsoft Advertising may prevent duplicate Shopify-supported goals for the same tag and goal category. |

## Manual: Set up UET using Shopify Customer Events

Use this option if you prefer to set up the tag yourself, if the recommended Shopify setup option isn't available, or if you need to create conversion goals manually.

You can complete this setup during conversion goal creation or as a standalone UET tag setup.

## Conversion goal setup

1. In Microsoft Advertising, start creating a conversion goal.

2. Enter or select the website you want to track.

3. Select **View instructions** in the **Set up with Shopify** option.

4. Sign in to your Shopify account.

5. In Shopify, search for **Customer events** and open the **Customer events** page.

6. Select **Add custom pixel**.

7. Configure the privacy settings required for your store.

8. Paste the UET custom pixel code and replace the placeholder with your UET tag ID.

9. Return to Microsoft Advertising and test the UET tag.

   - If a signal is received, continue to conversion goal setup.

   - If no signal is received, try testing again.

   - If the tag still can't be verified, use another setup method.

10. After your UET tag is verified, continue to conversion goal setup.

## UET tag setup

1. In Microsoft Advertising, go to **Conversions** \> **UET tag**.

2. Copy your UET tag ID. <br />
   <br />
   ![Copy UET tag](<media/BA_PROC_UET_WebPlatform_Shopify_Copy_UET.png>)

3. Sign in to your Shopify account.

4. In Shopify, search for **Customer events** and open the **Customer events** page. <br />
   <br />
   ![Customer events search in Shopify](<media/BA_PROC_UET_WebPlatform_Shopify_Search.png>) <br />
   <br />
   ![Customer events page in Shopify](<media/BA_PROC_UET_WebPlatform_Shopify_Customer_Events.png>)

5. Select **Add custom pixel**. <br />
   <br />
   ![Add custom pixel in Shopify](<media/BA_PROC_UET_WebPlatform_Shopify_Add_Custom_Pixel.png>)

6. Configure the privacy settings required for your store. <br />
   <br />
   ![Configure privacy settings in Shopify](<media/BA_PROC_UET_WebPlatform_Shopify_Privacy_Settings.png>)

7. Paste the UET custom pixel code and replace the placeholder with your UET tag ID. <br />
   <br />
   ![Edit custom pixel code in Shopify](<media/BA_PROC_UET_WebPlatform_Shopify_Code.png>)

   ```
   // Step 1. Initialize the JavaScript pixel SDK (make sure to exclude HTML) 
   
   (function(w,d,t,r,u){var f,n,i;w[u]=w[u]||[],f=function(){var o={ti:"PUT_YOUR_UET_TAG_ID_HERE", disableAutoPageView: true, enableAutoSpaTracking: false};o.q=w[u],w[u]=new UET(o),w[u].push("pageLoad")},n=d.createElement(t),n.src=r,n.async=1,n.onload=n.onreadystatechange=function(){var s=this.readyState;s&&s!=="loaded"&&s!=="complete"||(f(),n.onload=n.onreadystatechange=null)},i=d.getElementsByTagName(t)[0],i.parentNode.insertBefore(n,i)})(window,document,"script","//bat.bing.com/bat.js","uetq"); 
   
   window.uetq = window.uetq || []; 
   
   window.uetq.push('consent', 'update', { 
   
       'ad_storage': 'granted' 
   
       }); 
   
     
   
   // Step 2. Subscribe to customer events with analytics.subscribe(), and add tracking 
   
   analytics.subscribe("page_viewed", (event) => { 
   
     window.uetq = window.uetq || [];  
   
     window.uetq.push('event', 'page_view', { 'page_location': event.context.window.location.href }); 
   
   }); 
   
                        
   
   analytics.subscribe("all_standard_events", event => { 
   
     
   
     let productIds = ''; 
   
     let revenueValue = 0; 
   
     let currency = ''; 
   
     
   
     switch (event.name) { 
   
       case "product_viewed": 
   
         if (event.data?.productVariant) { 
   
           productIds = String(event.data.productVariant.product.id); 
   
           window.uetq = window.uetq || []; 
   
           window.uetq.push('event', '', { 
   
             'ecomm_prodid': productIds, 
   
             'ecomm_pagetype': 'product' 
   
           }); 
   
         } 
   
         break; 
   
     
   
       case "cart_viewed": 
   
         if (event.data?.cart) { 
   
           if (Array.isArray(event.data?.cart?.lines)) { 
   
             const cartItemIds = event.data.cart.lines.map(line => String(line.merchandise.product.id)); 
   
             productIds = cartItemIds.join(',').slice(0, 50); 
   
           } 
   
           window.uetq = window.uetq || []; 
   
           window.uetq.push('event', 'product_page', { 
   
             'ecomm_prodid': productIds, 
   
             'ecomm_pagetype': 'cart' 
   
           }); 
   
         } 
   
         break; 
   
     
   
       case "product_added_to_cart": 
   
         if (event.data?.cartLine) { 
   
           productIds = String(event.data.cartLine.merchandise.product.id); 
   
           window.uetq = window.uetq || []; 
   
           window.uetq.push('event', 'add_to_cart', { 
   
             'ecomm_prodid': productIds, 
   
             'ecomm_pagetype': 'cart' 
   
           }); 
   
         } 
   
         break; 
   
     
   
       case "checkout_completed": 
   
         if (event.data?.checkout) { 
   
           revenueValue = event.data.checkout.totalPrice?.amount; 
   
           currency = event.data.checkout.totalPrice?.currencyCode; 
   
     
   
           if (Array.isArray(event.data?.checkout?.lineItems)) { 
   
             const lineItemIds = event.data.checkout.lineItems.map(item => String(item.variant.product.id)); 
   
             productIds = lineItemIds.join(',').slice(0, 50); 
   
           } 
   
     
   
           window.uetq = window.uetq || []; 
   
           window.uetq.push('event', 'purchase', { 
   
             'ecomm_prodid': productIds, 
   
             'ecomm_pagetype': 'purchase', 
   
             'revenue_value': revenueValue, 
   
             'currency': currency 
   
           }); 
   
         } 
   
         break; 
   
     } 
   
   }); 
       
   ```

8. At the top of the page, select **Save**. <br />
   <br />
   ![Save button in Shopify](<media/BA_PROC_UET_WebPlatform_Shopify_Save_Button.png>)

9. Select **Test**, and then visit several pages on your website to test the new tag. <br />
   <br />
   ![Test button in Shopify](<media/BA_PROC_UET_WebPlatform_Shopify_Test_Button.png>) <br />
   <br />
   ![UET Tag Helper validation](<media/BA_PROC_UET_WebPlatform_Shopify_Pixel_helper.png>)

## Helpful information for manual setup

- If you use UET Tag Helper for validation, you might see a warning that a UET event was fired from within an iframe. This behavior is expected for Shopify web pixel implementations, and events are still collected.

- Manual Shopify setup supports the following events, which can also be used for dynamic remarketing:

- Page view

- Custom events

- Product page view, including product ID

- Add to cart, including product ID

- Cart view, including product ID

- Purchase, including product ID, revenue, and currency

- UET Consent Mode is automatically supported.

- Recommended conversion goals:

- Adding to cart (event action = 'add\_to\_cart')

- Purchase (event action = 'purchase')

> [!IMPORTANT]
> The product ID in Shopify must match an ID in your product feed.
>
> Shopify automatically creates product IDs for your products. You can configure Shopify to update your feed management solution with Shopify product IDs, which can then be imported into Microsoft Merchant Center.

## Related links

- [Microsoft Advertising on Shopify: The Microsoft Channel app](<https://go.microsoft.com/fwlink/?LinkId=2109447>) - Learn more about app setup, Merchant Center, product feeds, reporting, and other Shopify-related features.

- [Shopify Help Center](<https://go.microsoft.com/fwlink/?LinkId=2010843>) - Learn more about Shopify apps, Customer Events, and store permission requirements.
