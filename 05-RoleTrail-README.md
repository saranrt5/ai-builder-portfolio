# RoleTrail | Human-governed multi-agent workflows

[Back to portfolio](README.md) · **Status:** private working personal pilot; safety and reconciliation hardening underway

## Problem

A multi-agent workflow can generate a convincing document and still fail at the final mile: duplicate execution, lost approval, wrong artifact, ambiguous receipt or a stalled handoff. RoleTrail explores how to make those states visible and recoverable.

## Product

- Native macOS workflow for discovering, reviewing and tailoring source-grounded application documents.
- Owner approval of the exact document and intended action.
- Agent handoff and outcome synchronization, with separate evidence for dispatch, processing and final confirmation.
- A local privacy-oriented record, cost-aware model usage, safe status reconciliation and failure recovery.

## Evidence and boundaries

A controlled end-to-end production pilot demonstrated that a user-approved application could reach an external filing agent, receive employer portal confirmation and return an outcome. That did not establish complete production readiness: status reconciliation and recovery cases are still being hardened and broader filing is held pending validation. One successful handoff is not proof of reliability at scale.

## Next experiment

Create synthetic requests, mock forms and receipts; compare compatible open-model document generation and agent decision configurations. Measure factual faithfulness, duplicate-execution prevention, exact-artifact preservation, correct outcome classification, abstention and cost. No personal application data is needed for the benchmark.

**Technology:** Swift/SwiftUI, encrypted local persistence, model-provider adapters, event handoff and a cloud relay.

*Personal records, documents, credentials, private architecture details and implementation remain private.*
