# F1 TrackStrat | Race strategy, predictive models and 3D CFD

[Back to portfolio](README.md) · **Status:** Apple Silicon macOS research preview with historical replay and computational fluid dynamics (CFD) lab

## Problem

Race-strategy calls should be understandable at the moment of decision. A forecast can look convincing in hindsight even when it would have failed under the data available live.

## Product

A native macOS replay cockpit with driver-vs-driver comparisons, pace ranges, pit scenarios, tyre and traffic context and a dedicated model lab. Actual outcomes are revealed separately from the decision-time view.

## CFD and aerodynamic engineering lab

The Model Lab includes an interactive 3D garage and wind tunnel for comparing aerodynamic scenarios using four approximate vehicle reconstructions.

- **Active aerodynamics:** compare controlled configurations of front and rear wings, and inspect reconstructed sidepods, floor, diffuser and tyres from different angles.
- **Viscous CFD and wake analysis:** run wing-section and whole-vehicle flow experiments; compare matched cases with editable speed, yaw, ride height and atmospheric conditions.
- **Interactive flow visualization:** inspect computed airflow paths, time-resolved wake cross-sections, underfloor flow and surface pressure probes, with controlled A/B comparisons.
- **Moving road, rolling wheels and wet-weather research:** explore hypothetical water films and modeled spray alongside air-flow studies.
- **Validation discipline:** resolution studies and numerical consistency checks are incorporated into the research workflow. Comparisons against independent measurements still show model limitations and grid sensitivity. The reconstructed geometry and modeled flow are not validated team-level aerodynamic predictions, and cannot change live strategy calls.

## Method and evidence

- Historical validation tests forecasting and pit detection separately; later events are not allowed into earlier decisions.
- A development experiment with position/speed fallback identified **130/134 independently timed pit visits**, compared with 111 in the preceding approach.
- A separate advance-warning test lost timely notices on another race, so the proposed warning remained disabled. Detection is not the same as prediction.
- The preview preserves the prior alert configuration until a new approach clears its evidence gates.

## Current research milestone — December 27, 2026

The latest backend research cycle completed **23/23 exploratory CFD jobs** across tyre and vehicle studies. A separate stricter eight-configuration gap-flow qualification has **1/8 independently verified**; three configurations remain rejected by geometry checks. Completion of the exploratory queue does not establish aerodynamic accuracy. The new inspector remains gated pending the complete verification set. Next: resolve geometry and numerical sensitivity, complete controlled reference comparisons, and validate independently before promoting the simulation outputs.

## Next experiment

Compare probabilistic forecasting and anomaly detection models on held-out comparable stints. Investigate how calibrated intervals behave around regime changes and incomplete data before considering any new warning. Track accuracy, recall, false alarms and cost independently. For CFD, benchmark against suitable public aerodynamic reference cases, refine grid and time-step convergence, and verify pressure and wake measurements before drawing performance conclusions.

**Technology:** Swift/native macOS interface, historical telemetry, model evaluation, causal replay, computational fluid dynamics and interactive 3D visualization.

*Research preview; no claim of live decision readiness. Implementation and evaluation datasets are private.*
