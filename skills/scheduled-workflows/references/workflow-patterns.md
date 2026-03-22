# Workflow Patterns

## Purpose

Use these patterns to design repeatable background workflows that are durable, low-noise, and auditable.

## Pattern 1: Observe -> Summarize -> Store -> Notify

Use when recurring inputs should become a persistent digest.

Examples:
- mail digest
- daily agenda summary
- inbox triage snapshot

## Pattern 2: Check -> Compare -> Emit Delta

Use when repeated runs mostly produce the same result and only changes matter.

Examples:
- competitor tracking
- status monitoring
- config drift checks
- release watching

## Pattern 3: Collect -> Merge -> Publish Report

Use when multiple sources need a combined artifact.

Examples:
- weekly review
- project status rollup
- multi-source briefing

## Delivery choices

### Artifact only
Use when the output is primarily for later lookup.

### Notify on change
Use when unchanged runs would become noise.

### Notify on failure
Use when success is routine and only exceptions need attention.

### Always notify
Use only when every run is expected to produce a high-value briefing.

## Design questions

Ask these before finalizing a workflow:

1. What durable artifact will exist after each run?
2. Is a delta more useful than a full repeat?
3. Who needs to be notified, and only under what condition?
4. What evidence remains if the run fails?
5. Can future workflows consume this artifact?
