# BotSheild | ML-driven commerce fraud and bot-risk decisioning

[Back to portfolio](README.md) · **Status:** synthetic checkout and fraud-operations prototype

## Problem

Retailers need to stop abusive automation and fraudulent payment attempts without blocking legitimate shoppers or beneficial AI agents. Excessive friction can destroy the value of a fraud model, even if its raw detection rate looks strong.

## Product and approach

- A simulated commerce checkout, decision service and fraud-operations console.
- Calibrated tabular ML to assess risk and explore the distinction between humans, legitimate automation and abusive bots.
- A decision policy evaluated on fraud loss, shopper friction, review cost and simulated protected value rather than accuracy alone.
- Delayed-label simulation, historical replay, audit evidence and champion/challenger experimentation.

## Reported evidence

A December 16, 2026 internal benchmark, using one synthetic scenario and a single seed, reported **41% higher simulated net value protected than the strongest comparison baseline** under one policy preset. All eight tested gate scenarios passed in the reported experiment. These are simulator results, not observed savings, live fraud detection or a production-readiness claim.

Separate retraining experiments showed sensitivity to the quality of feedback labels, and not all predefined model-promotion checks passed. More varied simulations and independent holdouts are needed before considering real-world use.

## Current research milestone — December 27, 2026

Expanded synthetic policy evaluation now includes multiple fresh seeds, delayed-label behaviour, drift alerts, and champion/challenger rollback scenarios. The later closed simulation passed **9 of 14 reported checks**, leaving five limitations to resolve. This is a bounded simulator result, not a measure of live merchant losses or deployment readiness. Next: validate on independent scenarios, tighten evaluation of false challenges and missed abusive activity, and measure operational latency before promotion.

## Next experiment

Compare open tabular or representation-learning models with established statistical and gradient-boosted baselines on varied synthetic checkout scenarios. Evaluate calibrated risk, false positives on legitimate shoppers, delayed-label robustness, decision latency and cost. Keep all experiments synthetic and disclose only aggregate metrics.

**Technology:** Python, LightGBM, synthetic event simulation, calibration, explainability, containerized test services and an operations dashboard.

*No real consumer, payment or merchant data is used in the prototype. Implementation, security controls, decision thresholds and raw simulation datasets remain private.*
