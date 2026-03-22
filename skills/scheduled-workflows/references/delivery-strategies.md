# Delivery Strategies

## Purpose

Use this guide to decide when a scheduled workflow should stay artifact-only, when it should announce through cron delivery, and when it should send an explicit outbound message.

## Core rule

Choose the quietest delivery mode that still preserves the workflow's value.

## Delivery modes

### Artifact only
Use when the result is mainly for later lookup or downstream reuse.

Good fit:
- routine snapshots
- healthy status checks
- background collections
- high-frequency monitors with low change rate

### Notify on change
Use when unchanged runs would become noise and only deltas matter.

Good fit:
- competitor watch
- change-detection monitors
- config drift checks
- release tracking

### Notify on failure
Use when routine success is unremarkable but breakage matters.

Good fit:
- healthchecks
- connector-dependent jobs
- sync or ingestion workflows

### Always notify
Use only when every run is expected to deliver user-facing value.

Good fit:
- daily agenda summary
- daily briefing
- weekly review ritual

## Cron announce vs explicit outbound message

### Prefer cron announce when
- the run summary is short
- the workflow already has a durable artifact
- the result should stay tied to job execution history
- no custom formatting or alternate channel routing is needed

### Prefer explicit outbound message when
- a specific user or channel must receive the result
- formatting matters materially
- a workflow must route to a different destination than the cron run context
- the message is itself part of the workflow output contract

Do not use explicit outbound sends when cron announce is sufficient.

## Multi-channel strategy

When multiple channels exist:
- choose one primary delivery channel by default
- send duplicates only when there is a clear reason
- do not let one failing channel create duplicate retries on all channels
- if secondary channels exist, prefer escalation on failure rather than always-send everywhere

## Noise controls

Use one or more of these patterns:
- notify on change only
- batch related findings into one run summary
- suppress repeat notifications for unchanged failure states
- write the full artifact, but send only a short delta or status line
- escalate only after repeated failures or prolonged degradation

## Delivery decision questions

Ask these before finalizing delivery:
1. If nothing changed, does the user still benefit from a message?
2. Is the artifact enough on its own?
3. Does the run need a human-facing summary, or only a machine-readable record?
4. Would cron announce preserve enough visibility without extra messaging?
5. If one channel fails, should the workflow retry, degrade, or escalate elsewhere?

## Example mappings

- daily agenda -> always notify
- mail digest -> notify on change or always notify, depending on user expectation
- competitor watch -> notify on change
- healthcheck -> artifact only when healthy, notify on failure or anomaly
- hourly monitor -> artifact only + notify on change
