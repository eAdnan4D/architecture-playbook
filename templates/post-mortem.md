# Post-Mortem: <Short Incident or Failure Title>

- **Incident / Failure ID:** PM-000
- **Date:** YYYY-MM-DD
- **Severity:** SEV-1 | SEV-2 | SEV-3 | Design Review
- **Duration:** <HH:MM or N/A>

## Summary & Impact

Summarize what broke, which users or workflows were affected, and the measured blast radius.

## Timeline (UTC)

- **HH:MM** — <Trigger event or deployment>
- **HH:MM** — <Detection signal or report>
- **HH:MM** — <Mitigation or rollback applied>
- **HH:MM** — <Full recovery verified>

## Root Cause & Contributing Factors

- **Root Cause:** <Primary technical cause>
- **Contributing Factors:** <Missing guardrails, assumptions, or contract gaps that allowed it through>

## What Worked / What Failed

- **Worked:** <Detection, isolation, or rollback step that reduced impact>
- **Failed:** <Gap that delayed detection, allowed invalid state, or slowed recovery>

## Structural Action Items

| Action | Prevention Gate (Test / CI / Lint / Monitor) | Owner | Status |
| --- | --- | --- | --- |
| <Concrete code or design fix> | <Automated check preventing recurrence> | <Owner> | Open |
