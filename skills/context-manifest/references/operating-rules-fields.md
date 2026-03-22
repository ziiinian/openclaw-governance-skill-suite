# Operating Rules Fields

## Purpose

Use this guide to keep `MANIFEST.md -> Operating Rules` consistent, compact, and actionable.

## Core rule

Put stable project-level execution preferences here. Do not duplicate personal habits, transient task instructions, or full process documentation.

## Recommended fields

### Default output path
Use for the normal destination of deliverables.

Examples:
- `Default output path: /deliverables`
- `Default output path: /reports/weekly`

### Approval mode
Use for project-level execution gating.

Examples:
- `Approval mode: ask before destructive changes`
- `Approval mode: ask before external sends and config edits`

### Review queue path
Use when ambiguous or low-confidence items need a stable review location.

Examples:
- `Review queue path: /needs-review`
- `Review queue path: /docs/review-queue`

### Recommended skills
Use for the preferred skills or skill stack for this project.

Examples:
- `Recommended skills: context-manifest, trust-boundary`
- `Recommended skills: skill-orchestrator -> skill-creator`

### Blocked or discouraged tools
Use when certain tools should not be used by default in this project.

Examples:
- `Blocked tools: browser for routine local tasks`
- `Discouraged tools: broad web fetch unless research is required`

### Model or thinking defaults
Use only when the project consistently benefits from a specific model or reasoning level.

Examples:
- `Default thinking: high`
- `Model preference: rayincode/gpt-5.3-codex for sub-agents`

### Artifact style
Use for stable output shape expectations.

Examples:
- `Artifact style: concise Markdown summaries`
- `Artifact style: JSON for machine-consumable outputs`

### Sensitive handling note
Use when the project has special sensitive-data boundaries beyond the `Sensitive` section.

Examples:
- `Sensitive handling: never pass customer data to sub-agents`
- `Sensitive handling: ask before reading billing exports`

## What does not belong here

Do not put these into `Operating Rules`:

- one-off task instructions
- long implementation procedures
- personal tone or communication style
- volatile notes that change every day
- full inventories better placed in `Domain Map` or `Archive`

## Suggested order

Use a stable order so the section is easy to scan:

1. Default output path
2. Approval mode
3. Review queue path
4. Recommended skills
5. Blocked or discouraged tools
6. Model or thinking defaults
7. Artifact style
8. Sensitive handling note

## Example block

```md
## Operating Rules
- Default output path: /deliverables
- Approval mode: ask before destructive changes, external sends, and config edits
- Review queue path: /needs-review
- Recommended skills: context-manifest, trust-boundary
- Blocked tools: browser for routine local tasks
- Default thinking: high
- Artifact style: concise Markdown summaries
- Sensitive handling: never pass customer data to sub-agents
```

## Maintenance rule

Keep `Operating Rules` short and stable. If a rule is temporary or task-specific, keep it in the current task instead of promoting it here.
