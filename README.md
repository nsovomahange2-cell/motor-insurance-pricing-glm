# Motor Insurance Pricing: Claims Frequency and Severity GLM

**Question:** Which policy characteristics drive motor claims, and what pure premium should each risk segment be charged?

**Notebook:** [Motor_Insurance_Pricing_Claims_Frequency_and_Severity_GLM.ipynb](Motor_Insurance_Pricing_Claims_Frequency_and_Severity_GLM.ipynb)

**Data:** freMTPL2 French motor third-party liability data (OpenML): 678,013 policies and 26,639 claim records. Amounts are in the dataset's currency units (France, presumably EUR).

## Method
- **Frequency:** Poisson GLM, log link, log(Exposure) offset, 80/20 train/test split.
- **Severity:** Gamma GLM, log link, average claim per policy weighted by number of claims. Claims capped at the 99.9th percentile (162,784). The simple model (BonusMalus only) beat the fuller model out of sample (gamma deviance 1.4532 vs 1.4605).
- **Pure premium** = predicted frequency x predicted severity, rebased by a factor fitted on training data (0.736) to offset claims that have no amount in the severity table.

## Results (test set)
- Predicted claims 7,189 vs actual 7,239 (within 1%); decile ratios between 0.93 and 1.11.
- Pure premium ranges from about 68 (lowest-risk decile) to about 379 (highest) per policy-year, a 5.6x spread. Actual losses range from about 54 to 378 per policy-year, and the top decile matches (379 vs 378).
- Strongest rating factor: BonusMalus (+25.9% claim frequency per 10 points). Vehicle age +5 years: -18.2%. Regular petrol vs diesel: +6.1%. Severity is barely explained by rating factors.

![Frequency model: actual vs predicted](chart1_frequency_deciles.png)

![Pure premium: actual vs predicted](chart2_pure_premium_deciles.png)

![Main rating factor effects](chart3_factor_effects.png)

## Limitations
- About a quarter of claim policies have no amount in the severity table, so actual losses are understated.
- Driver age is modelled linearly, but the true effect is more U-shaped.
- Pearson chi-square / degrees of freedom of about 2.5 suggests overdispersion.
- Middle deciles are noisy because large claims are rare and heavy-tailed.

## Next steps
- Non-linear age effects (splines or bands)
- overdispersion models
- a tail model for large claims
- feeding the pure premium into an ORSA capital model.
