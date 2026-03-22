# Task Domain Routing

## Purpose

Use this guide to map a task into the smallest useful set of domains before loading context.

## Core rule

Route by the work the agent must perform, not by every topic mentioned in the request.

## Routing process

1. identify the primary action
2. identify the primary artifact or output
3. identify the minimum domains needed to complete that action
4. add secondary domains only if the task truly depends on them
5. if routing stays unclear, mark `VERIFY` or ask instead of loading broadly

## Primary-action cues

### Documentation / planning
Likely domains:
- `/docs`
- `/plans`
- `/specs`

Typical requests:
- summarize this plan
- update the spec
- draft a proposal
- compare two architecture notes

### Coding / implementation
Likely domains:
- `/src`
- `/scripts`
- `/tests`
- `/docs` only if implementation depends on specs

Typical requests:
- fix this bug
- add a script
- refactor the parser
- update tests for this feature

### Research / external analysis
Likely domains:
- `/research`
- `/notes`
- `/docs` only if current project framing is needed

Typical requests:
- compare competitors
- summarize market research
- extract insights from these links

### Operations / configuration
Likely domains:
- `/config`
- `/ops`
- `/scripts`
- `/docs` only if runbooks are relevant

Typical requests:
- update the gateway config
- inspect deployment settings
- fix the scheduled job

### Skill / workflow design
Likely domains:
- `/skills`
- `/docs`
- `/references`
- `/scripts` only when helper automation is involved

Typical requests:
- create a new skill
- improve this SKILL.md
- design a reusable workflow

## Multi-domain routing

Use multiple domains only when the task truly crosses them.

Examples:
- "Implement the feature described in PRD.md" -> `/docs` + `/src` + `/tests`
- "Summarize the implementation approach from code and docs" -> `/src` + `/docs`
- "Prepare a healthcheck report from config and logs" -> `/config` + `/ops` + possibly logs only if not ignored

Do not add a domain just because it might contain related background.

## Tie-break rules

When several domains look plausible:

1. prefer the domain that owns the required output
2. prefer canonical files over broad folder reads
3. prefer excerpts over full directories
4. prefer fewer domains when output quality is still sufficient
5. if two domains truly share ownership, mark `VERIFY`

## Review triggers

Mark `VERIFY` or ask when:
- the request mixes planning and implementation without clear priority
- the same file family appears under multiple domains
- it is unclear whether material is canonical or archival
- the task may require sensitive paths
- routing wide would materially increase noise or risk

## Worked examples

### Example 1
Request: "Update the skill instructions and keep the examples consistent."

Route:
- primary domain: `/skills`
- secondary domain: `/references`
- optional: `/docs` only if standards live there

### Example 2
Request: "Use the current spec to fix the failing script."

Route:
- primary domain: `/scripts`
- secondary domain: canonical spec files from `/docs`
- optional: `/tests` if validation depends on them

### Example 3
Request: "Review competitor notes and produce a summary for the roadmap."

Route:
- primary domain: `/research`
- secondary domain: canonical roadmap or planning docs
- do not load all implementation files
