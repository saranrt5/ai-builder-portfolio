# ATLAS | Empirical model learning and engineering validation

[Back to portfolio](README.md) · **Status:** active research harness, not a finished autonomous assistant

## Problem

A model remembering a previous mistake is not the same thing as learning a generalizable procedure. ATLAS explores whether controlled memory and guidance actually improve new tasks and builds a separate verification layer for AI-written software.

## Approach

- Versioned experiments with predetermined success criteria and baseline/control comparisons.
- Open-weight model inference and controlled GPU experiments in **Google Colab**, orchestrated from a local macOS controller with separate evidence checking.
- Held-out task variations, explicit handling of truncated outputs and independent rescoring.
- Engineering validation fixtures that distinguish reproducible results from plausible model explanations.

## Evidence

In the December 24, 2026 V1.20 experiment, the research harness completed **1,352 requests across 36 scored shards**. The guidance condition improved a held-out task from 78.5% to 82.3% on scored rows, only **3.8 percentage points**. This missed the predefined improvement requirement. The model's selection of when to add guidance also fell short of the acceptance criterion. Independent rescoring reached the same FAIL verdict.

This is a useful negative result: wording-specific gains from an earlier experiment did not establish robust transfer. That study did not authorize broader memory activation or fine-tuning. The assistant product is still a future goal.

## Current research milestone — December 27, 2026

A later offline qualification reported **564/564 regression tests passing** and **576/576 synthetic verification decisions** matching a reference, versus 408/576 for the earlier bounded baseline. That is offline conformance, not evidence of general model learning. A new controlled Google Colab comparison was interrupted after 204 of 1,155 planned requests; 24 responses exhausted their token allowance. Surviving evidence was preserved and the live comparison remains inconclusive. The next milestone is a more economical generation configuration and independently complete matched batches, with recovery evidence before a new GPU study. No model promotion or fine-tuning is implied.

## Next experiment

Investigate token exhaustion offline, validate a shorter generation profile, and prepare smaller independently complete matched experiments. Compare correctness, abstention, latency and cost per correct result with frozen baselines before any new promotion.

**Technology:** Python, Google Colab GPU notebooks, macOS, open-weight LLMs, evaluation harnesses and local experiment orchestration.

*Public summary; notebooks, raw model outputs, private evaluation artifacts and implementation are not public.*
