# F1 TrackStrat | Native strategy model lab

[Back to portfolio](README.md) · **Status:** Apple Silicon macOS preview with historical research

## Problem

Race-strategy calls should be understandable at the moment of decision. A forecast can look convincing in hindsight even when it would have failed under the data available live.

## Product

A native macOS replay cockpit with driver-vs-driver comparisons, pace ranges, pit scenarios, tyre and traffic context and a dedicated model lab. Actual outcomes are revealed separately from the decision-time view.

## Method and evidence

- Historical validation tests forecasting and pit detection separately; later events are not allowed into earlier decisions.
- A development experiment with position/speed fallback identified **130/134 independently timed pit visits**, compared with 111 in the preceding approach.
- A separate advance-warning test lost timely notices on another race, so the proposed warning remained disabled. Detection is not the same as prediction.
- The preview preserves the prior alert configuration until a new approach clears its evidence gates.

## Next experiment

Compare probabilistic forecasting and anomaly detection models on held-out comparable stints. Investigate how calibrated intervals behave around regime changes and incomplete data before considering any new warning. Track accuracy, recall, false alarms and cost independently.

**Technology:** Swift/native macOS interface, historical telemetry, model evaluation and causal replay.

*Research preview; no claim of live decision readiness. Implementation and evaluation datasets are private.*
