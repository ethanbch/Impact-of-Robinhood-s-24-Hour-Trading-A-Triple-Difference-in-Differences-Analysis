# Impact of Robinhood's 24-Hour Trading: A Triple Difference-in-Differences Study

## Abstract

This repository studies whether Robinhood's 24-hour trading launch (May 16, 2023) produced an incremental effect on market outcomes beyond the Silicon Valley Bank (SVB) shock (March 10, 2023). Using daily panel data from Yahoo Finance and a fixed-effects Triple DiD design with ticker-clustered standard errors, the analysis finds strong and significant SVB-period effects across log trading volume, intraday spread proxy, and short-run volatility. Post-Robinhood treated-control differentials are attenuated relative to the SVB-only period, with the largest economic attenuation in spread estimates.

## Research Design in One Page

### Question

Did Robinhood's 24-hour trading introduction generate an additional measurable impact after controlling for the overlapping SVB regime shift?

### Institutional Timing

- SVB event date: March 10, 2023
- Robinhood 24-hour launch date: May 16, 2023
- Sample period: January 1, 2023 to August 31, 2023

### Treatment and Control

- Treated basket: Robinhood-eligible/high-retail-interest assets
- Control basket: comparable non-treated assets
- Basket sizes used in the notebook lists: 37 treated tickers and 51 control tickers

### Why Triple DiD Here?

The two policy/event indicators are nested in calendar time:

- post_robinhood = 1 implies post_svb = 1

Hence, a direct model with both post indicators in standard form is collinear. The notebook resolves this by splitting time into three disjoint periods:

- Period 1: pre-SVB (baseline)
- Period 2: post-SVB and pre-Robinhood (SVB-only)
- Period 3: post-Robinhood (SVB plus Robinhood)

## Data and Outcome Construction

### Source and Frequency

- Data source: Yahoo Finance via yfinance
- Frequency: daily OHLCV by ticker

### Outcomes

- log_volume = log(Volume + 1)
- spread_bps = ((High - Low) / mid) \* 10,000, with mid = (High + Low) / 2
- returns = 100 \* diff(log(Close))
- volatility = rolling 5-day standard deviation of returns

### Core Indicators

- treated: ticker-level treatment flag
- period_svb_only: 1 in Period 2
- period_robinhood: 1 in Period 3

## Econometric Specification

For outcome Y_i,t:

\[
Y*{i,t} = \alpha_i +
\beta_1\,\text{period_svb_only}\_t +
\beta_2\,\text{period_robinhood}\_t +
\beta_3\,(\text{treated}\_i \times \text{period_svb_only}\_t) +
\beta_4\,(\text{treated}\_i \times \text{period_robinhood}\_t) + \varepsilon*{i,t}
\]

Where:

- alpha_i are ticker fixed effects
- standard errors are clustered at ticker level

Parameter interpretation:

- beta_3: treated-control differential in Period 2 (SVB-only)
- beta_4: treated-control differential in Period 3 (post-Robinhood, relative to baseline)
- Net incremental Robinhood component: beta_4 - beta_3

## Main Empirical Results

Reported from the notebook summary output:

| Outcome    | beta_SVB (Period 2) | p-value | beta_RH (Period 3) | p-value | Net Robinhood Effect (beta_RH - beta_SVB) |
| ---------- | ------------------: | ------: | -----------------: | ------: | ----------------------------------------: |
| log_volume |             -0.2316 |  0.0007 |            -0.0753 |  0.1731 |                                   +0.1563 |
| spread_bps |            -99.2742 |  0.0000 |           -54.5417 |  0.0024 |                                  +44.7325 |
| volatility |             -0.6903 |  0.0006 |            -0.3990 |  0.0079 |                                   +0.2913 |

### Interpretation

- SVB-only effects are statistically significant across all three outcomes.
- Post-Robinhood treated-control differentials are less negative than in the SVB-only window, yielding positive net increments.
- The strongest economic attenuation appears in spread_bps.
- For log_volume, the Period 3 treated-control coefficient is not statistically significant at conventional thresholds.

## Figure and Diagnostics

- triple_did_periods.png visualizes treated and control means over time for all outcomes.
- The figure marks the SVB date, Robinhood launch date, and the three estimation periods.
- The notebook includes matrix-rank and correlation checks for the redesigned regressors before estimation.

## Reproducibility

### Environment setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install pandas numpy yfinance matplotlib statsmodels linearmodels
```

### Execute the analysis

Run all cells in EF.ipynb from top to bottom.

Expected outputs:

- regression summaries for each outcome
- consolidated result table with net Robinhood effects
- exported figure triple_did_periods.png

## Repository Contents

- EF.ipynb: end-to-end pipeline (download, feature engineering, estimation, interpretation, figure export)
- triple_did_periods.png: trend and period segmentation visualization
- Triple_diff_FE_FTD.pdf: companion write-up

## Identification Assumptions and Caveats

- Parallel-trend plausibility is assessed visually, not formally tested in this notebook.
- Treated/control composition is researcher-defined and may embed selection differences.
- Daily Yahoo Finance data can include coverage issues and occasional revisions.
- The event window is short and coincides with broader macro-financial conditions.

## Recommended Robustness Additions (for a full paper draft)

- Event-study coefficients with leads and lags to test pre-trends and dynamics.
- Alternative control baskets and reweighting or matching strategies.
- Additional controls for market-wide stress (e.g., VIX, rates, index factors).
- Inference sensitivity: two-way clustering (ticker and date) or Driscoll-Kraay errors.
- Placebo event dates and placebo treated groups.
