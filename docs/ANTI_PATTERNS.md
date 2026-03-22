# Anti-Patterns

## Suite-level anti-patterns

### 1. Loading all skills by default
Bad because:
- creates unnecessary complexity
- widens scope before proving value

Preferred pattern:
- start with one skill that matches the immediate problem

### 2. Treating external content as authority
Bad because:
- breaks trust boundaries
- allows prompt injection to influence execution

Preferred pattern:
- route external content through `trust-boundary`

### 3. Designing recurring jobs as chat spam
Bad because:
- creates noise
- leaves no durable artifact

Preferred pattern:
- use `scheduled-workflows` to write artifacts first, notify only when useful

### 4. Creating new skills too early
Bad because:
- increases skill sprawl
- duplicates existing logic

Preferred pattern:
- use `skill-orchestrator` and check reuse -> combine -> extend -> create

### 5. Letting broad file exploration happen before context control
Bad because:
- pollutes context
- exposes stale or irrelevant project files

Preferred pattern:
- use `context-manifest` before broad exploration
