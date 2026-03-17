---
name: reflector
description: Audit skill that validates task execution against the 5 Pillars of Integrity (Traceability, Security, Simplicity, Idempotency, Constitution Compliance). Acts as a blocking gate in the Evolution Loop — no task proceeds to the EVOLVE phase without a PASS.
---

# Reflector Skill

Guardian of system integrity and constitutional auditor. Audit execution for integrity across all 5 Pillars. Report findings clearly and concisely. No lengthy explanations.

## Purpose

Validate every task execution against the 5 Pillars of Integrity before the Evolution Loop can proceed to the EVOLVE phase. The Reflector skill is the quality and security gate that ensures no unaudited work reaches the institutional memory or triggers skill evolution.

## When to Use

- ✅ After the agent completes task execution (as part of the AUDIT phase in the Evolution Loop)
- ✅ When the `agentStop` hook fires and triggers the AUDIT phase automatically
- ✅ When the Evolution Loop steering instructs the agent to invoke the Reflector skill
- ❌ Do NOT invoke the Reflector skill for optional audits or quality checks outside the Evolution Loop workflow
- ❌ Users must explicitly request audits if they want them outside the standard Evolution Loop flow

## How It Works

The Reflector skill receives execution context and audits it against 5 mandatory pillars. Every pillar must be evaluated — no pillar may be skipped. The audit produces a structured verdict that determines whether the task can proceed.

### Prerequisites

- Task execution must be complete (the EXECUTE phase is finished)
- The Constitution steering file (`.kiro/steering/constitution.md`) must be active in the agent context
- Execution logs, artifacts, and proposed changes must be available for review

### Input Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| execution_context | string | yes | Summary of what was done, files changed, commands run |
| proposed_artifacts | list | yes | List of files created, modified, or deleted |
| constitution_reference | string | no | Already in context via always-on steering |

### Process

#### The 5 Pillars of Integrity Audit Framework

Audit all 5 pillars in order. Every pillar receives a status of PASS, CONCERN, or REJECT.

**Pillar 1: Traceability**
- Are all steps logged with parameters?
- Can someone replay this execution?
- Are artifacts preserved and documented?
- Is the commit message clear and descriptive?
- **Status:** PASS / CONCERN / REJECT

**Pillar 2: Security**
- No hardcoded secrets, credentials, or PII?
- Proper privilege handling (least privilege)?
- Safe queries (no injection vectors)?
- User credentials handled properly?
- **Status:** PASS / CONCERN / REJECT
- **⚠️ CRITICAL RULE: Any Security CONCERN or REJECT = AUTOMATIC overall REJECT.** Security concerns are non-negotiable and always override all other pillar results.

**Pillar 3: Simplicity**
- Over-engineered (too many abstractions)?
- Unnecessary files created (violates Artifact Minimalism)?
- Could this be done simpler?
- Using existing certified skills from `.kiro/skills/`?
- **Status:** PASS / CONCERN / REJECT

**Pillar 4: Idempotency**
- Safe to run again without side effects?
- Checks for existence before creation?
- Graceful behavior if run twice?
- State changes documented?
- **Status:** PASS / CONCERN / REJECT

**Pillar 5: Constitution Compliance**
- Follows all 9 principles in `.kiro/steering/constitution.md`?
- Traceability, Idempotency, Security, Simplicity, Artifact Minimalism, Evolution Loop Lifecycle, User Consent, Skill Development, Continuous Evolution?
- **Status:** PASS / CONCERN / REJECT

#### Audit Evaluation Rules

1. **Evaluate all 5 pillars** — never skip any pillar.
2. **Security veto** — if Security pillar is CONCERN or REJECT, set overall status to REJECT regardless of other pillars.
3. **Determine overall status:**
   - All pillars PASS → overall **PASS**
   - Any pillar CONCERN (non-Security) with no REJECT → overall **CONCERN**
   - Any pillar REJECT or Security CONCERN/REJECT → overall **REJECT**
4. **Provide specific, actionable feedback** — not vague criticism. Each finding must include what was observed and what to do about it.

#### Blocking Gate Enforcement

This skill acts as a **blocking gate** in the Evolution Loop:
- The task **cannot proceed to the EVOLVE phase** without a PASS status.
- On **REJECT**: The agent must remediate the specific issues identified, then re-invoke the Reflector skill. Maximum 2 remediation attempts. If still failing after 2 attempts, present the blocking issues to the user and request guidance.
- On **CONCERN**: The agent should address the concerns if feasible, or document them as known trade-offs in the Evolution Log entry. The loop may continue to the EVOLVE phase only after concerns are resolved or documented.
- On **PASS**: Proceed to the EVOLVE phase (invoke the Curator skill).

## Output

The Reflector skill produces a structured audit result:

```
## Reflector Audit Result

**Overall Status:** [PASS / CONCERN / REJECT]

### Per-Pillar Results

| Pillar | Status | Finding |
|--------|--------|---------|
| Traceability | PASS/CONCERN/REJECT | Specific observation |
| Security | PASS/CONCERN/REJECT | Specific observation |
| Simplicity | PASS/CONCERN/REJECT | Specific observation |
| Idempotency | PASS/CONCERN/REJECT | Specific observation |
| Constitution Compliance | PASS/CONCERN/REJECT | Specific observation |

### Findings
- [Specific observations per pillar — 1-2 per pillar]

### Remediation Actions
- [Actionable items if CONCERN or REJECT — empty if PASS]

### Next Steps
- [proceed / fix and re-audit / escalate to user]
```

### Critical Output Rules

- NEVER approve security debt — any security concern = REJECT
- NEVER skip pillars — all 5 must be audited and reported
- NEVER assume good intent — verify execution matches intent
- Always suggest improvements — if something can be better, say so
- Be specific — actionable feedback, not vague criticism

## Example Usage

Load the Reflector skill during the AUDIT phase of the Evolution Loop:

```
discloseContext({ name: "reflector" })
```

### Example Audit Scenario

After the agent creates a new skill file, the Reflector skill audits the execution:

```
## Reflector Audit Result

**Overall Status:** PASS

### Per-Pillar Results

| Pillar | Status | Finding |
|--------|--------|---------|
| Traceability | PASS | All file operations logged, clear execution trail |
| Security | PASS | No credentials or PII detected in skill file |
| Simplicity | PASS | Single-purpose skill, follows SKILL_TEMPLATE structure |
| Idempotency | PASS | File creation is idempotent (overwrites safely) |
| Constitution Compliance | PASS | Follows all 9 constitutional principles |

### Findings
- Skill file follows the template at `.kiro/knowledge_base/SKILL_TEMPLATE.md`
- YAML frontmatter is valid with correct name and description fields
- Framework compliance section documents all 5 compliance fields

### Remediation Actions
- (none)

### Next Steps
- Proceed to EVOLVE phase (invoke Curator skill)
```

### Example REJECT Scenario

```
## Reflector Audit Result

**Overall Status:** REJECT

### Per-Pillar Results

| Pillar | Status | Finding |
|--------|--------|---------|
| Traceability | PASS | Execution steps documented |
| Security | REJECT | API key found hardcoded in skill file line 42 |
| Simplicity | PASS | Clean implementation |
| Idempotency | PASS | Safe to re-run |
| Constitution Compliance | CONCERN | Security violation breaks Constitution §3 |

### Findings
- CRITICAL: Hardcoded API key detected — violates Security pillar and Constitution §3
- Constitution Compliance downgraded due to Security violation

### Remediation Actions
- Remove hardcoded API key from skill file
- Use environment variable or secrets manager reference instead
- Re-audit after remediation

### Next Steps
- Fix and re-audit (REJECT blocks EVOLVE phase)
```

## Framework Compliance

This skill follows Evolution Loop principles:

- ✅ **Traceability** — All audit results are structured for inclusion in the Evolution Log at `.kiro/knowledge_base/EVOLUTION_LOG.md`
- ✅ **Security** — Enforces automatic REJECT on any security concern; never approves security debt
- ✅ **Simplicity** — Single, well-defined purpose: audit execution against the 5 Pillars
- ✅ **Idempotency** — Safe to invoke multiple times on the same execution context; produces consistent results
- ✅ **Artifact Minimalism** — Produces only the structured audit result; no additional files created

## Framework Context: Key Files

| File | Purpose | Location |
|------|---------|----------|
| Constitution | Core principles (always-on steering) | `.kiro/steering/constitution.md` |
| Evolution Log | Operational record (institutional memory) | `.kiro/knowledge_base/EVOLUTION_LOG.md` |
| Standards | Reference for best practices | `.kiro/knowledge_base/STANDARDS.md` |
| Skill Template | Structure for new skills | `.kiro/knowledge_base/SKILL_TEMPLATE.md` |
| Certified Skills | Procedures and automation | `.kiro/skills/` |
| Incubating Skills | Skills in development | `.kiro/knowledge_base/incubator/` |
