# Extend vs Create and Stack Conflicts

## Purpose

Use this guide to decide when to extend an existing skill, when to create a new one, and how to handle multi-skill conflicts.

## Extend an existing skill when

- one skill already covers most of the workflow
- the missing gap is project-specific rules or examples
- the new logic would make sense for all future uses of that skill
- a wrapper reference or small addition is enough

## Create a new skill when

- the gap is stable and recurring
- no existing skill is a natural owner
- combining existing skills repeatedly still leaves a missing workflow
- the new skill meaningfully reduces future prompting and maintenance

## Prefer a wrapper or companion when

- you want to preserve the original skill unchanged
- the added logic is local to one project or one environment
- the orchestration matters more than the underlying capability

## Conflict types

### Scope conflict
Two skills both try to own the same phase.

Handling:
- assign one as primary
- demote the other to companion or remove it
- if ownership remains unclear, do not combine by default

### Authority conflict
One skill assumes project truth while another is working from external or low-trust material.

Handling:
- insert `trust-boundary` or `context-manifest`
- keep evidence and project truth separated

### Output conflict
Two skills expect different artifact formats or destinations.

Handling:
- choose the format required by the downstream consumer
- if both outputs matter, make them separate artifacts instead of forcing one mixed output

### Process conflict
One skill expects a direct path while another imposes a review or approval gate.

Handling:
- keep the stricter gate
- do not remove review steps just to make the stack shorter

## Routing tie-breakers

When unsure between extend and create:
1. prefer extend if one skill already covers 70 percent or more cleanly
2. prefer a wrapper if the extra behavior is project-local
3. prefer create only when the workflow is both recurring and ownerless

When unsure between two stacks:
1. prefer the shorter stack that still preserves trust, review, and output quality
2. prefer the stack with clearer ownership of each phase
3. prefer explicit review gates over implicit convenience
