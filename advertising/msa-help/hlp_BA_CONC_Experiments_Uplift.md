---
title: "Create and evaluate a Performance Max Uplift experiment"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_Experiments_Uplift"
description: "A Performance Max Uplift experiment measures the incremental impact of adding Performance Max alongside your existing campaigns."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Create and evaluate a Performance Max Uplift experiment

Use a Performance Max Uplift experiment to estimate the additional conversions or conversion value that Performance Max generates beyond your current campaign setup.

The control group can receive ads from comparable non-Performance Max campaigns. The treatment group can receive ads from those same campaigns plus the Performance Max campaign. Microsoft Advertising uses a fixed 50/50 user split to measure the additional results generated when Performance Max is added.

> [!NOTE]
> Performance Max Uplift experiments are generally available. Comparable campaigns can be Search, Shopping, or Audience campaigns.

## When to use an Uplift experiment

Use an Uplift experiment to help answer questions such as:

- What additional results can Performance Max generate?

- Should I run Performance Max alongside my existing campaigns?

- Do the additional conversions or conversion value justify the increased cost?

## Choose participating campaigns

- Choose one eligible Performance Max campaign as the treatment.

- Choose eligible Search, Shopping, or Audience campaigns that provide comparable coverage.

- Confirm that all participating campaigns belong to the same account.

> [!NOTE]
> Campaigns that use shared budgets or lifetime budgets aren't eligible.

Before you create the experiment, review the guidance on campaign readiness, comparability, conversion volume, budget, and statistical power in [Best practices and FAQs for Performance Max Upgrade and Uplift experiments](<hlp_BA_CONC_Experiments_PerformanceMaxBestPractices.md>).

## Create your experiment

1. From **Campaigns**, select **Experiments**, and then select **Create**.

2. Under **Choose your experiment type**, select **Performance Max uplift**, and then select **Next**.

3. Under **Performance Max treatment campaign**, select **Choose Performance Max campaign**. Choose the Performance Max campaign you want to test, and then select **Add**.

4. Under **Comparable campaigns**, select **Choose comparable campaigns**. Choose the non-Performance Max campaigns, and then select **Add**.

5. Choose the experiment start and end dates. An experiment must run for at least two weeks, but we recommend running it for eight weeks. The experiment uses a fixed 50/50 user split, so you can't adjust the split.

6. Enter an experiment name, review the settings, and then select **Create**.

> [!NOTE]
> After the experiment starts, you can't change the Performance Max treatment campaign, comparable campaigns, or start date.

## Edit experiment details

| Experiment stage | Details you can edit |
| --- | --- |
| Before the experiment starts | Performance Max treatment and comparable campaigns, start date, end date, and experiment name |
| After the experiment starts | End date and experiment name |
| After the experiment ends | Experiment name |

## Review and interpret results

1. From **Campaigns**, select **Experiments**, and then select the experiment name.

2. Use the date range selector to exclude the first week of the experiment from the results period.

3. Review the scorecard, **Leading** or **Winner** label, lift, confidence interval, **Performance comparison**, and **Key metric comparison**.

4. See [Best practices and FAQs for Performance Max Upgrade and Uplift experiments](<hlp_BA_CONC_Experiments_PerformanceMaxBestPractices.md>) for guidance on selecting the primary outcome, interpreting the **Leading** or **Winner** label, and evaluating statistical and business significance.

Use the confidence level selector to view results at 80%, 85%, 90%, or 95% confidence. We recommend using 95% confidence because it provides the strongest statistical confidence. Lower confidence levels can provide directional insights, but the results are less certain.

## End the experiment early

1. From **Campaigns**, select **Experiments**, and then select the experiment name.

2. Select **End experiment now**.

> [!NOTE]
> The ended experiment remains available in the **Experiments** table for reference.

## After the experiment

If the treatment shows a statistically significant improvement in the primary outcome aligned with your bid strategy, and the related efficiency metric doesn't worsen significantly, consider continuing to run Performance Max alongside your non-Performance Max campaigns.

You may also want to increase the Performance Max budget after the experiment because the campaign becomes eligible for additional traffic.

## Experiment statuses

| Status | What it means |
| --- | --- |
| Scheduled | The experiment was created successfully, but its start date is in the future. |
| Active | The experiment is running. |
| Completed | The experiment is no longer running because it reached its end date or was ended early. |
