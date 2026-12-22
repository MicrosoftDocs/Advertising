---
title: "Combined lists: Mix and match audiences to reach just the right customers"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-audience-display-video"
source_topic: "hlp_BA_CONC_Audiences_CustomCombo"
description: "Learn how to combine audiences to reach just the right set of customers."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Combined lists: Mix and match audiences to reach just the right customers

> [!IMPORTANT]
> Not everyone has this feature yet. If you don't, don't worry—it's coming soon!

With combined lists, you combine existing audience lists to create a new one. Combine lists using AND, OR, and NOT conditions to reach just the right set of customers.

## Examples

- **Selling products**: Let's say you sell camping gear, and you want to drive sales of camping accessories:

  | Column 1 | Column 2 | Column 3 | Column 4 | Column 5 | Column 6 | Column 7 |
  | --- | --- | --- | --- | --- | --- | --- |
  | **List A**<br />Purchased a tent | **AND** | **( List B**<br />Viewed an air mattress | **OR** | **List C )**<br />Viewed a sleeping bag | **=** | **Combined list**<br />Audience for accessories sale |

- **Getting leads**: Let's say you provide tax-preparation services, and you want to reach new customers:

  | Column 1 | Column 2 | Column 3 | Column 4 | Column 5 |
  | --- | --- | --- | --- | --- |
  | **List A**<br />Previous website visitor | **NOT** | **List B**<br />Already filed taxes | **=** | **Combined list**<br />Potential new customers |

Both of these examples were possible previously, but required multiple audience associations or audience exclusions. With combined lists, there's just one audience list to work with.

## Using combined lists

<div class="msa-expandos" data-multiple="true">

<details>
<summary>How do I create a combined list?</summary>

1. From the navigation menu on the left, select **Tools** \> **Audiences**.

2. Select **Create**.

3. Give this audience a unique name.

4. For **Type**, select **Custom combination list**.

5. Select **Next**.

6. Combine audience lists into a set of conditions:

   1. First, select **how** you want to combine audiences:

      | Combination option | What it means |
      | --- | --- |
      | **Any of these audiences (OR)** | This will include customers who are in any of these audience lists. |
      | **Each of these audiences (AND)** | This will include only customers who are in every single one of these audience lists. |
      | **None of these audiences (NOT)** | This will **exclude** customers who are in any of these audience lists. |

   2. Then, search or browse for existing audience lists and select the appropriate ones.

   3. Select **Done**.

7. You now have the option to select **Add** and create another set of conditions to combine with the set you just created. Each condition set is combined with the other using an AND condition.

8. When you're done, select **Save**.

> [!NOTE]
> Combined lists must have at least 300 members.

</details>

<details>
<summary>How do I associate combined lists?</summary>

1. From the navigation menu on the left, hover over **Campaigns** and select **Audiences**.

2. Select **Create association**.

3. Select the ad group or campaign you want to associate with the combined list.

4. Under **Ad group targeting** or **Campaign targeting**, select **Combined list** and then select the appropriate list.

5. Select your **Targeting setting**:

   - **Bid only**: Ads in this ad group or campaign can show to everyone but the bid adjustment will apply to people included in the audience.

   - **Target and bid**: This setting limits your ads to people in your selected audiences. You may choose to make bid adjustments for those audiences.

6. Set the **Default bid adjustment**. By default, new targeting associations are set to 15%, however, the bid adjustment can range from -90% to +900%.

7. Select **Save**.

</details>

<details>
<summary>What audience types can I combine, and are there any restrictions?</summary>

| Audience type | Restrictions |
| --- | --- |
| **Remarketing list** | Can only be combined with customer match lists, custom audiences, other remarketing lists and/or dynamic remarketing lists. |
| **Dynamic remarketing list** | Can only be combined with customer match lists, custom audiences, other dynamic remarketing lists and/or remarketing lists. |
| **Custom audience** | Can be combined with other custom audiences, customer match lists, remarketing lists and/or dynamic remarketing lists. |
| **Similar audience** | Can only be combined using a single OR condition with one other similar audience. |
| **Customer match** | Can be combined with remarketing lists and/or dynamic remarketing lists or custom audiences. |
| **In-market audience** | Not eligible for combined lists. |
| **LinkedIn profile targeting** | Not eligible for combined lists. |
| **Combined list** | Combined lists cannot be combined. |

</details>

</div>

> [!NOTE]
> Combined lists are just one of our [audience targeting options](<hlp_BA_CONC_Audiences_Options.md>).
