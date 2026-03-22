# Scoped Task Package

## Purpose

Use this template when delegating work to a sub-agent or when building a tightly-scoped context bundle.

## Template

```md
# Scoped Task Package

## Task Goal
- <what the sub-agent must achieve>

## Success Criteria
- <what counts as done>

## Constraints
- <important rules>
- <what not to do>

## Canonical Context
- <required file or excerpt>
- <required file or excerpt>

## Domain Context
- <domain-specific file or excerpt>
- <domain-specific file or excerpt>

## Sensitive Boundaries
- Do not access: <paths or topics>
- Ask before using: <paths or topics>

## Output Requirements
- <format>
- <location>
- <style or schema>

## Uncertainty Handling
- Mark `VERIFY` when ownership or classification is unclear
- Route ambiguous items to `needs-review`

## Notes
- <small amount of extra context only if necessary>
```

## Packaging rules

- include only what the sub-agent needs
- prefer excerpts over full files when possible
- keep unrelated project history out
- keep sensitive paths blocked unless explicitly approved
- if multiple domains are required, include only the relevant slices from each one

## Audit value

A good scoped task package makes failures reviewable later:
- what the sub-agent was asked to do
- what context it actually received
- what constraints were active at the time
