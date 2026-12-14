# Blog Post 11 — Which Treasury Yield Moves More When the Fed Tightens?

This [Quarto source](index.qmd) contains the entire analysis, including this guide.
The main comparison is the change in the ten-year minus two-year yield spread three months after a 25 bp policy shock.

## Data

- [UNRATE](https://fred.stlouisfed.org/series/UNRATE)
- [CPIAUCSL](https://fred.stlouisfed.org/series/CPIAUCSL)
- [FEDFUNDS](https://fred.stlouisfed.org/series/FEDFUNDS)
- [GS2](https://fred.stlouisfed.org/series/GS2)
- [GS10](https://fred.stlouisfed.org/series/GS10)

The first render needs internet access and saves 277 monthly observations in `fred11.csv`. No API key is required. December 1984 supplies the first inflation calculation. The model covers January 1985 through December 2007.
Keep the CSV beside the source to reproduce this vintage offline. To refresh it, move it aside and render again. FRED revisions can change results.

## Reproduce

Tested with R 4.4.2, ggplot2 4.0.2, knitr 1.51 and rmarkdown 2.30. See `session11.txt` for the current environment.

Install Quarto and R. In the R Console, run

```r
install.packages(c("knitr", "rmarkdown", "ggplot2"))
```

In RStudio, open `index.qmd` and click **Render**. Alternatively, run this from the website repository root.

```sh
quarto render blog/posts/post11/index.qmd
```

## Model specification

The matrix-normal prior centers first own lags at 0.9 except for inflation, centered at zero. Other coefficients center on zero. The inverse-Wishart prior has 7 degrees of freedom and mean diag(s^2).

The VAR has an intercept and three lags. Four Gibbs chains use seeds 6401 through 6404. Each discards 500 draws and retains 2,000.

The main identification orders unemployment, monthly inflation, the effective federal funds rate, the two-year Treasury yield and the ten-year Treasury yield. The alternative identification places monetary policy last.

Both specifications normalize the monetary policy shock to a 25 basis point increase in the effective federal funds rate on impact.

Diagnostics cover all retained draws. R-hat uses rank-normalized and folded split chains. ESS uses nonoverlapping batches of 50, capped at the draw count. Responses condition on a companion matrix with all eigenvalues inside the unit circle.

## Check the results

- 273 fitted months. 7806 of 8000 draws are stable.
- Maximum R-hat 1.0011. Minimum approximate ESS 6076.
- Month 3 median responses in bp. Two-year 20.8, ten-year 9.7.
- Main spread -11.0 (-14.6 to -7.7) bp. Policy last -1.8 (-5.2 to 1.6) bp.

## Files beside the source

- `index.qmd` contains the complete article and estimation code.
- `fred11.csv` contains the official FRED data snapshot.
- `diagnostics11.csv` lists parameter and response diagnostics.
- `responses11.csv` gives monthly 5th, 50th and 95th percentiles in bp and the posterior fraction below zero. The last series changes the timing assumption.
- `chains11.png` and `responses11.png` reproduce the two figures.
- `session11.txt` records R and package versions.

For this website the rendered page is `docs/blog/posts/post11/index.html`.

Keep the source, README, snapshot and outputs together when committing. Edit this guide in the source chunk to retain changes.


# Blog Post 10: Better Bus Forecasts—for Weekdays or Weekends?

This guide reproduces the comparison of Ridge regression, random forest and boosted trees with a weekly benchmark. It also recreates the weekday/weekend error chart and the accumulated local effects (ALE) plot. The article and all R code are in the same Quarto file. [Article URL](https://leebaba999.github.io/aeds-website/blog/posts/post10/) · [Source](index.qmd)

## Data

The analysis uses the official [MTA Daily Ridership and Traffic dataset](https://data.ny.gov/d/sayj-mze2), selecting the **Bus** observations from **January 1, 2022 through December 31, 2025**.

| File | What it supplies |
| --- | --- |
| `blog10_mta_bus.csv` | A saved snapshot of 1,461 daily bus ridership estimates, including dates, transportation mode and ride counts. |

If the saved snapshot is missing, rendering downloads it from the official API and saves it beside `index.qmd`. Otherwise, it reuses that local CSV. Keep the CSV with the Quarto source in the repository: downloading a new copy may produce different results if the MTA revises historical estimates. No API key is required.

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

Final training runs from **December 26, 2023 through December 24, 2024**. The fitted models remain fixed throughout the **365 days of 2025**, while lagged inputs update with earlier observed counts. The seven-day data-availability assumption is not a reconstruction of historical releases. This is a retrospective holdout comparison rather than fresh independent confirmation.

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

# Blog Post 9: Would I Trust a Stock Picker That More Than Doubled $100?

Can a model rank stocks well enough to beat buying all 95? This post starts with 45 teams in a classroom investing game, then tests two stock pickers over 37 rounds. Each model buys its ten highest-ranked stocks. I track how accurately it forecasts returns and how much of an initial $100 survives trading costs.

[Read the article](https://leebaba999.github.io/aeds-website/blog/posts/post9/) · [Quarto source](blog/posts/post9/index.qmd) · [Detailed replication guide](blog/posts/post9/README.md)

## Reproduce

Open the website project in RStudio. The analysis runs in R and was tested with R 4.4.2 and `xgboost` 3.2.1.1. To set up a fresh R library, run this once in the R Console.

```r
install.packages(c("knitr", "rmarkdown", "data.table", "ggplot2", "readxl", "TTR", "xgboost"))
```

Open `blog/posts/post9/index.qmd` and click **Render**, or run the following in a Terminal from the repository root.

```sh
quarto render blog/posts/post9/index.qmd
```

The document reads the class workbook and two price files. On a fresh checkout it downloads the pinned copies for the render. The HTML includes the forecast table and uses three figures saved alongside the page in `docs/blog/posts/post9/index_files/figure-html/`. [Data snapshot](https://github.com/Changlin-DU/Stock_Returns/tree/ff987ed36c83bf17f9644aa0e65304515e37c788/data/raw)

## Check the results

The revised model’s forecast error (RMSE) is **9.219 percentage points**. For comparison, the classroom model scores **9.547** and the historical-mean forecast scores **9.245**. Lower values mean more accurate forecasts on this measure.

At the last holding-period end, $100 is worth **$234** with the revised model, **$189** with the classroom model and **$168** with an equal investment across all 95 stocks. One useful check is to give the revised portfolio the benchmark return in its two best relative rounds. Its ending value falls to **$167**.

---

# Blog Post 8: Is That Wage Difference More Than Sampling Noise?

All data are simulated; no download or API key is needed. The article and all Python code are in `index.qmd`. Rendering creates `data/observed_wages.csv`, tables and `summary.json` in `results/`, and three figures in `results/figures/` (including two interactive HTML charts).

## Reproduce

Use Quarto, R, and Python 3.13. Install the R packages once in the R Console:

```r
install.packages(c("knitr", "rmarkdown", "reticulate"))
```

In the Terminal, create the Python environment if it does not already exist, then install the tested packages:

```sh
python3.13 -m venv ~/aeds6400-python
~/aeds6400-python/bin/python -m pip install numpy==2.5.3 pandas==3.0.6 matplotlib==3.11.2 plotly==7.1.0
```

The document defaults to that environment. To use another, set `RETICULATE_PYTHON` to its Python executable before rendering.

Open `blog/posts/post8/index.qmd` in RStudio and click **Render**, or run from the repository root:

```sh
quarto render blog/posts/post8/index.qmd
```

Allow a few minutes: every render reruns the simulations and recreates the outputs. The website page is written to `docs/blog/posts/post8/index.html`.

## Check the results

With seed **20261101**, the sample mean is **$20.43**, the 95% bootstrap interval is **[$19.69, $21.17]**, and the two-sided simulated p-value is **0.260**. Coverage across 5,000 samples is **93.04%, 93.94%, and 94.90%** for sample sizes 25, 100, and 400. Test Figure 1's Play/Pause and slider, and Figure 2's sample-size dropdown.

For GitHub Pages, keep the generated chart files with the page. Render `blog/index.qmd` to refresh the listing, then commit and push the source and `docs/` changes. This repository publishes the website from `docs/`.

---

# Blog 7: Back to Normal—for Which Jobs?

This post asks whether the three main parts of U.S. leisure and hospitality had regained their February 2020 payroll-job levels by December 2025. Two interactive Plotly charts compare recovery paths and animate monthly job gains or shortfalls during 2023–2025.

## Data

The data are monthly, seasonally adjusted BLS employment estimates from FRED, measured in thousands of payroll jobs. The analysis covers January 2019–December 2025 (84 months), using a snapshot downloaded on October 26, 2026.

| Series | FRED ID |
|---|---|
| Arts, entertainment, and recreation | [CES7071000001](https://fred.stlouisfed.org/series/CES7071000001) |
| Accommodation | [CES7072100001](https://fred.stlouisfed.org/series/CES7072100001) |
| Food services and drinking places | [CES7072200001](https://fred.stlouisfed.org/series/CES7072200001) |
| Leisure and hospitality total | [USLAH](https://fred.stlouisfed.org/series/USLAH) |

Keep the supplied raw CSV to reproduce the reported numbers. If it is missing, the code downloads current data without an API key; later revisions may change results. The download URL and checksum are recorded in `data/raw/source.json`.

## Files

```text
index.qmd          Article and all analysis/chart code
requirements.txt   Python package versions
 data/raw/         Original CSV and source metadata
 data/processed/   Employment levels and recovery indices
 results/figures/  Self-contained HTML: recovery chart and monthly animation
 results/tables/   Recovery summary and monthly animation CSVs
```

## Reproduce

Use RStudio with Quarto, R, and Python 3.13 (the version used here). If needed, install the R packages once in the R Console:

```r
install.packages(c("knitr", "rmarkdown", "reticulate"))
```

The document defaults to `~/aeds6400-python/bin/python`. If this environment does not exist, create it in the Terminal:

```sh
python3 -m venv ~/aeds6400-python
```

From this `post7` folder in the Terminal, install the Python dependencies and render:

```sh
~/aeds6400-python/bin/python -m pip install -r requirements.txt
quarto render index.qmd
```

Alternatively, open `index.qmd` in RStudio and click **Render** after installing dependencies. To use another Python environment, set `RETICULATE_PYTHON` to its executable in the first R chunk before rendering.

Rendering regenerates the processed CSVs, recovery summary, animation data, and both interactive HTML charts. In this website, the article is written to `docs/blog/posts/post7/index.html`; outside a website project, it appears beside `index.qmd`. Keep the chart's relative folder path when publishing.

## Quick check

The December 2025 changes from February 2020 should round to **+7.4%** for arts/recreation, **−8.0%** for accommodation, **+0.5%** for food/drink services, and **+0.4%** for the total. Check the chart's view dropdown, hover labels, legend, and date slider in the rendered page. For the animation, test **Play**, **Pause**, and the month slider. September 2025 should show the industry total about 18,000 jobs above February 2020. These are descriptive job-count comparisons, not estimates of the pandemic's causal effects.



# Blog 6: Does One Year's Income Tell the Whole Story?

This tutorial matches biological fathers and adult children in official PSID
data with SQL inside Python. It compares family-income IGE estimates using
one income year, three observed income years, and two child life stages.

## Folder structure

```text
post6/
  index.qmd                 # Article and all Python analysis code
  README.md                # Replication instructions
  .gitignore               # Keeps individual records out of Git
  data/raw/                # Official Excel file and codebook, local only
  data/processed/          # Generated person-year and matched data, local only
  sql/                     # Queries saved by the code
  results/tables/
    ige_estimates.csv       # Four IGEs, confidence intervals, N, R-squared
    timing_comparison.csv   # Paired comparison of the two averaged-income IGEs
  results/figures/          # Two saved figures
```

The executable code is in `index.qmd`; a separate code folder is unnecessary.
All analysis paths are relative to the post's folder. SQL uses an in-memory
SQLite database, so no database server is needed.

## Obtain the data

1. Register and sign in at the [official PSID website](https://psidonline.isr.umich.edu/).
   Review and follow its conditions of use.
2. Go to **Data → Data Center → Variable List**. Paste this list and click
   **Add Variables**:

   ```text
   ER30001 ER30002 ER32016 ER32017
   ER30429 ER30430 V10419 V11022
   ER30463 ER30464 V11606 V12371
   ER30498 ER30499 V13011 V13623
   ER33501 ER33502 ER13010 ER16462
   ER33601 ER33602 ER17013 ER20456
   ER33701 ER33702 ER21017 ER24099
   ER34001 ER34002 ER42017 ER46935
   ER34101 ER34102 ER47317 ER52343
   ER34201 ER34202 ER53017 ER58152
   ```

3. Open the cart and select **Checkout**. Choose **PDF** codebook,
   **Microsoft Excel Spreadsheet**, **All Individuals**, and ZIP compression.
   Leave the subsetting field blank. Submit the extract.
4. Download and unzip the files. Create `data/raw/` inside `post6/`, copy the
   Excel file there, and name the copy `psid.xlsx`. Keep its codebook and labels
   in the same folder. The workbook's worksheet is named `Data`.

The tested download was extract **J366633**, obtained October 23, 2026:
46,354 individual records and 61 columns. PSID automatically added release,
relationship, and other standard columns to the 40 requested variables.
The individual file is 1968–2023 Release 2 (December 2025). The extract's
codebook records the releases of the individual and family files.
Future PSID revisions may change results. Retain the original extract locally.

The four identifiers name the person and their biological father. Each row
of the remaining variable list gives a wave's family ID, membership sequence,
household-head age, and total family income, in that order. The waves are
1984, 1985, 1986, 1999, 2001, 2003, 2009, 2011, and 2013.

## Run the analysis

Use RStudio with Quarto and the R packages `knitr`, `rmarkdown`, and `reticulate`.
The first R chunk points to the course Python environment at
`~/aeds6400-python/bin/python`. Change that line if your Python is elsewhere.

In RStudio's **Terminal**, install the tested Python dependencies:

```bash
~/aeds6400-python/bin/python -m pip install pandas==3.0.6 numpy==2.5.3 matplotlib==3.11.2 statsmodels==0.15.0 python-calamine==0.9.0
```

The `calamine` reader is needed for this PSID Excel export. It avoids an
Excel metadata error encountered with `openpyxl`.

Restart the R session, open `index.qmd`, and click **Render**. Alternatively,
from the website project root run:

```bash
quarto render blog/posts/post6/index.qmd
```

The code reads the local official extract and rebuilds the processed data,
SQL files, two results tables, and two figures. No data download occurs during
rendering. Tested with Python 3.13.2 and a full Quarto HTML render.

## Analytical choices and expected results

- A stable person ID combines original family ID and person number. Father IDs
  use `ER32016` and `ER32017`; zero father identifiers mean no identified link.
- Child and father must share a 1985 family ID, and the child's 1985 sequence
  must be 1–20, confirming presence in that family at the interview.
- Sequence 1 identifies current household heads. Children must be ages 27–32
  in 2001 and fathers ages 30–60 in 1985.
- Each person needs three usable observations in every applicable window.
  Nominal family incomes of $1 or less and missing incomes are excluded.
  Early PSID values of $1 include zero and negative income.
- Survey-year income refers to the previous calendar year. Income is converted
  to 2019 dollars using annual CPI-U, then averaged before taking logarithms.
- Father income: 1983–1985, with 1984 as the single year. Early adult-child
  income: 1998, 2000, 2002, with 2000 as the single year. Later income:
  2008, 2010, 2012, with 2010 as the single year.
- All four OLS models use the same sample and an intercept. Standard errors
  are clustered by father because siblings can have related outcomes.

Expected output for the tested extract: **170 children and 152 fathers**.
IGE estimates, in the article's order, are approximately **0.502, 0.529,
0.574, and 0.659**. The age comparison holds the father's multiyear measure
fixed. It demonstrates measurement sensitivity, not a pure age effect or
a known amount of bias relative to unobserved lifetime income.

The model table also reports R-squared. For the later three-year average,
R-squared is about 0.183: the regression explains about 18% of the sample
variation in logged adult-child family income. The fitted income ratio for
a doubling of parental income is `2 ** 0.659`, or about 1.58.

A short paired check regresses `log(later_mean / early_mean)` on
`log(parent_mean)` and an intercept, again clustering by father. Because
both age regressions use exactly the same children and parental predictor,
this slope equals the difference between their IGEs. The estimated change
is 0.130, with a 95% confidence interval of approximately [-0.021, 0.280].
The interval includes zero, so the sample does not establish an increase
in IGE between these two age windows. Calendar conditions and family
composition also change over time. The check is saved in
`results/tables/timing_comparison.csv`.

This selected, unweighted sample of household heads is not nationally
representative. Family income includes other family members' resources;
family composition and calendar conditions may change over time.

## GitHub and sources

Keep the accompanying `.gitignore`. Commit the QMD, README, SQL queries,
aggregate results table, and figures. **Do not commit the raw Excel file,
processed individual records, or matched-pair records.** Other users should
register and obtain their own extract through PSID.

The website writes this page to `docs/blog/posts/post6/index.html`.
After rendering the post, render `blog/index.qmd` to refresh the blog listing.
Commit the source and rendered website files following the project's publishing workflow.
The Sources section at the bottom of `index.qmd` cites PSID, the codebooks,
BLS CPI-U, Haider and Solon (2006), and Python SQLite documentation.


# Blog Post 5: Same Region, Different Incomes
------------------------------------
This post asks where Pennsylvania's higher-income counties are concentrated and how Philadelphia compares with four nearby counties. It maps median household income for all 67 Pennsylvania counties and compares Philadelphia, Bucks, Chester, Delaware, and Montgomery.

## Data sources
------------------------------------
- [U.S. Census Bureau, 2020–2024 American Community Survey five-year estimates](https://api.census.gov/data/2024/acs/acs5/groups/B19013.html): variable `B19013_001E`, median annual household income in inflation-adjusted 2024 dollars.
- [U.S. Census Bureau, 2024 cartographic county boundaries](https://www.census.gov/geographies/mapping-files/2024/geo/carto-boundary-file.html): the national county file at 1:500,000 scale, filtered to Pennsylvania (`STATEFP = 42`).

Income estimates and boundaries are joined using county `GEOID`. The map uses the EPSG:5070 equal-area projection. These are descriptive comparisons of survey estimates, not causal effects or comparisons of individual wages.

## Folder structure
------------------------------------
```text
post5/
├── index.qmd                       # Article and all analysis code
├── README.md                       # Replication instructions
├── data/
│   ├── raw/
│   │   ├── acs_2024_pa_county_income.csv
│   │   └── cb_2024_us_county_500k.zip
│   └── processed/
│       └── county_income.csv
└── results/
    ├── figures/
    │   ├── income_map.png
    │   └── nearby_counties.png
    └── tables/
        └── nearby_counties.csv
```

All Python analysis code is embedded in `index.qmd`; this is the documented equivalent of a separate `code/` folder. The small R setup chunk selects the Python environment used by `reticulate`.

## Software and setup
------------------------------------
Use RStudio with Quarto and R. Install the R packages if needed:

```r
install.packages(c("knitr", "rmarkdown", "reticulate"))
```

The document expects the course Python environment at `~/aeds6400-python/bin/python`. On a new machine, create it first from a terminal:

```bash
python3 -m venv ~/aeds6400-python
```

If the course environment already exists, skip its creation. Install the Python dependencies into that environment:

```bash
~/aeds6400-python/bin/python -m pip install pandas geopandas matplotlib requests
```

If using another environment, update the `RETICULATE_PYTHON` path in the first chunk of `index.qmd` before rendering.

## Reproduce the post
------------------------------------
1. Clone or download the repository, keeping this post's `index.qmd`, `data/`, and `results/` together in `blog/posts/post5/`.
2. Open `website2.Rproj` in the repository root, then open `blog/posts/post5/index.qmd`.
3. Restart R after setting up the Python environment, then click **Render**. Run the complete document so the data and figures are regenerated in order.

Alternatively, run this command from the website repository root:

```bash
quarto render blog/posts/post5/index.qmd
```

The website configuration sets `output-dir: docs`, so the rendered page is written to `docs/blog/posts/post5/index.html`. The analysis uses paths relative to the post's directory and creates its data and results folders automatically.

### Downloads and Census API key
------------------------------------
The raw CSV and boundary ZIP are included in the repository. With both files present, the analysis reuses those inputs and does not need a Census API key or new Census downloads.

If the raw income CSV is missing, obtain and activate a [free Census API key](https://api.census.gov/data/key_signup.html). Add the following line to your user `~/.Renviron` file, replacing the placeholder with your own key, and restart R:

```text
CENSUS_API_KEY=your_key_here
```

Never commit the API key or your `.Renviron` file. Internet access is needed when either raw input must be downloaded. Keeping the saved inputs preserves the data snapshot used for the post.

## Expected results
------------------------------------
Rendering checks that all 67 counties have unique identifiers and usable positive income estimates, then saves:

- `data/processed/county_income.csv`: cleaned income estimates for all Pennsylvania counties.
- `results/figures/income_map.png`: statewide county income map.
- `results/figures/nearby_counties.png`: Philadelphia and four nearby counties.
- `results/tables/nearby_counties.csv`: the five-county comparison underlying the bar chart.

The saved data give median household income of $127,208 in Chester County and $61,953 in Philadelphia, a difference of $65,255. The HTML should display both figures and their captions.

Figures and tables are generated and saved by the code rather than copied manually. County medians hide differences within counties, the estimates have sampling uncertainty, and the comparisons do not adjust for local living costs or establish why incomes differ.



Blog Post 4: Did Paychecks Keep Up With Prices?
------------------------------------

For this post, I used Python and FRED data to check whether U.S. wages kept up with inflation after COVID. The three charts compare actual and inflation-adjusted pay, wage growth and inflation, and real pay changes across 13 industries from February 2020 to August 2026.

Where to find everything
------------------------------------

Inside `blog/posts/post4/`:

- `index.qmd` has all the code and writing.
- `data/raw/` has the FRED downloads, saved the first time the code runs.
- `data/processed/` has the cleaned monthly data.
- `results/figures/` has the three charts and `results/tables/` has two summary tables, all made by the code.
- `requirements.txt` lists the Python packages.

How to run the analysis
------------------------------------

You will need R, Quarto, and Python. Install the R packages once in the R Console:

```r
install.packages(c("knitr", "rmarkdown", "reticulate"))
```

Then set up the class Python environment once in the Terminal:

```bash
python3 -m venv ~/aeds6400-python
~/aeds6400-python/bin/python -m pip install -r blog/posts/post4/requirements.txt
```

Open `blog/posts/post4/index.qmd` and click **Render**. The code only downloads a FRED series if it isn't already in `data/raw/`, so it uses the same data I used. To get newer data, delete the files in `data/raw/` and render again; the numbers may then differ from my post. On a Mac, if the download fails with `CERTIFICATE_VERIFY_FAILED`, run `Install Certificates.command` from your Python folder in Applications.


Blog Post 3: Education and Unemployment Through the Pandemic and Recovery
------------------------------------

For this post, I used R and IPUMS CPS data to compare unemployment across education groups from 2019 to 2024. The three charts show the trends, the increase in 2020, and differences within age groups in 2024. I focus on civilians ages 25–64 in the labor force and use the CPS person weight, `WTFINL`.

Where to find everything
------------------------------------

Inside `blog/posts/post3/`:

- `index.qmd` contains all the code and writing.
- `data/` holds the downloaded CPS file locally; it is excluded from GitHub.
- `results/` contains three PNG charts and `summary_results.csv`, all generated by the code.

How to run the analysis
------------------------------------

Download the whole repository and open `website2.Rproj` in RStudio. You will need R and Quarto. Install the packages once in the R Console:

```r
install.packages(c("here", "tidyverse", "knitr", "rmarkdown"))
```

Get the data from [IPUMS CPS](https://cps.ipums.org/cps/):

1. Sign in and select **Cross-sectional**, then all **72 Basic Monthly samples** from January 2019 through December 2024. Do not select ASEC samples.
2. Include `YEAR`, `MONTH`, `ASECFLAG`, `AGE`, `EDUC`, `EMPSTAT`, and `WTFINL`. Keep the preselected variables and all person records.
3. Request **CSV**, **Rectangular (cross-sectional)** format. Rename the downloaded file `cps_2019_2024.csv.gz` and put it in `blog/posts/post3/data/`, creating that folder if needed. Keep it compressed.

Each person downloads the raw data separately because [IPUMS restricts redistribution](https://cps.ipums.org/cps/terms.shtml).

Open `blog/posts/post3/index.qmd` and click **Render**. This recreates the analysis, charts, summary CSV, and blog post. Keep the folder structure unchanged so the file paths work.





Blog Post 2: What Should I Build Next?
------------------------------------

For this post #2, I used R to collect job listings from the Python.org Job Board annd compared their topic tags to help decide whether a beginner's next Python project should focus on backend development or machine learning since I had the exact confusion when I was a freshmen.

All of the code and writing are in `blog/posts/post2/index.qmd`.

I saved a copy of the webpage because job listings change over time. This lets someone else repeat the analysis using the same listings that I used.

Where to find everything
-----------------------

Inside `blog/posts/post2/`:

- `index.qmd` has the code and blog post.
- `data/` has the saved webpage, collection date, and cleaned data.
- `results/tables/` has the topic counts, overlap results, and data checks.
- `results/figures/` has the bar chart.

How to run the analysis 
----------------------

Download the whole repository and open `website2.Rproj` in RStudio. You will need R and Quarto installed.

If you have not installed the packages yet, run this in the R Console:

```r
install.packages(c("here", "rvest", "tidyverse", "knitr", "rmarkdown"))
```

Then open `blog/posts/post2/index.qmd`, leave `refresh <- FALSE`, and click Render. The code will use the saved webpage and recreate the cleaned data, tables, chart, and blog post. To collect a newer set of listings, change `refresh` to `TRUE`. The results may then differ from those discussed in my original post.


