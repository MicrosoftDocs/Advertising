---
title: "Best practices and FAQs for Performance Max Upgrade and Uplift experiments"
ms.topic: "article"
ms.service: "msa-help"
source_topic: "hlp_BA_CONC_Experiments_PerformanceMaxBestPractices"
description: "Use these recommendations to prepare, monitor, and interpret Performance Max Upgrade and Uplift experiments."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Best practices and FAQs for Performance Max Upgrade and Uplift experiments

For setup instructions and guidance on reviewing results, see [Create and evaluate a Performance Max Upgrade experiment](<hlp_BA_CONC_Experiments_Upgrade.md>) or [Create and evaluate a Performance Max Uplift experiment](<hlp_BA_CONC_Experiments_Uplift.md>).

- **A Performance Max Upgrade experiment** compares an existing non-Performance Max campaign with a Performance Max campaign. Use it to determine whether moving budget from the existing campaign to Performance Max could improve results before you make the change.

- **A Performance Max Uplift experiment** measures the incremental impact of adding Performance Max alongside existing campaigns. Use it to estimate the additional conversions or conversion value that Performance Max generates beyond your current campaign setup.

> [!NOTE]
> Performance Max Upgrade experiments currently have limited availability. If you're interested in learning more, contact your account manager or [Support](<https://go.microsoft.com/fwlink/?LinkId=398371>).

## Prepare participating Performance Max and non-Performance Max campaigns

- Use active campaigns with working conversion tracking (either UET or offline conversions).

- Confirm that required feeds, assets, and asset groups are complete and approved.

- Campaigns that use shared budgets or lifetime budgets aren't eligible.

- Use campaigns with stable recent delivery and performance. Review at least the previous 7 to 14 days for significant changes in spend, conversions, CPA, conversion value, or ROAS.

- Avoid starting an experiment immediately after a major campaign, budget, bidding, or conversion-tracking change.

If a participating campaign is new or has been significantly reactivated, allow it to establish stable delivery before starting the experiment.

## Choose suitable Performance Max and non-Performance Max campaigns

Participating campaigns should represent a fair comparison or a realistic additive scenario. Consider:

- Audience and targeting overlap

- Conversion goals and optimization objectives

- Landing pages, products, and customer intent

- Bidding strategies and target KPIs

- Recent spend and conversion activity

## Upgrade-specific selection

Choose one Search, Shopping, or Audience campaign as the control and one Performance Max campaign as the treatment. Both campaigns should pursue similar business outcomes. For example, compare target CPA campaigns with similar target CPA objectives or target ROAS campaigns with similar target ROAS objectives.

## Uplift-specific selection

Choose Search, Shopping, or Audience campaigns that represent the existing coverage alongside which Performance Max will run. The comparable campaigns should overlap meaningfully with the Performance Max campaign so the experiment can measure the additional value of adding Performance Max.

## Check conversion volume and experiment power

Experiments need enough conversion activity to detect meaningful differences. For both Upgrade and Uplift experiments, use recent conversion volume as a proxy for experiment power. The control campaign or comparable campaign set should have at least 100 conversions during the previous seven days, and 200 or more is preferred. Lower-volume experiments may require more time and may remain inconclusive.

> [!NOTE]
> Conversion-volume guidance is diagnostic. It isn't an eligibility requirement, and falling below it doesn't automatically invalidate an experiment.

## Prepare budgets

## Upgrade experiments

Use a 50/50 experiment split by default. Keep the control and treatment campaign budgets proportional to the selected split so both campaigns can serve their assigned traffic. See [Create and evaluate a Performance Max Upgrade experiment](<hlp_BA_CONC_Experiments_Upgrade.md>) for guidance on adjusting budgets.

## Uplift experiments

Uplift experiments use a fixed 50/50 user split. Ensure that the Performance Max campaign and comparable campaigns have enough budget to serve the traffic for which they remain eligible.

As a prelaunch readiness check, compare recent Performance Max spend with recent control-campaign spend for Upgrade experiments, or recent comparable-campaign spend for Uplift experiments. A spend ratio between 0.5x and 2.0x suggests that the campaigns have recently operated at a broadly comparable scale.

> [!NOTE]
> Participating-spend guidance is diagnostic. It isn't an eligibility requirement, and falling outside this range doesn't automatically invalidate an experiment.

## Monitor the experiment

- Exclude the first week from the results period. The displayed results and the **Leading** or **Winner** label update when you change the selected date range or confidence level.

- Continue monitoring throughout the recommended eight-week experiment.

- Confirm that participating campaigns continue serving and recording conversions.

- Monitor spend, conversions, conversion value, CPA, and ROAS.

- Investigate significant delivery, tracking, configuration, or budget changes before interpreting results.

## Monitor delivery and spend

Compare total treatment-arm spend with total control-arm spend as a delivery diagnostic. Use these investigation guidelines:

| Experiment type | Treatment-to-control spend ratio |
| --- | --- |
| Upgrade | 0.5x-2.0x |
| Uplift | Below 3.0x |

A ratio outside these ranges should prompt investigation, but it doesn't automatically invalidate the experiment. Consider additional spend alongside incremental conversions, conversion value, CPA, or ROAS. Investigate unexpected underdelivery or abrupt spend changes before interpreting results.

## Interpret results

Evaluate the primary outcome that aligns with the Performance Max treatment campaign's bid strategy:

- Use **Conversions** for Maximize Conversions.

- Use **Conversion value** for Maximize Conversion Value or target ROAS.

A statistically significant positive lift in the primary outcome supports choosing the Performance Max treatment as part of your business decision. Review CPA or ROAS as a secondary efficiency metric. The current **Leading** or **Winner** label is a separate Conversions-based UI summary.

We recommend using 95% confidence. Also consider the size of the lift, its confidence interval, efficiency, and business value. An inconclusive result doesn't prove that Performance Max and the control perform the same, or that Performance Max generated no incremental value.

## Respond to experiment issues

- If a campaign isn't serving, check campaign status, budget, bidding, assets, feeds, targeting, and conversion tracking.

- If spend differs significantly, check budgets, bidding, campaign settings, and serving constraints. Unequal spend doesn't invalidate the experiment, but assess whether the additional volume reflects genuine lift or a delivery or configuration issue. Evaluate volume alongside CPA or ROAS.

- If an issue affects the valid results period, correct it and collect additional stable results before making a decision.

- If results remain inconclusive, consider extending the experiment instead of lowering the confidence level solely to produce a winner.

## Frequently asked questions

## How long should the experiment run?

The technical minimum is two weeks, but we recommend running the experiment for eight weeks. Exclude the first week from the results period.

## Why should I exclude the first week?

Campaign delivery and budgets may need time to adjust after launch. Excluding the first week helps reduce the influence of this initial transition period on the results.

## What determines the Leading or Winner label?

The current label compares aggregate Conversions for the treatment and control groups over the selected results period and confidence level. It doesn't account for the treatment campaign's bid strategy or efficiency metrics. Use the bid-strategy-aligned primary outcome and related efficiency metric when making your business decision.

## What does an inconclusive result mean?

It means the experiment didn't estimate the treatment effect precisely enough to establish a statistically significant difference at the selected confidence level. It doesn't mean the control and treatment performed the same.

## Why are treatment values adjusted when I use an unequal traffic split for a Performance Max Upgrade experiment?

If you use a split other than 50/50 for a Performance Max Upgrade experiment, the **Experiment Results** page scales treatment values for **Cost**, **Conversions**, and **Conversion value** to the control traffic share. Control values, CPA, and ROAS aren't adjusted.
