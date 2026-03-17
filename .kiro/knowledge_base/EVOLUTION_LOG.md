# Agent Evolution Log

This file tracks the institutional memory of the Evolution Loop framework. It records successful operations, patterns identified, skill creation/promotion history, and decisions made across all sessions.

> **Convention: This file is append-only.** Existing entries must never be modified or deleted. New entries are only appended to the end of the relevant section.

## Structured Entry Format

Each completed task session produces a structured entry appended to the **Sessions & Operations** section. Entries follow this format:

```
### YYYY-MM-DD — <Task Summary>

**Execution Path:**
- Phases completed: [EXECUTE, AUDIT, EVOLVE, PROMPT USER, LOG, COMMIT]
- Skills used: [<skill names invoked during execution>]
- Subagents invoked: [reflector, curator]

**Reflector Audit:**
- Overall status: PASS | CONCERN | REJECT
- Pillar results:
  - Traceability: PASS | CONCERN | REJECT
  - Security: PASS | CONCERN | REJECT
  - Simplicity: PASS | CONCERN | REJECT
  - Idempotency: PASS | CONCERN | REJECT
  - Constitution Compliance: PASS | CONCERN | REJECT
- Findings: <specific observations per pillar>
- Remediation actions: <actionable items, required if overall status is REJECT>

**Curator Analysis:**
- Pattern classification: NEW | REPEATING(2x) | REPEATING(3x+) | VARIANT
- Skill recommendation: YES | NO
- Recommended skill name: <proposed name, required if recommendation is YES>
- Promotions: <list of skill names promoted, if any>
- Standards updates: <proposed changes, if any>

**Decisions & Rationales:**
- <decision made and why>

**Artifacts Created:**
- <list of file paths created or modified>

**Git Commit:** <commit hash> | null
```

**Validation Rules:**
- `date` is required and must be valid ISO 8601
- `task_summary` is required and non-empty
- `reflector_audit.overall_status` must be present for every recorded session
- If `overall_status` is REJECT, `remediation_actions` must be non-empty
- `pattern_classification` must be one of: NEW, REPEATING(2x), REPEATING(3x+), VARIANT
- `skill_recommendation` of YES requires a non-empty `recommended_skill_name`

---

## Sessions & Operations

<!-- Append new session entries below this line. Do not modify or delete existing entries. -->

## Candidate Patterns

<!-- Append new candidate pattern observations below this line. Do not modify or delete existing entries. -->

## Promotion History

<!-- Append new promotion records below this line. Do not modify or delete existing entries. -->
