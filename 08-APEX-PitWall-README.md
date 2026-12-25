# APEX PitWall | Race engineering and interactive simulation

[Back to portfolio](README.md) · **Status:** working replay desk; advanced garage/aerodynamic simulation under development

## Problem

Seeing race telemetry is useful, but understanding why a setup or strategy change affects performance is harder. APEX combines an engineering-focused interface with replay, predictive views and a developing interactive laboratory.

## Product

- Timing, tyre and pit analysis, race control, telemetry and historical sessions in a single cockpit.
- Qualifying elimination and time-based replay, weather and strategy scenarios.
- Local speech-to-text for race radio context.
- Developing 3D garage/wind-tunnel experience for exploring aerodynamic trade-offs and car setup. Simulation outputs are illustrative until validated against suitable reference data.

## Reported evidence

An earlier v0.7.1 internal replay report covered **92 races** and reported zero look-ahead violations in **3,966 checks**. Historical stop matching within ±2 laps was 55%; that definition includes calls made at the stop and must not be read as predictive accuracy. Later strict scoring evaluates calls against future stops instead. Qualifying validation also reported Q1/Q2 eliminations matching 26/26 evaluated sessions.

The current simulation and live integrations require additional independent validation; the latest build is still in development.

## Next experiment

Test small GPU-assisted surrogate models for engineering exploration using appropriate public benchmark cases and separately held-out reference data. A model must show convergence, physical consistency and error against a reference before a visually persuasive result is treated as an engineering measurement.

**Technology:** Tauri, Rust, React/TypeScript, SQLite, local transcription and developing 3D visualization.

*Independent enthusiast project. No CFD-grade validation or live-team deployment is claimed. Source code and datasets are private.*
