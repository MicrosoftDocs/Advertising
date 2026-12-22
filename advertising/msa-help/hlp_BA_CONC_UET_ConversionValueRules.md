---
title: "Conversion value rules"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-conversions-uet"
source_topic: "hlp_BA_CONC_UET_ConversionValueRules"
description: "With conversion value rules, you can adjust your conversion values if the conversion meets certain conditions that are relevant to your business goals."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Conversion value rules

With conversion value rules, you can adjust your conversion values if the conversion meets certain conditions that are relevant to your business goals. We use the additional value information you provide to optimize your campaigns in real time to those values.

The conditions you can set include Audiences, Geographic Locations, and Devices. You can set two of these conditions simultaneously—the primary condition and the secondary condition. Note: It is not necessary to set a secondary condition.

## Types of conditions

- Location conditions let you add to or multiply the value of leads based on specific targeted and excluded locations.

- Device conditions let you target specific types of devices, either Desktop, Tablet, or Mobile.

- Audience conditions let you use audience lists to indicate which users you would like to target.

## Implement Conversion value rules

1. From the navigation menu on the left, select **Conversions**, then select **Conversion value rules**.

2. Select the **Create conversion value rule** button.

3. Enter a name for the conversion value rule.

4. Select the primary condition of the rule.

   1. Select the type of condition.

      1. For a location condition, select **All available countries/regions** or **Let me choose specific locations**.

         1. If you select **Let me choose specific locations**, enter a location name in the **Search for location** text box.

         2. Select whether you want to target the location or exclude the location. **Note**: Select **Remove all** to remove any selected locations and start over.

         3. Under **For locations you want to include, adjust values for**, select **People in your targeted locations** or **People searching for or viewing pages about your targeted locations**.

         4. Under **For locations you want to exclude, select values for**, select **People in your targeted locations** or **People searching for or viewing pages about your targeted locations**.

         5. Choose a **Value adjustment** by selecting **Add** or **Multiply** and entering the adjustment and selecting the currency.

      2. For a device condition, select **Desktop**, **Tablet**, **Mobile**, or some combination of those to target those devices.

      3. For an audience condition, select **All available audiences** or **Let me choose specific audiences**.

         1. If you select **Let me choose specific audiences**, select at least one audience from the dropdown menu. **Note**: Select **Remove all** to remove any selected audiences and start over.

5. **Optional**: Select a secondary condition and repeat the process outlined in step 4 above.

6. Select **Save**.

## Frequently asked questions

- **Do all conversion value rules in an account need to have the same primary and secondary condition types?**\
  Yes. For example, if a rule has a primary condition type of location, all other rules must also have location as the primary condition type.

- **What happens if two conversion value rules have different primary and secondary condition types?**\
  If two rules overlap, e.g., one has a primary condition location of "USA", and another has a primary condition location of "Texas", the one with the narrower scope (Texas) is applied.

- **Do all conversion value rules apply to all conversion goals in an account?**\
  Yes.

- **Where can I find the impact of my conversion value rules?**\
  You can find the impact of your conversion value rules in your campaign performance reports under the columns **Conv. rule revenue adj.**, **Conv. rule all revenue adj.**, and **Conv. rule view-through revenue adj.**.

- **Will conversion value rules impact conversions that occur before the rule was created?**\
  No. Conversion value rules will only impact performance and show on reporting for conversions occurring after the rule is created.
