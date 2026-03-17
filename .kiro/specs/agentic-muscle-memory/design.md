# Design Document: Agentic Muscle Memory for Kiro

## Overview

Agentic Muscle Memory is a self-evolving framework that transforms repeating patterns of agent work into permanent, high-quality skills through an Evolution Loop (Execute → Audit → Evolve). This design re-implements the existing Claude Code / OpenCode architecture as a green-field, Kiro-native system that leverages steering files, skills, and hooks rather than custom agent definitions.

The core challenge is mapping a 3-agent model (Generator, Reflector, Curator) onto Kiro's primitives. In Kiro, there are no first-class "agent roles" — instead, behavior is shaped by always-on steering, conditionally-loaded steering, on-demand skills, event-driven hooks, and subagent delegation. The design embraces this by decomposing the agent roles into a combination of steering (behavioral rules), skills (reusable procedures), and hooks (lifecycle automation).

## Architecture

### High-Level System Map

```mermaid
graph TD
    subgraph "Kiro Workspace (.kiro/)"
        subgraph "Steering Layer"
            CONST[".kiro/steering/constitution.md<br/>(always-on)"]
            EVO_STEER[".kiro/steering/evolution-loop.md<br/>(always-on)"]
        end

        subgraph "Skills Layer"
            REFL_SKILL[".kiro/skills/reflector.md<br/>(audit skill)"]
            CUR_SKILL[".kiro/skills/curator.md<br/>(pattern analysis skill)"]
            subgraph "Certified Skills"
                CERT_N["...user-evolved skills..."]
            end
        end

        subgraph "Hooks Layer"
            HOOK_STOP["agent-stop.json<br/>(post-task Evolution Loop)"]
            HOOK_SUBMIT["prompt-submit.json<br/>(context priming)"]
            HOOK_SKILL_EDIT["skill-file-edited.json<br/>(skill validation)"]
        end

        subgraph "Knowledge Base"
            EVOLOG[".kiro/knowledge_base/EVOLUTION_LOG.md"]
            STANDARDS[".kiro/knowledge_base/STANDARDS.md"]
            subgraph "Incubator"
                INC_N["...incubating skills..."]
            end
        end
    end

    USER((User)) -->|prompt| HOOK_SUBMIT
    HOOK_SUBMIT -->|primes context| KIRO_AGENT
    KIRO_AGENT[Kiro Agent<br/>Primary Executor] -->|governed by| CONST
    KIRO_AGENT -->|follows lifecycle| EVO_STEER
    KIRO_AGENT -->|executes task| EXEC[Task Execution]
    EXEC -->|triggers| HOOK_STOP
    HOOK_STOP -->|invokes subagent| AUDIT_SUB[Audit Subagent<br/>loads reflector skill]
    AUDIT_SUB -->|PASS/REJECT| HOOK_STOP
    HOOK_STOP -->|invokes subagent| EVOLVE_SUB[Evolve Subagent<br/>loads curator skill]
    EVOLVE_SUB -->|patterns & recommendations| EVOLOG
    KIRO_AGENT -->|uses| CERT_N
    EVOLVE_SUB -->|incubates| INC_N
```

### Mapping: Claude/OpenCode Agents → Kiro Primitives

| Original Role | Kiro Mapping | Mechanism |
|---|---|---|
| @GENERATOR (The Doer) | Kiro's primary agent + always-on steering | `constitution.md` + `evolution-loop.md` steer default behavior. The agent IS the generator. |
| @REFLECTOR (The Guardian) | On-demand skill + subagent invocation | `reflector.md` skill loaded via `discloseContext`, executed as subagent via hook or inline. |
| @CURATOR (The Librarian) | On-demand skill + subagent invocation | `curator.md` skill loaded via `discloseContext`, executed as subagent via hook or inline. |
| CONSTITUTION.md | Always-on steering file | `.kiro/steering/constitution.md` — loaded into every conversation automatically. |
| EVOLUTION_LOG.md | Knowledge base file (referenced by steering) | `.kiro/knowledge_base/EVOLUTION_LOG.md` — referenced via `#[[file:...]]` from steering. |
| STANDARDS.md | Knowledge base file (referenced by steering) | `.kiro/knowledge_base/STANDARDS.md` — referenced via `#[[file:...]]` from steering. |
| Evolution Loop enforcement | Always-on steering + agentStop hook | Steering defines the rules; hook automates the audit/evolve phases. |


## Components and Interfaces

### Component 1: Constitution Steering File

**Location:** `.kiro/steering/constitution.md`

**Purpose:** The immutable North Star governing all agent behavior. Loaded into every Kiro conversation automatically via always-on steering.

**Steering Frontmatter:**
```yaml
# No frontmatter needed — always-on by default
```

**Responsibilities:**
- Enforce the 9 constitutional principles (Traceability, Idempotency, Security, Simplicity, Artifact Minimalism, Evolution Loop Lifecycle, User Consent, Skill Development, Continuous Evolution)
- Reference the Evolution Log and Standards via `#[[file:../knowledge_base/EVOLUTION_LOG.md]]` and `#[[file:../knowledge_base/STANDARDS.md]]`
- Define the behavioral contract that the primary Kiro agent must follow at all times
- Gate git commits behind user consent
- Mandate the Evolution Loop lifecycle for every task

**Key Adaptation from Claude/OpenCode:**
- In Claude/OpenCode, the Constitution is a standalone document read by the Generator agent. In Kiro, it becomes an always-on steering file, meaning its rules are injected into every agent context automatically — no agent needs to "remember" to read it.

---

### Component 2: Evolution Loop Steering File

**Location:** `.kiro/steering/evolution-loop.md`

**Purpose:** Defines the step-by-step Evolution Loop lifecycle that the Kiro agent must follow for every task. This replaces the Generator agent's "Operational Mandates" section.

**Steering Frontmatter:**
```yaml
# No frontmatter — always-on
```

**Content Structure:**
- Phase definitions: EXECUTE → AUDIT → EVOLVE → PROMPT USER → LOG → COMMIT
- Instructions for invoking the Reflector skill (via `discloseContext` or subagent)
- Instructions for invoking the Curator skill (via `discloseContext` or subagent)
- Failure mode handling (re-audit on CONCERN, iterate on user rejection)
- Secondary deliverables policy
- Speculative work policy
- Agent invocation policy (when to auto-invoke vs. ask user)

**Key Adaptation:**
- In Claude/OpenCode, the Generator agent definition contains both "what to do" (execute tasks) and "how to do it" (the lifecycle). In Kiro, the "what" is inherent to the agent, and the "how" is extracted into this steering file. This separation is cleaner — the lifecycle rules apply regardless of what task is being performed.

---

### Component 3: Reflector Skill

**Location:** `.kiro/skills/reflector.md`

**Purpose:** The audit skill that validates execution against the 5 Pillars of Integrity. Activated on demand via `discloseContext` when the Evolution Loop reaches the AUDIT phase.

**Skill Interface:**
```
Input:
  - Execution context (what was done, files changed, commands run)
  - Proposed artifacts/changes
  - Constitution reference (via steering, already in context)

Output:
  - Overall Status: PASS | CONCERN | REJECT
  - Per-Pillar Status (5 pillars):
    - Traceability: PASS | CONCERN | REJECT
    - Security: PASS | CONCERN | REJECT
    - Simplicity: PASS | CONCERN | REJECT
    - Idempotency: PASS | CONCERN | REJECT
    - Constitution Compliance: PASS | CONCERN | REJECT
  - Findings: specific observations per pillar
  - Remediation: actionable items (if CONCERN or REJECT)
```

**Responsibilities:**
- Audit all 5 pillars — never skip any
- Automatic REJECT on any security concern
- Provide specific, actionable feedback (not vague criticism)
- Act as a blocking gate — task cannot proceed without PASS

**Key Adaptation:**
- In Claude/OpenCode, the Reflector is a separate agent definition with its own `mode: subagent` frontmatter. In Kiro, it becomes a skill file that provides instructions to the agent (or subagent) when loaded. The behavioral contract is the same, but the delivery mechanism is Kiro-native.

---

### Component 4: Curator Skill

**Location:** `.kiro/skills/curator.md`

**Purpose:** The pattern analysis and institutional memory management skill. Activated on demand via `discloseContext` when the Evolution Loop reaches the EVOLVE phase.

**Skill Interface:**
```
Input:
  - Execution logs from current task
  - Reflector audit results (must be PASS)
  - EVOLUTION_LOG.md content (via #[[file:...]] reference)
  - STANDARDS.md content (via #[[file:...]] reference)

Output:
  - Pattern Classification: NEW | REPEATING(2x) | REPEATING(3x+) | VARIANT
  - Skill Recommendation: YES/NO + proposed skill name
  - Promotion Recommendations: list of incubator skills ready for promotion
  - Standards Updates: proposed changes (if any)
  - Evolution Log Entry: structured session record
```

**Analysis Steps (4-step process):**
1. Pattern Detection — search EVOLUTION_LOG for similar tasks, classify pattern
2. Skill Candidacy — evaluate if pattern should become automated skill (2x+ repeats, 50%+ toil reduction)
3. Skill Promotion — review incubator skills for promotion readiness
4. Standards Updates — identify new best practices or framework gaps

**Responsibilities:**
- Never recommend skill creation for one-off tasks (2x minimum)
- Never promote skills without Reflector approval
- Auto-incubate skills in `.kiro/knowledge_base/incubator/` when clear patterns detected
- Keep recommendations brief and actionable

**Key Adaptation:**
- Same as Reflector — transforms from a standalone agent definition to a Kiro skill. The Curator's analysis logic is encoded as skill instructions rather than agent mandates.

---

### Component 5: Hook — Post-Task Evolution Loop (`agentStop`)

**Location:** `.kiro/hooks/evolution-loop-post-task.json`

**Purpose:** Automates the AUDIT → EVOLVE phases after every agent task completion. This is the primary automation mechanism that replaces the Generator's self-invocation of Reflector and Curator.

**Hook Configuration:**
```json
{
  "name": "evolution-loop-post-task",
  "description": "Triggers the Evolution Loop audit and evolution phases after task completion",
  "event": "agentStop",
  "actions": [
    {
      "type": "askAgent",
      "prompt": "The previous task has completed. Execute the AUDIT phase: load the reflector skill and audit the execution against the 5 Pillars of Integrity (Traceability, Security, Simplicity, Idempotency, Constitution Compliance). Then execute the EVOLVE phase: load the curator skill and analyze for patterns, skill candidacy, and promotion opportunities. Update the Evolution Log with the session record. Present findings to the user."
    }
  ]
}
```

**Responsibilities:**
- Fire after every agent task completion
- Trigger the Reflector audit (via subagent or inline skill load)
- Trigger the Curator analysis (after Reflector PASS)
- Update EVOLUTION_LOG.md
- Present summary to user for approval

**Key Adaptation:**
- In Claude/OpenCode, the Generator must "remember" to invoke Reflector and Curator at the end of every task. This is enforced by the agent definition but relies on the agent's compliance. In Kiro, the `agentStop` hook makes this automatic and structural — the Evolution Loop fires whether the agent "remembers" or not. This is a significant reliability improvement.

---

### Component 6: Hook — Context Priming (`promptSubmit`)

**Location:** `.kiro/hooks/evolution-loop-context-prime.json`

**Purpose:** Primes the agent context at the start of each user prompt by reminding it of the Evolution Loop lifecycle and available certified skills.

**Hook Configuration:**
```json
{
  "name": "evolution-loop-context-prime",
  "description": "Primes agent context with Evolution Loop awareness on each prompt",
  "event": "promptSubmit",
  "actions": [
    {
      "type": "askAgent",
      "prompt": "Before executing this task, check .kiro/skills/ for any certified skills relevant to this request. Prioritize using existing skills over manual operations. Remember: this task must complete the full Evolution Loop (Execute → Audit → Evolve → Log)."
    }
  ]
}
```

**Responsibilities:**
- Remind agent of skill-first approach
- Ensure Evolution Loop awareness at task start
- Lightweight — should not add significant latency

---

### Component 7: Hook — Skill File Validation (`fileCreated` / `fileEdited`)

**Location:** `.kiro/hooks/skill-validation.json`

**Purpose:** Validates skill files when they are created or edited in the skills directory, ensuring compliance with the skill template and naming conventions.

**Hook Configuration:**
```json
{
  "name": "skill-validation",
  "description": "Validates skill files against template and naming conventions",
  "event": "fileCreated",
  "condition": {
    "fileMatch": ".kiro/skills/**/*.md"
  },
  "actions": [
    {
      "type": "askAgent",
      "prompt": "A skill file was just created or modified. Validate it against the skill template in .kiro/knowledge_base/SKILL_TEMPLATE.md: check YAML frontmatter (name, description required), naming conventions (lowercase, hyphens only), and Evolution Loop compliance documentation. Report any issues."
    }
  ]
}
```


## Data Models

### Model 1: Evolution Log Entry

The Evolution Log is the institutional memory of the system. Each session produces a structured entry appended to `.kiro/knowledge_base/EVOLUTION_LOG.md`.

```
EvolutionLogEntry:
  date: ISO 8601 timestamp
  task_summary: string (1-2 sentence description of user request)
  execution_path:
    phases_completed: list of [EXECUTE, AUDIT, EVOLVE, LOG, COMMIT]
    skills_used: list of skill names invoked during execution
    subagents_invoked: list of [reflector, curator]
  reflector_audit:
    overall_status: PASS | CONCERN | REJECT
    pillar_results:
      traceability: PASS | CONCERN | REJECT
      security: PASS | CONCERN | REJECT
      simplicity: PASS | CONCERN | REJECT
      idempotency: PASS | CONCERN | REJECT
      constitution_compliance: PASS | CONCERN | REJECT
    findings: list of strings
    remediation_actions: list of strings (if any)
  curator_analysis:
    pattern_classification: NEW | REPEATING(2x) | REPEATING(3x+) | VARIANT
    skill_recommendation: YES | NO
    recommended_skill_name: string (if YES)
    promotions: list of skill names promoted
    standards_updates: list of proposed changes
  decisions_and_rationales: list of strings
  artifacts_created: list of file paths
  git_commit: string (commit hash, if committed) | null
```

**Validation Rules:**
- `date` is required and must be valid ISO 8601
- `task_summary` is required and non-empty
- `reflector_audit.overall_status` must be present
- If `overall_status` is REJECT, `remediation_actions` must be non-empty
- `pattern_classification` must be one of the 4 valid values
- `skill_recommendation` of YES requires non-empty `recommended_skill_name`

---

### Model 2: Skill Definition (Kiro-Native)

Skills live in `.kiro/skills/<skill-name>.md` (certified) or `.kiro/knowledge_base/incubator/<skill-name>.md` (incubating).

```
SkillDefinition:
  frontmatter:
    name: string (lowercase alphanumeric + hyphens, no leading/trailing hyphens)
    description: string (1-1024 characters)
  content:
    purpose: string
    when_to_use: string
    how_it_works: string
    prerequisites: list of strings
    input_parameters: list of SkillParameter
    process: string (step-by-step)
    output: string
    example_usage: string
    framework_compliance:
      traceability: boolean
      security: boolean
      simplicity: boolean
      idempotency: boolean
      artifact_minimalism: boolean
```

```
SkillParameter:
  name: string
  type: string
  required: boolean
  description: string
```

**Validation Rules:**
- `name` must match regex: `^[a-z0-9]+(-[a-z0-9]+)*$`
- `description` length must be 1-1024 characters
- All 5 `framework_compliance` fields must be `true` for certified skills
- Incubating skills may have `false` compliance fields (work in progress)

---

### Model 3: Skill Lifecycle State

Tracks the promotion state of each skill through the lifecycle funnel.

```
SkillLifecycleState:
  skill_name: string
  current_stage: INCUBATOR | CANDIDATE | IMPLEMENTATION | REVIEW | CERTIFIED
  stage_history:
    - stage: string
      entered_at: ISO 8601 timestamp
      reason: string
  promotion_criteria:
    adoption_demonstrated: boolean
    reflector_audit_passed: boolean
    feedback_positive: boolean
    operational_value_demonstrated: boolean
    maintenance_owner_identified: boolean
    zero_blocking_issues: boolean
  pattern_origin:
    first_seen: ISO 8601 timestamp
    occurrence_count: integer (minimum 2 for candidacy)
    related_log_entries: list of dates referencing EVOLUTION_LOG entries
```

**Validation Rules:**
- `occurrence_count` must be >= 2 for any skill to enter CANDIDATE stage
- All 6 `promotion_criteria` must be `true` to advance to CERTIFIED
- `current_stage` transitions must follow the funnel order (no skipping stages)

---

### Model 4: Hook Configuration

Hooks are JSON files in `.kiro/hooks/` that automate Evolution Loop phases.

```
HookConfig:
  name: string
  description: string
  event: agentStop | promptSubmit | fileCreated | fileEdited | fileDeleted |
         userTriggered | preToolUse | postToolUse | preTaskExecution | postTaskExecution
  condition: (optional)
    fileMatch: glob pattern string
  actions: list of HookAction

HookAction:
  type: askAgent | runCommand
  prompt: string (if askAgent)
  command: string (if runCommand)
```

**Validation Rules:**
- `name` is required and unique across all hooks
- `event` must be a valid Kiro hook event
- At least one action is required
- `askAgent` actions require non-empty `prompt`
- `runCommand` actions require non-empty `command`

## Sequence Diagrams

### Evolution Loop: Complete Task Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant K as Kiro Agent
    participant CS as Constitution Steering
    participant ELS as Evolution Loop Steering
    participant RS as Reflector Skill
    participant CUS as Curator Skill
    participant EL as Evolution Log
    participant SK as Skills Directory

    U->>K: Submit task prompt
    Note over K: promptSubmit hook fires
    K->>SK: Check for relevant certified skills
    K->>CS: Load constitutional rules (always-on)
    K->>ELS: Load lifecycle rules (always-on)
    
    rect rgb(230, 245, 255)
        Note over K: EXECUTE Phase
        K->>K: Execute task (using skills if available)
        K->>K: Document execution artifacts
    end

    Note over K: agentStop hook fires
    
    rect rgb(255, 245, 230)
        Note over K,RS: AUDIT Phase
        K->>RS: Load reflector skill (discloseContext)
        RS->>RS: Audit 5 Pillars
        RS-->>K: PASS / CONCERN / REJECT
        alt CONCERN or REJECT
            K->>K: Remediate issues
            K->>RS: Re-audit
            RS-->>K: PASS
        end
    end

    rect rgb(230, 255, 230)
        Note over K,CUS: EVOLVE Phase
        K->>CUS: Load curator skill (discloseContext)
        CUS->>EL: Search for similar patterns
        CUS->>CUS: Classify pattern (NEW/REPEATING/VARIANT)
        alt REPEATING(2x+)
            CUS->>SK: Incubate new skill
        end
        CUS-->>K: Recommendations
    end

    rect rgb(255, 230, 255)
        Note over K,U: USER APPROVAL Phase
        K->>U: Present summary + findings
        U-->>K: Approve / Reject / Iterate
    end

    K->>EL: Append session record (LOG Phase)
    
    opt User approved commit
        K->>K: Git commit (COMMIT Phase)
    end
```

### Skill Lifecycle: Discovery to Certification

```mermaid
sequenceDiagram
    participant K as Kiro Agent
    participant CUS as Curator Skill
    participant EL as Evolution Log
    participant INC as Incubator
    participant RS as Reflector Skill
    participant SK as Certified Skills
    participant U as User

    Note over K,EL: 0. DISCOVERY
    K->>CUS: Post-task analysis
    CUS->>EL: Search for patterns
    CUS->>CUS: Pattern detected (2x+ occurrences)

    Note over CUS,INC: 1. INCUBATION
    CUS->>INC: Create skill draft in incubator/
    Note over INC: Skill not yet discoverable by agent

    Note over RS,INC: 2. REFINEMENT
    RS->>INC: Audit against Constitution + Standards
    RS-->>CUS: Feedback (PASS / NEEDS_WORK)
    alt NEEDS_WORK
        CUS->>INC: Revise skill
        RS->>INC: Re-audit
    end

    Note over CUS,SK: 3. CERTIFICATION & PROMOTION
    CUS->>CUS: Check all 6 promotion criteria
    CUS->>U: Recommend promotion
    U-->>CUS: Approve
    CUS->>SK: Move skill to .kiro/skills/
    Note over SK: Skill now discoverable and certified

    Note over SK: 4. MAINTENANCE
    Note over SK: Bug report or new requirement triggers<br/>update in place or return to incubator
```


## File Structure

The complete Kiro-native file layout for Agentic Muscle Memory:

```
.kiro/
├── steering/
│   ├── constitution.md              # Always-on: 9 constitutional principles
│   └── evolution-loop.md            # Always-on: Evolution Loop lifecycle rules
├── skills/
│   ├── reflector.md                 # Audit skill (5 Pillars of Integrity)
│   ├── curator.md                   # Pattern analysis & skill lifecycle skill
│   └── <certified-skill-name>.md    # User-evolved certified skills
├── hooks/
│   ├── evolution-loop-post-task.json    # agentStop: triggers AUDIT → EVOLVE
│   ├── evolution-loop-context-prime.json # promptSubmit: primes skill awareness
│   └── skill-validation.json            # fileCreated: validates new skills
└── knowledge_base/
    ├── EVOLUTION_LOG.md             # Institutional memory (append-only)
    ├── STANDARDS.md                 # Technical benchmarks & best practices
    ├── SKILL_TEMPLATE.md            # Template for new skill creation
    ├── SKILL_LIFECYCLE.md           # Lifecycle stage definitions
    └── incubator/
        └── <incubating-skill>.md    # Skills in development (not discoverable)
```

### Key Design Decisions

| Decision | Rationale |
|---|---|
| Constitution as always-on steering (not a skill) | Constitutional rules must govern ALL behavior, not just when explicitly loaded. Always-on steering ensures this structurally. |
| Reflector/Curator as skills (not steering) | These are invoked on-demand during specific lifecycle phases, not needed in every context. Skills are the right primitive for "load when needed." |
| `agentStop` hook for Evolution Loop | Makes the audit/evolve cycle structural rather than relying on agent compliance. The hook fires automatically — the agent can't "forget" to audit. |
| `promptSubmit` hook for context priming | Lightweight reminder at task start to check for existing skills. Prevents the agent from reinventing solutions that already exist as certified skills. |
| Incubator inside knowledge_base (not skills) | Incubating skills should NOT be discoverable by the agent. Placing them outside `.kiro/skills/` ensures they don't appear in skill discovery until promoted. |
| Single Evolution Log file (append-only) | Matches the Artifact Minimalism principle. One file, one source of truth. Pattern detection searches this file. |
| Flat skill structure | No nested directories for certified skills. Each skill is a single `.md` file in `.kiro/skills/`. Keeps discovery simple and predictable. |

## Error Handling

### Error Scenario 1: Reflector Audit Returns REJECT

**Condition:** The Reflector skill audits the execution and returns REJECT status (typically due to a security concern).
**Response:** The `agentStop` hook's askAgent prompt instructs the agent to remediate the specific issues identified in the Reflector's findings, then re-invoke the Reflector for a second audit.
**Recovery:** If remediation succeeds, the loop continues to the EVOLVE phase. If remediation fails after 2 attempts, the agent presents the situation to the user with the specific blocking issues and asks for guidance.

### Error Scenario 2: Reflector Audit Returns CONCERN

**Condition:** The Reflector identifies non-blocking concerns (e.g., simplicity could be improved, but no security risk).
**Response:** The agent addresses the concerns if feasible, or documents them as known trade-offs in the Evolution Log entry.
**Recovery:** The loop continues to the EVOLVE phase. Concerns are logged for future pattern detection by the Curator.

### Error Scenario 3: User Rejects Proposed Changes

**Condition:** The user reviews the execution summary and rejects the proposed changes or commit.
**Response:** The agent iterates on the task based on user feedback, then re-runs the AUDIT phase.
**Recovery:** The Evolution Log still records the session (including the rejection and iteration), preserving institutional memory even for failed attempts.

### Error Scenario 4: Curator Detects False Pattern

**Condition:** The Curator classifies a task as REPEATING but the similarity is superficial (different underlying intent).
**Response:** The user can override the Curator's recommendation during the approval phase. The skill is not incubated.
**Recovery:** The Evolution Log records the Curator's recommendation AND the user's override, so future pattern detection can learn from the correction.

### Error Scenario 5: Hook Fails to Fire

**Condition:** The `agentStop` hook fails to trigger (e.g., agent crashes, hook misconfiguration).
**Response:** The always-on `evolution-loop.md` steering file contains a self-check instruction: "Before declaring any task complete, verify that the AUDIT and EVOLVE phases have been executed."
**Recovery:** This provides a defense-in-depth approach — the steering file acts as a fallback reminder even if the hook automation fails. The agent can manually invoke the Reflector and Curator skills.

### Error Scenario 6: Skill Promotion Criteria Not Met

**Condition:** The Curator recommends promotion but one or more of the 6 promotion criteria are not satisfied.
**Response:** The skill remains in the incubator. The Curator documents which criteria are unmet in the Evolution Log.
**Recovery:** The skill is re-evaluated on subsequent Evolution Loop cycles. Criteria are checked again each time the related pattern appears.

## Testing Strategy

### Unit Testing Approach

- Validate each steering file loads correctly and contains required sections
- Validate each hook JSON file parses correctly and references valid events
- Validate skill files conform to the SKILL_TEMPLATE structure
- Test Evolution Log entry format against the data model schema
- Test skill naming convention regex against valid and invalid names

### Property-Based Testing Approach

**Property Test Library:** fast-check (if TypeScript tooling is available) or manual property assertions in steering

Key properties to verify:
- **Evolution Loop Completeness:** For any task execution, all 6 phases (EXECUTE, AUDIT, EVOLVE, PROMPT USER, LOG, COMMIT) are recorded in the Evolution Log
- **Audit Gating:** No task reaches EVOLVE phase without a Reflector PASS status
- **Pattern Monotonicity:** A pattern's occurrence count in the Evolution Log never decreases
- **Skill Promotion Ordering:** A skill's lifecycle stage never skips a stage in the funnel (INCUBATOR → CANDIDATE → IMPLEMENTATION → REVIEW → CERTIFIED)
- **Security Rejection:** Any Reflector audit with a Security pillar status of CONCERN or REJECT results in an overall REJECT

### Integration Testing Approach

- End-to-end test: Submit a task, verify the `agentStop` hook fires, verify Reflector and Curator skills are invoked, verify Evolution Log is updated
- Skill lifecycle test: Create a pattern (2 similar tasks), verify Curator recommends skill creation, verify incubation, verify promotion flow
- Hook chain test: Verify `promptSubmit` → task execution → `agentStop` fires in correct order
- Steering conflict test: Verify that always-on steering (constitution) takes precedence over skill instructions if they conflict

## Performance Considerations

- The `promptSubmit` hook should be lightweight — it only reminds the agent to check for skills, not load all skills into context
- The `agentStop` hook invokes two subagent calls (Reflector + Curator) sequentially. This adds latency to task completion but is acceptable because it runs after the primary task is done
- The Evolution Log is append-only and will grow over time. Pattern detection (Curator) searches this file, so very large logs may need periodic summarization or archival. Consider a `# Summary` section at the top that the Curator maintains
- Certified skills in `.kiro/skills/` are only loaded on demand via `discloseContext`, so having many skills does not impact baseline performance

## Security Considerations

- The Constitution steering file enforces: never log or commit credentials, secrets, or PII
- The Reflector skill has an automatic REJECT rule for any security concern — this is non-negotiable
- Skill files in the incubator have not been audited and must never be auto-loaded into agent context
- Hook configurations are JSON files that could be tampered with — the Constitution steering should instruct the agent to verify hook integrity if hooks produce unexpected behavior
- The Evolution Log may contain sensitive task descriptions — it should be included in `.gitignore` if the repository is public, or access-controlled if private
- Skill promotion requires Reflector re-audit, ensuring no security regressions are introduced during the incubation period

## Dependencies

| Dependency | Type | Purpose |
|---|---|---|
| Kiro Steering Files | Platform Feature | Always-on behavioral governance (constitution, evolution loop) |
| Kiro Skills | Platform Feature | On-demand skill loading for Reflector and Curator roles |
| Kiro Hooks | Platform Feature | Event-driven automation of Evolution Loop phases |
| Kiro Subagents (`invokeSubAgent`) | Platform Feature | Delegation of audit and pattern analysis to isolated subagent contexts |
| `discloseContext` tool | Platform Feature | Loading skills into agent context on demand |
| `#[[file:...]]` references | Platform Feature | Cross-referencing knowledge base files from steering files |
| Git | External Tool | Version control for commits gated behind user consent |

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Evolution Loop Completeness

*For any* completed task, the Evolution Log must contain an entry for that task with all required fields: date, task summary, execution path (with all 6 phases recorded), reflector audit results (including overall status), curator analysis (including pattern classification), decisions and rationales, and artifacts created.

**Validates: Requirements 5.4, 8.1, 8.2, 8.5**

### Property 2: Audit Gate

*For any* task that has entered the EVOLVE phase, the Reflector audit for that task must have returned an overall status of PASS. No task may proceed to pattern analysis without passing the integrity audit.

**Validates: Requirements 3.6, 5.3**

### Property 3: Security Veto

*For any* Reflector audit result, if the Security pillar status is CONCERN or REJECT, then the overall audit status must be REJECT. Security concerns always override all other pillar results.

**Validates: Requirements 3.3, 14.2**

### Property 4: Skill Candidacy Threshold

*For any* skill recommended for creation by the Curator, the pattern origin occurrence count must be 2 or greater. One-off tasks must be classified as NEW with no skill recommendation.

**Validates: Requirements 4.7, 10.3**

### Property 5: Promotion Completeness

*For any* skill with current lifecycle stage of CERTIFIED, all 6 promotion criteria (adoption demonstrated, reflector audit passed, feedback positive, operational value demonstrated, maintenance owner identified, zero blocking issues) must be true, and all 5 framework compliance fields (traceability, security, simplicity, idempotency, artifact minimalism) in the skill file must be true.

**Validates: Requirements 9.5, 10.4**

### Property 6: Lifecycle Ordering

*For any* skill, its stage history must be a valid subsequence of [INCUBATOR, CANDIDATE, IMPLEMENTATION, REVIEW, CERTIFIED]. No skill may skip stages in the promotion funnel.

**Validates: Requirements 10.5**

### Property 7: Incubator Isolation

*For any* skill with current lifecycle stage in {INCUBATOR, CANDIDATE, IMPLEMENTATION}, the skill file must reside in `.kiro/knowledge_base/incubator/` and must not be present in or discoverable via the `.kiro/skills/` directory.

**Validates: Requirements 10.6, 14.3**

### Property 8: Reflector Output Completeness

*For any* Reflector audit execution, the output must contain: an overall status (PASS, CONCERN, or REJECT), a per-pillar status for all 5 pillars (Traceability, Security, Simplicity, Idempotency, Constitution Compliance), specific findings, and remediation actions (non-empty when overall status is REJECT).

**Validates: Requirements 3.1, 3.2, 8.3**

### Property 9: Curator Output Validity

*For any* Curator analysis execution, the output must contain a pattern classification that is one of {NEW, REPEATING(2x), REPEATING(3x+), VARIANT}, a skill recommendation (YES or NO), and if YES, a non-empty recommended skill name.

**Validates: Requirements 4.1, 4.6, 8.4**

### Property 10: Skill File Validation

*For any* skill file (certified or incubating), the YAML frontmatter must contain a `name` field matching the regex `^[a-z0-9]+(-[a-z0-9]+)*$` and a `description` field of 1 to 1024 characters. The file must contain all required sections: purpose, when to use, how it works, prerequisites, input parameters, process, output, example usage, and framework compliance.

**Validates: Requirements 7.2, 7.3, 9.3, 9.4**

### Property 11: Evolution Log Append-Only

*For any* sequence of Evolution Log operations, existing entries must never be modified or deleted. New entries are only appended to the end of the file.

**Validates: Requirements 8.6**

### Property 12: Hook Configuration Validity

*For any* hook configuration JSON file in `.kiro/hooks/`, the file must parse as valid JSON, contain a valid Kiro hook event type, and include at least one action with a non-empty prompt (for askAgent) or command (for runCommand).

**Validates: Requirements 15.4**

### Property 13: Decision Traceability

*For any* user rejection of proposed changes or user override of a Curator recommendation, the Evolution Log entry must record both the original recommendation and the user's decision.

**Validates: Requirements 13.2, 13.3**

### Property 14: Skill Promotion Re-Audit

*For any* skill transitioning to CERTIFIED stage, the Reflector must have performed a re-audit of the skill and returned PASS, ensuring no security regressions were introduced during incubation.

**Validates: Requirements 14.4**
