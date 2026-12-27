# ML Trader | Evidence-first time-series research

[Back to portfolio](README.md) · **Status:** local research and paper-trading simulator; no live trading

## Problem

A promising historical prediction is often a consequence of leakage, overfitting or neglected transaction costs. This project treats market forecasting as an experiment to be disproved before it can inform a decision.

## Product and method

- Native watchlist, suggestion journal, scorecard and paper portfolio.
- Walk-forward evaluation against simple benchmarks; separate time horizons, fees, slippage and risk/uncertainty.
- Timestamped decisions, audit of fills and reconciliation after simulated restarts.
- Model promotion gates; weak signals can remain tracked without influencing a decision.

## Reported evidence

The December 16, 2026 macOS verification report records **75/75 Swift tests**, **16/16 Python timing tests**, and a successful synthetic paper pilot. The short-horizon strategy underperformed its walk-forward baseline and was relegated to observation rather than promoted. ML promotion remains subject to holdout validation.

These are engineering and research results, not profitability claims or investment advice. Live brokerage execution is not part of this portfolio's experiment plan.

## Current research milestone — December 27, 2026

The paper simulator preserves open historical calls when a symbol leaves the watchlist, preventing selective loss of forward evaluation evidence. Broker integration remains research-only and no broker has been selected for live execution. A chronological out-of-sample evaluation is planned; no new holdout or profitability result has been established. The earlier verified test counts remain the engineering baseline.

## Next experiment

Compare open time-series models and simpler statistical baselines on a fixed chronological holdout of permitted market data. Track prediction quality, stability, cost-aware paper results and out-of-sample uncertainty. Reject models that only improve in-sample scores.

**Technology:** Swift, Python research tooling, SQLite, paper simulation and historical market data.

*Source, personal finances, holdings and private data are not published.*
