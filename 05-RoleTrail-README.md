# RoleTrail | AI-powered career intelligence and multi-agent job application orchestration

[Back to portfolio](README.md) · **Status:** private working personal pilot; safety and reconciliation hardening underway

## Problem

Job searching is a fragmented workflow: finding relevant opportunities, preparing tailored materials, coordinating the application, and keeping track of outcomes often happen across disconnected systems. RoleTrail brings those steps into a single AI-powered orchestration platform, with human oversight and a traceable decision history.

## Product

- **Career intelligence:** discover relevant opportunities, review role requirements and maintain a structured application pipeline.
- **AI-assisted tailoring:** prepare source-grounded résumés and application materials for review.
- **Multi-agent orchestration:** delegate approved application tasks to an assigned agent, with explicit ownership and safeguards against duplicate execution.
- **Outcome intelligence:** synchronize agent reports and distinguish delivery, processing and employer confirmation.
- **Trust and control:** owner approval of exact documents and actions, cost-aware model usage, privacy-oriented local records and recovery from ambiguous or stalled handoffs.

## Evidence and boundaries

A controlled end-to-end production pilot demonstrated that a user-approved application could reach an external filing agent, receive employer portal confirmation and return an outcome. That did not establish complete production readiness: status reconciliation and recovery cases are still being hardened and broader filing is held pending validation. One successful handoff is not proof of reliability at scale.

## Current research milestone — December 27, 2026

A recent local release was installed and its signing verified after a reliability-hardening cycle. The project reports **772 local checks and two additional browser fixtures**, with two optional tests skipped. An independently reviewed cloud workflow plan remains in design review (seven of fifteen findings covered, eight partial). This does not establish live deployment readiness. Next: prove safe recovery, ownership, duplicate prevention and outcome reconciliation in synthetic end-to-end tests before any broader filing. The existing filing hold remains in effect.

## Next experiment

Create synthetic requests, mock forms and receipts; compare compatible open-model document generation and agent decision configurations. Measure factual faithfulness, duplicate-execution prevention, exact-artifact preservation, correct outcome classification, abstention and cost. No personal application data is needed for the benchmark.

**Technology:** Swift/SwiftUI, encrypted local persistence, model-provider adapters, event handoff and a cloud relay.

*Personal records, documents, credentials, private architecture details and implementation remain private.*
