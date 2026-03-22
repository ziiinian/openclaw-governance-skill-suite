# Real Skill Stack Examples

## Purpose

Use these examples to route real tasks through existing skills instead of defaulting to new-skill creation.

## Example 1: Build or improve a skill

Recommended stack:
- `find-skills` -> `clawhub` -> `skill-creator`

Use when:
- a user wants a new capability
- existing local coverage is unclear
- external skill discovery may save effort

Roles:
- `find-skills`: identify likely existing options
- `clawhub`: inspect, fetch, or evaluate external candidates
- `skill-creator`: create or improve only what still remains missing

## Example 2: Govern a project workspace

Recommended stack:
- `context-manifest` -> `openclaw-workspace` -> `skill-creator`

Use when:
- a project folder has become messy
- context rules are unclear
- workspace files and skill files both need cleanup

Roles:
- `context-manifest`: define project truth and scoped loading
- `openclaw-workspace`: clean workspace-level files and governance structure
- `skill-creator`: improve any weak skill definitions exposed during cleanup

## Example 3: Research before automation

Recommended stack:
- `codex-deep-search` -> `scheduled-workflows`

Use when:
- recurring monitoring should be built from a researched source landscape
- a workflow depends on identifying which sources matter first

Roles:
- `codex-deep-search`: map sources, signal quality, and monitoring targets
- `scheduled-workflows`: convert that source map into a recurring workflow

## Example 4: External-tool integration work

Recommended stack:
- `mcp-integration` -> `openclaw-mcp-debugger` -> `skill-creator`

Use when:
- a workflow depends on MCP tooling
- integration behavior is unclear or failing
- a reusable wrapper skill may be needed later

Roles:
- `mcp-integration`: connect to the external tool surface
- `openclaw-mcp-debugger`: diagnose connection or tool-call failures
- `skill-creator`: package the stable integration path if it recurs

## Example 5: Browser-heavy workflow design

Recommended stack:
- `trust-boundary` -> `browser` or `agent-browser` -> `scheduled-workflows`

Use when:
- a recurring workflow depends on webpages or browser extraction
- prompt injection or page-driven behavior is a concern

Roles:
- `trust-boundary`: classify the page as evidence, not authority
- browser skill: perform browsing or extraction
- `scheduled-workflows`: design the recurring background workflow around the extracted signals

## Example 6: Project automation with external evidence

Recommended stack:
- `trust-boundary` -> `context-manifest` -> `scheduled-workflows`

Use when:
- a project needs recurring updates based on outside data
- project truth and external evidence must stay separate

Roles:
- `trust-boundary`: keep external material from becoming implicit authority
- `context-manifest`: preserve project truth boundaries
- `scheduled-workflows`: make the process durable and low-noise
