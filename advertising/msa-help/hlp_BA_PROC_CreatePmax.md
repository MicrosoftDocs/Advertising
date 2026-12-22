---
title: "Create a Performance Max campaign"
ms.topic: "article"
ms.service: "msa-help"
# ms.subservice: "msa-general"
source_topic: "hlp_BA_PROC_CreatePmax"
description: "Learn how to create a Performance Max campaign."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Create a Performance Max campaign

> [!NOTE]
> This feature is available in [all Microsoft Advertising markets](<hlp_BA_CONC_Countries.md>).
>
> Support for Performance Max in SA360 is now available.
>
> We recommend using IndexNow to enhance ad performance for your Performance Max campaigns. By expediting indexing, IndexNow helps search engines update your ads with your most current website content, improving their relevance and effectiveness. See [Using IndexNow to enhance ad performance](<hlp_BA_CONC_IndexNow.md>) for more information.
>
> Performance Max campaigns don't currently support video assets.

Please follow the instructions below to create a Performance Max campaign. You can create a maximum of 300 Performance Max campaigns per account. For information about best practices and recommendations for Performance Max campaigns, see [Best practices for Performance Max campaigns](<hlp_BA_PROC_PmaxBestPractices.md>).

**Note:** See [asset group settings](<#Assets>) below for information about disallowed characters in your Final URL.

1. From the navigation menu on the left, select **Create**.

2. Choose **Drive conversions** or **Sell products** as your campaign goal.

3. Select **Performance Max**.

4. Below **Political advertising declaration**, you need to declare whether your campaign is intended for political advertising. If your campaign isn't intended for political advertising, select the checkbox next to **By selecting Continue, I confirm that this campaign is not intended for political advertising**. Otherwise, you must remove any political advertising from your campaign and then proceed. [Learn more about how we define political advertising.](<policies/hlp_BA_CONC_Policy_RestrictedPolitical.md>)

5. Select **Continue**.

6. (Optional) Select a Merchant Center store to advertise your products. If you want to deliver Product ads across the entire Microsoft Advertising Network and have already set up a Merchant Center store, then follow these steps:

   1. Choose the store you want to associate with your Performance Max campaign.

   2. Select **Start campaign**.

      **Note:** To display Product ads, you must select a Merchant Center store. However, if you do not wish to display Product ads, you can skip selecting a store. Keep in mind if you decide to advertise products in the future, you will need to create a new campaign. Additionally, once you select a store for this campaign, you cannot change it.

7. Follow the steps provided by the campaign creation wizard.

Here's some information about what you'll see in your settings for [products](<#Products>), [assets](<#Assets>), [targeting](<#Targeting>), [campaign](<#Campaign>), and [budget, bid strategy, and new customer acquisition](<#Budget>):

<a id="Products"></a>

<div class="msa-expandos" data-multiple="true">

<details>
<summary>Product settings</summary>

Product settings are only applicable if you chose a Merchant Center store to advertise your products. If you didn't select a store, skip down to [asset group settings](<#Assets>).

| Shopping settings |
| --- |
| Choose which products to show in your ads. Please note that some of your ads will use images, headlines, and descriptions from Merchant Center. <ul><li>By default, all products from the selected store will be made available to advertise in this campaign. You can choose to <strong>Filter by feed label</strong> or <strong>Filter by country/region of sale</strong>.</li><li>Optionally, select <strong>Enable local inventory ads</strong>.</li></ul> |
| **Listing groups** |
| Listing groups are used to determine which products from your Microsoft Merchant Center catalog should be included in a particular asset group under Performance Max campaigns. Up to 20,000 listing groups can be applied to each asset group. For your listing groups, you can choose to show **All products** in your ads, or you can select **Filtered products**. If you select **Filtered products**: <div><ol><li>Select <strong>Add filter</strong>.</li><li>Next to <strong>Divide by</strong>, choose your preferred filter from the dropdown.</li><li>Select the checkbox next to the products you want to show in your ads.</li><li>Select <strong>Save</strong>.</li></ol></div> |

</details>

</div>

<a id="Assets"></a>

<div class="msa-expandos" data-multiple="">

<details>
<summary>Asset group settings</summary>

| Asset group name |
| --- |
| Give your asset group a unique name. Your asset groups should be based on your campaign's goal, and it's a good idea to have your asset group's name reflect its goal. <p><strong>Note:</strong> An asset group name cannot contain scripts, HTML, or other markup language.</p> |
| **Text guardrails** |
| Text guardrails let you control the words and phrases used in our AI-generated assets for your campaign. These assets will follow your campaign's text guardrails to help keep your ads aligned with your brand. <p>AI-generated assets include:</p><div><ul><li><strong>Asset recommendations.</strong> In the campaign creation workflow, we prefill your <strong>Short headlines</strong>, <strong>Long headlines</strong>, and <strong>Descriptions</strong> with our recommendations based on your <strong>Final URL</strong> and text guardrails. Our recommendations will reflect your excluded terms.</li><li><strong>Autogenerated text assets.</strong> In the <a href="#Campaign">Campaign details</a> step below, you have the option to enable <strong>Text Assets</strong> below <strong>Autogenerated assets</strong>, which means that we'll generate text assets in combination with assets you provide to enhance ad relevance and performance. Your campaign's autogenerated text assets will reflect your excluded terms.</li></ul></div><p>To add your text guardrails, select <strong>Edit text guardrails</strong> below <strong>Term exclusions</strong> and enter words or phrases that shouldn't appear in your ads (up to 25). Note: Enter your <strong>Term exclusions</strong> before entering your <strong>Final URL</strong>. Otherwise, our asset recommendations won't reflect your exclusions.</p> |
| **Final URL** |
| This is your landing page URL; in other words, the URL of the page that displays after a customer selects your ad. The **Final URL** is required and once provided, we'll generate text assets and will download images from your website to be used in Performance Max campaigns. If you have selected to create a Performance Max for selling products from your Merchant Center store, then we'll auto-populate your **Final URL** based on your Merchant Center settings. Your **Final URL**'s domain must match your Merchant Center store's URL. <p>Spaces, <a href="hlp_BA_CONC_AutoTag.md">UTM tags</a>, and <a href="hlp_BA_CONC_UpgradeURL_WhatIsTracking.md">tracking templates</a> are disallowed in your Final URL, along with the following characters: &lt;, &gt;, {, }</p><p>To review your landing page URL, follow these steps:</p><div><ol><li><p>From the navigation menu on the left, select <strong>Campaigns</strong>.</p></li><li>Select your Performance Max campaign.</li><li>Select <strong>Asset groups</strong>.</li><li>Select <strong>Summary</strong>.</li><li>Select <strong>Edit asset group</strong>.</li><li>Review your <strong>Final URL</strong>.</li></ol></div> |
| **Images** |
| Add images to your ads. You may use an image from your existing images, **Website images**, **Stock images**, **Social**, or upload an image. See [this article](<hlp_BA_PROC_PmaxBestPractices.md>) for information about best practices for image assets. <p><strong>Note:</strong> You can add up to 20 images. You only need one wide (rectangle) image, sized 1200 x 628 pixels or higher (minimum 703 x 368 pixels). However, we recommend the maximum amount of images possible. Then, we'll automatically crop your image so that it can serve in placements that use the aspect ratios below. However, to serve in specific aspect ratios, they must meet the minimum image dimensions per aspect ratio.</p><div><strong>Aspect ratios</strong>: <ul><li>1:1 (Minimum dimensions: 300 x 300. Recommended: 1200 x 1200.)</li><li>1:2 (Minimum dimensions: 470 x 940. Recommended: 600 x 1200.)</li><li>4:1 (Minimum dimensions: 608 x 152. Recommended: 1200 x 300.)</li><li>1.24:1 (Minimum dimensions: 104 x 84. Recommended: 1200 x 968.)</li><li>1.53:1 (Minimum dimensions: 306 x 200. Recommended: 1200 x 785.)</li><li>1.69:1 (Minimum dimensions: 628 x 372. Recommended: 1200 x 710.)</li><li>1.91:1 (Minimum dimensions: 703 x 368. Recommended: 1200 x 628.)</li><li>2.01:1 (Minimum dimensions: 612 x 304. Recommended: 1200 x 598.)</li></ul></div><p></p> |
| **Logos (optional)** |
| Add brand logos to your ads. <p><strong>Note:</strong> You can add up to five logos with the minimum dimensions of 128 x 128 pixels. If you add a logo to your asset group and a logo extension is present at the account level, the asset group's logo will take priority during ad delivery. Additionally, if you've added logos to a brand kit at the campaign level and to an asset group in that same campaign, the campaign-level logo will be prioritized during ad delivery. For more information about brand kits, see <a href="hlp_BA_CONC_AdStudio.md">About Ads Studio</a>.</p> |
| **Headlines** |
| Enter up to 15 **Short headlines** and up to five **Long headlines**. Both are required for display flexibility. Short headlines must be 30 characters or fewer and long headlines must be 90 characters or fewer. |
| **Description** |
| Enter up to five ad descriptions. Descriptions must be 90 characters or fewer. This is the most visible text of the ad and allows for more character space to engage with potential customers. |
| **Business name** |
| Enter your **Business name**. Depending on your ad's placement, your business name may appear in your ad. <p><strong>Note:</strong> A business name cannot contain scripts, HTML, or other markup language.</p> |
| **Call to action** |
| <p>Choose a <strong>Call to action</strong> from the predefined list. This will provide potential customers with a brief, compelling reason to click your ad right now.</p><p><strong>Note:</strong> “Automated” is the default option for your <strong>Call to action</strong>. If you don't choose a <strong>Call to action</strong> from the predefined list, then it will be automated by default during ad delivery to help boost campaign performance. This means that we'll automatically choose your <strong>Call to action</strong> and the language it serves in.</p> |
| **Ad extensions** |
| Ad extensions are additional pieces of information about your business that you can add. We'll feature the ad extensions that are most relevant to your selected campaign goal. [Learn more about ad extensions](<hlp_BA_CONC_AboutAdExtensions.md>). |
| **Path** |
| A simplified webpage address that appears in your ads, similar to the display URL in text ads. Please note that the **Path** is distinct from the **Final URL**. The **Final URL** is the actual webpage URL that customers are taken to after they select your ad. The **Path** can be a shorter or friendlier version of your URL showing one or two subdirectories. |
| **Mobile URL** |
| Add a **Mobile URL** where potential customers go to after selecting your ad on mobile devices. For more information about Mobile URLs, please see [Can I set a separate URL for my mobile website?](<hlp_BA_CONC_UpgradeURL_Mobile.md>) |
| **URL rules and custom labels** |
| <p>Add URL rules and custom labels to target certain webpages on your website. URL rules send traffic to the most relevant pages of your website when it's likely to result in better performance. Custom labels are associated with your <a href="hlp_BA_PROC_PageFeedsPMAX.md">page feeds</a> and allow you to focus on specific categories of pages to help generate relevant ads. Please note that when a page feed is associated with your campaign and no URL rules are added, your ads will only use the URLs provided in your page feed which contain your <a href="#Assets">asset group's</a> Final URL. For example, if your asset group's Final URL is <strong>contoso.co.dk/teahouse</strong> and your page feed is formatted <strong>as contoso.co.dk/tea/herbal</strong>, we won't be able to match them and won't deliver any ads.</p><p><strong>Note:</strong> Your campaign will target all webpages associated with your Final URL by default.</p><ul><li><strong>URL rules</strong>: Use the “contains” operator to target URLs, categories, page titles, or page content that contains specific words or a specific sequence of characters. If you use the "and" condition (for example, URL contains "food" and URL contains "delivery"), make sure that you have webpages that meet all the specified conditions on your website.</li><li>A "page title" is the text that appears at the top of a webpage—in your website's code, it's the text in this area: <div><pre><code>                  &lt;head&gt;&#10;&#10;                    &lt;title&gt;This is the page title&lt;/title&gt;&#10;&#10;                  &lt;/head&gt;&#10;                </code></pre></div></li><li>"Page content" is the visible text on a webpage—in your website's code, it's the text between these tags: <div><pre><code>                  &lt;body&gt;&lt;/body&gt;&#10;                </code></pre></div></li><li><strong>Custom labels</strong>: Use custom labels from your <a href="hlp_BA_PROC_PageFeedsPMAX.md">page feeds</a> to specify which categories of pages you want to target to help generate ads. <strong>Note:</strong> To use custom labels, you must have a page feed associated with your campaign.</li></ul> |
| **Start and end dates** |
| Choose when you want your ads to run. |

</details>

</div>

<a id="Targeting"></a>

<div class="msa-expandos" data-multiple="">

<details>
<summary>Targeting settings</summary>

| Location |
| --- |
| This is where you want your ads to appear. You can target or exclude specific countries/regions, states/provinces, cities, or zip/postal codes. [Learn more about how language and location targeting affect who can see your ads](<hlp_BA_CONC_LocTargetAndLang.md>). |
| **Language** |
| This is the language you'll write your ads in. This should match the language of the sites that you'd like your ads to appear on. [Learn more about language options in Microsoft Advertising](<hlp_BA_CONC_AboutLanguageOptions.md>). |
| **Age and gender** |
| <p>Age and gender targeting gives you more control over who can see ads for your Performance Max campaign. Use campaign-level settings to exclude age and gender groups that you don't want to reach, helping you meet targeting requirements and avoid serving ads to unintended audiences. If the settings conflict, campaign-level targeting takes precedence, so an excluded demographic group isn't made eligible by including that group in an audience signal.</p><p><strong>Age groups</strong></p><p>You can select or clear individual age groups based on the audience you want your Performance Max campaign to reach.</p><ul><li>18-24</li><li>25-34</li><li>35-49</li><li>50-64</li><li>65+</li><li>Unknown</li></ul><p><strong>Gender groups</strong></p><p>You can select or clear individual gender groups based on the audience you want your Performance Max campaign to reach.</p><ul><li>Male</li><li>Female</li><li>Unknown</li></ul> |
| **Audience signals (optional)** |
| Create an audience signal or choose from your existing audience signals. We'll use them as a starting point to find customers and determine who sees your ads. [Learn more about audience signals](<hlp_BA_CONC_AudienceSignals.md>). We recommend providing audience signals as this can reduce learning period for the campaign as well as improve overall performance. |
| **Search themes (optional)** |
| <p>Search themes are an optimization tactic. Enter search themes (words or phrases) associated with your campaign to help optimize it. Search themes act as signals to help us reduce the learning period and get your campaign up and running quicker. They also help determine who sees your ads and are intended to drive conversions, but they don't limit ad reach. You can refresh your search themes on an ongoing basis (i.e., every few months) to help your campaign perform well. See <a href="hlp_BA_PROC_PmaxBestPractices.md">this article</a> for more information about best practices for search themes.</p><p>This is an asset group-level feature and can be provided during asset group creation or editing. You can create asset groups relevant to specific search themes/audience signals to better reach your audience. Up to 50 search themes can be included, and each theme can be 80 characters or less.</p><p><strong>Note:</strong> Customers will not see any of the search themes in your ads. The search themes act as signals to help during the learning period by letting us know how to better target your ads to the right customers at the right time.</p> |
| **Context exclusions (optional)** |
| <div><div class="msa-alert msa-note"><p><strong>Note</strong></p> Not everyone has excluded content terms yet. If you don't, don't worry—it's coming soon! </div></div><p>Context exclusions help ensure your ads show in contexts that are relevant to your business and suitable for your brand. Context exclusions consist of excluded content terms and negative keywords.</p><p>Excluded content terms block your ads from showing next to unwanted terms (i.e., page titles). For example, if you're selling tech devices and your excluded content term is “faulty tech devices,” then we won't show your ads next to page titles mentioning faulty tech devices. Any excluded content terms you add will be automatically applied to all campaigns in your account to save you time later. For more information about viewing and managing your excluded content terms at the account level, see <a href="hlp_BA_CONC_BrandSafety.md">About content suitability</a>.</p><p>Negative keywords prevent your ads from being shown with certain search queries. <a href="hlp_BA_CONC_AboutNegativeKeywords.md">Negative phrase match</a> is the default negative keyword match type, which you can edit after creating your campaign by going to <strong>Campaigns</strong> &gt; <strong>Negative keywords</strong>. See <a href="hlp_BA_CONC_AboutNegativeKeywords.md">this article</a> to learn more about negative keywords.</p><p>You can choose to add a prompt and let AI help generate negative keywords and excluded content terms for you, or you can enter them manually. To add your prompt:</p><div><ol><li>Select <strong>Add prompt</strong> next to <strong>Need help? Describe your exclusions and we'll create negative keywords and excluded content terms.</strong></li><li>Below <strong>Describe your exclusions</strong>, enter your exclusions. Then, we'll automatically generate negative keywords and excluded content terms for you. Please note that you can always edit or remove them.</li></ol></div><p>For more information about adding negative keywords and negative keyword lists after campaign creation, see <a href="hlp_BA_PROC_AddNegativeKeywords.md">this help page</a>. If you want to change your <a href="hlp_BA_CONC_AboutNegativeKeywords.md">negative keyword match type</a>, follow these steps after creating your campaign:</p><div><ol><li><p>From the navigation menu on the left, select <strong>Campaigns</strong>.</p></li><li>Select the appropriate Performance Max campaign.</li><li>Select <strong>Negative keywords</strong>.</li><li>In the <strong>Match type</strong> column, select the pencil icon for the appropriate negative keyword.</li><li>Choose <strong>Phrase</strong> or <strong>Exact</strong> from the dropdown menu.</li><li>Select <strong>Save</strong>.</li></ol></div> |

</details>

</div>

<a id="Campaign"></a>

<div class="msa-expandos" data-multiple="">

<details>
<summary>Campaign details</summary>

| Campaign name |
| --- |
| Give your campaign a unique name. It's a good idea to have your campaign's name reflect its goal. <p><strong>Note:</strong> A campaign name cannot contain scripts, HTML, or other markup language.</p> |
| **Ad schedule** |
| Select **Ad schedule** if you want to show your ads only on certain days or certain times of day. Learn more about ad schedule settings: [How can I get my ads in front of my customers?](<hlp_BA_CONC_Targeting.md>) |
| **Conversions** |
| This allows you to specify which actions to count as conversions, as recorded by UET. You have two options for choosing conversion goals: <ul><li>Use your account's <strong>Include in “Conversions”</strong> setting. This applies your account's conversion goals to this campaign. To see which conversion goals are included in your account settings: <p>From the navigation menu on the left, hover over <strong>Conversions</strong> and select <strong>Conversion goals</strong>.</p></li><li>Choose specific conversion goals for this campaign.</li></ul>**Note:** Conversions for your store visit goals are only included at the account and campaign levels, and only if your campaigns have enough ad clicks to pass our privacy thresholds. <p>Learn more about conversion goals: <a href="hlp_BA_CONC_UETv2CTGoalType.md">What are conversion goals and goal types?</a></p> |
| **Autogenerated assets (optional)** |
| <div class="msa-alert msa-note"><p><strong>Note</strong></p>Note: Previously, any Performance Max campaign serving only Product ads with autogenerated assets enabled failed to serve autogenerated assets. This was an error, and we have fixed the issue.If your Performance Max campaign serves Product ads <strong>and</strong> has autogenerated assets enabled, then it'll now serve autogenerated assets in your ads in addition to the assets associated with your feed file. Your ads will be eligible to serve in both Search and Product ad placements. This includes any Smart Shopping campaigns with autogenerated assets enabled that were upgraded to Performance Max. </div><p>This setting allows Microsoft Advertising to automatically generate assets to enhance ad relevance and performance. We use information pulled from your <strong>Final URL</strong> as well as any assets you provide to automatically generate additional assets for your ads when available.</p><p>Choose which assets you'd like us to automatically generate by selecting the checkbox next to <strong>Text assets</strong>, <strong>Image assets</strong>, and/or <strong>Final URL expansion</strong>. Below <strong>Text assets</strong>, you can select <strong>Edit text guardrails</strong> and update or add your <strong>Term exclusions</strong>. Your campaign's autogenerated text assets will reflect your excluded terms.</p><p>Final URL expansion navigates traffic to relevant URLs on your website to drive better results, including the URLs provided in your page feeds. For more information about how page feeds and Final URL expansion interact, see <a href="hlp_BA_PROC_PageFeedsPMAX.md">About Performance Max page feeds</a>. See <a href="#AutogeneratedAssets">below</a> for more information about deleting autogenerated text assets from your asset groups.</p> |
| **Page feeds** |
| Upload all the relevant URLs for your campaign by spreadsheet. For more information about setting up page feeds for Performance Max campaigns, see [About Performance Max page feeds](<hlp_BA_PROC_PageFeedsPMAX.md>). |
| **Campaign URL options (optional)** |
| Set up the tracking and redirect information for your ads. [Learn more about including tracking templates or URL parameters in your final URL](<hlp_BA_CONC_UpgradeURL_URLParameters.md>). |
| **Brand exclusions** |
| This setting allows you to add brand lists for the branded search queries you don't want your ads to serve on. [Learn more about brand exclusions](<hlp_BA_CONC_BrandLists.md>). |
| **Disclaimers** |
| This setting allows you to inform customers about specific information related to your business or products. If you're advertising products that require additional caveats for legal or other reasons, select the checkbox to add a disclaimer. For more information, see [Disclaimer in ads](<hlp_BA_CONC_Feeds_DisclaimerInAds.md>). **Note:** Disclaimers are available for Performance Max campaigns that don't serve [Product ads](<hlp_BA_CONC_AboutProductAds.md>) (i.e., campaigns without a catalog feed file). |

</details>

</div>

<a id="Budget"></a>

<div class="msa-expandos" data-multiple="">

<details>
<summary>Budget, bid strategy, and new customer acquisition</summary>

| Budget |
| --- |
| This is the amount of money you want to spend per day. <p><strong>Note:</strong> A constrained budget hinders Performance Max campaign optimization. It's best to give Performance Max campaigns up to two to three times the budget of your historical standalone campaigns in Microsoft Advertising, due to Performance Max serving across multiple ad formats and inventory.</p><p>Here are the benefits and drawbacks of smaller versus larger budgets:</p><p><strong>Smaller budget</strong></p><p>Pros:</p><div><ul><li>You can test how well your budget performs without committing a large amount of money.</li></ul></div><p>Cons:</p><div><ul><li>A constrained budget won't provide enough data for accurate optimization and insights.</li><li>With fewer conversion opportunities and potential budget exhaustion, it'll take longer to gather meaningful results and make adjustments during the learning period.</li><li>Your campaign might not reach a wide enough audience for significant performance improvements.</li></ul></div><p><strong>Larger budget</strong></p><p>Pros:</p><div><ul><li>Ample budget will provide enough data for accurate optimization and insights.</li><li>A larger budget offers faster campaign learning periods which gather meaningful results to help you meet your performance goals.</li><li>Get wider available reach by finding more conversion opportunities that drive results.</li></ul></div><p>Cons:</p><div><ul><li>There's greater financial risk if the campaign doesn't initially perform well.</li><li>A larger budget requires more oversight to ensure that the funds are used effectively, and that the campaign is seeing results.</li></ul></div> |
| **Bid strategy** |
| <p><strong>Note:</strong> We highly recommend setting up <a href="hlp_BA_CONC_UETv2WhatIsCT.md">conversion tracking</a> to take full advantage of our automated bid strategies.</p><div><div class="msa-alert msa-note"><p><strong>Note</strong></p>If you don't have a conversion goal in Microsoft Advertising during Performance Max campaign creation, we'll automatically convert your campaign's bid strategy to maximize clicks. Once you create a conversion goal, we'll track a sufficient amount of conversion data and then your Performance Max campaign will automatically switch to your selected conversion-based bid strategy. Please note that you can always change the bid strategy in your campaign settings. </div></div><div>Your bid strategy setting tells Microsoft Advertising how you want to manage your bids. With automated bidding for Performance Max, we automatically adjust your bids to optimize your campaign and meet your performance goals. You can choose from these options: <ul><li><strong>Maximize conversion value</strong>: This bid strategy focuses on optimizing high-value conversions and the total sales value of your campaign. We'll automatically set your bids in real time to maximize total conversion value within your budget. If you have specific return on investment (ROI) goals, you can choose to add a <strong>Target ROAS (return on ad spend)</strong>. To learn more about <strong>Target ROAS</strong>, please see <a href="hlp_BA_CONC_BidStrategy.md">Let Microsoft Advertising manage your bids with bid strategies</a>.</li><li><strong>Maximize conversions</strong>: With this bid strategy type, Microsoft Advertising automatically sets your bids in real time to get as many conversions as possible within your budget. If you have specific ROI goals, you can choose to add a <strong>Target CPA (cost per acquisition)</strong>. To learn more about <strong>Target CPA</strong>, please see <a href="hlp_BA_CONC_BidStrategy.md">Let Microsoft Advertising manage your bids with bid strategies</a>.</li></ul> Learn more about auto-bidding: <a href="hlp_BA_CONC_BidStrategy.md">Let Microsoft Advertising manage your bids with bid strategies</a></div> |
| **Optimize for new customer acquisition** |
| <div><div class="msa-alert msa-note"><p><strong>Note</strong></p> Not everyone has this feature yet. If you don't, don't worry—it's coming soon!  To learn more about new customer acquisition for campaigns imported from Google Ads, see <a href="hlp_BA_CONC_ImportWhatInfo.md">What gets imported from Google Ads</a>. </div></div><p>When enabled, this setting helps your campaign drive conversions by reaching new customers who are ready to make purchases. You have two options for new customer acquisition:</p><div><ul><li><strong>Increase bids for new customers:</strong> This increases your bids for new customers while continuing to bid for existing customers. If you choose this option, you must: <ul><li>Set Maximize conversion value as your <a href="hlp_BA_CONC_BidStrategy.md">bid strategy</a>.</li><li>Create a Purchase conversion goal at the account level. <a href="hlp_BA_PROC_UETv2CreateGoal.md">Learn more about creating conversion goals</a>.</li><li>Select at least one <a href="hlp_BA_CONC_Audiences_Options.md">audience list</a>. Your audience list will help us optimize for targeting new customers during ad delivery.</li></ul></li><li><strong>Bid only for new customers:</strong> This optimizes your bids to target new customers exclusively. If you choose this option, you must select at least one <a href="hlp_BA_CONC_Audiences_Options.md">audience list</a>. Your audience list will help us optimize for targeting only new customers during ad delivery.</li></ul></div><p>If you enable <strong>Optimize for new customer acquisition</strong>, then you need to add your customer acquisition settings at the account level:</p><ul><li>If you haven't yet added your customer acquisition settings at the account level, you can do so during Performance Max campaign creation: <ol><li>Select <strong>Set up new customer acquisition</strong> within your Budget settings below <strong>Optimize for new customer acquisition</strong>.</li><li>Enter the <strong>Conversion value for new customers</strong> and optionally add an audience list. <strong>Note:</strong> If you choose <strong>Bid only for new customers</strong> as your optimization strategy, then you'll need to add an audience list.</li><li>Select <strong>Save</strong>.</li></ol></li><li>You can also add your customer acquisition settings at the account level from the <strong>Conversion goals</strong> page: <ol><li><p>From the navigation menu on the left, hover over <strong>Conversions</strong> and select <strong>Conversion goals</strong>.</p></li><li>Select <strong>Customer acquisition</strong>.</li><li>Select <strong>Create</strong>.</li><li>Enter the <strong>Conversion value for new customers</strong> and optionally add an audience list. <strong>Note:</strong> If you choose <strong>Bid only for new customers</strong> as your optimization strategy, then you'll need to add an audience list.</li><li>Select <strong>Save</strong>.</li></ol></li></ul> |

</details>

</div>

<div class="msa-expandos" data-multiple="">

<details>
<summary>Listing groups</summary>

You can use listing groups to view and analyze product-level performance within your Performance Max campaign.

**Navigate to listing groups**

1. From the navigation menu on the left, select **Campaigns**.

2. Select your Performance Max campaign.

3. Select **Listing groups** to view all listing groups associated with the campaign.

**View Listing group metrics**

In the listing group view, select **Columns** \> **Modify columns**.

1. Select **Add** next to individual metrics, or

2. Select **Add all columns** to include all available metrics.

3. Select **Apply** to save your column selections.

**Editing a Listing group**

1. Navigate to the **Asset groups** page.

2. In the **Listing group** column, select **View listing group details**.

3. You will be taken to the **Listing groups** management page for that particular asset group.

4. Select the edit (pencil) icon to edit the Listing group details.

</details>

</div>

> [!NOTE]
> Review your settings in the Summary page and select **Go live** or **Don't go live**.

<a id="AutogeneratedAssets"></a>

## Deleting autogenerated assets

Follow these instructions to delete any autogenerated assets that you don't want to serve in your ads:

1. From the navigation menu on the left, select **Campaigns**.

2. Select the appropriate Performance Max campaign.

3. Select **Asset groups**.

4. In the Assets column, select **View asset details** for the appropriate asset group.

5. Select the checkbox next to the autogenerated asset you want to delete.

6. Select **Delete** in the blue action bar.

**Note:** Once an asset is deleted it cannot be restored. You can still view asset reports for 30 days after deletion.

## Related videos

> [!VIDEO https://www.youtube.com/embed/DxvNUqZofls?si=N4mwiFWe3nFjYNYU]

Revolutionize your advertising with Performance Max campaigns

> [!VIDEO https://www.youtube.com/embed/KGwXlSMyrGk?si=-niRjrqj2RsyeuOT]

Embrace the power of Microsoft Advertising AI

> [!VIDEO https://www.youtube.com/embed/cCM5BUpSJ38?si=JSTdKFuYeETSbTuL]

Which campaign type is right for me?

> [!VIDEO https://www.youtube.com/embed/FaN9qjOAxU4?si=zFZI3I4PunoT_41V]

How to enhance your copywriting

> [!VIDEO https://www.youtube.com/embed/qvXdXjDbzqM?si=g5Tk4bmadCvxjlxy]

How to create beautiful images

> [!VIDEO https://www.youtube.com/embed/hu5FGb9zK-A?si=xYFLCa0NWwuvXCbz]

How to customize an images background
