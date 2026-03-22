# ROADMAP

## Project direction

OpenClaw Governance Skill Suite aims to make OpenClaw projects more governable, safer, and easier to automate over time.

The suite is organized around four layers:
- context governance
- trust boundaries
- recurring workflow design
- skill orchestration

---

## v0.1.0 — Initial public release

### Status
Released as the first public draft suite.

### Focus
- establish clear scope boundaries
- publish the first four reusable skills
- provide references for real-world trial use
- validate structure and keep the suite GitHub-ready

### Included skills
- `context-manifest`
- `trust-boundary`
- `scheduled-workflows`
- `skill-orchestrator`

---

## v0.2.0 — Practical trial expansion

### Goal
Move from validated draft skills toward stronger real-world trial use.

### Priorities
- add more real project examples for each skill
- add trial checklists and common misuses
- improve repository-level guidance for first-time adoption
- refine references based on real usage friction

### Expected outcomes
- clearer onboarding for new users
- more concrete usage patterns
- fewer ambiguities during first deployment

---

## v0.3.0 — Cross-skill integration

### Goal
Strengthen the handoff logic and shared conventions between skills.

### Priorities
- add cross-skill playbooks
- clarify handoff patterns between context, trust, workflow, and orchestration layers
- standardize conventions such as `VERIFY`, `needs-review`, artifact states, and fallback reporting
- improve how skills cooperate in multi-step tasks

### Expected outcomes
- stronger system behavior across multiple skills
- clearer routing for complex tasks
- less duplication of governance logic

---

## v0.4.0 — Operational maturity

### Goal
Move from a methodology repository toward a more operational toolkit.

### Priorities
- add helper templates and starter patterns
- explore optional helper scripts such as linting or scaffolding tools
- improve release discipline and packaging paths
- make the suite easier to reuse across multiple OpenClaw projects

### Expected outcomes
- better repeatability
- easier adoption in real projects
- stronger long-term maintainability

---

## Near-term practical plan

1. publish `v0.1.0`
2. run the suite on at least one real OpenClaw project
3. capture real examples, friction points, and edge cases
4. use those learnings to shape `v0.2.0`

---

## Skill-specific evolution

### `context-manifest`
Short term:
- more `MANIFEST.md` examples
- more task-to-domain routing examples
- stronger trial guidance

Longer term:
- stronger integration with workflow artifacts
- optional lint or helper tooling

### `trust-boundary`
Short term:
- more real input examples
- more review-routing examples
- more practical authorization edge cases

Longer term:
- stronger integration playbooks with other skills
- optional helper templates for evidence handling

### `scheduled-workflows`
Short term:
- more OpenClaw-specific recurring workflow examples
- more cron-oriented job design guidance
- more delivery and degradation examples

Longer term:
- stronger pipeline patterns across multiple workflows
- starter templates for recurring automation

### `skill-orchestrator`
Short term:
- more real stack examples
- more extend-vs-create cases
- more fallback routing patterns

Longer term:
- stronger cross-skill routing playbooks
- optional helper templates for orchestration planning

---

## Guiding principle

Do not expand the suite only by theory.

Prefer this loop:
1. publish
2. try on real tasks
3. observe friction
4. refine the smallest useful layer
5. release again
