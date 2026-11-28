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

Standardisation is essential for Ridge, KNN, and LinearSVR because calendar, lagged-demand, weather, and operational variables have substantially different scales. It is fitted on training data only within each fold and is not required for tree-based methods.

Lasso and Elastic Net are not included in the shown model configuration. Lasso would add L1 regularisation and sparse feature selection, while Elastic Net would combine L1 and L2 penalties. Neither was evaluated, however, because the task prioritises a comparison of well-established model families using fixed screening configurations; the notebook also already compares Ridge for L2 regularisation and no regularised linear model for a sparse, feature-selecting alternative was pre-specified. A small common ridge penalty can be more stable for correlated lag and rolling-window variables, whereas Lasso and Elastic Net would introduce additional tuning parameters (`alpha` and, for Elastic Net, the L1 ratio). Thus, adding them here would have enlarged the hyperparameter-search scope and risked creating an unevaluated candidate rather than an interpretable fixed benchmark. They remain candidates for a subsequent tuned study, where feature selection, coefficient stability, and cross-validation of the penalty parameters can be assessed explicitly.

### 3.2 Hyperparameter choices

The implemented configurations are screening choices, not an extensive hyperparameter search: unregularised Linear Regression; Ridge with `alpha=1`; KNN with five neighbours; LinearSVR with `C=1`, `epsilon=0.1`, and `max_iter=10000`; a depth-5 decision tree; bagging with ten depth-5 trees; random forest with ten trees of depth 5; gradient boosting with ten estimators, learning rate 0.1, and depth 3; and XGBoost and LightGBM with ten estimators, learning rate 0.1, and depth 3. Ridge, KNN, and LinearSVR use standardisation fitted on each training fold only; tree-based methods do not require scaling. Lasso and Elastic Net appear in the design discussion but are not included in the shown model configuration. LinearSVR is a linear support-vector method, rather than a nonlinear-kernel SVR.

The notebook fits a separate regressor for each target and forecast horizon (1–24 hours). It uses expanding-window folds, aligns each training example with its future target at the selected horizon, and evaluates predictions by horizon. MASE is scaled using the training fold's mean absolute 24-hour seasonal difference. Preprocessing is intended to be fitted on training data only.

## 4. Predictive performance

The reported validation comparison gives the following best results by target. Error values are in kWh.

| Target | Best reported model | MAE | RMSE | MASE |
|---|---|---:|---:|---:|
| Nanhu | ETS | 31.722 | 41.416 | 0.765 |
| Network | ETS | 103.678 | 132.805 | 1.022 |
| Tongxiang | Random Forest | 64.771 | 84.385 | 0.938 |
| Xiuzhou | ETS | 54.260 | 70.655 | 1.019 |

ETS leads on all three reported metrics for Nanhu, Network, and Xiuzhou. For Network, Random Forest's reported MAE is nearly identical (103.690 kWh). Random Forest is the reported best model for Tongxiang; Bagging is reported to match its RMSE and MASE, and ETS has a higher Tongxiang MAE of 67.585 kWh. The notebook also identifies Gradient Boosting as a useful ensemble alternative and reports competitive SVR/Ridge results for Nanhu, but ETS remains the strongest overall model in the displayed comparison.

Among baselines, Seasonal Naive (24h) is strongest for Network, Tongxiang, and Xiuzhou; Seasonal Naive (168h) is strongest for Nanhu. The statistical-model results report that SARIMAX improves on the selected SARIMA configuration, but does not consistently outperform ETS or leading ML models. Adding historical weather and operational features does not produce consistent gains over calendar and demand features alone. MASE is below 1 for the leading Nanhu and Tongxiang models, but slightly above 1 for Network and Xiuzhou; this is a scaled-error comparison, not a guarantee of winning against a naive forecast on every individual day or horizon.

## 5. Strengths, limitations, and operational suitability

**Strengths.** The experiments compare several model families, represent daily and weekly recurrence, trend, and target-specific histories, and use chronological rather than random validation. Direct horizon-specific models can capture different relationships at different lead times. The results suggest that a single model need not be best everywhere: ETS is a strong general choice, while Random Forest is promising for Tongxiang.

**Limitations.** The ensemble configurations use only ten estimators and are not extensively tuned, so these results do not establish the best achievable performance for each family. Although the notebook defines a final test period, no final-test scores are presented in the supplied results. More importantly, the stated operational protocol is one forecast issued daily at 00:00, whereas the ML evaluation constructs examples on an hourly index and aligns targets at each horizon. The shown calendar features are indexed by the forecast origin; a strict day-ahead implementation must explicitly provide the known calendar features for each future target hour. The notebook's statistical, baseline, and ML comparisons also need identical forecast origins, horizons, and aggregation to support a definitive ranking.

For deployment, rebuild the evaluation with exactly one 00:00 origin per day; construct all 24 target-hour calendar features; anchor every historical feature at the previous day's 23:00 cutoff; and score ML, statistical, and baseline models on the same validation origins and untouched final-test days. Tune only within development folds and report horizon-wise accuracy, stability, and runtime. Until this like-for-like evaluation is completed, ETS is the most defensible general benchmark and Random Forest is a promising Tongxiang-specific candidate, not a confirmed operational winner.

## 6. Conclusion

The reported validation results show that ML models can be competitive, particularly for Tongxiang, but do not displace ETS as the best overall model. Calendar and lagged demand features provide the core representation; adding historical weather and session aggregates has no consistent demonstrated benefit. The results are exploratory because the reported ML evaluation does not fully establish the specified once-daily 24-hour issuance protocol or provide final-test performance. Operational selection should therefore follow a corrected, aligned evaluation before deployment.
