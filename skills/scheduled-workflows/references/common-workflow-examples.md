# Common Workflow Examples

## Purpose

Use these examples to turn recurring requests into stable background workflows.

## Example 1: Mail digest

- Trigger: every weekday at 09:00
- Inputs: inbox unread messages
- Process: summarize unread items, group by urgency or sender
- Outputs: `mail-digest/YYYY-MM-DD-HHMM.md`
- Delivery: notify on change or always notify if the digest is expected daily
- Failure: notify on failure and preserve the failing stage

## Example 2: Agenda summary

- Trigger: daily in the morning
- Inputs: calendar events for today and tomorrow
- Process: summarize schedule, flag prep needs, note empty days explicitly
- Outputs: `agenda/YYYY-MM-DD.md`
- Delivery: always notify if the workflow is a daily briefing
- Failure: notify on failure

## Example 3: Competitor watch

- Trigger: daily or every few hours
- Inputs: chosen feeds, websites, search results, or notes
- Process: compare current findings to the last known state
- Outputs: timestamped snapshot plus optional delta summary
- Delivery: notify on change only
- Failure: notify on failure

## Example 4: Healthcheck report

- Trigger: every few hours or once daily
- Inputs: service status, logs, config state, gateway checks
- Process: check core signals, compare against expected healthy state, record anomalies
- Outputs: `healthcheck/YYYY-MM-DD-HHMMSS.md`
- Delivery: artifact only when healthy, notify on failure or anomaly
- Failure: notify immediately if the workflow itself breaks

## Example 5: Weekly review

- Trigger: weekly
- Inputs: prior artifacts, notes, tasks, activity logs
- Process: merge sources into one rollup, identify wins, blockers, and next actions
- Outputs: `weekly-review/YYYY-Www.md`
- Delivery: always notify if this is a high-value ritual
- Failure: notify on failure and preserve partial evidence if possible

## Example 6: Change-detection monitor

- Trigger: hourly or daily
- Inputs: target page, config, or report source
- Process: capture state, compare with previous artifact, emit only meaningful differences
- Outputs: timestamped snapshot plus delta summary
- Delivery: notify on change only
- Failure: notify on failure
