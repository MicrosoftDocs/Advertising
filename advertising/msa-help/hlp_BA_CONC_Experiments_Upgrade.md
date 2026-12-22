---
title: "Create and evaluate a Performance Max Upgrade experiment"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_Experiments_Upgrade"
description: "Learn how to create and evaluate a Performance Max Upgrade experiment before moving budget to Performance Max."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Create and evaluate a Performance Max Upgrade experiment

A Performance Max Upgrade experiment compares an existing campaign with a Performance Max campaign. Use it to determine whether moving budget to Performance Max could improve results before you make the change.

The existing campaign is the control, and the Performance Max campaign is the treatment. Microsoft Advertising divides eligible users between the two campaigns so you can compare performance under controlled conditions.

> [!NOTE]
> This feature currently has limited availability. If you're interested in learning more, contact your account manager or [Support](<https://go.microsoft.com/fwlink/?LinkId=398371>).

## When to use an Upgrade experiment

Use an Upgrade experiment to help answer questions such as:

- Would Performance Max perform better than my existing campaign?

- Should I move budget from my existing campaign to Performance Max?

- Can Performance Max increase conversions or conversion value without an unacceptable loss in efficiency?

## Choose participating campaigns

- Choose one eligible Search, Shopping, or Audience campaign as the control.

- Choose one eligible Performance Max campaign as the treatment.

- Confirm that both campaigns belong to the same account.

> [!NOTE]
> Campaigns that use shared budgets or lifetime budgets aren't eligible.

Before you create the experiment, review the guidance on campaign readiness, comparability, conversion volume, budget, and statistical power in [Best practices and FAQs for Performance Max Upgrade and Uplift experiments](<hlp_BA_CONC_Experiments_PerformanceMaxBestPractices.md>).

## Create your experiment

1. From the navigation menu on the left, hover over **Campaigns** and select **Experiments**.

   Select **Create**.

2. Under **Choose your experiment type**, select **Performance Max upgrade**, and then select **Next**.

3. Under **Control campaign**, select **Choose control campaign**. Choose the non-Performance Max campaign you want to compare, and then select **Add**.

4. Under **Performance Max treatment campaign**, select **Choose Performance Max campaign**. Choose the Performance Max campaign, and then select **Add**.

5. Choose the experiment start and end dates. An experiment must run for at least two weeks, but we recommend running it for eight weeks.

6. Set the experiment split, which determines the percentage of eligible users assigned to the Performance Max treatment. We recommend a 50/50 split.

7. Enter an experiment name, review the settings, and then select **Create**.

> [!NOTE]
> After the experiment starts, you can't change the control campaign, treatment campaign, start date, or experiment split.

## Edit experiment details

| Experiment stage | Details you can edit |
| --- | --- |
| Before the experiment starts | Control and treatment campaigns, start date, end date, experiment split, and experiment name |
| After the experiment starts | End date and experiment name |
| After the experiment ends | Experiment name |

## Adjust budgets after launch

After the experiment starts, adjust the control and treatment campaign budgets so they align with the experiment split. With a 50/50 split, assign equal budgets to both campaigns. Continue monitoring campaign delivery after making the adjustment.

## Review and interpret results

1. From the navigation menu on the left, hover over **Campaigns** and select **Experiments**.

   Select the experiment name.

2. Use the date range selector to exclude the first week of the experiment from the results period.

3. Review the scorecard, **Leading** or **Winner** label, lift, confidence interval, **Performance comparison**, and **Key metric comparison**.

4. See [Best practices and FAQs for Performance Max Upgrade and Uplift experiments](<hlp_BA_CONC_Experiments_PerformanceMaxBestPractices.md>) for guidance on selecting the primary outcome, interpreting the **Leading** or **Winner** label, and evaluating statistical and business significance.

Use the confidence level selector to view results at 80%, 85%, 90%, or 95% confidence. We recommend using 95% confidence because it provides the strongest statistical confidence. Lower confidence levels can provide directional insights, but the results are less certain.

If you use a split other than 50/50, the **Experiment Results** page scales treatment values for Cost, Impressions, Clicks, Conversions, and Conversion value to match the control traffic share. Control values, CPA, and ROAS aren't adjusted.

## End the experiment early

1. From the navigation menu on the left, hover over **Campaigns** and select **Experiments**.

   Select the experiment name.

2. Select **End experiment now**.

> [!NOTE]
> The ended experiment remains available in the **Experiments** table for reference.

## After the experiment

If the Performance Max treatment shows a statistically significant improvement in the primary outcome aligned with your bid strategy, and the related efficiency metric doesn't worsen significantly, consider shifting budget from the control campaign to the Performance Max campaign.

If the results are inconclusive, avoid assuming the two campaigns perform the same.

## Experiment statuses

| Status | What it means |
| --- | --- |
| Scheduled | The experiment was created successfully, but its start date is in the future. |
| Active | The experiment is running. |
| Completed | The experiment is no longer running because it reached its end date or was ended early. |
