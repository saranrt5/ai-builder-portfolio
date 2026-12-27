# Price Pulse | Precision-first price intelligence

[Back to portfolio](README.md) · **Status:** working prototype; forecast calibration ongoing

## Problem

Retail promotions can be misleading, and excessive alerts destroy trust. A consumer needs to know whether a price really dropped, how it compares with the observed history, and whether buying now makes sense.

## Product

- Multi-retailer product monitoring and historical price observations.
- Robust historical reference prices rather than relying on a retailer's advertised discount.
- Buy/wait guidance, alert suppression and clearly described data coverage.
- Price history and decision surfaces with a native mobile direction.

## Engineering focus

A deterministic baseline provides a stable comparison for later forecasting models. The important measures are precision of real-drop notifications, missed meaningful drops, uncertainty, cold-start behaviour and user alert fatigue. No claim of a validated revenue uplift or production-scale adoption is made.

## Current research milestone — December 27, 2026

The latest main application work includes native mobile screenshot preparation. A companion catalog descriptor and ongoing price-integrity review support clearer alert and product data semantics. These are development milestones, not evidence of deployed checkout or forecasting quality. Next: establish a real-drop precision and cold-start baseline, then compare probabilistic forecasting against simpler reference-price and seasonal methods.

## Next experiment

Run a controlled forecast/calibration study on synthetic or permitted price histories. Compare simple seasonality and historical-reference baselines with a compatible open forecasting model, measuring alert precision, useful lead time, cost and uncertainty.

**Technology:** Python, time-series storage, retailer adapters, scheduled collection, native SwiftUI research and web analytics.

*Private source, item histories, infrastructure details and personal wishlists remain private.*
