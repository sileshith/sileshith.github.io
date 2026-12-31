---
title: CreditRisk Atlas case study
description: How population choice and model information affect credit risk analysis, using 2.26 million LendingClub loans, ten models and a selective-labels experiment.
---
How much can historical loan data really tell a lender? This project measures what ten models can do on later loans, then tests one of the hardest problems in credit scoring: lenders never see how rejected applicants would have repaid.

[Open the dashboards](https://public.tableau.com/app/profile/sileshi.hirpa1285/viz/CreditRiskAtlas/ArchiveOverview) or [view the code and evidence](https://github.com/sileshith/creditrisk-atlas-experiments).

## Main findings

- **Ranking:** on 211,405 later loans, an interpretable scorecard reached a ROC-AUC of 0.6249. Gradient boosting on the same features reached 0.6358, a modest gain for a less transparent model.
- **Probability:** the scorecard predicted an average charge-off rate of 12.04%, but 14.70% was observed. Useful ranking did not guarantee accurate probabilities.
- **Selective labels:** a common statistical correction improved probability error, but by far less than the practical threshold I set in advance.

## The data

The source is the public LendingClub archive: 2,260,668 accepted loans from 2007 to 2018. I narrowed it to 454,535 loans with 36-month terms that ended as fully paid or charged off, issued from January 2009 through June 2015.

Periods stay in time order. Models are developed on earlier loans and evaluated on loans issued from July 2014 through June 2015.

## The dashboards, in reading order

Each dashboard answers one question about a different, clearly stated population.

### 1. Archive Overview: what does the archive contain?

An unresolved or other status covers 40.49% of all records, so a simple charge-off rate across the full archive would mislead.

{{< dash src="img/archive_overview.png" alt="Archive Overview dashboard: 2,260,668 records, $34.02 billion listed principal, 40.49% unresolved share, with charts by year, term and loan amount." url="https://public.tableau.com/app/profile/sileshi.hirpa1285/viz/CreditRiskAtlas/ArchiveOverview" link="Open Archive Overview on Tableau Public" >}}

### 2. Portfolio Risk: where does historical risk differ?

Among 243,130 resolved loans issued through June 2014, 12.64% were charged off. Rates rise from 5.61% in LendingClub grade A to 29.37% in grade G, which has only 126 loans.

{{< dash src="img/portfolio_risk.png" alt="Portfolio Risk dashboard: 243,130 loans, 30,731 charge-offs, a 12.64% rate, a state map, and rates by grade, income and purpose." url="https://public.tableau.com/app/profile/sileshi.hirpa1285/viz/CreditRiskAtlas/PortfolioRisk" link="Open Portfolio Risk on Tableau Public" >}}

### 3. Model Validation: how well do the models perform on later loans?

At a threshold frozen before evaluation, the scorecard flags 9.75% of loans and captures 16.77% of charge-offs. One in four flagged loans (25.28%) was charged off.

{{< dash src="img/model_validation.png" alt="Model Validation dashboard for the interpretable scorecard: ROC-AUC 0.6249, mean predicted risk 12.04%, observed rate 14.70%, a ten-model benchmark and screening outcomes." url="https://public.tableau.com/app/profile/sileshi.hirpa1285/viz/CreditRiskAtlas/ModelValidation" link="Open Model Validation on Tableau Public" >}}

## The selective-labels experiment

I hid the outcomes of some accepted loans, as if a lender had rejected them, and compared four scorecards on those hidden loans. The hypotheses and the threshold for a meaningful improvement were fixed in advance.

- **Inverse probability weighting** lowered the Brier score, a measure of probability error, by 0.00004. The threshold for a practical improvement was 0.001.
- **Fuzzy augmentation**, another standard correction, did not deliver the improvement predicted for it.
- **A hard approval cutoff** left some borrowers with no observed outcomes at all. Weighting cannot recover what was never observed.

**My conclusion:** on this evidence alone, the added complexity of these corrections is difficult to justify.

## What this does not show

- It covers accepted, resolved loans. It does not measure the risk of genuinely rejected applicants.
- It is a historical study, not a production model, and it claims no savings or prevented losses.
- The date each feature and outcome became available is not fully verified.
- It is independent research, with no FICO affiliation or endorsement.

## What I would do next

I would test on later loans whose outcomes have had time to mature, and confirm which features were available at the time of each decision.

## Authorship

I set the research question and scope and am responsible for the assumptions and interpretation. ChatGPT and Claude assisted with implementation, testing, documentation, dashboard design and review. Dataset credit belongs to Nathan George and LendingClub.
