# MARK | Context-aware meeting intelligence

[Back to portfolio](README.md) · **Status:** early private prototype; live capture and quality gates pending

## Problem

During a meeting, a person may need to recall what was agreed in a previous conversation, resolve a repeated question or identify a decision that conflicts with earlier context. Searching long transcripts in real time is disruptive.

## Product direction

- A discreet private interface that retrieves relevant earlier discussion and provides concise suggested responses.
- Evidence-linked suggestions with timestamps, speaker context and explicit uncertainty.
- Real-time transcription as a separate capture layer, with stored meeting notes as authorized context.
- The user chooses whether to use a suggestion. The assistant does not speak, send or commit on the user's behalf.

## Evaluation plan

Test retrieval relevance, source attribution, conflicting records, missing audio, unavailable context, p50/p95 latency and unsupported assertions using synthetic meetings. The intended latency and quality targets remain targets, not measured live performance. Real audio capture and private connector quality require separate consent and validation.

## Next experiment

Use an open-weight retrieval/generation or reranking model for synthetic meeting tasks, comparing simple retrieval with more capable approaches. Measure grounded response quality, time to first useful answer and cost.

**Technology:** native Mac application research, transcription, retrieval and MCP-backed context integration.

*Early prototype. No real meeting transcripts, personal recordings or private data are published.*
