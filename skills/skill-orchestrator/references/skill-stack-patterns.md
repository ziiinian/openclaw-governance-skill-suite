# Skill Stack Patterns

## Purpose

Use these patterns when deciding how multiple skills should cooperate.

## Pattern 1: Reuse-first

Use when one mature skill already covers most of the task.

Flow:
1. identify the dominant skill
2. confirm coverage
3. execute without adding extra layers

## Pattern 2: Combine

Use when the task clearly has multiple domains.

Flow:
1. assign one skill per domain or phase
2. define order or parallelism explicitly
3. merge outputs in the final step

Example:
- context governance -> workspace cleanup -> skill refinement

## Pattern 3: Extend

Use when one skill is close but missing project-specific rules.

Options:
- add references
- add wrapper instructions
- add project-level operating rules
- add a companion skill instead of forking

## Pattern 4: Create-new

Use only when:
- the gap is real
- the workflow recurs
- existing skills do not meet the quality bar
- project files alone are not enough

## Routing questions

Ask these before creating a new skill:

1. Is this a one-off task or a recurring workflow?
2. Can project files or `MANIFEST.md` solve it without a new skill?
3. Is there a local skill that already covers 70% or more?
4. Would a wrapper or companion skill be cleaner than a fork?
5. Will the new skill reduce future prompting enough to justify maintenance?

## Simple decision table

- One skill fits well -> reuse
- Several skills fit distinct phases -> combine
- One skill almost fits -> extend
- No stable coverage -> create new
