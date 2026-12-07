# Blog Post 10: Better Bus Forecasts—for Weekdays or Weekends?

This guide reproduces the comparison of Ridge regression, random forest and boosted trees with a weekly benchmark. It also recreates the weekday/weekend error chart and the accumulated local effects (ALE) plot. The article and all R code are in the same Quarto file. [Article URL](https://leebaba999.github.io/aeds-website/blog/posts/post10/) · [Source](index.qmd)

## Data

The analysis uses the official [MTA Daily Ridership and Traffic dataset](https://data.ny.gov/d/sayj-mze2), selecting the **Bus** observations from **January 1, 2022 through December 31, 2025**.

| File | What it supplies |
| --- | --- |
| `blog10_mta_bus.csv` | A saved snapshot of 1,461 daily bus ridership estimates, including dates, transportation mode and ride counts. |

On the first render, the code downloads this file from the official API and saves it beside `index.qmd`. Later renders reuse that local snapshot. Keep the CSV with the Quarto source in the repository: downloading a new copy may produce different results if the MTA revises historical estimates. No API key is required.

The predictors are weekday indicators, seasonal sine/cosine terms, and ridership 7, 14 and 28 days earlier. The first 28 observations supply lag history and are excluded from the modeling table. The code checks for missing values, duplicate dates and gaps in the daily sequence.

The snapshot records rides, not unique passengers. Ridership variables, predictions, MAE, RMSE and ALE values in the analysis outputs use **thousands of rides**. Weekday indicators and seasonal coordinates are dimensionless.

## Reproduce

Use Quarto and R. The numerical results below were checked with **R 4.4.2**, `ranger` **0.18.0** and `xgboost` **3.2.1.1**. In a fresh R installation, run this in the R Console:

```r
install.packages(c("knitr", "rmarkdown", "ggplot2", "ranger", "xgboost"))
```

The Quarto setup also attempts to install missing packages. Ridge regression is implemented directly in base R, so `glmnet` is not required.

Open `blog/posts/post10/index.qmd` in RStudio and click **Render**. From a Terminal at the repository root, the equivalent command is:

```sh
quarto render blog/posts/post10/index.qmd
```

Every render refits the models and rebuilds the article, while reusing the saved input snapshot. Supporting outputs are written beside `index.qmd`:

| Files | Contents |
| --- | --- |
| `blog10_scores.csv`, `blog10_tuning.csv` | Overall errors, candidate settings and validation scores. |
| `blog10_folds.csv`, `blog10_training_dates.csv` | Validation windows and final training dates. |
| `blog10_predictions.csv`, `blog10_day_types.csv` | Daily holdout predictions and weekday/weekend results. |
| `blog10_ale.csv`, `blog10_ale_bins.csv` | ALE curve values, bin counts and local prediction changes. |
| `blog10_day_types.png`, `blog10_ale.png` | Standalone copies of both figures. |
| `blog10_source_url.txt`, `blog10_session.txt` | Exact data query and R environment details. |

## Check the results

Validation covers **2023 Q4 through 2024 Q3**. Each fold uses 365 training dates followed by a seven-day gap. Settings and the candidate forecasting rule are selected using MAE pooled across all validation days.

Final training runs from **December 26, 2023 through December 24, 2024**. The fitted models remain fixed throughout the **365 days of 2025**, while lagged inputs update with earlier observed counts. The seven-day data-availability assumption is not a reconstruction of historical releases. Because 2025 was inspected in an earlier draft, this is a retrospective holdout comparison rather than fresh independent confirmation.

All errors below are in **thousands of rides per day**; lower is better.

| Forecast | Validation MAE | 2025 MAE | 2025 RMSE |
| --- | ---: | ---: | ---: |
| Last week | 90.173 | 97.115 | 173.586 |
| Ridge regression | 87.483 | 101.240 | 148.407 |
| Random forest | 75.175 | 101.044 | 139.083 |
| Boosted trees | 78.952 | 97.262 | 139.219 |

Validation selects the **random forest**, with 300 trees, three candidate predictors per split and `min.node.size = 5`. The weekly benchmark nevertheless has the lowest overall 2025 MAE. The forest reduces RMSE by **19.9%**, but its MAE is **4.0% higher**, so the article recommends retaining the weekly rule for now.

The first figure separates **261 weekdays** and **104 weekend days**. Relative to each group's weekly benchmark, the forest's MAE is **5.0% higher on weekdays** and **1.1% lower on weekends**. Boosting's MAE is **3.1% lower on weekdays** and **17.8% higher on weekends**. These are descriptive comparisons, not evidence that switching models by day type would reliably improve forecasts.

The second figure explains the forest using ten-bin ALE calculated from its final training inputs. Between the 10th and 90th percentiles of `lag7`, the estimated effect increases by approximately **167,184 rides**. The curve is relatively flat around **1.26–1.35 million** previous-week rides. It describes the fitted model's response, not a causal effect or a real-world demand threshold.