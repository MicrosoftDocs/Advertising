---
title: "Create and manage an Optimization experiment"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-campaigns-bidding"
source_topic: "hlp_BA_CONC_Experiments_About"
description: "Learn how to create, manage, evaluate, and apply an Optimization experiment."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Create and manage an Optimization experiment

An Optimization experiment measures the impact of a campaign change through a controlled A/B test. Microsoft Advertising creates a treatment campaign from an eligible control campaign and splits budget and traffic between them. You can update the treatment campaign settings, compare its performance with the control campaign, and then apply a successful treatment or end the experiment.

> [!NOTE]
> Optimization experiments are generally available for Search, Shopping, Audience, and Performance Max campaigns.

## How an Optimization experiment works

- Choose an eligible campaign to use as the control campaign.

- Microsoft Advertising creates a treatment campaign by copying the control campaign.

- Apply the optimization you want to test to the treatment campaign.

- Run the control and treatment campaigns concurrently using the selected experiment split.

- Compare results and apply the treatment to the control campaign or a new campaign, or end the experiment.

## Before you begin

For meaningful results, prepare the experiment before you create it. For planning guidance, see [Optimization experiments best practices and FAQs](<hlp_BA_CONC_Experiments_BestPractices.md>).

- Choose an active control campaign with stable recent delivery and performance.

- Confirm that conversion tracking and the campaign settings required for your primary success metric are working correctly.

- Define the change you want to test, your hypothesis, and your primary success metric.

- Test one major variable at a time.

- Allow time for the treatment campaign to stabilize before evaluating performance.

> [!NOTE]
> Campaigns that use shared budgets or lifetime budgets aren't eligible. Campaigns with Dynamic Search Ads enabled also aren't eligible.

## Create your experiment

1. From the left navigation menu, select **Campaigns** \> **Experiments** \> **Create**.

2. Select **Optimization** as the experiment type, and then select the campaign type.

3. Choose the campaign you want to use as the control campaign.

4. Choose the experiment start and end dates. Plan for a total duration of four to eight weeks, typically two to four weeks for treatment-campaign ramp-up followed by two to four weeks of results measurement.

5. Set the experiment split. We recommend a 50/50 split so that the control and treatment campaigns receive equal budget and eligible traffic.

6. For Search campaigns only, under **Advanced options**, choose **Cookie-based** or **Search-based** traffic allocation. This legacy option isn't available for Shopping, Audience, or Performance Max campaigns. We recommend Cookie-based for most tests. Use Search-based only for query-level or auction-level outcomes.

7. Enter an experiment name, review the settings, and then select **Create**.

8. After the treatment campaign is created, return to the **Experiments** table and check the experiment status. If creation fails, select **Download errors**, correct the reported issues, and create the experiment again.

> [!NOTE]
> After you select **Create**, you can't replace the control campaign or the generated treatment campaign. Before the experiment starts, you can edit the start date, end date, experiment split, and experiment name. After it starts, you can edit only the end date and experiment name. For Search Optimization experiments, you also can't change the traffic-allocation method after the experiment starts.

## Edit experiment details

| Experiment stage | Details you can edit |
| --- | --- |
| **After creation, before the experiment starts** | Start date, end date, experiment split, and experiment name |
| **After the experiment starts** | End date and experiment name |
| **After the experiment ends** | Experiment name |

## Update and stabilize the treatment campaign

The treatment campaign initially copies the control campaign. Update it so that the only meaningful difference is the optimization you want to test.

1. From the **Experiments** or **Campaigns** table, select the treatment campaign.

2. Select **Settings**.

3. Apply the optimization you want to test.

4. Review the campaign to confirm that it contains only the intended differences, and then select **Save**.

After the treatment campaign begins serving, allow it to complete its initial learning or stabilization period, which typically takes two to four weeks. Monitor delivery and performance for both campaigns. Begin measuring results only after both campaigns are serving consistently.

## Manage changes and budgets

- You can't change the experiment budget directly. Instead, change the control campaign budget. Microsoft Advertising divides the updated amount according to the experiment split.

- Changes made to the control campaign don't propagate to the treatment campaign after creation, except for budget changes.

- Avoid making material changes to either campaign while the experiment is running. Additional differences make it harder to attribute results to the optimization being tested.

## Review your results

1. From **Campaigns**, select **Experiments**.

2. Select the experiment name.

3. Use the date range selector to exclude the treatment campaign's initial stabilization period of two to four weeks. Winner calculations and displayed results use the selected date range.

4. Collect two to four weeks of valid results after stabilization and allow time for delayed conversions to be recorded.

5. Review the scorecard, **Leading** or **Winner** label, lift, confidence interval, **Performance comparison**, and **Key metric comparison**.

6. Evaluate your primary success metric together with the related efficiency metric. For example, review **Conversions** with **CPA**, or **Conversion value** with **ROAS**.

7. Consider both statistical evidence and business value before applying the treatment. If the result is inconclusive, don't assume the campaigns perform the same.

Use the confidence level selector to view results at 80%, 85%, 90%, or 95% confidence. We recommend using 95% confidence because it provides the strongest statistical confidence among the available options. Lower confidence levels can provide directional insights but carry greater uncertainty.

If you use a split other than 50/50, the **Experiment Results** page scales treatment values for **Cost**, **Impressions**, **Clicks**, **Conversions**, and **Conversion value** to the control traffic share. Control values, CPA, and ROAS aren't adjusted.

## Apply or end your experiment

## Apply the treatment

1. On the experiment results page, select **Apply experiment to**.

2. Choose one of the available options:

   - **Original campaign**: Apply the treatment settings to the control campaign and end the experiment. The control campaign resumes using its full budget and eligible traffic.

   - **New campaign**: Create a campaign using the treatment settings. The control campaign is paused, and the new campaign uses the control campaign's budget.

3. Review your selection, and then select **Save**.

## End the experiment without applying it

1. On the experiment results page, select **End experiment now**.

2. The ended experiment remains in the **Experiments** table for reference. To remove it, select the experiment checkbox, and then select **Edit** \> **Delete experiment**.

## Experiment statuses

| Status | Description |
| --- | --- |
| **Active** | The experiment is running. |
| **Creating experiment** | Microsoft Advertising is creating the treatment campaign and experiment. Check again in a few minutes. |
| **Experiment creation failed** | Creation encountered an error. Download the errors, correct them, and create the experiment again. |
| **Scheduled** | The experiment was created successfully, but its start date is in the future. |
| **Completed** | The experiment ran until its scheduled end date. |
| **Applying experiment** | Microsoft Advertising is applying the treatment to the selected destination. |
| **Experiment applied** | The treatment was applied successfully. |
| **Applying experiment failed** | The treatment couldn't be applied. Download the errors, correct them, and try again. |
