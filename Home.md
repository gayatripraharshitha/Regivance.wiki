# Regivance Wiki

**A reproducible research framework for market-regime-aware portfolio volatility forecasting.**

[Regivance](https://github.com/gayatripraharshitha/Regivance) investigates whether market-regime information improves **five-observation portfolio volatility forecasts** beyond strong statistical alternatives. It combines GARCH-family models, K-means regime detection, LSTM experiments, dependence-aware inference, and an interactive React research dashboard.

> **Main development finding:** Across **120 chronological folds and 2,520 forecast origins per model**, **Student-t GJR-GARCH** achieved the lowest pooled MAE, RMSE, and QLIKE. Regimes helped some neural comparisons but did not establish general superiority over statistical benchmarks.

## Explore the documentation

| Page | Contents |
|---|---|
| [[Getting Started]] | Setup, data requirements and commands |
| [[Architecture]] | Research pipeline and component boundaries |
| [[Data and Features]] | Source, portfolio, forward target and regime features |
| [[Forecasting Models]] | Statistical, regime-switching and LSTM specifications |
| [[Evaluation Protocol]] | Chronological splits, leakage controls and prospective test |
| [[Research Results]] | Model comparison and interpretation |
| [[Robustness Analysis]] | Statistical uncertainty, crash sensitivity and failures |
| [[Dashboard]] | React explorer and its data limitations |
| [[Reproducibility]] | Tests, CI, experiment manifests and checks |
| [[Limitations and Future Scope]] | Research boundaries and prioritized next steps |

## Project snapshot — 15 October 2026

| Measure | Documented state |
|---|---|
| Data | Kenneth R. French daily returns for 30 US industries |
| Portfolio | Equal weight across 30 value-weighted industry series |
| Target | Forward five-observation root sum of squared portfolio returns |
| Development evaluation | 2016-08-15 to 2026-08-24; 11 specifications; 2,520 common origins |
| Best pooled QLIKE | **0.419191** (Student-t GJR-GARCH) |
| Quality checks | 121 Python tests and 3 React tests reported locally; Python Windows/Linux CI succeeded on 2026-10-15 |
| Confirmatory prospective evidence | **Not yet available** |

The current system is a **research and demonstration prototype**, not a live-market forecasting API or trading strategy. Published results describe historical development evidence, **not an untouched confirmatory evaluation**.

**Primary sources:** [README](https://github.com/gayatripraharshitha/Regivance/blob/main/README.md) · [Research report](https://github.com/gayatripraharshitha/Regivance/blob/main/reports/research_report.md) · [Metrics CSV](https://github.com/gayatripraharshitha/Regivance/blob/main/reports/tables/research_all_model_metrics.csv)
