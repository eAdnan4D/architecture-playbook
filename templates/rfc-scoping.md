# RFC: <Feature or System Title>

- **Status:** Draft | In Review | Approved | Deferred
- **Date:** YYYY-MM-DD
- **Author:** <Name or Role>

## Problem & Goal

State the user or system problem and the single measurable outcome that defines success.

## Explicit Non-Goals

List what this effort deliberately excludes to prevent scope creep.

- <Excluded item 1>
- <Excluded item 2>

## System Boundaries & Contracts

- **UI Layer:** <Owned responsibilities, states, and components>
- **Domain Logic:** <Business rules, validation, and invariants>
- **API & Data Schemas:** <Request/response shapes, database changes, versioning/compatibility>
- **State Ownership:** <Client state vs server cache vs source-of-truth persistence>

## Failure Modes & Edge Cases

- <Duplicate submissions / retries>
- <Partial failures / timeouts / offline states>
- <Unauthorized or malformed input>
- <Concurrency / stale reads>

## Verification & Rollout Plan

- **Automated Tests:** <Unit, integration, and critical-path E2E coverage>
- **CI Gates:** <Type checks, lint rules, contract validation, build checks>
- **Rollout & Rollback:** <Feature flag, staged rollout, or clean reversal path>

## Open Questions

- [ ] <Question requiring resolution before implementation starts>
