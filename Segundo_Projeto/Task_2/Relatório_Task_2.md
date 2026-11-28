# Task 2 — Statistical Forecasting Models, Performance Evaluation and Residual Diagnostics

## 1. Introduction

The objective of this task is to develop, evaluate and compare statistical forecasting models for hourly electric vehicle (EV) charging demand at both network and district levels, building upon the data preparation, exploratory analysis and forecasting methodology established in Task 1.

The exploratory analysis conducted in Task 1 identified several important characteristics of the charging-demand process:

- Strong intraday seasonality.
- Moderate weekly and calendar-related variations.
- Substantial long-term demand growth.
- Changes in demand variability throughout the observation period.
- Potential structural disruptions.
- Distinct geographical demand patterns.

These characteristics motivate the investigation of statistical forecasting methods capable of representing trend, seasonality, temporal dependence and the influence of external predictors.

Three statistical modelling approaches are investigated:

- **ETS — Error, Trend and Seasonality.**
- **SARIMA — Seasonal Autoregressive Integrated Moving Average.**
- **SARIMAX — Seasonal Autoregressive Integrated Moving Average with Exogenous Variables.**

The SARIMAX approach is further investigated through three configurations incorporating progressively larger groups of exogenous predictors.

The analysis considers the same four forecasting targets established in Task 1:

- **Network:** Total charging demand across the complete network.
- **Nanhu:** Charging demand in the Nanhu district.
- **Tongxiang:** Charging demand in the Tongxiang district.
- **Xiuzhou:** Charging demand in the Xiuzhou district.

The task is organised into model specification, statistical model evaluation, comparison with baseline methods, temporal and spatial stability analysis, residual diagnostics and complementary investigation of seasonal model configurations.

## 2. Modelling Dataset and Experimental Framework

### 2.1 Modelling Dataset

The statistical forecasting experiments use the predictor-complete hourly dataset constructed in Task 1.

The initial observations are excluded because sufficient historical information is required to calculate lagged demand features and rolling statistics.

The resulting modelling dataset contains:

| Component | Description |
|---|---|
| Temporal coverage | 29 January 2020 – 31 December 2021 |
| Hourly observations | 16,872 |
| Complete calendar days | 703 |
| Forecasting targets | 4 |
| Exogenous predictors | 122 |
| Temporal frequency | Hourly |
| Demand measurement | kWh |

The hourly index is continuous, with equally spaced observations.

All statistical models are evaluated using the same predictor-complete temporal coverage, allowing comparisons without introducing differences resulting from the initial historical lookback period.

### 2.2 Chronological Data Partitioning

The chronological partitioning methodology established in Task 1 is maintained.

The dataset is divided into a development period and an independent final test period.

| Partition | Period | Days | Hourly observations | Percentage |
|---|---|---:|---:|---:|
| Development | 29 Jan 2020 – 12 Aug 2021 | 562 | 13,488 | 79.94% |
| Independent test | 13 Aug 2021 – 31 Dec 2021 | 141 | 3,384 | 20.06% |
| Total | 29 Jan 2020 – 31 Dec 2021 | 703 | 16,872 | 100% |

The development period is used for statistical model evaluation, model comparison and residual diagnostics.

The independent test period is reserved for subsequent assessment after model-development and selection decisions have been completed.

### 2.3 Expanding-Window Validation

Four expanding-window validation folds are used to investigate model performance across different chronological periods.

Each validation fold contains 30 consecutive days, corresponding to 720 hourly observations.

| Fold | Training period | Training days | Validation period | Validation days |
|---|---|---:|---|---:|
| 1 | 29 Jan 2020 – 14 Apr 2021 | 442 | 15 Apr – 14 May 2021 | 30 |
| 2 | 29 Jan 2020 – 14 May 2021 | 472 | 15 May – 13 Jun 2021 | 30 |
| 3 | 29 Jan 2020 – 13 Jun 2021 | 502 | 14 Jun – 13 Jul 2021 | 30 |
| 4 | 29 Jan 2020 – 13 Jul 2021 | 532 | 14 Jul – 12 Aug 2021 | 30 |

The training window expands progressively as additional historical observations become available.

This structure preserves chronological ordering and allows the investigation of model behaviour across different demand conditions.

The current statistical implementation generates forecasts for the complete validation block after fitting each model to its corresponding training window. Consequently, the reported results represent preliminary block-based validation rather than the strict daily 24-hour forecasting protocol defined in Task 1.

This distinction is considered explicitly when interpreting the experimental results.

## 3. Statistical Forecasting Models

### 3.1 Model Selection and Justification

The selected statistical models represent different approaches to modelling time-series behaviour.

| Model | Main modelling characteristics |
|---|---|
| ETS | Adaptive level, trend and seasonal components |
| SARIMA | Autoregressive dependence, differencing and seasonal dynamics |
| SARIMAX | Autoregressive dependence combined with exogenous predictors |

ETS is selected because the exploratory analysis revealed strong daily seasonality and substantial changes in demand level.

SARIMA is selected to investigate whether explicit autoregressive and seasonal dependence can provide accurate forecasts without external predictors.

SARIMAX extends the autoregressive modelling framework by incorporating calendar information, historical demand features, weather conditions and operational indicators.

The comparison therefore investigates whether charging demand can be represented effectively using its own historical behaviour or whether additional explanatory information provides meaningful improvements.

### 3.2 Exponential Smoothing — ETS

Exponential smoothing methods represent time-series behaviour through recursively updated components describing the underlying level, trend and seasonality.

Recent observations receive greater importance through exponentially decreasing weights assigned to historical information.

The selected configuration uses the Holt-Winters additive exponential smoothing formulation, corresponding to an additive-error, additive-trend and additive-seasonality interpretation:

$$
ETS(A,A,A)
$$

The seasonal period is defined as:

$$
m = 24
$$

This configuration is motivated by the strong intraday seasonality identified in Task 1.

The additive Holt-Winters formulation can be represented through the following equations.

**Level component**

$$
\ell_t =
\alpha(y_t-s_{t-m})
+
(1-\alpha)(\ell_{t-1}+b_{t-1})
$$

**Trend component**

$$
b_t =
\beta(\ell_t-\ell_{t-1})
+
(1-\beta)b_{t-1}
$$

**Seasonal component**

$$
s_t =
\gamma(y_t-\ell_t)
+
(1-\gamma)s_{t-m}
$$

**Forecasting equation**

$$
\widehat{y}_{t+h}
=
\ell_t+hb_t+s_{t+h-m(k+1)}
$$

where:

- $\ell_t$ represents the estimated level.
- $b_t$ represents the estimated trend.
- $s_t$ represents the seasonal component.
- $\alpha$ represents the level smoothing parameter.
- $\beta$ represents the trend smoothing parameter.
- $\gamma$ represents the seasonal smoothing parameter.
- $m$ represents the seasonal period.
- $h$ represents the forecasting horizon.
- $k=\lfloor(h-1)/m\rfloor$.

The smoothing parameters determine how rapidly the model adapts to changes in the observed time series.

The model configuration is summarised below.

| Component | Configuration |
|---|---|
| Error interpretation | Additive |
| Trend | Additive |
| Seasonality | Additive |
| Seasonal period | 24 hours |
| Exogenous predictors | None |
| Parameter estimation | Numerical optimisation |

The model is implemented using `ExponentialSmoothing` from the `statsmodels.tsa.holtwinters` module.

The additive seasonal configuration is investigated because it can represent recurring hourly variations directly on the original demand scale, including periods with zero demand.

Unlike multiplicative seasonal formulations, additive exponential smoothing does not require strictly positive observations.

However, the additive formulation does not explicitly account for changes in seasonal amplitude or residual variance as demand increases.

### 3.3 Seasonal Autoregressive Integrated Moving Average — SARIMA

SARIMA extends the traditional ARIMA framework by incorporating seasonal autoregressive, differencing and moving-average components.

The general representation is:

$$
SARIMA(p,d,q)(P,D,Q)_s
$$

where:

| Parameter | Description |
|---|---|
| $p$ | Non-seasonal autoregressive order |
| $d$ | Non-seasonal differencing order |
| $q$ | Non-seasonal moving-average order |
| $P$ | Seasonal autoregressive order |
| $D$ | Seasonal differencing order |
| $Q$ | Seasonal moving-average order |
| $s$ | Seasonal period |

The general multiplicative seasonal representation is:

$$
\phi(B)\Phi(B^s)(1-B)^d(1-B^s)^D y_t
=
\theta(B)\Theta(B^s)\varepsilon_t
$$

where $B$ represents the backshift operator:

$$
By_t=y_{t-1}
$$

The selected configuration is:

$$
SARIMA(1,1,0)(1,0,0)_{24}
$$

The corresponding model equation is:

$$
(1-\phi B)(1-\Phi B^{24})(1-B)y_t
=
\varepsilon_t
$$

The configuration includes:

- A first-order non-seasonal autoregressive component.
- First-order differencing to address changes in the underlying demand level.
- A first-order seasonal autoregressive component with a 24-hour period.
- No explicit moving-average components.

The first-order differencing component is motivated by the substantial long-term changes in charging demand observed during the exploratory analysis.

The seasonal autoregressive component is intended to represent daily temporal dependence.

The selected configuration provides a relatively parsimonious starting point for investigating the suitability of autoregressive statistical models.

It should not be interpreted as a globally optimised SARIMA configuration, since an exhaustive search over alternative model orders is not conducted.

### 3.4 Seasonal Autoregressive Integrated Moving Average with Exogenous Variables — SARIMAX

SARIMAX extends the SARIMA framework by incorporating explanatory variables.

The observed demand can be represented as:

$$
y_t=\boldsymbol{\beta}^{\top}\mathbf{x}_t+u_t
$$

where:

- $\mathbf{x}_t$ represents the vector of exogenous predictors.
- $\boldsymbol{\beta}$ represents the corresponding regression coefficients.
- $u_t$ represents the stochastic component modelled through an ARIMA-type process.

The general formulation is:

$$
\phi(B)\Phi(B^s)(1-B)^d(1-B^s)^D
\left(y_t-\boldsymbol{\beta}^{\top}\mathbf{x}_t\right)
=
\theta(B)\Theta(B^s)\varepsilon_t
$$

The initial SARIMAX configuration is:

$$
SARIMAX(1,0,0)(0,0,0)_{24}
$$

Under this configuration:

$$
u_t=\phi u_{t-1}+\varepsilon_t
$$

The model therefore combines a regression component with first-order autoregressive disturbances.

Although the model is implemented using the SARIMAX class, the initial configuration does not contain an active seasonal autoregressive or moving-average component.

Daily and weekly information is instead represented indirectly through calendar variables and historical demand predictors.

The motivation for this configuration is to investigate whether the engineered predictors can explain recurring demand patterns without introducing additional seasonal autoregressive parameters.

The adequacy of this assumption is subsequently investigated through residual diagnostics.

### 3.5 Exogenous Predictor Groups

The exogenous predictors constructed in Task 1 are organised into four groups.

| Predictor group | Number of variables | Main information |
|---|---:|---|
| Calendar | 11 | Calendar attributes, cyclical encodings and time trend |
| Demand | 92 | Historical lags, demand totals and rolling statistics |
| Weather | 5 | Historical temperature, humidity and precipitation summaries |
| Operational | 14 | Historical charging outcomes and fault-related aggregates |
| Total | 122 | Combined explanatory information |

#### 3.5.1 Calendar Predictors

Calendar variables represent deterministic information associated with the forecasting timestamp.

These predictors include hourly, daily, weekly and monthly calendar characteristics, together with cyclical transformations and a linear time trend.

They provide information about recurring charging behaviour and long-term changes in demand.

#### 3.5.2 Historical Demand Predictors

Historical demand predictors include lagged observations at:

$$
1,\ 24,\ 48,\ 168,\ 336,\ 672
$$

hours.

Additional predictors include previous-day and previous-week demand totals, rolling means, rolling minima, rolling maxima, rolling standard deviations and zero-demand counts.

These variables represent short-term dependence, daily and weekly recurrence, longer historical patterns and changes in demand variability.

Historical demand information from the network and all three districts is incorporated into the predictor group.

#### 3.5.3 Weather Predictors

The weather predictor group includes:

- Mean temperature.
- Minimum temperature.
- Maximum temperature.
- Mean relative humidity.
- Total precipitation.

The purpose of these variables is to investigate whether historical weather conditions provide additional predictive information beyond calendar and demand patterns.

The operational methodology established in Task 1 specifies the use of previous-day weather summaries rather than future observed weather.

#### 3.5.4 Operational Predictors

The operational predictor group contains historical information associated with charging outcomes and fault-related indicators.

Daily sums and averages are constructed for seven operational variables, producing 14 predictors.

These variables are intended to investigate whether previous operational conditions contribute additional information about subsequent charging demand.

### 3.6 Progressive SARIMAX Configurations

Three SARIMAX configurations are evaluated to investigate the incremental contribution of external predictor groups.

| Configuration | Calendar | Demand | Weather | Operational | Predictors |
|---|---|---|---|---|---:|
| SARIMAX (Calendar + Demand) | Yes | Yes | No | No | 103 |
| SARIMAX (Calendar + Demand + Weather) | Yes | Yes | Yes | No | 108 |
| SARIMAX (Calendar + Demand + Weather + Operational) | Yes | Yes | Yes | Yes | 122 |

The autoregressive model orders are maintained across the three configurations.

This allows the incremental contribution of weather and operational information to be investigated while maintaining the same underlying statistical model structure.

The first configuration establishes a reference based on calendar information and historical demand.

The second configuration investigates whether weather information improves forecasting accuracy.

The third configuration investigates whether operational information provides additional improvements.

This progressive comparison evaluates the predictive usefulness of the selected feature groups. It does not establish causal relationships between external variables and charging demand.

### 3.7 Summary of Statistical Model Configurations

Five statistical model configurations are formally evaluated.

| Model | Configuration | Exogenous predictors |
|---|---|---:|
| ETS | Additive trend and additive seasonality, $m=24$ | 0 |
| SARIMA | $(1,1,0)(1,0,0)_{24}$ | 0 |
| SARIMAX (Calendar + Demand) | $(1,0,0)(0,0,0)_{24}$ | 103 |
| SARIMAX (Calendar + Demand + Weather) | $(1,0,0)(0,0,0)_{24}$ | 108 |
| SARIMAX (Calendar + Demand + Weather + Operational) | $(1,0,0)(0,0,0)_{24}$ | 122 |

Each configuration is evaluated independently for the four forecasting targets.

## 4. Statistical Model Evaluation Methodology

### 4.1 Model Fitting and Forecast Generation

The evaluation procedure iterates over the five statistical configurations, four chronological validation folds and four forecasting targets.

This produces:

$$
5 \times 4 \times 4=80
$$

model-fitting and validation experiments.

For each experiment, the corresponding training and validation observations are selected chronologically.

ETS parameters are estimated using numerical optimisation.

SARIMA and SARIMAX models are estimated using the state-space implementation available in `statsmodels`.

The original validation implementation allows up to 1,000 optimisation iterations for SARIMA and SARIMAX and disables the automatic enforcement of stationarity and invertibility constraints.

For models requiring exogenous information, the selected predictor groups are combined and aligned with the corresponding training and validation timestamps.

The fitted model generates forecasts for the validation period.

The current implementation uses the entire 720-hour validation block as the forecasting horizon for each fold, without generating a new forecast at every daily issuance time.

### 4.2 Evaluation Metrics

Forecasting performance is evaluated using the three metrics established in Task 1.

**Mean Absolute Error**

$$
MAE=
\frac{1}{n}
\sum_{i=1}^{n}|y_i-\widehat{y}_i|
$$

MAE measures the average absolute forecasting error in kWh.

**Root Mean Squared Error**

$$
RMSE=
\sqrt{
\frac{1}{n}
\sum_{i=1}^{n}(y_i-\widehat{y}_i)^2
}
$$

RMSE penalises large forecasting errors more strongly.

**Mean Absolute Scaled Error**

$$
MASE=
\frac{
\frac{1}{n}\sum_{i=1}^{n}|y_i-\widehat{y}_i|
}{
\frac{1}{N-24}\sum_{t=25}^{N}|y_t-y_{t-24}|
}
$$

The MASE denominator is calculated exclusively from the corresponding training observations.

The seasonal scaling period is 24 hours.

MASE provides a scale-independent measure that facilitates comparison between geographical targets with different demand magnitudes.

A value below 1 indicates that the validation MAE is lower than the average in-sample error of the daily seasonal naïve scaling reference.

It does not necessarily imply that the model outperforms the seasonal naïve method evaluated on the validation period.

### 4.3 Aggregation of Validation Results

For each statistical configuration and forecasting target, the evaluation metrics are aggregated across the four validation folds.

The mean provides an overall estimate of experimental forecasting accuracy:

$$
\overline{M}
=
\frac{1}{K}
\sum_{k=1}^{K}M_k
$$

The standard deviation provides information about variability across chronological validation periods:

$$
s_M=
\sqrt{
\frac{1}{K-1}
\sum_{k=1}^{K}(M_k-\overline{M})^2
}
$$

where $K=4$ represents the number of validation folds.

The combination of average performance and variability supports the investigation of both predictive accuracy and temporal stability.

## 5. Statistical Model Evaluation Results

### 5.1 Network-Level Forecasting Performance

The following table summarises the mean validation performance for the complete network.

| Model | MAE (kWh) | RMSE (kWh) | MASE |
|---|---:|---:|---:|
| **ETS** | **103.678** | **132.805** | **1.022** |
| SARIMA | 242.929 | 295.987 | 2.396 |
| SARIMAX (Calendar + Demand) | 132.843 | 161.299 | 1.310 |
| SARIMAX (Calendar + Demand + Weather) | 132.778 | 161.248 | 1.309 |
| SARIMAX (Calendar + Demand + Weather + Operational) | 133.621 | 161.988 | 1.317 |

ETS achieves the lowest values for all three evaluation metrics.

SARIMA produces substantially larger errors, indicating that the selected autoregressive and differencing configuration does not adequately represent the network demand process under the implemented validation conditions.

The incorporation of exogenous predictors through SARIMAX substantially improves performance relative to SARIMA.

However, none of the SARIMAX configurations achieves the accuracy obtained by ETS.

The introduction of weather information produces only a marginal improvement, while the inclusion of operational information slightly increases the forecasting errors.

### 5.2 Nanhu Forecasting Performance

| Model | MAE (kWh) | RMSE (kWh) | MASE |
|---|---:|---:|---:|
| **ETS** | **31.722** | **41.416** | **0.765** |
| SARIMA | 55.545 | 65.885 | 1.340 |
| SARIMAX (Calendar + Demand) | 33.778 | 43.786 | 0.815 |
| SARIMAX (Calendar + Demand + Weather) | 33.871 | 43.780 | 0.817 |
| SARIMAX (Calendar + Demand + Weather + Operational) | 33.691 | 43.884 | 0.813 |

ETS achieves the best overall performance.

However, the difference between ETS and SARIMAX is considerably smaller than that observed at network level.

All three SARIMAX configurations achieve MASE values below 1, indicating that their validation errors are lower than the corresponding seasonal scaling reference.

The inclusion of operational predictors produces a small improvement in MAE relative to the other SARIMAX configurations.

Nevertheless, the improvement is insufficient to outperform ETS.

Nanhu represents the geographical target for which SARIMAX is most competitive.

### 5.3 Tongxiang Forecasting Performance

| Model | MAE (kWh) | RMSE (kWh) | MASE |
|---|---:|---:|---:|
| **ETS** | **67.585** | **86.531** | **0.978** |
| SARIMA | 145.319 | 172.781 | 2.104 |
| SARIMAX (Calendar + Demand) | 83.631 | 101.255 | 1.211 |
| SARIMAX (Calendar + Demand + Weather) | 83.460 | 101.103 | 1.209 |
| SARIMAX (Calendar + Demand + Weather + Operational) | 84.338 | 101.767 | 1.221 |

ETS achieves the lowest forecasting errors and is the only evaluated statistical configuration with a MASE below 1 for Tongxiang.

SARIMA exhibits substantially weaker performance.

Weather predictors produce a marginal improvement relative to the Calendar + Demand configuration.

The inclusion of operational information increases all three evaluation metrics.

Given that Tongxiang represents the largest contribution to total network demand, its forecasting performance is particularly relevant to the overall charging-demand analysis.

### 5.4 Xiuzhou Forecasting Performance

| Model | MAE (kWh) | RMSE (kWh) | MASE |
|---|---:|---:|---:|
| **ETS** | **54.260** | **70.655** | **1.019** |
| SARIMA | 97.319 | 116.930 | 1.826 |
| SARIMAX (Calendar + Demand) | 64.456 | 79.453 | 1.210 |
| SARIMAX (Calendar + Demand + Weather) | 64.630 | 79.580 | 1.213 |
| SARIMAX (Calendar + Demand + Weather + Operational) | 65.260 | 80.111 | 1.225 |

ETS again achieves the lowest forecasting errors.

The Calendar + Demand configuration provides the best SARIMAX performance.

Neither weather nor operational predictors improve forecasting accuracy for this district.

Although ETS achieves the best overall performance, its MASE remains slightly above 1.

### 5.5 Overall Statistical Model Comparison

The results consistently identify ETS as the best-performing statistical configuration across all four forecasting targets.

| Target | Best model | MAE (kWh) | RMSE (kWh) | MASE |
|---|---|---:|---:|---:|
| Network | ETS | 103.678 | 132.805 | 1.022 |
| Nanhu | ETS | 31.722 | 41.416 | 0.765 |
| Tongxiang | ETS | 67.585 | 86.531 | 0.978 |
| Xiuzhou | ETS | 54.260 | 70.655 | 1.019 |

The results indicate that the adaptive representation of level, trend and daily seasonality is particularly effective for the charging-demand series.

The selected SARIMA configuration consistently produces the weakest performance.

SARIMAX substantially improves upon SARIMA, demonstrating that the combined regression and autoregressive formulation provides a more competitive representation of demand.

Nevertheless, the additional model complexity and explanatory information do not produce better results than ETS.

These findings concern the specific configurations and validation implementation investigated in this task and should not be generalised to all possible ETS, SARIMA or SARIMAX specifications.

## 6. Comparison with Baseline Forecasting Methods

### 6.1 Baseline Performance

The statistical models are compared with the three baseline methods established in Task 1:

- Naïve.
- Seasonal Naïve (24h).
- Seasonal Naïve (168h).

The following table compares their mean MAE values with those obtained by ETS.

| Target | Naïve | Seasonal Naïve (24h) | Seasonal Naïve (168h) | ETS |
|---|---:|---:|---:|---:|
| Network | 138.313 | 117.530 | 125.191 | **103.678** |
| Nanhu | 43.695 | 41.831 | 40.972 | **31.722** |
| Tongxiang | 94.334 | 80.664 | 85.792 | **67.585** |
| Xiuzhou | 73.575 | 68.982 | 70.194 | **54.260** |

Seasonal Naïve (24h) represents the strongest baseline for Network, Tongxiang and Xiuzhou.

For Nanhu, Seasonal Naïve (168h) achieves the lowest baseline MAE.

The results reinforce the importance of recurring daily and weekly charging patterns.

### 6.2 Relative Improvement over the Seasonal Naïve Benchmark

The relative MAE improvement is calculated as:

$$
Improvement(\%)=
\frac{
MAE_{\text{baseline}}-MAE_{\text{model}}
}{
MAE_{\text{baseline}}
}
\times100
$$

The following table compares ETS with the daily seasonal naïve baseline.

| Target | Seasonal Naïve (24h) MAE | ETS MAE | Relative improvement |
|---|---:|---:|---:|
| Network | 117.530 | 103.678 | 11.79% |
| Nanhu | 41.831 | 31.722 | 24.17% |
| Tongxiang | 80.664 | 67.585 | 16.21% |
| Xiuzhou | 68.982 | 54.260 | 21.34% |

When compared with the strongest baseline for each geographical target, the results are:

| Target | Strongest baseline | Baseline MAE | ETS MAE | Improvement |
|---|---|---:|---:|---:|
| Network | Seasonal Naïve (24h) | 117.530 | 103.678 | 11.79% |
| Nanhu | Seasonal Naïve (168h) | 40.972 | 31.722 | 22.58% |
| Tongxiang | Seasonal Naïve (24h) | 80.664 | 67.585 | 16.21% |
| Xiuzhou | Seasonal Naïve (24h) | 68.982 | 54.260 | 21.34% |

ETS achieves lower reported MAE than the strongest baseline for every forecasting target.

However, the baseline and statistical forecasting implementations must be aligned with the same forecast issuance schedule before these improvements can be interpreted as definitive operational forecasting gains.

### 6.3 Interpretation of MASE Results

ETS achieves MASE values below 1 for Nanhu and Tongxiang.

For Network and Xiuzhou, the corresponding values are slightly above 1.

This does not contradict the observed improvement over the validation-period seasonal naïve MAE.

The MASE denominator is calculated from historical training observations, while the baseline comparison uses errors obtained during the validation period.

Changes in demand level and variability can therefore result in differences between the historical scaling reference and the validation-period baseline performance.

## 7. Influence of Exogenous Predictors

### 7.1 Incremental Contribution of Weather Information

The contribution of weather information is investigated by comparing the Calendar + Demand configuration with the Calendar + Demand + Weather configuration.

| Target | Without weather MAE | With weather MAE | MAE difference |
|---|---:|---:|---:|
| Network | 132.843 | 132.778 | -0.065 |
| Nanhu | 33.778 | 33.871 | +0.093 |
| Tongxiang | 83.631 | 83.460 | -0.171 |
| Xiuzhou | 64.456 | 64.630 | +0.174 |

Negative differences represent improvements, while positive differences represent increases in forecasting error.

Weather information produces marginal improvements for Network and Tongxiang but slightly increases the MAE for Nanhu and Xiuzhou.

All absolute differences remain below 0.2 kWh.

The results therefore provide little evidence that the selected historical weather summaries substantially improve forecasting accuracy under the investigated model specification.

This does not establish that weather has no influence on EV charging behaviour.

Alternative weather representations, nonlinear relationships or genuine day-ahead weather forecasts could produce different results.

### 7.2 Incremental Contribution of Operational Information

The contribution of operational information is investigated by comparing the weather-inclusive configuration with the complete SARIMAX configuration.

| Target | Without operational MAE | With operational MAE | MAE difference |
|---|---:|---:|---:|
| Network | 132.778 | 133.621 | +0.843 |
| Nanhu | 33.871 | 33.691 | -0.180 |
| Tongxiang | 83.460 | 84.338 | +0.878 |
| Xiuzhou | 64.630 | 65.260 | +0.630 |

Operational information produces a small improvement for Nanhu.

For the remaining three targets, the introduction of operational predictors increases forecasting errors.

The additional 14 predictors therefore do not provide consistent improvements across geographical targets.

### 7.3 Model Complexity and Predictive Information

The SARIMAX configurations contain between 103 and 122 explanatory variables.

Despite this relatively large number of predictors, the results remain weaker than those obtained by ETS.

Several possible explanations can be considered:

- Redundancy between historical demand predictors.
- Correlation between calendar variables and seasonal demand patterns.
- Limited incremental information provided by weather and operational summaries.
- Inadequate representation of residual seasonal dependence.
- Increased estimation complexity.

These explanations represent hypotheses motivated by the experimental results rather than independently verified causes.

The findings demonstrate that increasing the number of predictors does not necessarily improve forecasting accuracy.

Model selection must therefore consider predictive performance, complexity and the operational availability of explanatory information.

## 8. ETS Residual Diagnostics

### 8.1 Residual Construction

Following the identification of ETS as the strongest statistical configuration, a detailed residual analysis is conducted.

The ETS model is fitted independently to the complete development period for each forecasting target.

Residuals are defined as:

$$
e_t=y_t-\widehat{y}_t
$$

where:

- $y_t$ represents the observed demand.
- $\widehat{y}_t$ represents the fitted demand value.
- $e_t$ represents the corresponding residual.

A positive residual indicates that observed demand exceeds the fitted value, while a negative residual indicates that the model overestimates the observation.

The residual extraction produces:

| Target | Number of residuals |
|---|---:|
| Network | 13,488 |
| Nanhu | 13,488 |
| Tongxiang | 13,488 |
| Xiuzhou | 13,488 |

The diagnostics are conducted exclusively on development-period fitted residuals.

They therefore assess in-sample model adequacy rather than independent forecasting accuracy.

### 8.2 Temporal Behaviour of ETS Residuals

The temporal representation of residuals allows the investigation of systematic bias, changes in variability, structural patterns and unusually large errors.

*[Insert figure: ETS Residuals — Network, Nanhu, Tongxiang and Xiuzhou]*

The residual series are generally centred around zero for all four targets.

No persistent positive or negative displacement is visually apparent.

However, the magnitude of the residuals changes throughout the development period.

Residual variability is particularly low during the initial months of 2020 and becomes substantially larger during periods of increased charging activity.

This behaviour is consistent with the exploratory findings from Task 1, which identified increasing demand levels and changing variability throughout the observation period.

Several large positive and negative residuals are also visible.

These observations suggest that, although ETS captures important components of demand behaviour, the assumption of constant residual variance may not be fully satisfied.

A formal heteroscedasticity test would be required to confirm this interpretation.

### 8.3 Residual Autocorrelation

The autocorrelation function is used to investigate whether temporal dependence remains after fitting the model.

The sample autocorrelation at lag $k$ can be expressed as:

$$
\widehat{\rho}_k=
\frac{
\sum_{t=k+1}^{N}(e_t-\overline{e})(e_{t-k}-\overline{e})
}{
\sum_{t=1}^{N}(e_t-\overline{e})^2
}
$$

Residual autocorrelation is investigated for lags up to 72 hours.

This range covers short-term dependence and three complete daily cycles.

*[Insert figure: ETS Residual Autocorrelation]*

The autocorrelation coefficients are generally close to zero across the four forecasting targets.

Nevertheless, small recurring patterns remain visible, particularly around daily seasonal lags.

The Network and Tongxiang series exhibit more noticeable residual dependence than Nanhu and Xiuzhou at several lags.

The graphical analysis suggests that ETS captures a substantial proportion of the original temporal structure.

However, the relatively small magnitude of individual autocorrelations does not establish that the residuals are statistically uncorrelated.

A formal Ljung-Box test is therefore conducted.

### 8.4 Ljung-Box Test

The Ljung-Box test investigates the joint significance of residual autocorrelations up to a specified lag.

The null and alternative hypotheses are:

$$
H_0:\rho_1=\rho_2=\cdots=\rho_m=0
$$

$$
H_1:\text{At least one autocorrelation is non-zero}
$$

The test statistic is:

$$
Q(m)=N(N+2)
\sum_{k=1}^{m}
\frac{\widehat{\rho}_k^2}{N-k}
$$

The selected lags are 24 and 48 hours.

The significance level is:

$$
\alpha=0.05
$$

The results are summarised below.

| Target | LB statistic (24h) | p-value (24h) | LB statistic (48h) | p-value (48h) |
|---|---:|---:|---:|---:|
| Network | 295.422 | 1.398 × 10⁻⁴⁸ | 393.473 | 9.098 × 10⁻⁵⁶ |
| Nanhu | 68.726 | 3.404 × 10⁻⁶ | 138.277 | 1.111 × 10⁻¹⁰ |
| Tongxiang | 222.093 | 5.216 × 10⁻³⁴ | 343.727 | 2.626 × 10⁻⁴⁶ |
| Xiuzhou | 94.585 | 2.479 × 10⁻¹⁰ | 141.587 | 3.619 × 10⁻¹¹ |

All p-values are below the selected significance level.

Consequently, the null hypothesis of no residual autocorrelation is rejected for every forecasting target at both selected lags.

The results demonstrate that statistically significant temporal dependence remains in the ETS residuals.

Nevertheless, the relatively large sample size of 13,488 observations increases the ability of the test to detect small departures from the null hypothesis.

The statistical significance of residual autocorrelation should therefore be considered together with its magnitude and the observed forecasting performance.

### 8.5 Residual Distribution

The distribution of ETS residuals is investigated using histograms.

*[Insert figure: ETS Residual Distribution]*

The residual distributions exhibit a pronounced concentration around zero.

However, the distributions are not perfectly symmetric and contain relatively long tails.

Positive residual tails are particularly noticeable for Nanhu and Xiuzhou.

This suggests that the model occasionally underestimates periods of stronger-than-expected charging demand.

The histograms also indicate the presence of extreme residual values, motivating a more detailed statistical characterisation.

### 8.6 Residual Summary Statistics

The following table summarises the principal descriptive statistics of the ETS residuals.

| Target | Mean | Median | Std | Skewness | Kurtosis | Min | Max |
|---|---:|---:|---:|---:|---:|---:|---:|
| Network | -0.004 | -5.738 | 106.331 | 0.232 | 1.187 | -603.177 | 501.144 |
| Nanhu | -0.007 | -4.505 | 43.982 | 0.603 | 1.968 | -218.231 | 262.758 |
| Tongxiang | -0.003 | -4.591 | 72.395 | 0.321 | 1.237 | -373.530 | 349.960 |
| Xiuzhou | -0.004 | -5.175 | 56.694 | 0.519 | 1.536 | -251.806 | 314.142 |

#### 8.6.1 Residual Mean and Bias

The residual means are extremely close to zero for all four targets.

This indicates that the fitted ETS models do not exhibit substantial average in-sample bias.

However, the residual medians are consistently negative.

The combination of approximately zero means and negative medians is consistent with the positively skewed distributions.

These results do not guarantee that the models are unbiased when forecasting previously unseen observations.

#### 8.6.2 Residual Dispersion

The largest residual standard deviation occurs at network level, reaching 106.331 kWh.

Among the districts, Tongxiang exhibits the largest residual standard deviation, followed by Xiuzhou and Nanhu.

These differences are consistent with the different demand magnitudes identified in Task 1.

Absolute residual dispersion should therefore not be interpreted independently of the scale of each forecasting target.

#### 8.6.3 Skewness

All four residual distributions exhibit positive skewness.

Nanhu presents the highest skewness, at 0.603, followed by Xiuzhou, at 0.519.

The positive skewness indicates that the residual distributions exhibit greater asymmetry towards positive errors.

This is consistent with occasional underestimation of unusually high demand.

#### 8.6.4 Kurtosis

The reported kurtosis values correspond to excess kurtosis, for which a normal distribution has a reference value of zero.

All four targets exhibit positive excess kurtosis.

Nanhu presents the highest value, at 1.968.

These results suggest heavier residual tails than those associated with a normal distribution.

Consequently, forecasting uncertainty based on constant-variance Gaussian assumptions should be interpreted cautiously.

### 8.7 ETS Residual Diagnostic Conclusions

The residual analysis identifies several important characteristics:

- Residual means are approximately zero.
- Residual autocorrelations are generally small.
- Statistically significant temporal dependence remains.
- Residual variability changes throughout the development period.
- Residual distributions exhibit positive skewness and positive excess kurtosis.

ETS therefore provides a strong representation of the principal demand components but does not completely explain the underlying stochastic process.

The residual diagnostics indicate potential opportunities for further model refinement.

## 9. Temporal and Spatial Stability

### 9.1 Temporal Stability

Temporal stability is investigated by comparing the MAE obtained by each statistical model across the four chronological validation folds.

*[Insert figure: Temporal Stability — Statistical Models]*

The results reveal differences in forecasting accuracy across the validation periods.

**Network**

ETS maintains the lowest MAE across all four folds.

However, its forecasting error increases progressively over the validation period.

The SARIMAX configurations exhibit a similar increasing pattern, while SARIMA remains substantially weaker.

**Nanhu**

ETS provides the lowest average MAE and remains highly competitive across the four folds.

The difference between ETS and SARIMAX is relatively small, particularly during the third validation fold.

SARIMA exhibits substantially greater fluctuations in forecasting accuracy.

**Tongxiang**

ETS maintains a clear advantage over the alternative statistical configurations.

Forecasting errors increase during the later validation folds.

The three SARIMAX configurations produce almost overlapping performance trajectories.

**Xiuzhou**

ETS consistently achieves the lowest MAE.

All statistical configurations exhibit increasing errors during the later validation periods, with the largest deterioration observed for SARIMA.

The temporal analysis indicates that forecasting difficulty changes throughout the development period.

The increasing errors observed in later folds may be associated with changes in demand level, variability or other temporal conditions.

However, the available results do not establish a definitive explanation for these changes.

ETS maintains the strongest overall relative performance, although its absolute forecasting errors are not constant across time.

### 9.2 Spatial Stability

Spatial stability is investigated using mean MASE across the four forecasting targets.

MASE is particularly useful for this analysis because the network and districts exhibit substantially different demand magnitudes.

*[Insert figure: Spatial Stability — Statistical Models]*

The following table summarises the results.

| Target | ETS | SARIMA | SARIMAX C+D | SARIMAX C+D+W | SARIMAX C+D+W+O |
|---|---:|---:|---:|---:|---:|
| Network | **1.022** | 2.396 | 1.310 | 1.309 | 1.317 |
| Nanhu | **0.765** | 1.340 | 0.815 | 0.817 | 0.813 |
| Tongxiang | **0.978** | 2.104 | 1.211 | 1.209 | 1.221 |
| Xiuzhou | **1.019** | 1.826 | 1.210 | 1.213 | 1.225 |

C = Calendar; D = Demand; W = Weather; O = Operational.

ETS achieves the lowest mean MASE for every geographical target.

Nanhu represents the target with the lowest scaled forecasting errors across the statistical configurations.

SARIMA exhibits the weakest spatial performance, particularly at network level.

The SARIMAX configurations produce very similar results across all four targets.

The addition of weather and operational predictors does not substantially alter their relative geographical performance.

### 9.3 Stability Analysis Conclusions

The combined temporal and spatial analyses indicate that ETS provides the most consistent relative forecasting performance.

Its advantage is observed across geographical targets and throughout most chronological validation comparisons.

Nevertheless, forecasting errors increase during several later validation periods.

This suggests that relative model superiority does not necessarily imply constant forecasting accuracy over time.

The results support the importance of monitoring model performance as charging-demand conditions evolve.

## 10. SARIMA Residual Diagnostics

### 10.1 Residual Construction

The selected SARIMA configuration is fitted independently to the complete development period for each forecasting target.

The initial residuals associated with the model's likelihood initialization period are excluded using the `loglikelihood_burn` attribute.

The resulting residual series contain:

| Target | Number of residuals | Convergence |
|---|---:|---|
| Network | 13,487 | True |
| Nanhu | 13,487 | True |
| Tongxiang | 13,487 | True |
| Xiuzhou | 13,487 | True |

All four diagnostic model fits report successful convergence.

However, numerical convergence does not establish that the selected model specification adequately represents the demand process.

### 10.2 SARIMA Residual Autocorrelation

The autocorrelation function is calculated for lags up to 72 hours.

*[Insert figure: SARIMA Residual Autocorrelation]*

The residual autocorrelation patterns are substantially more pronounced than those observed for ETS.

Negative autocorrelation is visible at short lags, particularly around the second hourly lag.

Recurring patterns are also observed around 24, 48 and 72 hours.

The presence of these patterns indicates that the selected SARIMA configuration does not fully represent the temporal dependence of the charging-demand series.

Despite the inclusion of a seasonal autoregressive component, substantial daily seasonal structure remains in the residuals.

The observed short-term negative autocorrelation may also motivate further investigation of the differencing order and alternative moving-average components.

However, additional model specifications would need to be evaluated before attributing these patterns to a particular modelling decision.

### 10.3 SARIMA Ljung-Box Test

The Ljung-Box test is conducted at lags of 24 and 48 hours.

A degrees-of-freedom adjustment of two is applied to account for the estimated non-seasonal and seasonal autoregressive orders.

| Target | LB statistic (24h) | p-value (24h) | LB statistic (48h) | p-value (48h) |
|---|---:|---:|---:|---:|
| Network | 2,028.682 | ≈ 0 | 3,264.381 | ≈ 0 |
| Nanhu | 1,500.644 | 2.177 × 10⁻³⁰⁴ | 2,550.869 | ≈ 0 |
| Tongxiang | 1,532.711 | 2.927 × 10⁻³¹¹ | 2,722.753 | ≈ 0 |
| Xiuzhou | 1,622.404 | ≈ 0 | 2,525.956 | ≈ 0 |

The p-values reported as zero result from numerical underflow and should be interpreted as extremely small probabilities rather than exact mathematical zeros.

The null hypothesis of no residual autocorrelation is rejected for all forecasting targets.

The Ljung-Box statistics are considerably larger than those obtained for ETS.

These findings are consistent with the weaker forecasting performance observed for the selected SARIMA configuration.

## 11. SARIMAX Residual Diagnostics

### 11.1 Residual Construction

The three SARIMAX configurations are fitted to the complete development period for each forecasting target.

The corresponding exogenous predictor groups are aligned with the hourly demand observations.

A total of 12 diagnostic model fits are performed.

| Configuration | Targets | Residuals per target | Successful convergence |
|---|---:|---:|---:|
| Calendar + Demand | 4 | 13,488 | 4/4 |
| Calendar + Demand + Weather | 4 | 13,488 | 4/4 |
| Calendar + Demand + Weather + Operational | 4 | 13,488 | 4/4 |

All diagnostic fits report successful numerical convergence.

The residual series are retained for subsequent statistical comparison.

### 11.2 Diagnostic Estimation Considerations

The SARIMA and SARIMAX diagnostic fits preserve the model orders and predictor groups used in the original validation experiments.

However, the diagnostic implementation uses the default stationarity and invertibility enforcement settings and the default optimisation iteration limit.

These settings differ from those used in the original validation loop.

Consequently, the residual diagnostics represent closely related model configurations rather than exact reproductions of every original validation estimation condition.

This distinction should be considered when relating the residual results to forecasting performance.

## 12. Comparative Residual Diagnostics

### 12.1 Residual Dispersion Comparison

The residual standard deviation provides an indication of the magnitude of unexplained in-sample demand variability.

| Target | ETS | SARIMA | SARIMAX C+D | SARIMAX C+D+W | SARIMAX C+D+W+O |
|---|---:|---:|---:|---:|---:|
| Network | **106.331** | 145.999 | 136.962 | 136.952 | 136.933 |
| Nanhu | **43.982** | 57.912 | 51.321 | 51.313 | 51.291 |
| Tongxiang | **72.395** | 96.663 | 86.333 | 86.322 | 86.312 |
| Xiuzhou | **56.694** | 75.052 | 65.386 | 65.377 | 65.359 |

ETS achieves the lowest residual standard deviation for every forecasting target.

SARIMA exhibits the largest residual dispersion.

The SARIMAX configurations provide intermediate results.

The introduction of weather and operational information produces only marginal reductions in residual dispersion.

These findings indicate that the additional explanatory variables provide limited improvements in in-sample fit.

The results are also consistent with the absence of substantial improvements in validation forecasting accuracy.

### 12.2 Residual Distribution Comparison

The residual means remain close to zero across the statistical configurations.

However, all models exhibit positive residual skewness and positive excess kurtosis.

The SARIMAX configurations exhibit particularly pronounced positive skewness for Nanhu and Xiuzhou.

For example, the complete SARIMAX configuration produces skewness values of approximately 1.087 for Nanhu and 0.951 for Xiuzhou.

These results indicate that incorporating external predictors does not eliminate residual asymmetry or the occurrence of extreme errors.

### 12.3 Comparative Ljung-Box Analysis

The Ljung-Box test is extended to three temporal horizons:

- 24 hours.
- 48 hours.
- 168 hours.

The 168-hour lag corresponds to a complete weekly cycle.

The comparative implementation uses the same unadjusted degrees-of-freedom setting across the statistical configurations.

The resulting statistics are therefore primarily interpreted as comparative indicators of accumulated residual autocorrelation.

#### Ljung-Box Statistics — 24 Hours

| Target | ETS | SARIMA | SARIMAX C+D | SARIMAX C+D+W | SARIMAX C+D+W+O |
|---|---:|---:|---:|---:|---:|
| Network | **295.422** | 2,028.682 | 5,248.246 | 5,251.251 | 5,260.402 |
| Nanhu | **68.726** | 1,500.644 | 3,595.478 | 3,602.486 | 3,626.533 |
| Tongxiang | **222.093** | 1,532.711 | 3,159.637 | 3,165.924 | 3,174.684 |
| Xiuzhou | **94.585** | 1,622.404 | 2,510.083 | 2,513.654 | 2,524.087 |

#### Ljung-Box Statistics — 48 Hours

| Target | ETS | SARIMA | SARIMAX C+D | SARIMAX C+D+W | SARIMAX C+D+W+O |
|---|---:|---:|---:|---:|---:|
| Network | **393.473** | 3,264.381 | 10,862.594 | 10,867.343 | 10,882.696 |
| Nanhu | **138.277** | 2,550.869 | 7,739.233 | 7,750.072 | 7,793.509 |
| Tongxiang | **343.727** | 2,722.753 | 6,425.458 | 6,436.701 | 6,453.115 |
| Xiuzhou | **141.587** | 2,525.956 | 5,266.059 | 5,273.365 | 5,289.528 |

#### Ljung-Box Statistics — 168 Hours

| Target | ETS | SARIMA | SARIMAX C+D | SARIMAX C+D+W | SARIMAX C+D+W+O |
|---|---:|---:|---:|---:|---:|
| Network | **677.237** | 7,668.084 | 38,567.049 | 38,583.939 | 38,640.214 |
| Nanhu | **404.338** | 6,603.098 | 27,885.191 | 27,926.500 | 28,062.553 |
| Tongxiang | **731.313** | 7,536.252 | 22,376.195 | 22,413.959 | 22,480.185 |
| Xiuzhou | **389.494** | 6,155.115 | 18,422.054 | 18,445.459 | 18,501.737 |

All statistical configurations produce highly significant Ljung-Box results under the implemented test settings.

Nevertheless, substantial differences are observed in the magnitude of the statistics.

ETS consistently achieves the lowest Ljung-Box statistic across every geographical target and selected temporal horizon.

SARIMA exhibits substantially stronger accumulated residual autocorrelation.

The SARIMAX configurations produce the largest statistics, particularly at the weekly horizon.

### 12.4 Graphical Comparison of Residual Autocorrelation

*[Insert figure: Statistical Models — Residual Autocorrelation Comparison]*

The Ljung-Box statistics are represented using a logarithmic vertical scale because their magnitudes differ substantially between statistical configurations.

The graphical comparison reinforces the following observations:

- ETS produces substantially lower accumulated residual autocorrelation.
- SARIMA retains considerable temporal dependence.
- SARIMAX exhibits the strongest accumulated residual dependence.
- The three SARIMAX configurations produce almost identical diagnostic results.

Although SARIMAX improves forecasting accuracy relative to SARIMA, it exhibits stronger accumulated residual autocorrelation.

This demonstrates that lower forecasting errors and lower residual autocorrelation do not necessarily occur simultaneously.

Both predictive performance and residual adequacy must therefore be considered when assessing statistical forecasting models.

## 13. Residual Seasonality and Multiple Seasonal Patterns

### 13.1 Seasonal Autocorrelation Analysis

The previous Ljung-Box analysis evaluates accumulated residual autocorrelation across multiple lags.

To investigate seasonal dependence more directly, individual autocorrelation coefficients are extracted at:

$$
k\in\{24,48,168\}
$$

These lags represent:

| Lag | Temporal interpretation |
|---|---|
| 24 hours | One complete daily cycle |
| 48 hours | Two complete daily cycles |
| 168 hours | One complete weekly cycle |

The analysis investigates whether daily and weekly seasonal dependence remains after fitting each statistical configuration.

### 13.2 ETS Residual Seasonality

| Target | ACF (24h) | ACF (48h) | ACF (168h) |
|---|---:|---:|---:|
| Network | 0.0169 | -0.0020 | 0.0162 |
| Nanhu | -0.0045 | 0.0014 | 0.0297 |
| Tongxiang | 0.0362 | 0.0030 | 0.0060 |
| Xiuzhou | 0.0093 | 0.0036 | 0.0077 |

The ETS residual autocorrelations are close to zero at all three selected seasonal lags.

The largest absolute coefficient is 0.0362, observed for Tongxiang at 24 hours.

These results indicate that the additive daily seasonal component captures a substantial proportion of recurring demand behaviour.

The low autocorrelation at 168 hours also suggests that little dependence remains at this particular weekly lag.

However, ETS contains only one explicit seasonal period, and these results do not demonstrate that weekly seasonality has been modelled independently.

### 13.3 SARIMA Residual Seasonality

| Target | ACF (24h) | ACF (48h) | ACF (168h) |
|---|---:|---:|---:|
| Network | -0.1750 | 0.1554 | 0.1546 |
| Nanhu | -0.0694 | 0.1624 | 0.1662 |
| Tongxiang | -0.0951 | 0.1604 | 0.1579 |
| Xiuzhou | -0.0701 | 0.1599 | 0.1525 |

SARIMA exhibits substantially larger seasonal autocorrelation coefficients.

Negative dependence remains at 24 hours, while positive dependence is observed at 48 and 168 hours.

The consistency of these patterns across geographical targets suggests that the selected SARIMA configuration does not adequately represent recurring temporal behaviour.

The results motivate the investigation of alternative autoregressive, differencing and moving-average orders.

### 13.4 SARIMAX Residual Seasonality

The following table summarises the residual autocorrelation coefficients for the Calendar + Demand configuration.

| Target | ACF (24h) | ACF (48h) | ACF (168h) |
|---|---:|---:|---:|
| Network | 0.3692 | 0.3639 | 0.3592 |
| Nanhu | 0.2827 | 0.2940 | 0.2879 |
| Tongxiang | 0.2989 | 0.2831 | 0.2717 |
| Xiuzhou | 0.2753 | 0.2723 | 0.2579 |

The coefficients are consistently positive and substantially larger than those obtained for ETS.

Network exhibits the strongest residual seasonal dependence.

The weather-inclusive and complete SARIMAX configurations produce almost identical results.

For the complete SARIMAX configuration, the corresponding coefficients are:

| Target | ACF (24h) | ACF (48h) | ACF (168h) |
|---|---:|---:|---:|
| Network | 0.3697 | 0.3640 | 0.3592 |
| Nanhu | 0.2838 | 0.2946 | 0.2885 |
| Tongxiang | 0.2993 | 0.2832 | 0.2723 |
| Xiuzhou | 0.2758 | 0.2726 | 0.2579 |

The introduction of weather and operational information does not meaningfully reduce residual seasonal dependence.

This indicates that the additional predictor groups do not resolve the principal temporal limitations of the initial SARIMAX specification.

### 13.5 Representation of Multiple Seasonal Patterns

The statistical configurations represent seasonal information through different mechanisms.

| Model | Explicit daily seasonality | Explicit weekly seasonality | Calendar and historical predictors |
|---|---|---|---|
| ETS | Yes | No | No |
| SARIMA | Yes | No | No |
| SARIMAX Original | No | No | Yes |

ETS and SARIMA explicitly represent a 24-hour seasonal period.

The original SARIMAX configurations represent daily and weekly information indirectly through calendar variables and historical demand predictors.

However, none of the formally evaluated configurations contains separate explicit stochastic components for both daily and weekly seasonality.

The residual analysis demonstrates that these modelling approaches differ substantially in their ability to capture seasonal dependence.

ETS achieves the smallest remaining autocorrelation at the selected daily and weekly lags.

The original SARIMAX configurations exhibit substantial unexplained dependence, motivating an additional seasonal configuration experiment.

## 14. Complementary Seasonal SARIMAX Experiment

### 14.1 Motivation

The residual diagnostics reveal substantial autocorrelation in the original SARIMAX configurations.

A possible explanation is the absence of an explicit seasonal autoregressive component.

Although the models include calendar variables and historical demand predictors, these variables may not completely represent the seasonal structure of the stochastic disturbances.

An additional experiment is therefore conducted to investigate whether explicitly incorporating daily seasonal autoregression improves residual adequacy.

### 14.2 Experimental Configuration

The experiment is restricted to the Network target and uses the Calendar + Demand predictor configuration.

The original model is:

$$
SARIMAX(1,0,0)(0,0,0)_{24}
$$

The experimental model is:

$$
SARIMAX(1,0,0)(1,0,0)_{24}
$$

The non-seasonal model order and exogenous predictor groups are maintained.

The only model-order modification is the introduction of a first-order seasonal autoregressive component.

| Parameter | Original SARIMAX | Seasonal SARIMAX |
|---|---:|---:|
| Non-seasonal AR order | 1 | 1 |
| Non-seasonal differencing | 0 | 0 |
| Non-seasonal MA order | 0 | 0 |
| Seasonal AR order | 0 | 1 |
| Seasonal differencing | 0 | 0 |
| Seasonal MA order | 0 | 0 |
| Seasonal period | 24 | 24 |
| Exogenous predictors | 103 | 103 |

The modified stochastic component can be expressed as:

$$
(1-\phi B)(1-\Phi B^{24})u_t
=
\varepsilon_t
$$

Expanding the expression gives:

$$
u_t=
\phi u_{t-1}
+
\Phi u_{t-24}
-
\phi\Phi u_{t-25}
+
\varepsilon_t
$$

The seasonal configuration therefore explicitly represents dependence associated with the same hour of the previous day, together with its interaction with the non-seasonal autoregressive component.

### 14.3 Experimental Results

The seasonal SARIMAX diagnostic fit reports successful convergence.

The resulting residual statistics are:

| Indicator | Result |
|---|---:|
| Convergence | True |
| Residual standard deviation | 123.6025 |
| ACF (24h) | -0.1234 |
| ACF (48h) | 0.1752 |
| ACF (168h) | 0.1747 |

The results indicate a reduction in residual dispersion and in the magnitude of autocorrelation at the selected seasonal lags.

However, considerable residual dependence remains.

The negative autocorrelation at 24 hours indicates that the daily seasonal relationship has not been completely removed.

### 14.4 Comparison with ETS and Original SARIMAX

The experimental configuration is compared with the original Calendar + Demand SARIMAX model and ETS.

| Model | Residual Std | ACF (24h) | ACF (48h) | ACF (168h) |
|---|---:|---:|---:|---:|
| **ETS** | **106.3311** | **0.0169** | **-0.0020** | **0.0162** |
| SARIMAX Original | 136.9622 | 0.3692 | 0.3639 | 0.3592 |
| SARIMAX Seasonal | 123.6025 | -0.1234 | 0.1752 | 0.1747 |

The introduction of the seasonal autoregressive component reduces residual standard deviation by:

$$
\frac{136.9622-123.6025}{136.9622}
\times100
\approx9.75\%
$$

The relative reduction in absolute residual autocorrelation is summarised below.

| Indicator | Original SARIMAX | Seasonal SARIMAX | Relative reduction |
|---|---:|---:|---:|
| Residual standard deviation | 136.9622 | 123.6025 | 9.75% |
| Absolute ACF (24h) | 0.3692 | 0.1234 | 66.58% |
| Absolute ACF (48h) | 0.3639 | 0.1752 | 51.86% |
| Absolute ACF (168h) | 0.3592 | 0.1747 | 51.36% |

The explicit seasonal autoregressive component reduces the magnitude of residual autocorrelation by more than 50% at all three selected lags.

This supports the hypothesis that the absence of an explicit seasonal component contributes to the limitations of the original SARIMAX configuration.

Nevertheless, ETS continues to exhibit the lowest residual standard deviation and the smallest absolute seasonal autocorrelation coefficients.

The residual standard deviation of the seasonal SARIMAX remains approximately 16.24% higher than that of ETS.

### 14.5 Interpretation and Limitations

The complementary experiment demonstrates that changes in the seasonal model specification can substantially improve the in-sample adequacy of SARIMAX.

The reduction in autocorrelation at 168 hours also indicates that modelling daily dependence can reduce residual dependence observed at weekly lags.

However, the experimental model does not explicitly incorporate a separate weekly seasonal component.

Furthermore, the experiment is restricted to:

- The Network target.
- The Calendar + Demand predictor group.
- The complete development period.
- In-sample residual diagnostics.

The seasonal SARIMAX configuration is not evaluated through the same four-fold temporal validation procedure used for the five original statistical configurations.

Consequently, the observed improvements cannot be interpreted as demonstrated improvements in out-of-sample forecasting accuracy.

The seasonal configuration should be considered a candidate for further investigation rather than a validated replacement for ETS.

## 15. Overall Statistical Model Assessment

### 15.1 Comparative Assessment

The statistical forecasting models are assessed according to their predictive accuracy, temporal stability, spatial stability and residual adequacy.

| Evaluation criterion | ETS | SARIMA | SARIMAX |
|---|---|---|---|
| Mean validation accuracy | Best | Weakest | Intermediate |
| Spatial performance | Best across all targets | Weak | Intermediate |
| Temporal performance | Strongest overall | Generally weak | Intermediate |
| Residual standard deviation | Lowest | Highest | Intermediate |
| Accumulated residual autocorrelation | Lowest | Substantial | Highest |
| Daily seasonal representation | Effective | Incomplete | Limited in original specification |
| External predictor integration | Not supported by selected formulation | None | Supported |
| Model complexity | Relatively low | Moderate | Higher |
| Remaining statistical limitations | Present | Substantial | Substantial |

ETS provides the strongest overall experimental performance.

The results indicate that an adaptive representation of demand level, trend and daily seasonality is more effective than the investigated autoregressive configurations.

SARIMA performs poorly across all geographical targets and retains substantial residual temporal structure.

SARIMAX improves predictive accuracy relative to SARIMA but does not outperform ETS.

The progressive inclusion of weather and operational information produces limited improvements.

The complementary seasonal experiment indicates that SARIMAX may benefit more from improvements in its temporal specification than from simply increasing the number of explanatory variables.

### 15.2 Preliminary Model Selection

Based on the available validation results, ETS is selected as the preferred statistical candidate for all four forecasting targets.

| Target | Preferred statistical candidate | Mean MAE | Mean RMSE | Mean MASE |
|---|---|---:|---:|---:|
| Network | ETS | 103.678 | 132.805 | 1.022 |
| Nanhu | ETS | 31.722 | 41.416 | 0.765 |
| Tongxiang | ETS | 67.585 | 86.531 | 0.978 |
| Xiuzhou | ETS | 54.260 | 70.655 | 1.019 |

The selection is supported by several complementary findings:

1. ETS achieves the lowest mean MAE, RMSE and MASE for every forecasting target.
2. ETS achieves lower reported MAE than the strongest baseline for each target.
3. ETS maintains the strongest overall temporal and spatial performance.
4. ETS produces the lowest residual standard deviation across all targets.
5. ETS exhibits substantially weaker residual autocorrelation than SARIMA and SARIMAX.
6. ETS represents daily seasonality without requiring a large number of explanatory variables.

Nevertheless, the selection remains preliminary until the statistical configurations are evaluated under a common operational day-ahead forecasting protocol.

## 16. Methodological Limitations and Further Development

### 16.1 Operational Forecasting Horizon

The forecasting protocol established in Task 1 defines a daily issuance time of 00:00 and a forecasting horizon of 24 hours.

However, the current statistical validation implementation generates forecasts for the entire 30-day validation period:

$$
30\times24=720\text{ hours}
$$

This differs from generating a new 24-hour forecast at the beginning of each validation day.

The distinction is particularly important for adaptive statistical models because their forecasting states could be updated as additional observations become available.

Consequently, the reported metrics should be interpreted as preliminary block-based forecasting results.

A strictly operational evaluation would require successive daily forecasts, with all information restricted to the corresponding issuance time.

### 16.2 Availability of Exogenous Predictors

The SARIMAX implementation receives the exogenous predictor matrix corresponding to the complete validation period.

Calendar variables are deterministically available in advance.

However, historical demand, weather and operational predictors must be constructed relative to the forecast origin.

Even when weather and operational summaries are shifted by one day, their values for later days within a 30-day forecasting block may depend on observations that were unavailable at the beginning of that block.

Similarly, short-term demand lags and rolling statistics require particular attention when generating multi-step forecasts.

The current evaluation does not establish that every supplied exogenous predictor is available at the corresponding forecast issuance time.

Therefore, potential information leakage cannot be excluded.

### 16.3 Forecasting Strategy

Task 1 establishes a direct multi-step forecasting strategy involving horizon-specific models.

The statistical models investigated in Task 2 instead use their native multi-step forecasting mechanisms.

These approaches are not equivalent.

Statistical models can legitimately generate multi-step forecasts without fitting a separate model for each horizon, provided that their evaluation follows the same operational information constraints.

The methodological distinction must nevertheless be made explicit when comparing statistical models with subsequent forecasting approaches.

### 16.4 Model Specification and Optimisation

The evaluated statistical configurations represent selected model specifications rather than exhaustively optimised model families.

Alternative configurations could investigate:

- Damped trend components.
- Alternative autoregressive and moving-average orders.
- Different differencing strategies.
- Explicit weekly seasonality.
- Multiple seasonal components.
- More parsimonious exogenous predictor groups.

The complementary seasonal SARIMAX experiment demonstrates that modifying the seasonal specification can substantially change residual behaviour.

However, further optimisation would require additional temporal validation.

### 16.5 Residual Diagnostic Limitations

The residual diagnostics are calculated from models fitted to the complete development period.

They therefore assess in-sample statistical adequacy rather than independent forecasting errors.

The diagnostic SARIMA and SARIMAX estimation settings also differ from the original validation settings regarding stationarity enforcement, invertibility enforcement and optimisation iteration limits.

Furthermore, the comparative Ljung-Box implementation does not adjust the degrees of freedom separately for each statistical configuration.

The resulting diagnostics remain useful for identifying relative differences in residual behaviour, but these limitations should be considered when drawing formal statistical conclusions.

### 16.6 Forecasting Target Definition

The implemented statistical models forecast hourly charging-energy demand, measured in kWh, consistently with the time series constructed in Task 1.

Charging-energy demand and the number of charging sessions starting within an hour represent different forecasting targets.

A session-count series would instead be defined as:

$$
C_t=
\sum_i
\mathbb{1}
\left(
\text{Start Time}_i\in[t,t+1\text{ hour})
\right)
$$

where $\mathbb{1}$ represents the indicator function.

The current energy-based target should therefore not be interpreted as a prediction of the number of charging sessions.

If the required forecasting target is the number of session starts, the corresponding time series and forecasting experiments would need to be constructed using transaction counts rather than aggregated energy consumption.

### 16.7 Independent Final Evaluation

The final chronological test period remains reserved for subsequent evaluation.

The results presented in this task concern development-period validation and residual diagnostics.

No final independent test performance is reported.

A definitive model assessment requires an operationally consistent evaluation on the independent test period after model specification and selection decisions have been completed.

## 17. Conclusion

Task 2 investigates the application of statistical forecasting methods to hourly EV charging demand at network and district levels.

Five statistical configurations are evaluated, including additive exponential smoothing, SARIMA and three SARIMAX variants incorporating progressively larger groups of explanatory variables.

The experimental results consistently identify ETS as the strongest statistical configuration.

ETS achieves mean MAE values of 103.678 kWh for Network, 31.722 kWh for Nanhu, 67.585 kWh for Tongxiang and 54.260 kWh for Xiuzhou.

The model also achieves the lowest RMSE and MASE across all four forecasting targets.

Compared with the strongest reported baseline for each target, ETS reduces MAE by approximately 11.79% for Network, 22.58% for Nanhu, 16.21% for Tongxiang and 21.34% for Xiuzhou.

The temporal and spatial stability analyses demonstrate that ETS maintains the strongest overall relative performance across geographical targets and chronological validation periods.

Nevertheless, forecasting accuracy changes over time, particularly during later validation folds.

The progressive SARIMAX experiments indicate that the selected historical weather and operational predictors provide limited additional predictive information beyond calendar and historical demand features.

The residual diagnostics reinforce the comparative advantages of ETS.

Although statistically significant temporal dependence remains, ETS exhibits substantially lower residual dispersion and accumulated autocorrelation than SARIMA and SARIMAX.

The analysis also identifies non-constant residual variability, positive skewness and heavy-tailed residual distributions, indicating that the demand process is not completely explained by the investigated statistical models.

A complementary SARIMAX experiment introduces an explicit daily seasonal autoregressive component.

This modification reduces residual standard deviation by approximately 9.75% and absolute residual autocorrelation by more than 50% at the selected daily and weekly lags.

However, the experimental configuration remains weaker than ETS according to the investigated residual indicators and has not been independently validated for forecasting performance.

Overall, the results demonstrate the importance of appropriately representing temporal dependence and seasonality rather than relying exclusively on increasingly complex predictor sets.

**ETS is therefore identified as the preferred preliminary statistical forecasting candidate for all four geographical targets.**

The findings establish a statistical reference for subsequent forecasting experiments and model comparisons.

However, definitive operational model selection requires alignment with the daily 24-hour issuance protocol, verification of predictor availability, confirmation of the required forecasting target and evaluation on the independent chronological test period.