# Blog Post 9: Would I Trust a Stock Picker That More Than Doubled $100?

This guide reproduces the class-game comparison, the forecast accuracy table and the backtest of a $100 portfolio. The article and all of the R code are in the same Quarto file. [Published article](https://leebaba999.github.io/aeds-website/blog/posts/post9/) · [Source](index.qmd)

## Data

The analysis uses the following three files from a fixed snapshot of the class data. Keeping that snapshot matters because adjusted prices can change when a data provider revises a series. [Browse the input files](https://github.com/Changlin-DU/Stock_Returns/tree/ff987ed36c83bf17f9644aa0e65304515e37c788/data/raw)

| File | What it supplies |
| --- | --- |
| `Full_Results.xlsx` | Ending balances for the intuition and indicator portfolios of 45 teams. |
| `stock_prices_2022-01-01_to_2026-11-12.rds` | Daily prices and trading volume for the 95 stocks used in the backtest. |
| `spy_prices_2022-01-01_to_2026-11-12.rds` | SPY prices used to calculate the market-return input for the classroom model. |

On a fresh checkout, rendering downloads missing inputs from the archive to temporary files. To reuse local copies, put the three files beside `index.qmd` with the names above. The code also checks `~/Downloads`, where it looks for the workbook as `Full_Results copy.xlsx` and the two price files under their archive names.

## Reproduce

Use Quarto and R. The published results were reproduced with R 4.4.2 and `xgboost` 3.2.1.1. In a fresh R installation, run this in the R Console.

```r
install.packages(c("knitr", "rmarkdown", "data.table", "ggplot2", "readxl", "TTR", "xgboost"))
```

Open `blog/posts/post9/index.qmd` in RStudio and click **Render**. From a Terminal at the root of this repository, the equivalent command is

```sh
quarto render blog/posts/post9/index.qmd
```

Rendering fits both models and writes `docs/blog/posts/post9/index.html`. The forecast table is part of that page. The class-game scatterplot, return-by-rank chart and portfolio value chart are saved as PNGs in `docs/blog/posts/post9/index_files/figure-html/`.

## Check the results

In the class-game scatterplot, **30 of 45** teams finish above the diagonal. Across all 45 teams, the indicator portfolio finishes **$1,909 higher on average** than the intuition portfolio. For the separate stock backtest, training uses only returns whose holding periods ended before January 2024. Both models are then held fixed for **37 non-overlapping rounds** of 19 trading intervals each.

| Forecast | RMSE (percentage points) | Mean rank correlation |
| --- | ---: | ---: |
| Classroom model | 9.547 | 0.041 |
| Revised model | 9.219 | 0.037 |
| Historical mean | 9.245 | All stocks tied |

The equal-weight portfolio buys all 95 stocks. Each model buys its top ten. The backtest charges **0.10% per dollar bought or sold**, including the initial purchase. From $100, the final values before liquidation are **$189** for the classroom model, **$234** for the revised model and **$168** for equal weight.

The revised portfolio beats equal weight in **21 of 37** rounds. To reproduce the sensitivity check, replace its net returns in its two best rounds relative to equal weight (ending May 2025 and May 2026) with the benchmark’s returns for those rounds. Compounding the same $100 then gives **$167**, just below the benchmark.
