# uplift-modeling-retail-promotions
Causal/uplift modeling for retail promotion targeting (Qini/AUUC evaluation, profit-based targeting policy)

# Uplift Modeling for Retail Promotions

Which customers should receive a promotional e-mail? This project estimates **individual-level causal effects** of an e-mail campaign (uplift) and evaluates, with attention to statistical noise, whether targeting by predicted uplift beats e-mailing everyone. It is the second project in a series on data-driven retail decisions; the first is [decision-focused-inventory-forecasting](https://github.com/hashimz/decision-focused-inventory-forecasting).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hashimz/uplift-modeling-retail-promotions/blob/main/notebooks/01_uplift_modeling_hillstrom.ipynb)

## Data

The Hillstrom e-mail marketing experiment (loaded with `scikit-uplift`): 64,000 retail customers randomly assigned to a men's e-mail, a women's e-mail, or no e-mail. Outcomes are site visit, conversion and spend. This analysis uses the **men's e-mail vs. control** comparison (42,613 customers). Randomization was checked: the largest standardized mean difference across covariates is 0.016.

## Methods

- Models (LightGBM): S-learner, T-learner, class-transformation model, X-learner
- Evaluation: Qini curves, Qini AUC, uplift@30%
- Noise control: compared against 200 random rankings, 5-fold cross-fitting (out-of-fold predictions for every customer), bootstrap confidence intervals, repeated runs with 5 different seeds
- Decision analysis: profit-based targeting policy under an assumed margin and per-e-mail cost, with the targeting depth chosen on one half of the customers and profit measured on the other half

## Main results

1. The average effect is large: the men's e-mail raises the visit rate from 10.6% to 18.3% and average spend from $0.65 to $1.42 per customer.
2. Heterogeneity is mild. On a single 30% test set (12.8k rows), neither the S-learner nor the T-learner could be told apart from random ranking, because the evaluation was too noisy.
3. With cross-fitted predictions on all 42.6k customers, the S-learner is the best ranker (Qini AUC 0.0150, above 98% of random rankings). The T-learner (0.0074) and X-learner (0.0048) are weaker, and the class-transformation model (-0.0014) does not beat random.
4. Targeting the top 10 to 20% by predicted visit uplift gave a positive spend gain over e-mailing everyone in all 5 of 5 seeds for both the S- and X-learners. The size of the gain is uncertain: in one bootstrap analysis the X-learner's 95% interval at the top 10% was about $0.04 to $2.31 per targeted customer, and the S-learner's interval included zero.
5. Profit policy (assumed 30% margin, held-out evaluation): when e-mails are cheap ($0.10), e-mailing everyone is best. Targeting only helps as the per-e-mail cost approaches the average margin. At $0.30 per e-mail, the X-learner policy earned about $15.8 per 1,000 customers, against about -$72.4 for e-mailing everyone, though this is within about half a standard deviation of e-mailing nobody (0) across splits.

Table: held-out profit per 1,000 customers (assumed 30% margin)

| Cost per e-mail | E-mail all | Random | S-learner | X-learner |
|---|---|---|---|---|
| $0.10 | 127.6 | 125.0 | 120.1 | 120.6 |
| $0.20 | 27.6 | -2.5 | -2.5 | 20.6 |
| $0.30 | -72.4 | -25.4 | -15.2 | 15.8 |

## Takeaways

- Uplift targeting adds little when the average effect is large and fairly uniform and the cost per contact is low.
- Single train/test splits are too noisy to compare uplift models on a dataset of this size. Cross-fitting and a random-ranking noise floor changed the conclusions.
- Choosing a targeting depth and measuring profit on the same customers overstates the benefit; held-out policy evaluation is needed.
- The S-learner ranked customers best, but the X-learner made the best targeting policy at high cost. Ranking quality and policy value are not the same thing.

## Limitations

- One dataset, one arm (the women's e-mail arm is not analyzed yet).
- Models were trained on visit outcomes, while profit depends on spend, which is very skewed.
- The 30% margin and per-e-mail costs are assumptions, not data.
- Repeated cross-fitting and the 100 random splits reuse the same customers, so they show sensitivity to model training and splits, not full sampling uncertainty.

## Repository structure

- `notebooks/01_uplift_modeling_hillstrom.ipynb`: the full analysis, with a text cell above every code cell describing what it does.

## Reproduce

Click the Colab badge above and run the notebook top to bottom (it installs `scikit-uplift` in the first cell). No Kaggle account is needed; the dataset is downloaded by `scikit-uplift`.

## Possible extensions

- Analyze the women's e-mail arm and compare the two treatments
- Test on a larger dataset (for example the Criteo uplift dataset)
- Train spend-based models, and use multi-treatment uplift methods

## License

This project is released under the MIT License (see the LICENSE file).
