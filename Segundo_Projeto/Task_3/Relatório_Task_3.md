# Task 3 — Machine-Learning Forecasts of EV Charging Demand

## 1. Objective and forecasting protocol

This task evaluates machine-learning (ML) methods for forecasting hourly charging energy at the network level and for Nanhu, Tongxiang, and Xiuzhou. The operational protocol established in Task 1 issues a forecast at **00:00** for the next **24 hours**, using information available through **23:00 on the previous day**. Models are assessed using chronological expanding-window validation and MAE, RMSE, and MASE; lower values are better. The notebook reserves a later chronological period as a final test set, but the reported comparisons in this task are validation results, not final-test results.

## 2. Feature engineering

The feature design combines four information groups. Target-day observations and transaction outcomes are excluded because they are unavailable at forecast issuance and could cause leakage.

| Group | Features | Purpose |
|---|---|---|
| Calendar | Hour, weekday, weekend, day of month, month, quarter, cyclical hour and weekday sine/cosine, and linear time trend | Represents known daily and weekly recurrence, calendar effects, and longer-term growth. |
| Historical demand | Per-target lags of 1, 24, 48, 168, 336, and 672 hours; previous-day and previous-week totals; rolling mean, minimum, maximum, standard deviation, and zero-hour counts over 24, 168, and 672 hours | Captures recent level, same-hour daily and weekly patterns, longer-term behaviour, and variability. Features are intended to use only history ending at the issuance cutoff. |
| Historical weather | Previous-day mean/minimum/maximum temperature, mean humidity, and total precipitation | Adds context using completed-day observations only. No target-day observed weather is used; the notebook has no external weather-forecast source. |
| Historical operations | Lagged daily aggregates of full-charge, user-stop, abnormal, and fault indicators (counts and proportions) | Represents recent charging-session mix and operational conditions using completed sessions. |

The models use target-specific demand histories for the network and each district. The notebook compares feature sets with calendar and demand variables, then adds lagged weather and operational variables. This supports a test of whether contextual information adds value beyond historical demand and calendar patterns.

## 3. Algorithms and training strategy

The candidate algorithms cover linear regression, Ridge, K-nearest neighbours (KNN), LinearSVR, decision trees, bagging, random forests, gradient boosting, XGBoost, and LightGBM. 

### 3.1 Model-level choices

The following model-level choices justify their inclusion and the preprocessing or configuration used in this screening study.

| Model | Justification | Expected role / limitation |
|---|---|---|
| Linear Regression | Provides an interpretable, unregularised linear benchmark and tests whether calendar, lagged-demand, weather, and operational variables explain charging demand with a direct additive relationship. | May become unstable or overfit when correlated lag features are numerous; its coefficients are not a selection of the most useful predictors. |
| Ridge | Applies L2 regularisation to reduce variance and coefficient instability in a feature set containing correlated lags and rolling statistics. | Well suited to the correlated, high-dimensional representation, but reduces coefficient magnitude rather than performing feature selection. |
| KNN | Uses the shape of recent calendar and demand patterns to estimate demand from the most similar historical observations. | Captures local nonlinear patterns, but is sensitive to feature scale, irrelevant features, and the KNN curse of dimensionality; standardisation is required. |
| LinearSVR | Uses a regularised epsilon-insensitive margin to fit stable linear relationships while limiting sensitivity to a fixed amount of prediction error. | Offers a robust linear alternative to Ridge/linear regression, but requires scaling and has a higher training cost in large hourly feature matrices. |
| Decision tree | Models nonlinear thresholds and interactions without imposing a linear or additive structure. | Highly interpretable and flexible, but a depth-5 single tree can be unstable under small changes in the training data. |
| Bagging | Averages ten depth-5 trees trained on bootstrap samples to reduce the variance of individual trees. | Improves stability and nonlinear modelling, but offers less variance reduction and interpretability than a larger tuned ensemble. |
| Random forest | Combines bootstrap training with random feature selection across ten depth-5 trees to model nonlinearities and decorrelate tree predictions. | A strong nonlinear candidate that generally handles mixed-scale features without scaling, although ten trees may limit robustness. |
| Gradient boosting | Builds ten shallow trees sequentially, so each tree corrects the residual errors of the preceding ensemble. | Can capture interactions and often performs well with modest data, but is sensitive to learning rate and can overfit if not validated or tuned. |
| XGBoost | Provides a regularised, sequential tree-boosting implementation that can represent nonlinear interactions efficiently. | Useful for a controlled comparison with modern boosting, but the small ten-estimator configuration and depth limit may underfit. |
| LightGBM | Uses leaf-wise gradient boosting to construct nonlinear relationships efficiently for a large set of hourly observations and features. | Potentially efficient and expressive, but may require careful tuning and can become unstable on folds with limited or highly similar observations. |

Standardisation is essential for Ridge, KNN, and LinearSVR because calendar, lagged-demand, weather, and operational variables have substantially different scales. The scaler is fitted only on the training data in each fold. It is not required for the tree-based methods.

Lasso and Elastic Net are not included in the reported model configuration. Lasso uses L1 regularisation to promote sparse feature selection, whereas Elastic Net combines L1 and L2 regularisation. They were not evaluated because this task prioritises fixed screening configurations across well-established model families. Ridge already provides an L2 regularised linear alternative, but no sparse, feature-selecting alternative was pre-specified for this study.

A common small ridge penalty is stable for correlated lag and rolling-window variables. By contrast, Lasso and Elastic Net would require tuning additional parameters: `alpha` for both methods and the L1 ratio for Elastic Net. Including them would have expanded the hyperparameter-search scope and introduced unevaluated candidates rather than retaining a compact, interpretable benchmark. They remain suitable for a subsequent tuned study, where cross-validation can assess the penalty parameters, feature selection, and coefficient stability.

### 3.2 Hyperparameter choices

These configurations are screening choices rather than the result of an extensive hyperparameter search:

- **Linear and linear-like methods:** unregularised Linear Regression; Ridge with `alpha=1`; KNN with five neighbours; and LinearSVR with `C=1`, `epsilon=0.1`, and `max_iter=10000`. LinearSVR is a linear support-vector method, not a nonlinear-kernel SVR.
- **Tree-based methods:** a decision tree of depth 5; bagging with ten depth-5 trees; a random forest with ten depth-5 trees; and gradient boosting with ten estimators, a learning rate of 0.1, and depth 3.
- **Boosting methods:** XGBoost and LightGBM, each with ten estimators, a learning rate of 0.1, and depth 3.

Ridge, KNN, and LinearSVR require feature standardisation fitted only on the training data in each fold. The tree-based methods do not require scaling. Lasso and Elastic Net are discussed in the study design but are not included in the reported model configuration.

The notebook fits a separate regressor for each target and each forecast horizon from 1 to 24 hours. In each expanding-window fold, training examples are aligned with their future target at the selected horizon, and predictions are evaluated by horizon. MASE uses the training fold's mean absolute 24-hour seasonal difference. Preprocessing is fitted only on training data.

## 4. Predictive performance

The validation results below compare the best candidate in each family for every target. Error values are in kWh; lower values are better.

| Target | Family | Best model | MAE | RMSE | MASE |
|---|---|---|---:|---:|---:|
| Nanhu | Baseline | Seasonal Naive (168h) | 40.972 | 55.598 | 0.988 |
| Nanhu | ML | Support Vector Regression | 32.924 | 44.140 | 0.794 |
| Nanhu | Statistical | ETS | 31.722 | 41.416 | 0.765 |
| Network | Baseline | Seasonal Naive (24h) | 117.530 | 156.243 | 1.159 |
| Network | ML | Random Forest Regression | 103.690 | 136.388 | 1.022 |
| Network | Statistical | ETS | 103.678 | 132.805 | 1.022 |
| Tongxiang | Baseline | Seasonal Naive (24h) | 80.664 | 107.192 | 1.168 |
| Tongxiang | ML | Random Forest / Bagging Regression (tie) | 64.771 | 84.385 | 0.938 |
| Tongxiang | Statistical | ETS | 67.585 | 86.531 | 0.978 |
| Xiuzhou | Baseline | Seasonal Naive (24h) | 68.982 | 91.266 | 1.297 |
| Xiuzhou | ML | Random Forest Regression | 55.520 | 74.640 | 1.044 |
| Xiuzhou | Statistical | ETS | 54.260 | 70.655 | 1.019 |

### 4.1. Multi-Step Forecasting Evaluation Performance

For each target, will be used the best model to evaluate the performance of multi-step forecasting. The evaluation will be based on the MAE, RMSE, and MASE metrics for each forecast horizon from 1 to 24 hours. The results will be presented in plots for each evaluation metric to visualize the performance of the best model across different forecast horizons. This will help to understand how the model's accuracy changes as the forecast horizon increases and identify any patterns or trends in the forecasting performance:

- **Nanhu:**

![Nanhu Multi-Step Forecasting Evaluation](./img/nanhu_ml_performance_forecast_horizons.png)

- **Network:**

![Network Multi-Step Forecasting Evaluation](./img/network_multistep_forecasting_evaluation.png)

- **Tongxiang:**

![Tongxiang Multi-Step Forecasting Evaluation](./img/tongxiang_multistep_forecasting_evaluation.png)

- **Xiuzhou:**

![Xiuzhou Multi-Step Forecasting Evaluation](./img/xiuzhou_multistep_forecasting_evaluation.png)

Errors fluctuate across forecast horizons rather than increasing steadily from hour 1 to hour 24. Across the plots, lower MAE generally coincides with lower RMSE and MASE, so the main model rankings are reasonably consistent across metrics. Patterns differ by target:

- **Nanhu:** Support Vector Regression has the lowest errors at most horizons and is comparatively stable. The decision tree is notably more variable and less accurate. This supports SVR as the leading ML model for Nanhu.
- **Network:** Random Forest and Bagging are clearly the strongest ML models across the horizons, with nearly overlapping curves. Decision Tree performs better than most remaining candidates; linear and boosting models have much larger errors.
- **Tongxiang:** Random Forest and Bagging have the lowest and most closely matched errors across nearly all horizons. Decision Tree is the next competitive option, while linear and boosting models are generally less accurate.
- **Xiuzhou:** Random Forest and Bagging lead across the horizons, with Decision Tree generally behind them. SVR and KNN are intermediate, while linear and boosting models produce higher errors.

Overall, the best ML choice is target-dependent: SVR for Nanhu and the tree ensembles for Network, Tongxiang, and Xiuzhou. These are validation curves, not final-test results, and their hourly-horizon evaluation does not by itself verify the specified once-daily 00:00 forecast protocol.

### 4.1 Overall comparison

- **ETS** achieved the lowest MAE and RMSE for **Nanhu, Network, and Xiuzhou**.
- **Random Forest and Bagging** achieved the lowest MAE for **Tongxiang**, with identical validation scores.
- **Nanhu and Xiuzhou:** ETS also achieved the lowest MASE.
- **Network:** ETS and Random Forest tied at MASE **1.022** to the reported precision. Their MAE values are also effectively equal: ETS **103.678** kWh versus Random Forest **103.690** kWh, a difference of only **0.012 kWh**.
- **Tongxiang:** Random Forest and Bagging outperformed ETS across all three metrics:
  - Random Forest/Bagging — MAE **64.771**, RMSE **84.385**, MASE **0.938**
  - ETS — MAE **67.585**, RMSE **86.531**, MASE **0.978**

Overall, ETS is the strongest statistical choice and the best-performing model on **three of four targets**. Random Forest is the best ML candidate and the only ML model that outperformed ETS on a target.

### 4.2 Improvement over baselines

The best ML model reduced MAE relative to the best baseline as follows:

| Target | Baseline MAE | Best ML MAE | MAE reduction |
|---|---:|---:|---:|
| Nanhu | 40.972 | 32.924 (SVR) | 19.6% |
| Network | 117.530 | 103.690 (Random Forest) | 11.8% |
| Tongxiang | 80.664 | 64.771 (Random Forest/Bagging) | 19.7% |
| Xiuzhou | 68.982 | 55.520 (Random Forest) | 19.5% |

ETS also outperformed the best baseline for every target. Thus, ML consistently provides an improvement over the seasonal-naive benchmark, although the degree of improvement varies by target.

### 4.3 ML rankings by target

The following rankings are based on **MAE**; RMSE and MASE generally lead to the same or a closely related ordering.

- **Nanhu:** SVR 32.924; Ridge 33.620; Linear Regression 33.757; Bagging 33.855; Random Forest 33.858; KNN 34.505; LightGBM 34.680; Gradient Boosting 34.689; XGBoost 34.739; Decision Tree 35.549.
  - All ML models outperformed the best baseline (MAE 40.972).
  - None outperformed ETS (MAE 31.722).

- **Network:** Random Forest 103.690; Bagging 103.694; Decision Tree 109.022; KNN 120.517; SVR 132.311; Ridge 137.693; Linear Regression 138.367; Gradient Boosting 140.142; XGBoost 140.436; LightGBM 140.471.
  - The top three ML models outperformed the best baseline (MAE 117.530).
  - ETS (MAE 103.678) narrowly outperformed every ML model.

- **Tongxiang:** Random Forest 64.771; Bagging 64.771; Decision Tree 66.057; KNN 78.535; LightGBM 82.784; Gradient Boosting 82.847; XGBoost 82.865; SVR 83.996; Ridge 87.671; Linear Regression 87.945.
  - The first four ML models outperformed the best baseline (MAE 80.664).
  - The Random Forest/Bagging tie also outperformed ETS (MAE 67.585).

- **Xiuzhou:** Random Forest 55.520; Bagging 55.570; Decision Tree 57.165; KNN 60.477; SVR 63.182; Ridge 64.760; Linear Regression 65.090; Gradient Boosting 67.891; LightGBM 67.968; XGBoost 68.113.
  - The top four ML models outperformed the best baseline (MAE 68.982).
  - ETS (MAE 54.260) outperformed every ML candidate.

**Summary:** ETS was the best overall model on three of four targets, while Random Forest was the strongest ML candidate and the only ML model to outperform ETS, specifically for Tongxiang. The best ML model improved on the best baseline for every target, but no ML model outperformed ETS for Nanhu, Network, or Xiuzhou. These are validation scores; final-test performance is not presented.

### 4.4 Feature ablation study

The validation results below compare the performance of the two best models for each target with three predictor sets:

- **Calendar + Demand:** the core representation of known calendar effects and lagged demand.
- **Calendar + Demand + Weather:** adds lagged weather variables to the core representation.
- **Calendar + Demand + Weather + Operational:** adds lagged operational variables to the core representation.

The results show the effect of adding weather and operational variables to the core representation. The MAE change is relative to the Calendar + Demand predictor set.

| Target | Model | Predictor set | MAE | RMSE | MASE | MAE change vs. Calendar + Demand |
|---|---|---|---:|---:|---:|---:|
| Nanhu | Support Vector Regression | Calendar + Demand | 32.948 | 44.471 | 0.795 | — |
| Nanhu | Support Vector Regression | Calendar + Demand + Weather | 32.925 | 44.252 | 0.794 | -0.023 (-0.07%) |
| Nanhu | Support Vector Regression | Calendar + Demand + Weather + Operational | 32.925 | 44.141 | 0.794 | -0.023 (-0.07%) |
| Nanhu | Ridge Regression | Calendar + Demand | 33.495 | 43.852 | 0.808 | — |
| Nanhu | Ridge Regression | Calendar + Demand + Weather | 33.573 | 43.861 | 0.810 | +0.078 (+0.23%) |
| Nanhu | Ridge Regression | Calendar + Demand + Weather + Operational | 33.620 | 43.811 | 0.811 | +0.125 (+0.37%) |
| Network | Random Forest | Calendar + Demand | 103.811 | 136.477 | 1.024 | — |
| Network | Random Forest | Calendar + Demand + Weather | 103.858 | 136.539 | 1.024 | +0.047 (+0.05%) |
| Network | Random Forest | Calendar + Demand + Weather + Operational | 103.690 | 136.388 | 1.022 | -0.121 (-0.12%) |
| Network | Gradient Boosting | Calendar + Demand | 140.160 | 176.185 | 1.381 | — |
| Network | Gradient Boosting | Calendar + Demand + Weather | 140.162 | 176.189 | 1.381 | +0.002 (+0.00%) |
| Network | Gradient Boosting | Calendar + Demand + Weather + Operational | 140.142 | 176.174 | 1.381 | -0.018 (-0.01%) |
| Tongxiang | Random Forest | Calendar + Demand | 64.783 | 84.429 | 0.938 | — |
| Tongxiang | Random Forest | Calendar + Demand + Weather | 64.780 | 84.404 | 0.938 | -0.003 (-0.00%) |
| Tongxiang | Random Forest | Calendar + Demand + Weather + Operational | 64.771 | 84.385 | 0.938 | -0.012 (-0.02%) |
| Tongxiang | Gradient Boosting | Calendar + Demand | 82.855 | 104.125 | 1.199 | — |
| Tongxiang | Gradient Boosting | Calendar + Demand + Weather | 82.852 | 104.121 | 1.199 | -0.003 (-0.00%) |
| Tongxiang | Gradient Boosting | Calendar + Demand + Weather + Operational | 82.847 | 104.115 | 1.199 | -0.008 (-0.01%) |
| Xiuzhou | Random Forest | Calendar + Demand | 55.536 | 74.634 | 1.044 | — |
| Xiuzhou | Random Forest | Calendar + Demand + Weather | 55.532 | 74.641 | 1.044 | -0.004 (-0.01%) |
| Xiuzhou | Random Forest | Calendar + Demand + Weather + Operational | 55.520 | 74.640 | 1.044 | -0.016 (-0.03%) |
| Xiuzhou | Gradient Boosting | Calendar + Demand | 67.891 | 90.236 | 1.275 | — |
| Xiuzhou | Gradient Boosting | Calendar + Demand + Weather | 67.893 | 90.240 | 1.275 | +0.002 (+0.00%) |
| Xiuzhou | Gradient Boosting | Calendar + Demand + Weather + Operational | 67.891 | 90.240 | 1.275 | 0.000 (0.00%) |

**Analysis:** Differences between predictor sets are minimal.

- For Nanhu, adding historical weather slightly improves the SVR's MAE; adding operational variables makes no further difference. Ridge Regression's MAE increases slightly as contextual variables are added.
- For Network, Tongxiang, and Xiuzhou, Random Forest achieves its lowest MAE with the full predictor set, but the gains are under 0.12 kWh. Gradient Boosting is largely unaffected across these targets.
- Overall, calendar and demand features are sufficient for most models. Historical weather and operational variables provide little consistent or practically meaningful predictive value.

## 5. Strengths, limitations, and operational suitability

### 5.1 Strengths

- Compares several model families.
- Captures daily and weekly patterns, long-term trends, and target-specific demand histories.
- Uses chronological, rather than random, validation.
- Trains separate models for each forecast horizon, allowing performance to vary by lead time.
- Suggests that model selection may be target-specific: ETS is a strong general choice, whereas Random Forest is promising for Tongxiang.

### 5.2 Limitations

- The ensemble methods use only ten estimators and are not extensively tuned. Therefore, the results do not identify the best achievable performance for each model family.
- Although the notebook defines a final-test period, no final-test scores are reported.
- The stated operational protocol issues one forecast per day at 00:00, but the ML evaluation instead uses hourly examples and aligns targets by forecast horizon.
- The calendar features appear to be indexed by the forecast origin. A strict day-ahead implementation must instead provide the known calendar features for all 24 future target hours.
- The baseline, statistical, and ML comparisons do not yet use fully identical forecast origins, horizons, and aggregation methods, so they do not support a definitive ranking.

### 5.3 Requirements for deployment

Before deployment, the evaluation should:

1. Issue one forecast at 00:00 on each forecast day.
2. Include the calendar features for all 24 future target hours.
3. Anchor every historical feature to the previous day's 23:00 cutoff.
4. Evaluate all model families using the same validation origins and aggregation method.
5. Keep the final-test days untouched until the final evaluation.
6. Perform tuning only within the development folds.
7. Report horizon-wise accuracy, stability, and runtime.

Until a like-for-like evaluation is completed, ETS remains the most defensible general benchmark. Random Forest is a promising candidate for Tongxiang, but it is not yet a confirmed operational winner.

## 6. Conclusion

The reported validation results show that ML models can be competitive, particularly for Tongxiang, but do not displace ETS as the best overall model. Calendar and lagged demand features provide the core representation; adding historical weather and session aggregates has no consistent demonstrated benefit. The results are exploratory because the reported ML evaluation does not fully establish the specified once-daily 24-hour issuance protocol or provide final-test performance. Operational selection should therefore follow a corrected, aligned evaluation before deployment.
