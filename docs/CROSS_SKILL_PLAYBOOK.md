# Cross-Skill Playbook

## Purpose

Use this playbook when a project needs more than one governance skill.

## Recommended baseline sequence

### Sequence A — Safe project setup
1. `context-manifest`
2. `trust-boundary`

Use when:
- the project is large or messy
- external inputs may influence planning or execution

### Sequence B — Governed recurring automation
1. `context-manifest`
2. `trust-boundary` (if external inputs exist)
3. `scheduled-workflows`

Use when:
- recurring jobs need durable outputs
- automation should stay low-noise and auditable

### Sequence C — New skill decision flow
1. `context-manifest`
2. `skill-orchestrator`
3. `trust-boundary` if outside content is involved

Use when:
- the team is unsure whether to create a new skill
- multiple existing skills may already cover the task

## Handoff rule

When chaining skills, keep handoffs explicit:
- current problem
- current trust level
- current context source of truth
- current output artifact or decision
- next skill to apply

Do not hand off vague summaries when an explicit artifact or decision record can be passed instead.
