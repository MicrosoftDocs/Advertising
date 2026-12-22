---
title: "Optimization experiments best practices and FAQs"
ms.topic: "article"
ms.service: "msa-help"
ms.subservice: "msa-campaigns-bidding"
source_topic: "hlp_BA_CONC_Experiments_BestPractices"
description: "Use these recommendations to design an Optimization experiment, protect the validity of the comparison, and interpret results."
author: "rgaritta"
ms.author: "v-garittar"
ms.date: "12/18/2026"
ROBOTS: NOINDEX, NOFOLLOW
---

# Optimization experiments best practices and FAQs

Use these recommendations to design an Optimization experiment, protect the validity of the comparison, and interpret results. For instructions on creating and managing experiments, see [Create and manage an Optimization experiment](<hlp_BA_CONC_Experiments_About.md>).

> [!NOTE]
> Optimization experiments are generally available for Search, Shopping, Audience, and Performance Max campaigns.

## Plan a focused test

Start with a decision the Optimization experiment can answer. Define the change, expected outcome, primary success metric, and related efficiency metric before you launch the experiment.

- Test one variable at a time.

- Define what result would be meaningful enough to change your campaign strategy.

**Example**

If I change this campaign from manual bidding to target CPA, conversions will increase while maintaining CPA.

Other suitable tests include:

- Audience or targeting strategy.

- Creative or ad copy.

- Bidding strategy or target.

- Feed, asset, or other supported campaign setting.

## Choose a suitable control campaign

Choose the control campaign carefully before creating the experiment. After you select **Create**, you can't replace the control campaign or the generated treatment campaign.

- Use an active campaign with stable recent delivery and performance.

- Confirm that conversion tracking and offline conversion imports, if used, are working correctly.

- Avoid campaigns that have recently undergone significant campaign or conversion-tracking changes.

- Use campaigns with enough activity to support a meaningful comparison.

## Protect the comparison

- Use a 50/50 split so the control and treatment campaigns receive equal budget and eligible traffic.

- Allow two to four weeks for treatment-campaign ramp-up, followed by two to four weeks of results measurement.

- Avoid making material changes to the control or treatment campaign while the experiment is running.

- Avoid running multiple experiments at the same time if their campaigns target overlapping audiences. Concurrent experiments can affect delivery and performance, making it difficult to isolate the impact of each experiment.

## Monitor the experiment

- Confirm that both the control and treatment campaigns continue serving and recording conversions.

- Monitor spend, eligible traffic, conversion tracking, and the metrics selected for the test.

- Investigate any significant delivery, configuration, or tracking issues before interpreting results.

## Interpret results

Consider lift, confidence intervals, efficiency metrics, and business value together. We recommend using 95% confidence as the default confidence level.

A statistically significant result isn't automatically valuable, and an inconclusive result doesn't prove that the control and treatment campaigns perform the same.

## Frequently asked questions

## How long should an experiment run?

Plan for a total duration of four to eight weeks, typically two to four weeks for treatment-campaign ramp-up followed by two to four weeks of results measurement. Lower-volume campaigns and smaller expected effects may require additional time.

## What if my campaign has low volume?

Low-volume campaigns may require a longer measurement period and can still produce inconclusive results. Don't lower the confidence threshold or end the experiment early solely to force a winner.

## What does an inconclusive result mean?

An inconclusive result means the experiment didn't estimate the treatment effect precisely enough to identify a statistically reliable difference at the selected confidence level. It doesn't mean the campaigns are proven to perform the same.

## Can I change the control or treatment campaign after creating the experiment?

No. After you select **Create**, you can't replace the control campaign or the generated treatment campaign. To use different campaigns, create a new experiment.

## Why do I see traffic-allocation options?

Traffic-allocation options are available only for search Optimization experiments and are maintained for legacy Search testing scenarios.

- Use **Cookie-based** allocation for conversion, automated bidding, creative, and other customer-level tests.

- Use **Search-based** allocation only for query-level or auction-level tests.

You can't change the traffic-allocation method after the experiment starts.

## Why are treatment values adjusted when I use an unequal traffic split?

If you use a split other than 50/50, the **Experiment Results** page scales treatment values for **Cost**, **Impressions**, **Clicks**, **Conversions**, and **Conversion value** to the control traffic share. Control values, CPA, and ROAS aren't adjusted.
