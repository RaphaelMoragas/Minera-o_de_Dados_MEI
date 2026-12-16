# Project 2 — Day-Ahead Forecasting of EV Charging Demand

## Index

1. [Introduction](#1-introduction)
2. [Project Objective](#2-project-objective)
3. [Task 1 — Time-Series Construction and Forecasting Protocol](#3-task-1--time-series-construction-and-forecasting-protocol)
4. [Task 2 — Statistical Forecasting Models](#4-task-2--statistical-forecasting-models)
5. [Task 3 — Machine-Learning Models](#5-task-3--machine-learning-models)
6. [Task 4 — Recurrent Neural Networks](#6-task-4--recurrent-neural-networks)
7. [Task 5 — Optimisation and Final Evaluation](#7-task-5--optimisation-and-final-evaluation)
8. [Global Analysis](#8-global-analysis)
9. [Operational Recommendations](#9-operational-recommendations)
10. [Methodological Limitations](#10-methodological-limitations)
11. [Conclusion](#11-conclusion)
12. [Artificial Intelligence Declaration](#12-artificial-intelligence-declaration)
13. [Reference](#13-reference)

---

# 1. Introduction

This report presents the complete development of Project 2 about day-ahead forecasting of electric-vehicle charging demand. The study uses the number of charging sessions starting in each hour for the complete network and for three districts: Nanhu, Tongxiang and Xiuzhou.

The operational objective is to issue a 24-hour forecast at 00:00. Each forecast represents the expected number of charging sessions for every hour of the following day. The methodology uses only information available through 23:00 on the previous day, preventing the use of future observations or activity occurring during the forecast period.

The project contains five interconnected tasks:

- construction and analysis of the time series;
- evaluation of statistical forecasting models;
- evaluation of machine-learning models;
- evaluation of recurrent neural networks;
- optimisation of promising models and final evaluation on an independent test period.

The results are compared using MAE, RMSE and MASE. MASE uses a seasonal period of 24 hours. This report uses only the results presented in `Projeto_MINDD_Final.ipynb`.

---

# 2. Project Objective

The overall objective is to determine whether historical charging activity and temporal patterns can accurately predict hourly charging demand for the next 24 hours.

Forecasts are considered at four levels:

| Target | Description |
|---|---|
| Network | Total sessions starting across the complete network |
| Nanhu | Sessions starting in the Nanhu district |
| Tongxiang | Sessions starting in the Tongxiang district |
| Xiuzhou | Sessions starting in the Xiuzhou district |

Performance is evaluated according to:

- overall predictive accuracy;
- forecast horizons;
- temporal stability;
- demand regimes;
- computational cost;
- operational applicability;
- consistency between network and district forecasts.

---

# 3. Task 1 — Time-Series Construction and Forecasting Protocol

## 3.1 Dataset and temporal coverage

The original dataset contains 441,077 transactions and 24 variables.

The target time series is constructed by counting the number of charging sessions starting in each hour:

$$
C_t = \sum_{i} \mathbf{1}(\text{session } i \text{ starts in hour } t)
$$

Only sessions with positive transferred energy are counted. The notebook identifies 386,456 valid sessions. Records corresponding to failed sessions or sessions with zero transferred energy are not counted as valid charging sessions.

A continuous hourly index is created. Hours without sessions are treated as legitimate zero-demand observations rather than missing values.

The forecasting protocol specifies:

- issue time: 00:00;
- target period: the following 24 hours;
- horizons: 1–24 hours;
- information cutoff: 23:00 on the previous day.

## 3.2 Data-quality assessment

The timestamps are converted to datetime format.

The principal preparation procedures are:

- aggregate transactions by charging-start hour;
- exclude sessions without positive transferred energy;
- construct a continuous hourly index;
- assign zero to intervals without sessions;
- construct separate series for Network, Nanhu, Tongxiang and Xiuzhou;
- verify that network demand equals the sum of district demand.

Zero-demand periods are retained because they represent legitimate low-demand observations.

## 3.3 Exploratory characteristics

### Intraday seasonality

Demand follows a strong hourly pattern.

At network level:

- the minimum average occurs at 05:00, with 4.71 sessions;
- demand increases rapidly from 08:00;
- demand remains high between 11:00 and 15:00;
- the maximum average occurs at 15:00, with 37.70 sessions;
- a secondary peak occurs at 19:00, with 31.42 sessions;
- demand remains 29.21 sessions at 22:00.

The median is 39 sessions at 12:00, 14:00 and 15:00.

Variability is greatest during high-demand periods:

- standard deviation at 11:00: 16.04 sessions;
- standard deviation at 12:00: 15.77 sessions;
- standard deviation at 15:00: 14.98 sessions.

The maximum observed hourly value is 82 sessions, recorded on 19 September 2021 at 14:00.

![Average network charging-session demand by hour](./img/task1_intraday_profile.png)

*Figure 1. Average intraday network charging-session profile.*

### Weekly pattern

Charging demand is relatively stable across the week.

| Day | Average hourly demand |
|---|---:|
| Wednesday | 21.53 sessions |
| Tuesday | 21.56 sessions |
| Sunday | 21.56 sessions |
| Monday | 21.91 sessions |
| Thursday | 22.00 sessions |
| Friday | 22.69 sessions |
| Saturday | 22.76 sessions |

Average weekend demand is 22.32 sessions per hour. Average weekday demand is 21.91 sessions per hour.

Friday records the largest weekly total, with 57,179 sessions.

![Calendar-based demand patterns](./img/task1_calendar_seasonality.png)

*Figure 2. Calendar patterns in hourly charging-session demand.*

### Monthly seasonality

Demand increases from February through the summer.

- February has the lowest average, with 7.44 sessions per hour;
- July–December remains on a high plateau between 27.17 and 28.60 sessions;
- October reaches 28.60 sessions per hour;
- December reaches 27.17 sessions per hour.

The standard deviation increases during higher-demand months. December records 17.14 sessions.

### Long-term demand growth

Charging demand increases substantially during the observation period.

| Period | Average hourly demand |
|---|---:|
| January 2020 | 7.44 sessions |
| 2020-H1 | 12.02 sessions |
| 2020-H2 | 25.47 sessions |
| 2021-H1 | 19.94 sessions |
| 2021-H2 | 30.54 sessions |
| October 2021 | 33.05 sessions |
| December 2021 | 31.90 sessions |

Demand more than doubles between 2020-H1 and 2020-H2, with an increase of approximately 112%.

Demand increases by approximately 53% between 2021-H1 and 2021-H2.

Average daily demand increases from 178.48 sessions in January 2020 to 765.68 sessions in December 2021.

![Hourly, daily, weekly and monthly network charging-session demand](./img/task1_network_demand_trend.png)

*Figure 3. Network charging-session demand across multiple time scales.*

February is an unusually low-demand period:

- February 2020: 1.67 sessions per hour;
- February 2020 average daily demand: 40.03 sessions;
- February 2021: 13.41 sessions per hour.

These periods may reflect operational disruptions, unusual external conditions or data-collection effects.

### Peak observations

- maximum hourly value: 82 sessions;
- maximum daily value: 984 sessions on 1 October 2021;
- highest weekly total: 6,101 sessions;
- highest monthly total: 24,586 sessions in October 2021.

## 3.4 District comparison

The districts differ in magnitude and intraday profile.

| District | Average hourly demand | Peak hourly demand | Network contribution |
|---|---:|---:|---:|
| Nanhu | 3.71 sessions | 32 sessions | 16.85% |
| Tongxiang | 11.35 sessions | 46 sessions | 51.54% |
| Xiuzhou | 6.96 sessions | 38 sessions | 31.62% |

Tongxiang is the dominant district and is the most important district for network-level forecasting.

District-specific patterns are:

- Nanhu: minimum at 04:00 with 0.77 sessions; peak at 11:00 with 8.07 sessions;
- Tongxiang: minimum at 05:00 with 2.15 sessions; typical peak at 14:00–15:00 with approximately 19.3 sessions;
- Xiuzhou: minimum at 03:00 with 1.43 sessions; peak at 11:00–12:00 with approximately 12.3 sessions.

Tongxiang reaches a secondary evening peak at 19:00 with 18.10 sessions.

![Charging-session demand comparison across districts](./img/task1_district_comparison.png)

*Figure 4. District-level daily, monthly, intraday and total charging-session comparisons.*

## 3.5 Predictors

### Calendar predictors

The predictors known in advance include:

- hour of day;
- day of week;
- weekend indicator;
- day of month;
- month;
- quarter;
- cyclic hour encoding;
- cyclic weekday encoding;
- linear time trend.

### Historical demand predictors

The demand lags are:

- 1 hour;
- 24 hours;
- 48 hours;
- 168 hours;
- 336 hours;
- 672 hours.

Previous-day and previous-week totals are also used. Rolling statistics cover 24-hour, 168-hour and 672-hour windows.

### Weather predictors

Future observed weather is excluded.

Historical predictors use previous-day summaries:

- mean, minimum and maximum temperature;
- mean humidity;
- total precipitation.

### Operational predictors

Historical aggregates include:

- full-charge sessions;
- user-stop sessions;
- abnormal sessions;
- non-system faults;
- system issues;
- EV faults;
- other faults.

All operational aggregates refer only to the previous day.

## 3.6 Temporal partition

| Period | Days |
|---|---:|
| Development | 562 |
| Independent test | 141 |
| Total | 703 |

The development period contains 13,488 hourly observations. The test period contains 3,384 hourly observations.

Four expanding-window validation folds are used:

| Fold | Validation period |
|---|---|
| 1 | 15 April–14 May 2021 |
| 2 | 15 May–13 June 2021 |
| 3 | 14 June–13 July 2021 |
| 4 | 14 July–12 August 2021 |

### Baselines

The reference models are:

- latest-value naive;
- 24-hour seasonal naive;
- 168-hour seasonal naive.

## 3.7 Task 1 conclusions

Task 1 establishes:

- a continuous hourly session-count series;
- strong daily seasonality;
- substantial long-term growth;
- periods of low demand;
- different district profiles;
- a direct 24-hour forecasting objective;
- forecasts issued at 00:00;
- a strict 23:00 previous-day information cutoff;
- chronological validation and an independent test period.

---

# 4. Task 2 — Statistical Forecasting Models

## 4.1 ETS

ETS is the best statistical model for all four targets.

| Target | MAE | RMSE | MASE |
|---|---:|---:|---:|
| Network | 4.589 | 6.087 | 0.894 |
| Nanhu | 1.359 | 1.832 | 0.671 |
| Tongxiang | 2.912 | 3.843 | 0.857 |
| Xiuzhou | 2.696 | 3.614 | 0.974 |

ETS has MASE below 1 for every target.

Its MAE improvement over the 24-hour seasonal naive is:

- Network: 20.3%;
- Nanhu: 23.9%;
- Tongxiang: 22.9%;
- Xiuzhou: 25.3%.

For Nanhu, the 168-hour baseline has MAE 1.780. ETS reduces MAE by approximately 23.7% against that baseline.

ETS is the most stable model, with MAE standard deviations across folds between 0.079 and 0.142 sessions.

## 4.2 SARIMA

SARIMA obtains:

| Target | MAE | MASE |
|---|---:|---:|
| Network | 8.531 | 1.662 |
| Nanhu | 2.047 | 1.011 |
| Tongxiang | 5.415 | 1.594 |
| Xiuzhou | 4.741 | 1.713 |

SARIMA is the weakest statistical model for every target.

The selected configuration reverts quickly toward the latest observed level and does not reproduce the complete daily profile.

## 4.3 SARIMAX

Three SARIMAX configurations are investigated:

- Calendar + Demand;
- Calendar + Demand + Weather;
- Calendar + Demand + Weather + Operational.

The configurations produce similar accuracy.

Weather predictors do not provide consistent improvements.

Operational predictors do not provide consistent improvements.

The complete predictor set is slightly worse for Network, Tongxiang and Xiuzhou.

SARIMAX improves over SARIMA but does not outperform ETS.

## 4.4 Temporal stability

The largest errors occur in fold 4, corresponding to mid-July–mid-August 2021.

This period corresponds to continued demand growth.

Among statistical models:

- ETS is the most stable;
- SARIMA is the least stable;
- SARIMAX is particularly unstable at network level;
- network SARIMAX MAE increases from approximately 5.6 sessions in fold 1 to 7.2–7.4 sessions in fold 4.

## 4.5 Residual diagnostics

ETS residuals are approximately unbiased.

Ljung-Box tests reject the null hypothesis of no residual autocorrelation for every target.

ETS residual variance increases with demand, indicating heteroscedasticity.

ETS residuals are:

- positively skewed;
- heavy-tailed;
- associated with occasional positive peaks;
- affected by underestimation of sudden demand peaks.

Examples from the notebook include positive residual spikes of approximately 37 sessions for Network and 25 sessions for Nanhu.

SARIMA and especially SARIMAX retain stronger seasonal residual structure.

## 4.6 Seasonal SARIMAX experiment

A complementary experiment adds an explicit daily seasonal autoregressive term to SARIMAX.

This modification:

- reduces residual dispersion;
- reduces daily and weekly residual autocorrelation;
- does not eliminate all residual dependence.

The seasonal configuration is therefore a candidate for further research, but it is not validated as a replacement for ETS.

## 4.7 Task 2 conclusions

The Task 2 conclusions are:

- ETS is the best statistical model for all targets;
- ETS is the only statistical model with MASE below 1 for every target;
- SARIMA is worse than the baselines;
- SARIMAX improves over SARIMA but not over ETS;
- weather and operational predictors provide no consistent benefit;
- ETS is the strongest statistical reference for subsequent tasks.

---

# 5. Task 3 — Machine-Learning Models

## 5.1 Algorithms evaluated

Ten algorithms are compared:

- Linear Regression;
- Ridge;
- KNN;
- Linear SVR;
- Decision Tree;
- Bagging;
- Random Forest;
- Gradient Boosting;
- XGBoost;
- LightGBM.

The models are trained:

- separately for each target;
- separately for each horizon from 1 to 24;
- using a direct 24-step strategy;
- using chronological expanding-window validation;
- only with information available at the forecast cutoff.

## 5.2 Feature groups

The feature set combines:

- calendar features;
- historical demand lags;
- previous-day and previous-week totals;
- rolling statistics;
- historical weather aggregates;
- historical operational aggregates;
- information from all four series.

The historical lags are 1, 24, 48, 168, 336 and 672 hours.

Target-day observations are not used.

## 5.3 Best machine-learning models

| Target | Best model | MAE | MASE |
|---|---|---:|---:|
| Network | Bagging | 4.647 | 0.905 |
| Nanhu | LightGBM | 1.432 | 0.707 |
| Tongxiang | LightGBM | 2.931 | 0.863 |
| Xiuzhou | Random Forest | 2.862 | 1.034 |

The second-best models are:

- Network: Random Forest, MAE 4.651;
- Nanhu: XGBoost, MAE 1.448;
- Tongxiang: Gradient Boosting, MAE 2.939;
- Xiuzhou: SVR, MAE 2.871.

Tree-based ensembles are the strongest family.

The following validation plots compare model error across the 24-hour forecast horizon for each target:

![Network model validation error by forecast horizon](./img/task3_network_model_horizons.png)

*Figure 5. Network validation error across forecast horizons.*

![Nanhu model validation error by forecast horizon](./img/task3_nanhu_model_horizons.png)

*Figure 6. Nanhu validation error across forecast horizons.*

![Tongxiang model validation error by forecast horizon](./img/task3_tongxiang_model_horizons.png)

*Figure 7. Tongxiang validation error across forecast horizons.*

![Xiuzhou model validation error by forecast horizon](./img/task3_xiuzhou_model_horizons.png)

*Figure 8. Xiuzhou validation error across forecast horizons.*

## 5.4 Comparison with ETS

| Target | Best ML | ETS | Result |
|---|---|---:|---|
| Network | 4.647 Bagging | 4.589 ETS | ETS slightly better |
| Nanhu | 1.432 LightGBM | 1.359 ETS | ETS better |
| Tongxiang | 2.931 LightGBM | 2.912 ETS | ETS better |
| Xiuzhou | 2.862 Random Forest | 2.696 ETS | ETS better |

ETS retains the lowest MAE for every target.

The ML ensembles achieve lower RMSE for Network, Nanhu and Tongxiang.

## 5.5 Improvement over baselines

| Target | Best ML model | MAE improvement |
|---|---|---:|
| Network | Bagging | 19.25% |
| Nanhu | LightGBM | 19.56% |
| Tongxiang | LightGBM | 22.39% |
| Xiuzhou | Random Forest | 20.64% |

Every best ML model outperforms the seasonal-naive baseline.

## 5.6 Feature ablation

Three predictor groups are compared:

1. Calendar + Demand;
2. Calendar + Demand + Weather;
3. Calendar + Demand + Weather + Operational.

Differences are smaller than 1% of MAE.

The conclusions are:

- calendar and historical demand carry almost all predictive information;
- weather predictors provide no consistent benefit;
- operational predictors provide no consistent benefit;
- simpler feature sets are preferable;
- additional complexity does not improve accuracy substantially.

## 5.7 Task 3 conclusions

Machine-learning models are:

- more flexible than ETS;
- capable of nonlinear relationships;
- fast to retrain;
- effective at reducing large errors;
- nearly equivalent to ETS on average;
- dependent on tuning for consistent gains.

The candidates selected for tuning are Random Forest and LightGBM.

---

# 6. Task 4 — Recurrent Neural Networks

## 6.1 Architecture

Two recurrent architectures are compared:

- LSTM;
- GRU.

The input contains:

- the previous 168 hours of demand;
- hour encoding;
- weekday encoding;
- weekend indicator.

The network produces 24 output values in one multi-output step.

The configuration includes:

- 64 recurrent units;
- dropout of 0.2;
- Adam optimiser;
- learning rate 0.001;
- MSE loss;
- up to 100 epochs;
- early stopping.

Trainable parameters:

| Model | Parameters |
|---|---:|
| LSTM | 19,736 |
| GRU | 15,384 |

GRU has approximately 22% fewer parameters.

## 6.2 Predictive performance

| Target | LSTM MAE | LSTM RMSE | LSTM MASE | GRU MAE | GRU RMSE | GRU MASE |
|---|---:|---:|---:|---:|---:|---:|
| Network | 4.547 | 6.181 | 0.886 | 4.585 | 6.226 | 0.893 |
| Nanhu | 1.383 | 1.868 | 0.683 | 1.401 | 1.892 | 0.692 |
| Tongxiang | 2.900 | 3.806 | 0.854 | 2.895 | 3.796 | 0.852 |
| Xiuzhou | 2.951 | 4.069 | 1.066 | 2.948 | 4.058 | 1.064 |

LSTM and GRU achieve practically the same accuracy.

The MAE difference is below 1.3% for every target.

Both architectures have MASE below 1 for Network, Nanhu and Tongxiang.

Xiuzhou has MASE near or above 1.

![LSTM and GRU mean absolute error across forecast horizons](./img/task4_lstm_gru_horizons.png)

*Figure 9. LSTM and GRU MAE by forecast horizon for the four targets.*

## 6.3 Convergence

The mean values are:

- LSTM: 42.9 epochs, best epoch 33.3;
- GRU: 44.1 epochs, best epoch 34.4;
- approximately 18–20 seconds per model.

Across all executions:

- LSTM training takes approximately 262 seconds;
- GRU training takes approximately 223 seconds.

Convergence depends more on target than architecture.

Network requires the longest training.

Xiuzhou shows the largest generalisation gap.

## 6.4 Overfitting

The analysis identifies:

- Xiuzhou: largest generalisation gap;
- Network: mild overfitting;
- Tongxiang: limited evidence of overfitting;
- Nanhu: validation better than training in several runs.

The reported gaps are:

- Xiuzhou LSTM: loss 0.1569 and MAE 0.0852;
- Xiuzhou GRU: loss 0.1493 and MAE 0.0620;
- Network: small positive gaps;
- Tongxiang: small gaps.

![Optimised RNN post-overfitting analysis](./img/task4_rnn_overfitting.png)

*Figure 6. Gap between validation and training loss for the optimised LSTM and GRU models. Positive values indicate that validation loss is higher than training loss; negative values indicate the opposite.*

Nanhu is the only target with negative loss gaps: −0.0868 for LSTM and −0.0661 for GRU. These negative gaps do not indicate overfitting and may reflect an easier validation period or the effect of dropout during training. At the selected best validation epoch, Network has small positive gaps for both architectures, Tongxiang has gaps close to zero, and Xiuzhou has the largest positive gaps. Early stopping limits these differences by restoring the weights from the epoch with the lowest validation loss.

## 6.5 Cross-paradigm comparison

| Target | Best model | MAE | RMSE | MASE |
|---|---|---:|---:|---:|
| Network | LSTM | 4.547 | 6.181 | 0.886 |
| Nanhu | ETS | 1.359 | 1.833 | 0.671 |
| Tongxiang | GRU | 2.895 | 3.796 | 0.852 |
| Xiuzhou | ETS | 2.696 | 3.614 | 0.974 |

Every learning paradigm outperforms the baselines.

Average baseline gains are:

- Network: 20.98%;
- Nanhu: 22.31%;
- Tongxiang: 23.32%;
- Xiuzhou: 25.27%.

The differences among ETS, ML and RNN are smaller than the common gains over the baselines.

## 6.6 Task 4 conclusions

The results indicate:

- LSTM and GRU have equivalent accuracy;
- error follows the intraday demand cycle;
- multi-output forecasting does not produce systematic horizon accumulation;
- RNNs have higher computational cost than ETS;
- recurrent complexity does not provide consistent gains;
- Xiuzhou is the most difficult target;
- ETS remains the most stable and interpretable model;
- RNN is not recommended for immediate operational use.

---

# 7. Task 5 — Optimisation and Final Evaluation

## 7.1 Optimisation strategy

Optimisation uses development data only.

The methodology:

- preserves chronological order;
- uses the existing expanding-window folds;
- tunes Random Forest and LightGBM;
- tunes LSTM and GRU;
- compares tuned and untuned configurations;
- selects candidate models primarily by MAE;
- preserves the independent test period.

The independent test contains:

- 141 forecast origins;
- 24 forecasts per origin;
- 3,384 observations per target;
- 40,608 predictions across four targets and three main test models.

### Optimised model subset by target

The same candidate model subset was optimised for Network, Nanhu, Tongxiang and Xiuzhou:
ETS represents the statistical family, Random Forest and LightGBM the tree-based machine-learning family, and LSTM and GRU the recurrent neural-network family. This subset is justified by the preceding tasks, where these models were the strongest or most relevant candidates for hourly day-ahead forecasting. Hyperparameters were selected independently for each target by the corresponding development-only expanding-window cross-validation; therefore, the fact that two targets share a search space does not imply that they must share the final configuration.

| Target | Statistical model | Machine-learning models | Recurrent neural networks |
|---|---|---|---|
| Network | ETS | Random Forest, LightGBM | LSTM, GRU |
| Nanhu | ETS | Random Forest, LightGBM | LSTM, GRU |
| Tongxiang | ETS | Random Forest, LightGBM | LSTM, GRU |
| Xiuzhou | ETS | Random Forest, LightGBM | LSTM, GRU |

### Hyperparameters optimised and search intervals

| Model type | Optimised feature / hyperparameter | Search interval or candidate values |
|---|---|---|
| ETS | Trend | None, additive, multiplicative |
| ETS | Seasonal component | None, additive, multiplicative |
| ETS | Damped trend | False, True |
| ETS | Seasonal period | Fixed at 24 hours |
| Random Forest | Number of trees (`n_estimators`) | 100–200, evaluated at 100 and 200 |
| Random Forest | Maximum depth (`max_depth`) | None, 10, 20 |
| Random Forest | Minimum samples to split (`min_samples_split`) | 2–5, evaluated at 2 and 5 |
| Random Forest | Minimum samples per leaf (`min_samples_leaf`) | 1–2, evaluated at 1 and 2 |
| LightGBM | Number of estimators (`n_estimators`) | 100–200, evaluated at 100 and 200 |
| LightGBM | Maximum depth (`max_depth`) | −1, 10, 20 |
| LightGBM | Learning rate | 0.01–0.10, evaluated at 0.01 and 0.10 |
| LightGBM | Number of leaves (`num_leaves`) | 31–63, evaluated at 31 and 63 |
| LSTM | Recurrent units | 64–128, evaluated at 64 and 128 |
| LSTM | Learning rate | 0.0005–0.001, evaluated at 0.0005 and 0.001 |
| GRU | Recurrent units | 64–128, evaluated at 64 and 128 |
| GRU | Learning rate | 0.0005–0.001, evaluated at 0.0005 and 0.001 |

For both recurrent architectures, dropout was fixed at 0.2, batch size at 32, maximum epochs at 60, lookback at 168 hours and forecast horizon at 24 hours. Random Forest and LightGBM were optimised for every target using the same GridSearchCV parameter intervals.

The finite intervals keep the search reproducible and computationally bounded while covering the principal values likely to affect model complexity and regularisation. No independent-test observations were used to choose these intervals or configurations.

## 7.2 ETS optimisation

The optimised ETS configuration remains:

- trend: none;
- seasonal component: additive;
- damping: false;
- seasonal period: 24.

This configuration was selected for every target:

| Target | Trend | Seasonal component | Damped trend | Seasonal period | MAE |
|---|---|---|---|---:|---:|
| Network | None | Additive | False | 24 | 4.588 |
| Nanhu | None | Additive | False | 24 | 1.358 |
| Tongxiang | None | Additive | False | 24 | 2.911 |
| Xiuzhou | None | Additive | False | 24 | 2.693 |

The same ETS structure is justified for all targets because trendless additive-seasonal ETS matched the strongest AIC-based configuration in the expanding-window folds, while the hourly seasonal period is fixed at 24 by the forecasting protocol. Damping was not used because the search selected `False` consistently.

| Target | MAE | RMSE | MASE |
|---|---:|---:|---:|
| Network | 4.588 | 6.087 | 0.894 |
| Nanhu | 1.358 | 1.833 | 0.671 |
| Tongxiang | 2.911 | 3.842 | 0.857 |
| Xiuzhou | 2.693 | 3.614 | 0.973 |

ETS optimisation produces MAE gains below 0.003.

RMSE and MASE remain almost unchanged.

## 7.3 Random Forest and LightGBM optimisation

### Random Forest

| Target | Untuned MAE | Tuned MAE |
|---|---:|---:|
| Network | 4.651 | 4.419 |
| Nanhu | 1.541 | 1.388 |
| Tongxiang | 2.961 | 2.840 |
| Xiuzhou | 2.862 | 2.692 |

Tuned Random Forest metrics:

| Target | MAE | RMSE | MASE |
|---|---:|---:|---:|
| Network | 4.419 | 5.597 | 0.846 |
| Nanhu | 1.388 | 1.741 | 0.694 |
| Tongxiang | 2.840 | 3.555 | 0.822 |
| Xiuzhou | 2.692 | 3.473 | 0.931 |

### LightGBM

| Target | Untuned MAE | Tuned MAE |
|---|---:|---:|
| Network | 4.864 | 4.583 |
| Nanhu | 1.432 | 1.436 |
| Tongxiang | 2.931 | 2.925 |
| Xiuzhou | 2.916 | 2.807 |

Tuned Random Forest obtains lower MAE than tuned LightGBM for every target.

### Optimised hyperparameter configurations

| Target | Model | Optimised hyperparameters |
|---|---|---|
| Network | Random Forest | `n_estimators=100`, `max_depth=10`, `min_samples_split=2`, `min_samples_leaf=2` |
| Nanhu | Random Forest | `n_estimators=100`, `max_depth=10`, `min_samples_split=5`, `min_samples_leaf=2` |
| Tongxiang | Random Forest | `n_estimators=100`, `max_depth=10`, `min_samples_split=5`, `min_samples_leaf=2` |
| Xiuzhou | Random Forest | `n_estimators=200`, `max_depth=20`, `min_samples_split=5`, `min_samples_leaf=1` |
| Network | LightGBM | `n_estimators=200`, `max_depth=-1`, `learning_rate=0.01`, `num_leaves=31` |
| Nanhu | LightGBM | `n_estimators=100`, `max_depth=-1`, `learning_rate=0.01`, `num_leaves=31` |
| Tongxiang | LightGBM | `n_estimators=200`, `max_depth=10`, `learning_rate=0.01`, `num_leaves=31` |
| Xiuzhou | LightGBM | `n_estimators=200`, `max_depth=10`, `learning_rate=0.01`, `num_leaves=31` |

These configurations are justified by the lowest cross-validation MAE obtained over the shared grid. They differ where the target-specific fold scores favoured a different complexity or sample partition. In particular, Xiuzhou requires the deepest and largest Random Forest configuration, whereas the other targets use 100 trees and depth 10. For LightGBM, the grids consistently prefer a low learning rate of 0.01 and 31 leaves; the remaining differences concern estimators and, for Tongxiang and Xiuzhou, maximum depth.

## 7.4 LSTM and GRU optimisation

| Model | Target | Initial MAE | Optimised MAE |
|---|---|---:|---:|
| LSTM | Network | 4.547 | 4.609 |
| LSTM | Nanhu | 1.383 | 1.378 |
| LSTM | Tongxiang | 2.900 | 2.888 |
| LSTM | Xiuzhou | 2.951 | 2.904 |
| GRU | Network | 4.585 | 4.591 |
| GRU | Nanhu | 1.401 | 1.389 |
| GRU | Tongxiang | 2.895 | 2.896 |
| GRU | Xiuzhou | 2.948 | 2.840 |

RNN tuning improves Nanhu and Xiuzhou.

The gains are mixed for Network and Tongxiang.

| Target | LSTM optimised configuration | GRU optimised configuration |
|---|---|---|
| Network | 128 units, learning rate 0.001, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours | 64 units, learning rate 0.001, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours |
| Nanhu | 64 units, learning rate 0.0005, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours | 64 units, learning rate 0.001, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours |
| Tongxiang | 128 units, learning rate 0.001, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours | 128 units, learning rate 0.001, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours |
| Xiuzhou | 128 units, learning rate 0.001, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours | 128 units, learning rate 0.0005, dropout 0.2, batch size 32, maximum 60 epochs, lookback 168 hours |

The RNN results justify the target-specific unit and learning-rate choices because GridSearchCV minimised validation MAE independently for each target and architecture. The selected differences are operationally small, and the table should be interpreted together with the generally mixed MAE changes: tuning improved both architectures on Nanhu and Xiuzhou, while the changes for Network and Tongxiang were near or above zero. The fixed dropout, batch size, epoch limit and 168-hour lookback were held constant so that only units and learning rate varied.

### Post-overfitting analysis of optimised RNNs

After hyperparameter optimisation, the post-overfitting analysis retrained each optimised LSTM and GRU on the final expanding-window training portion and evaluated it on the corresponding validation portion. It used early stopping with restoration of the best validation-loss weights.

| Model | Target | Best epoch | Training loss | Validation loss | Loss gap | Training MAE | Validation MAE | MAE gap |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| LSTM | Network | 16 | 0.1706 | 0.1871 | 0.0165 | 0.3083 | 0.3177 | 0.0094 |
| LSTM | Nanhu | 44 | 0.4031 | 0.3164 | −0.0868 | 0.4571 | 0.4192 | −0.0379 |
| LSTM | Tongxiang | 16 | 0.2210 | 0.2249 | 0.0039 | 0.3553 | 0.3619 | 0.0066 |
| LSTM | Xiuzhou | 18 | 0.4017 | 0.5586 | 0.1569 | 0.4655 | 0.5507 | 0.0852 |
| GRU | Network | 21 | 0.1783 | 0.1918 | 0.0134 | 0.3210 | 0.3256 | 0.0047 |
| GRU | Nanhu | 59 | 0.3851 | 0.3190 | −0.0661 | 0.4466 | 0.4217 | −0.0249 |
| GRU | Tongxiang | 17 | 0.2197 | 0.2250 | 0.0053 | 0.3555 | 0.3625 | 0.0070 |
| GRU | Xiuzhou | 6 | 0.4345 | 0.5838 | 0.1493 | 0.4975 | 0.5601 | 0.0626 |

Positive gaps indicate higher validation than training error and are consistent with overfitting. The gaps are largest for Xiuzhou, small for Network and Tongxiang, and negative for Nanhu. Nanhu's negative gaps may result from an easier validation period or from dropout being active during training; they do not demonstrate overfitting at the selected epoch. These results are diagnostic rather than an independent test estimate because the validation fold was used for early stopping and to identify the best epoch.

## 7.5 Final model selection

Tuned Random Forest is selected for every target.

| Target | Selected model | MAE | RMSE | MASE |
|---|---|---:|---:|---:|
| Network | Tuned Random Forest | 4.419 | 5.597 | 0.846 |
| Nanhu | Tuned Random Forest | 1.388 | 1.741 | 0.694 |
| Tongxiang | Tuned Random Forest | 2.840 | 3.555 | 0.822 |
| Xiuzhou | Tuned Random Forest | 2.692 | 3.473 | 0.931 |

For Nanhu, ETS has lower development MAE and MASE:

- ETS MAE: 1.358;
- ETS MASE: 0.671;
- Random Forest MAE: 1.388;
- Random Forest MASE: 0.694.

Random Forest is selected for Nanhu because it has lower RMSE and provides a consistent target-specific model family. The selection remains conditional on independent-test verification.

Final configurations:

| Target | Configuration |
|---|---|
| Network | depth 10, min leaf 2, min split 2, 100 trees |
| Nanhu | depth 10, min leaf 2, min split 5, 100 trees |
| Tongxiang | depth 10, min leaf 2, min split 5, 100 trees |
| Xiuzhou | depth 20, min leaf 1, min split 5, 200 trees |

## 7.6 Independent test results

The test period contains 141 forecast origins.

Each origin generates 24 hourly forecasts.

### Overall test accuracy

| Target | Best model | MAE | RMSE | MASE |
|---|---|---:|---:|---:|
| Network | Tuned Random Forest | 5.652 | 7.502 | 1.082 |
| Nanhu | Seasonal Naive (24h) | 2.327 | 3.248 | 1.164 |
| Tongxiang | Tuned Random Forest | 3.214 | 4.231 | 0.931 |
| Xiuzhou | Tuned Random Forest | 3.250 | 4.381 | 1.124 |

### Complete test comparison

| Target | Model | MAE | RMSE | MASE |
|---|---|---:|---:|---:|
| Nanhu | Seasonal Naive (24h) | 2.327 | 3.248 | 1.164 |
| Nanhu | Tuned Random Forest | 2.536 | 3.293 | 1.268 |
| Nanhu | Seasonal Naive (168h) | 2.599 | 3.582 | 1.300 |
| Network | Tuned Random Forest | 5.652 | 7.502 | 1.082 |
| Network | Seasonal Naive (24h) | 6.495 | 8.488 | 1.243 |
| Network | Seasonal Naive (168h) | 7.046 | 9.208 | 1.349 |
| Tongxiang | Tuned Random Forest | 3.214 | 4.231 | 0.931 |
| Tongxiang | Seasonal Naive (24h) | 4.163 | 5.481 | 1.206 |
| Tongxiang | Seasonal Naive (168h) | 4.327 | 5.687 | 1.253 |
| Xiuzhou | Tuned Random Forest | 3.250 | 4.381 | 1.124 |
| Xiuzhou | Seasonal Naive (24h) | 4.004 | 5.315 | 1.385 |
| Xiuzhou | Seasonal Naive (168h) | 4.059 | 5.427 | 1.404 |

### Test conclusions

- Network: Random Forest improves MAE and RMSE over the 24-hour baseline;
- Nanhu: 24-hour Seasonal Naive is the best model;
- Tongxiang: Random Forest is the best model and the only model with MASE below 1;
- Xiuzhou: Random Forest improves MAE and RMSE, but MASE remains above 1;
- ETS is not included in the independent-test comparison.

Test MAE across the 24-hour forecast horizon is shown separately for each target:

![Network independent-test MAE by forecast horizon](./img/task5_network_test_mae_horizons.png)

*Figure 10. Network independent-test MAE by forecast horizon.*

![Nanhu independent-test MAE by forecast horizon](./img/task5_nanhu_test_mae_horizons.png)

*Figure 11. Nanhu independent-test MAE by forecast horizon.*

![Tongxiang independent-test MAE by forecast horizon](./img/task5_tongxiang_test_mae_horizons.png)

*Figure 12. Tongxiang independent-test MAE by forecast horizon.*

![Xiuzhou independent-test MAE by forecast horizon](./img/task5_xiuzhou_test_mae_horizons.png)

*Figure 13. Xiuzhou independent-test MAE by forecast horizon.*

## 7.7 Temporal stability

The standard deviation of daily MAE is:

| Target | Model | Mean daily MAE | Standard deviation |
|---|---|---:|---:|
| Network | Tuned Random Forest | 5.652 | 1.550 |
| Network | Seasonal Naive (24h) | 6.495 | 1.291 |
| Nanhu | Tuned Random Forest | 2.536 | 0.674 |
| Nanhu | Seasonal Naive (24h) | 2.327 | 0.702 |
| Tongxiang | Tuned Random Forest | 3.214 | 0.621 |
| Tongxiang | Seasonal Naive (24h) | 4.163 | 0.730 |
| Xiuzhou | Tuned Random Forest | 3.250 | 0.758 |
| Xiuzhou | Seasonal Naive (24h) | 4.004 | 0.641 |

Random Forest has lower variability for Nanhu and Tongxiang.

The 24-hour baseline has lower variability for Network and Xiuzhou.

## 7.8 Demand-regime performance

The demand regimes are defined using development-data quartiles.

### Peak MAE

| Target | Random Forest | 24-hour naive | Difference |
|---|---:|---:|---:|
| Network | 6.833 | 7.860 | 13.1% lower |
| Nanhu | 3.316 | 3.451 | 3.9% lower |
| Tongxiang | 3.589 | 4.930 | 27.2% lower |
| Xiuzhou | 4.085 | 4.926 | 17.1% lower |

Random Forest improves peak MAE for every target.

The largest gains are:

- Tongxiang: 27.2%;
- Xiuzhou: 17.1%;
- Network: 13.1%;
- Nanhu: 3.9%.

### MAE by regime

| Target | Model | Normal | Off-Peak | Peak |
|---|---|---:|---:|---:|
| Network | Seasonal Naive (24h) | 5.291 | 3.473 | 7.860 |
| Network | Tuned Random Forest | 4.846 | 1.896 | 6.833 |
| Nanhu | Seasonal Naive (24h) | 2.016 | 1.326 | 3.451 |
| Nanhu | Tuned Random Forest | 2.102 | 2.280 | 3.316 |
| Tongxiang | Seasonal Naive (24h) | 3.724 | 2.230 | 4.930 |
| Tongxiang | Tuned Random Forest | 3.132 | 1.767 | 3.589 |
| Xiuzhou | Seasonal Naive (24h) | 3.027 | 1.932 | 4.926 |
| Xiuzhou | Tuned Random Forest | 2.126 | 1.784 | 4.085 |

For Nanhu, Random Forest improves only the peak regime and is worse for normal and off-peak demand.

For Network, Tongxiang and Xiuzhou, Random Forest improves in all three regimes.

![Network test MAE by demand regime](./img/task5_network_demand_regimes.png)

*Figure 14. Network test MAE for normal, off-peak and peak demand.*

![Nanhu test MAE by demand regime](./img/task5_nanhu_demand_regimes.png)

*Figure 15. Nanhu test MAE for normal, off-peak and peak demand.*

![Tongxiang test MAE by demand regime](./img/task5_tongxiang_demand_regimes.png)

*Figure 16. Tongxiang test MAE for normal, off-peak and peak demand.*

![Xiuzhou test MAE by demand regime](./img/task5_xiuzhou_demand_regimes.png)

*Figure 17. Xiuzhou test MAE for normal, off-peak and peak demand.*

## 7.9 Computational requirements

| Model | Total time |
|---|---:|
| Seasonal Naive (24h) | 0.0107 s |
| Seasonal Naive (168h) | 0.0108 s |
| Tuned Random Forest | 7.8672 s |

Time per target:

- Network: 1.6126 s;
- Nanhu: 1.4318 s;
- Tongxiang: 1.3899 s;
- Xiuzhou: 3.4330 s.

Tuned Random Forest uses approximately 7.8176 seconds for training and 0.0497 seconds for prediction.

The baselines have practically no computational cost.

## 7.10 Error diagnosis

Forecast error is defined as:

$$
\text{Error} = \text{Actual} - \text{Predicted}
$$

- positive error indicates underestimation;
- negative error indicates overestimation;
- the largest absolute errors occur during peaks;
- Random Forest reduces peak MAE for every target;
- Nanhu remains better predicted by the baseline overall;
- Xiuzhou remains above the MASE reference;
- forecasts can be fractional or negative.

For operational reporting:

- clip forecasts at zero;
- optionally round predictions to whole sessions;
- evaluate the effect of clipping and rounding.

## 7.11 Network and district consistency

The historical network series is exactly equal to the sum of Nanhu, Tongxiang and Xiuzhou.

The notebook does not present a quantitative reconciliation analysis for:

- independent network forecasts;
- the sum of independent district forecasts.

The magnitude of network-versus-district discrepancies cannot be determined from the report evidence.

An operational deployment should:

- compare the network forecast with the sum of district forecasts;
- calculate reconciliation error;
- define which geographical level is authoritative;
- reconcile districts to the network total;
- reconcile the network to district proportions;
- monitor discrepancies by horizon and demand regime.

---

# 8. Global Analysis

## 8.1 Task 1

The principal Task 1 results are:

- 441,077 transactions;
- 386,456 valid sessions;
- maximum hourly value of 82 sessions;
- maximum daily value of 984 sessions;
- network average of 22.02 sessions per hour;
- network average of 527.95 sessions per day;
- Tongxiang contributes 51.54%;
- Xiuzhou contributes 31.62%;
- Nanhu contributes 16.85%.

## 8.2 Task 2

ETS is the best statistical model.

| Target | ETS MAE | ETS MASE |
|---|---:|---:|
| Network | 4.589 | 0.894 |
| Nanhu | 1.359 | 0.671 |
| Tongxiang | 2.912 | 0.857 |
| Xiuzhou | 2.696 | 0.974 |

SARIMA is the weakest statistical model.

SARIMAX improves over SARIMA but not over ETS.

## 8.3 Task 3

The best ML models are:

- Bagging for Network;
- LightGBM for Nanhu;
- LightGBM for Tongxiang;
- Random Forest for Xiuzhou.

Every best ML model improves on the baselines by approximately 19–22%.

The ML models are close to ETS in accuracy.

Weather and operational predictors add little or no value.

## 8.4 Task 4

LSTM and GRU have similar accuracy.

In development:

- LSTM is better for Network and Nanhu;
- GRU is better for Tongxiang and Xiuzhou;
- ETS is better for Nanhu and Xiuzhou;
- RNN does not consistently outperform ETS.

Baseline gains are 18–25%.

Additional recurrent-model complexity does not provide consistent gains.

## 8.5 Task 5

In the independent test:

- Random Forest is better for Network;
- Seasonal Naive (24h) is better for Nanhu;
- Random Forest is better for Tongxiang;
- Random Forest is better for Xiuzhou.

Tongxiang is the only target with MASE below 1 in the test.

Random Forest improves peak MAE for every target.

---

# 9. Operational Recommendations

## 9.1 Target-specific selection

| Target | Recommendation | Justification |
|---|---|---|
| Network | Tuned Random Forest | Best MAE and RMSE in the test |
| Nanhu | Seasonal Naive (24h) | Best MAE and RMSE in the test |
| Tongxiang | Tuned Random Forest | Best accuracy and MASE below 1 |
| Xiuzhou | Tuned Random Forest | Best MAE and RMSE, requires monitoring |

## 9.2 Deployment strategy

A production system could use:

- Random Forest for Network, Tongxiang and Xiuzhou;
- 24-hour Seasonal Naive for Nanhu;
- ETS as an automatic benchmark;
- 168-hour Seasonal Naive as a weekly benchmark;
- chronological retraining;
- daily stability monitoring;
- demand-regime monitoring;
- horizon-specific monitoring;
- network-district reconciliation;
- clipping of negative values;
- optional rounding to whole sessions.

## 9.3 Monitoring requirements

The operational system should monitor:

- MAE;
- RMSE;
- MASE;
- mean signed error;
- daily MAE variability;
- peak MAE;
- off-peak MAE;
- normal-demand MAE;
- horizon-specific error;
- network-versus-district discrepancy;
- structural demand changes;
- frequency of zero-demand periods;
- growth in maximum demand.

---

# 10. Methodological Limitations

The principal limitations are:

1. The final series represents session count, while several earlier experiments report energy-demand analysis;
2. ETS is not included in the independent-test comparison;
3. The independent test contains only 141 days;
4. The final test includes only Random Forest and seasonal-naive baselines;
5. No quantitative network-district reconciliation is presented;
6. Forecasts can be negative or fractional;
7. Future weather forecasts are not used;
8. Operational predictors do not provide sufficient improvement;
9. Future performance may differ from the observed period;
10. Probabilistic prediction intervals are not reported.

The notebook conclusions are valid for the observed dataset and periods, but they do not guarantee future performance.

---

# 11. Conclusion

This project evaluates hourly charging demand measured as the number of charging sessions starting in each hour.

The analysis shows that:

- intraday seasonality is strong;
- district profiles are substantially different;
- demand grows structurally over time;
- historical lags contain important predictive information;
- calendar features carry most predictable signal;
- weather and operational predictors provide no consistent gains;
- ETS is the strongest statistical model;
- ML models can reduce large errors;
- LSTM and GRU have similar accuracy;
- additional complexity does not provide uniform gains;
- Random Forest is competitive in the independent test;
- Nanhu remains better predicted by the 24-hour seasonal naive;
- Tongxiang is the only target with MASE below 1 in the test;
- Random Forest improves peak MAE for every target.

In development, ETS is the most robust and interpretable model.

In the independent test, the final solution is target-specific:

- Tuned Random Forest for Network;
- Seasonal Naive (24h) for Nanhu;
- Tuned Random Forest for Tongxiang;
- Tuned Random Forest for Xiuzhou.

Production deployment should include continuous monitoring, chronological retraining and reconciliation between geographical levels.

---

# 12. Artificial Intelligence Declaration

Artificial Intelligence tools were used to support report drafting and the organisation of experimental findings.

All numerical results presented in this report were extracted from `Projeto_MINDD_Final.ipynb`. No numerical values were substituted from other reports or from a different time-series formulation.

---

# 13. Reference

Zhang, Y., Xu, T., Chen, T., et al. (2025). “A high-resolution electric vehicle charging transaction dataset with multidimensional features in China.” *Scientific Data*, 12, 643.
