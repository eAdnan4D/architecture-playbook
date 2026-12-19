# Risk Register

Track technical and operational risks before shipping critical workflows.

| ID | Risk | Likelihood | Impact | Early Signal | Mitigation | Rollback Trigger | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R-001 | *(Example)* Duplicate write on client retry due to missing idempotency key | Medium | High | Spike in duplicate records or HTTP 409/500 retry logs | Enforce client-generated idempotency key with unique DB constraint | >0.5% duplicate or failed write errors in 10 min | Backend / FE |

## Usage Guide

- **Pre-build:** Add top failure modes discovered during RFC scoping alongside concrete mitigations.
- **Pre-release:** Verify every `High` impact row has an observable early signal and a tested rollback trigger.
- **Post-incident:** Convert any newly uncovered failure mode into a tracked row linked to its prevention gate.
