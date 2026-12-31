# Beyond Historical Crises: An AI-Assisted Scenario Generation Framework for Stress-Testing Indian Equity Portfolios
[![DOI](https://zenodo.org/badge/github/1519002099.svg)](https://doi.org/10.5281/zenodo.25822510)

This repository provides the computational replication package for the study *"Beyond Historical Crises: An AI-Assisted Scenario Generation Framework for Stress-Testing Indian Equity Portfolios Under Extreme Market Shocks."*

## Repository Structure
- `pipeline.ipynb` — Complete Jupyter Notebook implementing data synchronization, univariate Student-$t$ GARCH(1,1) estimation, Mahalanobis distance calibration ($h = 5.2267$), conditional Monte Carlo simulation ($10,000$ paths over $10$ synchronized steps), historical replay, and out-of-sample Value-at-Risk (VaR) backtesting.
- `results/` — Reproducible summary tables corresponding to Tables 1–8 of the manuscript (`table_0_descriptive_stats.csv`, `table_1_garch_estimates.csv`, `table_2_matched_comparison.csv`, `all_condition_vectors.csv`, `condition_grid_comparison.csv`, `table_6_condition_results.csv`, `followup_results.csv`, `table_4_historical_replay.csv`, and `table_5_portfolio_backtest.csv`).
- `figures/` — High-resolution (300 DPI) manuscript figures formatted to APA 7th edition specifications (`figure_1_conditional_tail_losses.png`, `figure_2_scenario_loss_distribution.png`, and `figure_3_random_cohort_reference.png`).

## Data Provenance & Licensing
Raw third-party closing-price files are excluded from version control in accordance with data redistribution restrictions. Underlying series span October 2005 to September 2026 from the National Stock Exchange of India (NIFTY 50, NIFTY BANK), S&P Dow Jones Indices (S&P 500), Federal Reserve Economic Data (`DEXINUS`), and the U.S. Energy Information Administration (Europe Brent Spot Price FOB).

## Reproducibility
All stochastic simulations use fixed pseudo-random number generator seeds (`20261228`, `20261301`, and `20261237`). Running all cells sequentially in `pipeline.ipynb` reproduces every numerical table and figure in `results/` and `figures/`.
