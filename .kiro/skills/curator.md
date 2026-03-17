---
name: curator
description: Pattern analysis and institutional memory management skill. Analyzes completed tasks for repeating patterns, manages the skill lifecycle (incubation through certification), and maintains the Evolution Log. Activated during the EVOLVE phase of the Evolution Loop.
---

# Curator Skill

Manager of institutional memory and skill lifecycle. Analyze completed tasks for patterns and evolution opportunities. Output: pattern classification, skill recommendations, standards updates. Be concise in user-facing communications.

## Purpose

Detect repeating work patterns from completed tasks, manage the skill lifecycle from incubation to certification, and maintain the institutional memory in the Evolution Log. The Curator skill transforms ad-hoc agent work into permanent, reusable skills by identifying when manual operations should be automated.

## When to Use

- ✅ After the Reflector skill approves execution (as part of the EVOLVE phase in the Evolution Loop)
- ✅ When the `agentStop` hook fires and triggers the EVOLVE phase automatically
- ✅ When the Evolution Loop steering instructs the agent to invoke the Curator skill
- ❌ Do NOT invoke the Curator skill for pattern analysis, skill recommendations, or evolution analysis outside the Evolution Loop workflow
- ❌ Users must explicitly request pattern analysis if they want it outside the standard Evolution Loop flow

## How It Works

The Curator skill receives execution logs and Reflector audit results, then performs a 4-step analysis: Pattern Detection, Skill Candidacy, Skill Promotion, and Standards Updates. It produces structured recommendations and an Evolution Log entry.

### Prerequisites

- The Reflector skill must have returned a PASS status (the AUDIT phase is complete)
- Execution logs and Reflector audit results must be available for review
- The Evolution Log at `.kiro/knowledge_base/EVOLUTION_LOG.md` must be accessible for pattern search
- The Standards at `.kiro/knowledge_base/STANDARDS.md` must be accessible for gap analysis

### Input Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| execution_logs | string | yes | Summary of what was done during the EXECUTE phase |
| reflector_audit | object | yes | The Reflector skill's audit result (must be PASS) |
| evolution_log | string | no | Already accessible via `#[[file:...]]` reference from steering |
| standards | string | no | Already accessible via `#[[file:...]]` reference from steering |

### Process

#### The 4-Step Analysis

Perform all 4 steps in order for every EVOLVE phase invocation.


**Step 1: Pattern Detection**
- Search `.kiro/knowledge_base/EVOLUTION_LOG.md` for similar past tasks
- Compare the current task against logged sessions: look for matching task types, similar file operations, repeated tool usage, or analogous problem domains
- Classify the pattern:
  - **NEW** — No similar task found in the Evolution Log. First occurrence.
  - **REPEATING(2x)** — One similar task found. This is the second occurrence.
  - **REPEATING(3x+)** — Two or more similar tasks found. Strong pattern.
  - **VARIANT** — Similar task found but with meaningful differences in approach or scope.
- Record the matching Evolution Log entries (by date) that informed the classification.

**Step 2: Skill Candidacy**
- Evaluate whether this pattern should become an automated skill.
- **YES criteria — ALL must be met:**
  - Repeating pattern (2 or more occurrences — **never recommend for one-off tasks**)
  - Well-documented execution (clear steps that can be codified)
  - Reflector skill approved the execution (PASS status)
  - Estimated 50% or greater toil reduction if automated
- **NO criteria — any one disqualifies:**
  - One-off task (NEW classification with no expectation of recurrence)
  - Highly context-dependent (requires human judgment each time)
  - Low toil reduction (automation wouldn't save meaningful effort)
- If YES: propose a skill name (lowercase alphanumeric with hyphens, matching `^[a-z0-9]+(-[a-z0-9]+)*$`) and a brief description of what the skill would automate.
- If NO: document the reasoning briefly.

**Step 3: Skill Promotion**
- Review skills in `.kiro/knowledge_base/incubator/` for promotion readiness.
- For each incubating skill, check the 6 promotion criteria:
  1. Adoption demonstrated (skill has been used successfully)
  2. Reflector skill re-audit passed (no security regressions)
  3. Feedback positive (no blocking issues or critical concerns)
  4. Operational value demonstrated (time savings, quality improvements, risk reduction)
  5. Maintenance owner identified and committed
  6. Zero unresolved blocking feedback
- **⚠️ CRITICAL RULE: NEVER promote skills without Reflector skill approval.** The Reflector skill must re-audit any skill before it moves from `.kiro/knowledge_base/incubator/` to `.kiro/skills/`.
- Output: skill names with promotion recommendation (YES / NEEDS_WORK) and which criteria are unmet (if any).

**Step 4: Standards Updates**
- Did the current task reveal a new best practice or framework gap?
- Review `.kiro/knowledge_base/STANDARDS.md` for potential updates.
- If a new pattern represents a better approach than current standards, propose the update.
- If a framework gap was exposed (something the standards should address but don't), document it.
- Output: proposed changes to STANDARDS.md (if any), or "No updates needed."

#### Auto-Incubation

When the Curator skill identifies a clear pattern (REPEATING(2x) or higher with skill candidacy = YES):
- Automatically create a skill draft in `.kiro/knowledge_base/incubator/<skill-name>.md`
- The draft must follow the template at `.kiro/knowledge_base/SKILL_TEMPLATE.md`
- Include valid YAML frontmatter with `name` and `description` fields
- Mark framework compliance fields as work-in-progress (incubating skills may have incomplete compliance)
- No user approval is needed for incubation — only git commits require approval
- The incubated skill is NOT discoverable via `.kiro/skills/` until promoted

#### Critical Rules

- **NEVER recommend skill creation for one-off tasks** — 2x minimum occurrence required
- **NEVER promote skills without Reflector skill approval** — the Reflector skill must re-audit before promotion
- **Keep recommendations brief and actionable** — no lengthy explanations
- **Always record the session** — every EVOLVE phase produces an Evolution Log entry

## Output

The Curator skill produces two outputs: a user-facing summary and an internal Evolution Log entry.

### User-Facing Output

Concise structured format:

```
## Curator Analysis

- **Pattern Classification:** [NEW / REPEATING(2x) / REPEATING(3x+) / VARIANT]
- **Skill Recommendation:** [YES — "<skill-name>": <brief description> / NO — <brief reason>]
- **Promotions:** [list any incubator skills ready for promotion, or "None ready"]
- **Standards Updates:** [proposed changes, or "No updates needed"]
```

### Internal Records: Evolution Log Entry

Append a structured session record to `.kiro/knowledge_base/EVOLUTION_LOG.md`:

```
## Session: <date ISO 8601>

**Task:** <1-2 sentence summary of user request>

**Execution Path:**
- Phases completed: [EXECUTE, AUDIT, EVOLVE, LOG, COMMIT]
- Skills used: [list of skill names invoked]
- Subagents invoked: [reflector, curator]

**Reflector Audit:**
- Overall: [PASS / CONCERN / REJECT]
- Pillars: Traceability [status], Security [status], Simplicity [status], Idempotency [status], Constitution Compliance [status]
- Findings: [list]
- Remediation: [list, if any]

**Curator Analysis:**
- Pattern: [NEW / REPEATING(2x) / REPEATING(3x+) / VARIANT]
- Skill recommendation: [YES/NO + name if applicable]
- Promotions: [list]
- Standards updates: [list]

**Decisions & Rationales:** [why this approach was chosen]

**Artifacts Created:** [list of file paths]

**Git Commit:** [commit hash or "pending user approval" or "not applicable"]
```

## Example Usage

Load the Curator skill during the EVOLVE phase of the Evolution Loop:

```
discloseContext({ name: "curator" })
```

### Example Analysis: Repeating Pattern Detected

After the agent creates a third API integration skill, the Curator skill detects the pattern:

```
## Curator Analysis

- **Pattern Classification:** REPEATING(3x+)
- **Skill Recommendation:** YES — "api-integration-scaffold": Automates the creation of API integration skills with standard error handling, retry logic, and authentication patterns.
- **Promotions:** None ready
- **Standards Updates:** No updates needed
```

The Curator skill would auto-incubate the proposed skill in `.kiro/knowledge_base/incubator/api-integration-scaffold.md`.

### Example Analysis: New One-Off Task

```
## Curator Analysis

- **Pattern Classification:** NEW
- **Skill Recommendation:** NO — First occurrence, no pattern established yet.
- **Promotions:** None ready
- **Standards Updates:** No updates needed
```

### Example Analysis: Promotion Ready

```
## Curator Analysis

- **Pattern Classification:** REPEATING(2x)
- **Skill Recommendation:** NO — Existing incubator skill covers this pattern.
- **Promotions:** "data-migration-tool" meets all 6 promotion criteria — recommend promotion to `.kiro/skills/`. Requires Reflector skill re-audit before promotion.
- **Standards Updates:** Propose adding "Data Migration Best Practices" section to STANDARDS.md based on patterns observed across 4 migration tasks.
```

## Framework Compliance

This skill follows Evolution Loop principles:

- ✅ **Traceability** — All pattern analysis and recommendations are recorded in the Evolution Log at `.kiro/knowledge_base/EVOLUTION_LOG.md`
- ✅ **Security** — Never promotes skills without Reflector skill re-audit; incubating skills are isolated from agent discovery in `.kiro/knowledge_base/incubator/`
- ✅ **Simplicity** — Single, well-defined purpose: pattern analysis and skill lifecycle management
- ✅ **Idempotency** — Safe to invoke multiple times on the same execution context; produces consistent classifications
- ✅ **Artifact Minimalism** — Consolidates all analysis into the Evolution Log entry; only creates new files when auto-incubating skills (required deliverable)

## Framework Context: Key Files

| File | Purpose | Location |
|------|---------|----------|
| Constitution | Core principles (always-on steering) | `.kiro/steering/constitution.md` |
| Evolution Log | Operational record and pattern source | `.kiro/knowledge_base/EVOLUTION_LOG.md` |
| Standards | Project standards and best practices | `.kiro/knowledge_base/STANDARDS.md` |
| Skill Template | Structure for new skills | `.kiro/knowledge_base/SKILL_TEMPLATE.md` |
| Skill Lifecycle | Lifecycle stages and promotion criteria | `.kiro/knowledge_base/SKILL_LIFECYCLE.md` |
| Certified Skills | Promoted, discoverable skills | `.kiro/skills/` |
| Incubating Skills | Skills in development (not discoverable) | `.kiro/knowledge_base/incubator/` |
