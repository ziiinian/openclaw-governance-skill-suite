# Failure, Retry, and Degradation

## Purpose

Use this guide to make scheduled workflows fail visibly, retry deliberately, and degrade gracefully instead of becoming noisy or misleading.

## Core rule

A failed workflow must leave behind enough evidence to debug, and a degraded workflow must say clearly that it degraded.

## Failure classes

### Input failure

Examples:
- source unavailable
- missing credentials
- empty or malformed input
- upstream connector failure

Preferred handling:
- record which input failed
- notify when the workflow cannot complete its intended value
- retry only if the upstream source is likely transient

### Processing failure

Examples:
- parser crash
- transformation error
- comparison logic failure
- sub-step timeout

Preferred handling:
- preserve partial evidence when safe
- record the stage that failed
- notify on failure
- retry only if the step is idempotent and likely transient

### Delivery failure

Examples:
- artifact write failed
- notification channel rejected send
- downstream delivery format mismatch

Preferred handling:
- prefer preserving the artifact even if delivery fails
- if artifact exists but notify fails, record a partial-success state
- do not mark the run as fully successful when delivery was required but failed

## Retry policy

Use retries deliberately, not automatically everywhere.

### Safe to retry
- transient network issues
- temporary upstream unavailability
- idempotent fetch or comparison steps

### Retry with caution
- workflows that may duplicate side effects
- workflows with unstable input snapshots
- workflows that call external systems with rate limits

### Do not retry blindly
- destructive steps
- ambiguous partial writes
- failures caused by bad configuration until configuration is fixed

## Degradation modes

### Artifact-only degradation
Use when the workflow can still write a useful result but notification is optional or temporarily broken.

### Partial artifact degradation
Use when some inputs failed but enough signal remains to produce a clearly-marked partial output.

### Notify-only degradation
Use when the normal artifact cannot be produced, but a short failure or anomaly notice is still valuable.

### Stop-hard
Use when trust, correctness, or side effects would be compromised by continuing.

## State reporting

Prefer these run states:
- success
- partial-success
- degraded
- failed

Do not collapse all non-success states into a generic "done" message.

## Evidence to preserve

When safe and useful, keep:
- run timestamp
- stage reached
- failing input or dependency
- short error summary
- whether retry is safe
- whether a partial artifact was produced

## Notification guidance

- notify immediately on hard failure for important workflows
- notify on degraded state only when the degradation affects user value
- avoid repeated alert spam for the same unchanged failure
- if a failure persists, prefer one clear status artifact plus bounded reminders

## Design questions

Ask these before finalizing a workflow:
1. If input A fails, can the workflow still produce a useful partial artifact?
2. Is retry safe, idempotent, and worth the noise?
3. If delivery fails but artifact succeeds, how should the run be labeled?
4. What evidence will remain for debugging tomorrow?
5. How will repeated failures avoid becoming notification spam?
