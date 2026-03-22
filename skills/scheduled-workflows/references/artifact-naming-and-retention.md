# Artifact Naming and Retention

## Purpose

Use this guide to keep scheduled workflow outputs easy to find, compare, and audit over time.

## Core rule

Name artifacts so a future agent can infer what they are, when they were produced, and how they relate to previous runs.

## Naming patterns

### Daily outputs
Use when the workflow runs once or a few times per day.

Examples:
- `daily-briefing/2026-03-19.md`
- `agenda/2026-03-19.md`
- `mail-digest/2026-03-19-0900.md`

### Weekly outputs
Use for weekly rollups and reviews.

Examples:
- `weekly-review/2026-W12.md`
- `status-rollup/2026-W12.md`

### Timestamped snapshots
Use when multiple runs per day may differ materially.

Examples:
- `healthcheck/2026-03-19-091500.md`
- `competitor-watch/2026-03-19-180000.md`

## Retention guidance

### Keep latest-only
Use only when the artifact is purely operational and historical comparison has little value.

### Keep rolling window
Use when recent history matters.

Examples:
- keep last 7 daily digests
- keep last 4 weekly reviews
- keep last 30 healthcheck snapshots

### Keep full history
Use when trend comparison or auditability matters.

Examples:
- competitor tracking
- important reports
- workflow failure logs

## Delta companion pattern

When a workflow compares against prior state, consider storing:
- a full artifact
- a short delta artifact or summary

Example:
- `competitor-watch/2026-03-19-180000.md`
- `competitor-watch/delta-2026-03-19-180000.md`

## Recommended metadata inside artifacts

Include a short header when useful:
- run timestamp
- workflow name
- source window
- comparison target, if any
- result status

## Anti-patterns

Avoid:
- generic names like `report.md`
- overwriting artifacts that should be historically comparable
- storing only a notification message with no durable record
- keeping high-volume snapshots forever without a clear reason
