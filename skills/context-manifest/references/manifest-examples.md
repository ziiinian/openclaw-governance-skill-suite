# Manifest Examples

## Purpose

Use these examples to keep `MANIFEST.md` practical, concise, and stable across real projects.

## Example 1: Simple project manifest

```md
# MANIFEST.md

## Canonical
- PRD.md — current product requirements
- ARCHITECTURE.md — active system design
- TASKS.md — current execution backlog

## Domain Map
- /docs — working documentation and decisions
- /scripts — automation and helpers
- /research — external research and competitor analysis

## Archive
- /archive — retired drafts and superseded plans

## Ignore
- /logs
- /dist
- /tmp

## Sensitive
- /secrets
- finance/private

## Operating Rules
- Default output path: /deliverables
- Ask before destructive changes
- Prefer minimal context for sub-agents
```

## Example 2: Project manifest + workspace manifest

Use this split when both a project/repo root and an agent workspace root need manifests.

### Project/repo `MANIFEST.md`
Use for project truth:
- canonical specs
- domain ownership
- archive/ignore/sensitive boundaries
- project-specific workflow rules

### Agent-workspace `MANIFEST.md`
Use for workspace-local behavior:
- scratch directories
- local notes
- generated deliverables
- workspace-specific helper paths

## Conflict handling

When both manifests exist:

1. use the project manifest for project truth
2. use the workspace manifest only for workspace-local execution details
3. if both claim ownership of the same file or folder, prefer the project manifest
4. if they conflict on workflow behavior, prefer the project manifest unless the rule is explicitly marked workspace-local
5. if conflict remains unclear, mark `VERIFY`

## Example 3: Review routing inside the manifest

Use review routing when classification is uncertain.

```md
## Domain Map
- /docs — stable documentation
- /research — external research
- VERIFY: /notes/raw — may contain both working notes and research fragments

## Needs Review
- notes/raw/customer-call-2026-03-18.md — unclear whether canonical notes or temporary scratch
```

## Good manifest habits

- keep entries short and high-signal
- update ownership when reality changes
- move retired truth into `Archive`
- keep `Ignore` strict to reduce noise
- avoid turning the manifest into a full file inventory
