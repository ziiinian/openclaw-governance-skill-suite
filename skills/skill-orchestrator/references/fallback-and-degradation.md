# Fallback and Degradation

## Purpose

Use this guide when the preferred skill stack cannot run as planned, a candidate skill is unavailable, or a composed path turns out to be heavier than the task justifies.

## Core rule

Degrade to the simplest path that still preserves trust, review quality, and output usefulness.

## Common fallback cases

### Case 1: Preferred skill is unavailable

Examples:
- a local skill is missing
- an external skill cannot be installed
- a required integration skill is currently broken

Fallback order:
1. use an already-available local skill with narrower coverage
2. use a wrapper workflow around existing skills
3. extend a nearby skill if the gap is small and recurring
4. create a new skill only if the gap remains stable and important

## Case 2: External candidate is not worth adopting

Examples:
- low quality
- too risky
- too broad for the actual need
- maintenance burden outweighs benefit

Fallback order:
1. keep the task local
2. combine existing trusted skills
3. add project-local references or wrapper logic
4. postpone new-skill creation until the gap recurs

## Case 3: Multi-skill path is too heavy

Examples:
- the stack is longer than the task complexity justifies
- orchestration cost exceeds expected benefit
- too many gates for a one-off or low-value task

Fallback order:
1. reduce to one dominant skill
2. keep only prerequisite or trust/safety companions
3. drop optional companions
4. avoid creating a new skill for one-off convenience

## Case 4: Trust or review requirements increase mid-task

Examples:
- outside evidence becomes central
- sensitive files become necessary
- execution risk rises beyond the original plan

Fallback order:
1. insert `trust-boundary` or `context-manifest`
2. reclassify the stack with stricter review gates
3. stop the execution path if the trusted approval path is missing

## Case 5: Output expectations conflict

Examples:
- one skill wants JSON, another wants Markdown
- one path produces durable artifacts, another only chat output

Fallback order:
1. prefer the output required by the downstream consumer
2. if both outputs matter, split into separate artifacts
3. do not force a mixed compromise that weakens both

## Degradation principles

- Prefer shorter stacks for low-complexity tasks.
- Prefer safer stacks when trust or side effects are involved.
- Prefer existing trusted skills over attractive but unverified additions.
- Prefer project-local wrappers over new global skills when the need is narrow.
- Prefer postponing skill creation until recurrence is proven.

## Reporting format

When a stack degrades, report:
- original preferred path
- reason it degraded
- chosen fallback path
- what capability was lost, if any
- whether follow-up improvement is worth doing later
