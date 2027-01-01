# Which risk model for an index mandate? Covariance estimators and tracking error on 49 US industries

An index fund needs no return forecast, only an estimate of how the assets' returns move together, its covariance matrix. This study asks whether the choice of covariance estimator matters when a long-only portfolio must track its benchmark under a mandate, the question Dom, Howard, Jansen and Lohre (2025) ask of minimum-variance portfolios. It runs on Ken French's 49 US industry portfolios from July 1979 to August 2026 and measures the tracking error each estimator realises, on monthly and on daily returns.

The results are on the [dashboard](https://www.carlohofer.com/risk-models-for-index-tracking/dashboard/) and in the [note](note/risk-models-for-index-tracking_note_2026-11.pdf). The project page is [carlohofer.com/projects/risk-models-for-index-tracking](https://www.carlohofer.com/projects/risk-models-for-index-tracking/).

## Findings

- **The mandate.** On French's 49 industries from July 1979 to August 2026, an optimiser, a routine that minimises the forecast tracking error, holds the long-only portfolio with the smallest forecast tracking error under a mandate: each industry outside the industry tilt within 2 percentage points of its benchmark weight (the bound), one-way turnover of at most 2 per cent a month (the turnover limit), Coal, Oil and Utilities at no more than half their benchmark weight, tobacco and weapons excluded, and a beta of one. The four estimators built from three years of daily returns realise 84.7 to 93.4 basis points a year of tracking error. On monthly returns the six-factor and principal-component models realise 7 to 9 basis points a year more than the sample covariance and than shrinkage. Each of these four differences is statistically significant at the 5 per cent level on a paired test after Holm's correction. On daily returns the principal-component model realises 3.4 and the six-factor model 4.1 basis points a year more than the sample covariance, and the monthly sample covariance 12.7 more, each difference statistically significant at the 5 per cent level on the paired test after Holm's correction. Every estimator's forecast of the tracking error is too low: over 1979 to 2026 the realised active return is 22 to 39 per cent more volatile than forecast for the five estimators built from daily returns and 61 per cent for the sample covariance of 120 monthly returns, each bias statistic above 1 by a margin statistically significant at the 5 per cent level on a block bootstrap. No optimised portfolio's active return under the industry tilt alone is statistically significant at the 5 per cent level (+1.8 to +6.9 basis points a year, standard errors 11.6 to 13.2, which take the months as independent; on a Newey-West standard error the t-statistics are 0.17 to 0.60). The data rule out a cost of the industry tilt of more than about 21 basis points a year.
- **Why the structured models realise more.** Both structured models set the covariance between the residuals of different industries, i.e., the parts of their returns the models do not explain, to zero. When they include half of that covariance, no difference from the sample covariance is detected on daily returns at the 5 per cent level on the paired test after Holm's correction (six-factor −0.05 basis points a year, interval −0.50 to +0.40; principal-component −0.09, interval −0.53 to +0.36), where without it both realise more, +4.1 and +3.4, each statistically significant at that level. On monthly returns, with half, no difference from the sample covariance is detected for either model at the 5 per cent level on the paired test after Holm's correction (six-factor +2.1 and principal-component +1.6 basis points a year, Holm p-values 0.14 and 0.44). When the four estimators built from daily returns use only the last three months of them, the six-factor model realises 2.2 and the principal-component model 2.3 basis points a year less than the sample covariance of the same three months on daily returns, each statistically significant at the 5 per cent level on the paired test after Holm's correction.
- **The minimum-variance portfolios.** Dom, Howard, Jansen and Lohre judge estimators by the volatility of the minimum-variance portfolio built from each. Judged that way, the two structured models realise 0.95 to 1.58 percentage points a year more volatility than the sample covariance when weights may be negative, on monthly and on daily returns, each difference statistically significant at the 5 per cent level on the paired test after Holm's correction. Long-only, none of the five differences from the sample covariance is statistically significant at that level on monthly returns, and the data rule out a difference of more than about 0.4 percentage points a year for the four estimators built from daily returns and about 1.0 for the monthly sample covariance. On daily returns RiskMetrics realises 0.20 percentage points a year less and the monthly sample covariance 1.28 more, both statistically significant at the 5 per cent level on the paired test after Holm's correction.
- **The factor tilt.** The optimiser spends a risk budget of 100 basis points a year of forecast tracking error on value, profitability, investment and momentum. The forecast exposure, which the optimiser maximises and computes with each industry's betas from the three years before the month, is 0.095 to 0.140 in beta units. Measured on the returns, the optimised portfolios realise 0.40 to 0.56 of it, below the forecast exposure by a margin statistically significant at the 5 per cent level in each of the seven, on a standard error that takes the months as independent. Profitability and investment carry 74 to 85 per cent of the forecast exposure. The realised tracking error is 115.6 to 150.1 basis points a year. The targeted factors contributed +26.7 to +35.5 basis points a year in five of the seven optimised portfolios, each statistically significant at the 5 per cent level on a Newey-West standard error, and for the monthly sample covariance and the robust portfolio the contribution is not statistically significant at that level (+34.8 and +21.7, t-statistics 1.82 and 1.62). The six factors together contributed +31 to +47 in six of the seven, each statistically significant at that level on a Newey-West standard error, and for the monthly sample covariance the contribution is not statistically significant at that level (+36.7, t-statistic 1.92). The residual, i.e., the part of the active return the factors do not explain, was −33 to −37 for the sample covariance, shrinkage and the principal-component model, each statistically significant at that level on a Newey-West standard error, and for the other four it is not statistically significant at that level (−28 to −32, t-statistics −1.56 to −1.93). No optimised portfolio's active return is statistically significant at that level on a Newey-West standard error (+2.3 to +15.5 basis points a year, t-statistics 0.14 to 0.79).

As a replication check, on daily returns no difference is detected between RiskMetrics and the sample covariance of the same five years at the 5 per cent level on the paired test (−0.37 basis points a year, interval −0.88 to +0.14), and that interval excludes the gain Dom, Howard, Jansen and Lohre report for RiskMetrics on their constrained portfolio, 2.7 per cent, which is 2.0 basis points a year here.

## The note, the dashboard and the companion page

The note is a PDF with its HTML source beside it in `note/`. The dashboard, `dashboard/index.html`, shows the results in five views, *Summary*, *Tracking error*, *Minimum variance*, *Factor exposure* and *Method and terms*. The last lists the committed table each exhibit is drawn from. The companion page, `companion/industry_tilts_factor_exposures.html`, explains how holding some industries below their benchmark weight creates exposures to the common factors.

## How to run

Each notebook runs from a blank Google Colab runtime: upload it and run all cells. It writes the code it needs into `src/bp/` and downloads French's files when it runs, so nothing from his library is stored here. From a checkout, run `pip install -r requirements.txt`, then `python3 -m pytest tests`, then the notebooks in order. `build_notebooks.py` writes the notebooks from their text and the modules in `src/bp/`, and they are committed without outputs.

Each notebook writes its tables to `outputs/`, with a record of each file's download date, hash and CRSP vintage. The tables the note and the dashboard cite are committed in `results/202608/`, computed on the files French built from the CRSP database of August 2026. The figures of notebook 02 are not in committed tables and come from rerunning it. To rebuild the dashboard, run `cp results/202608/* outputs/` and then `python3 dashboard/build_dashboard.py` from the repository root. The build stops unless each table matches its committed copy. French revises his files, so a run on a later vintage reproduces the comparisons and not every digit.

The repository's early history is shared with the study Optimal versus naive diversification, [optimal-vs-naive-diversification](https://github.com/ochofer/optimal-vs-naive-diversification).

`checks/crsp_direct_test.py` checks the benchmark against the CRSP monthly stock file, where that file is held under a WRDS subscription. Only its aggregate results are committed, and no notebook depends on it.

## Settings

The sample boundaries and every setting of the mandate, the minimum-variance comparison and the factor tilt are in `src/bp/constants.py`, each with its source. The expectations of the mandate and of the factor tilt were written before the code that tests them ran.

## The notebooks

One idea per notebook, run in order: the mandate and its tests in 01 to 09, the minimum-variance comparison in 10, and the factor tilt in 11 to 13.

| Notebook | What it does |
|---|---|
| 01 `cap_weight_check` | Builds the benchmark from the 49 industries' cap weights and checks that it tracks French's market return within 47 basis points a year |
| 02 `principal_components` | Finds the principal components of the 49 industries and shows that the first is the market, with a correlation of 0.956 with the benchmark |
| 03 `covariance_estimators` | Compares the four estimators on monthly and daily data, by their forecasts and by their minimum-variance portfolios |
| 04 `optimiser` | Builds the constrained tracking-error optimiser and checks it against known answers and an independent solver |
| 05 `rolling_evaluation` | Runs every estimator month by month, 1979 to 2026: realised tracking error, forecast bias, active return and trading |
| 06 `factor_attribution` | Splits each month's active return into the contributions of six factors and a residual |
| 07 `paired_tests` | Compares the realised tracking errors of two optimised portfolios with the paired variance test of Ledoit and Wolf (2011) |
| 08 `daily_tracking_error` | Measures every optimised portfolio's tracking error on daily returns and repeats the paired tests on them |
| 09 `structured_models` | Includes in the two structured models a share of the residual covariance between industries, from none to all of it, and runs the four estimators built from daily returns on the last 3, 6 and 12 months of them |
| 10 `minimum_variance_comparison` | Tests the minimum-variance portfolios of five covariance estimates against the daily sample covariance's, unconstrained and long-only, on monthly and on daily returns, as Dom, Howard, Jansen and Lohre (2025) judge their estimators |
| 11 `factor_objective` | Sets up the factor tilt: the largest forecast exposure within a risk budget of forecast tracking error |
| 12 `factor_objective_evaluation` | Runs the factor tilt's nineteen optimised portfolios month by month, five estimators at three risk budgets and four more at 100 basis points, and judges six of its seven expectations |
| 13 `factor_objective_attribution` | Splits the factor tilt's active return into factor contributions and a residual, and judges the seventh expectation |

## Terms

- **Covariance matrix**: the table of the variances and covariances of the 49 industries' returns, 1,225 different numbers.
- **Covariance estimator**: a method for estimating it from a window of past returns. The study compares the sample covariance, Ledoit-Wolf shrinkage, RiskMetrics, a six-factor model, a principal-component model and the sample covariance of 120 monthly returns.
- **Structured model**: the six-factor model or the principal-component model, which describe the covariance by six or five common sources of movement plus each industry's own variance, and set the covariance between the industries' residuals to zero.
- **Active return**: the portfolio's return minus the benchmark's.
- **Robust portfolio**: the portfolio that minimises the largest forecast across five of the estimators, the four built from three years of daily returns and the sample covariance of 120 monthly returns.
- **Optimiser**: the routine that each month chooses the long-only weights with the smallest forecast tracking error under the rules in force, starting from the previous month's weights.
- **Optimised portfolio**: the portfolios the optimiser builds month by month with one estimator, or the robust portfolio. Each is named by its estimator, so 'the six-factor model realises 93.4' means that the optimised portfolio built with it realises that tracking error.
- **Industry tilt alone**: the bound, the turnover limit and the industry tilt, without the exclusions and the beta of one.
- **Tracking error**: the standard deviation of the active return, annualised by the square root of 12 on monthly returns and of 252 on daily returns. It is forecast before the month and realised after it.
- **Industry tilt**: holding Coal, Oil and Utilities at no more than half their benchmark weight.
- **Bias statistic**: the standard deviation of the realised active return divided by its forecast, 1 for an accurate forecast and above 1 when the forecast is too low.
- **Sharpe ratio**: the mean excess return divided by its standard deviation.
- **Minimum-variance portfolio**: the fully invested portfolio with the lowest variance under a covariance matrix, unconstrained when weights may be negative and long-only when they may not.
- **Paired variance test**: the test of Ledoit and Wolf (2011) of whether two portfolios, measured on the same months or days, have the same variance.
- **Holm's correction**: an adjustment of p-values for the number of comparisons read together (Holm, 1979).
- **Newey-West standard error**: a standard error of a mean of monthly figures that allows for correlation between months up to six months apart (Newey and West, 1987).
- **Forecast exposure**: the sum of the portfolio's active exposures to value, profitability, investment and momentum as the optimiser computes it, with each industry's betas from the three years before the month.
- **Factor tilt**: the setting in which the optimiser, under the mandate, makes the forecast exposure as large as it can within the risk budget.
- **Risk budget**: the limit on the forecast tracking error under the factor tilt, 75, 100 or 150 basis points a year.
- **Residual**: the part of a return a model does not explain, in the factor tilt the part of the active return the six factors do not explain.
- **Beta units**: the portfolio's beta to the factor minus the benchmark's.

The note opens with the full list of the terms it uses.

## Layout

```
build_notebooks.py      writes notebooks/ from their text and the modules in src/bp/
src/bp/                 the code: French's files, the benchmark, the covariance estimators, the optimiser,
                        the evaluation, the attribution, the paired test and the daily returns, with the
                        rules and the simulated market the covariance tests use
notebooks/              one idea per notebook, run in order, committed without outputs
results/202608/         the tables the note and the dashboard cite, with the record of French's files and the solver
note/                   the note, as PDF and HTML
dashboard/              the dashboard, its template, its build script and its static figures
companion/              the companion page, its template and its build script
checks/                 the direct test against CRSP with its aggregate results, and a pilot of the daily test on made-up data
tests/                  known-answer tests that run without a network connection
outputs/                written when the notebooks run, and not committed
index.html, .nojekyll   the GitHub Pages site, which opens the dashboard
LICENSE                 the MIT licence
```

## Other projects

**Optimal versus naive diversification: a replication, and the same question under an index mandate.** Replicates DeMiguel, Garlappi and Uppal (2009): 29 of the 30 Sharpe ratios tested are within 0.03 of the published values, and all 26 turnover figures of the strategies that trade are within 25 per cent. It then asks the paper's question under an index mandate on Ken French's 49 US industries. Applying the mandate's industry tilt without an optimiser realises 105.6 basis points a year of tracking error, 14.7 to 25.9 more than the optimised portfolios with the same industry tilt, each difference statistically significant at the 5 per cent level on the paired variance test of Ledoit and Wolf (2011) after Holm's correction. [Page](https://www.carlohofer.com/projects/optimal-vs-naive-diversification/), [dashboard](https://www.carlohofer.com/optimal-vs-naive-diversification/dashboard/), [note](https://www.carlohofer.com/optimal-vs-naive-diversification/note/optimal-vs-naive-diversification_note_2026-11.pdf), [code](https://github.com/ochofer/optimal-vs-naive-diversification)

**Climate risk as an equity signal.** An ownership graph linking 328 ownership entities in the US and developed Europe, 302 of them listed companies with a price series, to 5,115 asset holdings, built from Global Energy Monitor's free tracker. Of 19 restatement changes between two releases, drawn at random and checked by hand, 12 had no corporate event behind them. [Page](https://www.carlohofer.com/projects/climate-risk-equity-signal/), [note](https://github.com/ochofer/paper1-hazard-exposure-data/releases/latest/download/what-a-vintage-difference-measures.pdf), [code](https://github.com/ochofer/paper1-hazard-exposure-data)

**Volatility-managed portfolios: a replication, the real-time critique, and the months after the sample.** Volatility estimation and position sizing on Ken French's six equity factors, replicating Moreira and Muir (2017) and the real-time critique of Cederburg, O'Doherty, Wang and Yan (2020). A volatility-managed factor is the factor scaled each month by the inverse of last month's realised variance. Its Sharpe ratio differs from the original factor's by a margin that is statistically significant at the 5 per cent level on the bootstrap of Ledoit and Wolf (2008) for momentum alone, tested on its own, where it is higher, and for no factor after Holm's correction for the six tests. In the 136 months after Moreira and Muir's sample no difference is detected for any factor, and for the six volatility-managed factors the confidence intervals do not rule out the differences found on their sample. [Page](https://www.carlohofer.com/projects/volatility-managed-portfolios/), [dashboard](https://www.carlohofer.com/volatility-managed-portfolios/dashboard/), [note](https://www.carlohofer.com/volatility-managed-portfolios/note/volatility-managed-portfolios_note_2026-11.pdf), [code](https://github.com/ochofer/volatility-managed-portfolios)

**S&P 500 index tracking and performance attribution: a point-in-time benchmark, a long-only mandate, and its active return by sector.** Rebuilds the S&P 500 month by month from the list of members kept by the Center for Research in Security Prices (CRSP), at a tracking error of 11.5 basis points a year from 1926 to 2024 against CRSP's own return of the same list, and runs a long-only index-tracking mandate on it from 1999 to 2024, with its active return attributed by sector. Under the four covariance estimators the mandate realises 78.9 to 83.6 basis points a year of tracking error, and each estimator's forecast understates it by a margin that is statistically significant at the 5 per cent level on a circular block bootstrap of the months: the realised active return is 48 to 85 per cent more volatile than forecast. Index changes require 11.4 per cent of the turnover under the Ledoit-Wolf estimator. [Page](https://www.carlohofer.com/projects/stock-level-tracking/), [dashboard](https://www.carlohofer.com/stock-level-tracking/dashboard/), [note](https://www.carlohofer.com/stock-level-tracking/note/stock-level-tracking_note_2026-11.pdf), [code](https://github.com/ochofer/stock-level-tracking)

**Return prediction: machine learning on the S&P 500's members, corrected for overfitting.** Forecasts of each S&P 500 member's return over the next month from twelve characteristics built from CRSP and Compustat, by six models from least squares to a neural network, out of sample from 2006 to 2024. The study follows the method of Gu, Kelly and Xiu (2020), reduced to the index's members, and corrects the highest Sharpe ratio among the portfolios built from these forecasts for overfitting, that is, for having tried many versions and kept the one with the highest. In build: its findings are stated when the study is complete. [Page](https://www.carlohofer.com/projects/ml-return-prediction-backtest-overfitting/), [code](https://github.com/ochofer/ml-return-prediction-backtest-overfitting)

**Rules-based portfolio.** Runs a real-money portfolio under rules published before the first trade, with every later change dated in the repository: two UCITS ETFs at 70/30, a monthly cycle with each rule checked before the trades, and a public dashboard with the look-through of both ETFs and the estimated risk. [Page](https://www.carlohofer.com/projects/rules-based-portfolio/), [dashboard](https://www.carlohofer.com/rules-based-portfolio/), [guide](https://www.carlohofer.com/rules-based-portfolio/guide/guide.pdf), [code](https://github.com/ochofer/rules-based-portfolio)

The code, the notebooks and the text are released under the MIT licence (`LICENSE`). French's data are his and are downloaded from his library at run time.

Carlo Hofer, 2026.
