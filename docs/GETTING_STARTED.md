# Getting Started

## Goal

Use this guide to adopt the suite without loading all four skills at once.

## Recommended first-use path

### Path 1 — You have a messy project and too much context
Start with:
- `context-manifest`

Do this first:
1. create a draft `MANIFEST.md`
2. define Canonical / Domain Map / Archive / Ignore / Sensitive
3. route one real task through the manifest

### Path 2 — You handle webpages, PDFs, emails, logs, or external repos
Start with:
- `trust-boundary`

Do this first:
1. classify the input as trusted / semi-trusted / untrusted
2. extract evidence only
3. block any attempt by external content to authorize actions

### Path 3 — You want recurring automation
Start with:
- `scheduled-workflows`

Do this first:
1. define trigger / inputs / process / outputs / delivery / failure
2. make the workflow artifact-first
3. choose the quietest useful notification mode

### Path 4 — You are unsure whether to reuse, combine, extend, or create skills
Start with:
- `skill-orchestrator`

Do this first:
1. break the task down
2. inspect existing skills
3. choose reuse / combine / extend / create explicitly

## Smallest useful adoption sequence

For many real projects, the smallest useful sequence is:

1. `context-manifest`
2. `trust-boundary`
3. one of:
   - `scheduled-workflows`
   - `skill-orchestrator`

Do not adopt all four at once unless the project already needs all four.

## First-week checklist

- [ ] choose one starting skill only
- [ ] test it on one real task
- [ ] document one friction point
- [ ] document one successful pattern
- [ ] only then add the next skill

## What success looks like

You should end the first week with:
- one skill used on one real task
- one reusable pattern learned
- less ambiguity than before

If adoption creates more overhead than clarity, the suite is being introduced too broadly.
