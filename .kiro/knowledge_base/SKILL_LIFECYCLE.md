# Skill Lifecycle Management

This document defines the lifecycle stages, promotion criteria, and transition rules for skills within the Agentic Muscle Memory framework. Every skill progresses through a structured funnel from initial discovery to certified status.

## Lifecycle Stages

Skills progress through 5 ordered stages. Each stage has a clear purpose, entry criteria, and expected actions.

### Stage 1: INCUBATOR

- **Purpose:** Isolate newly discovered patterns as draft skills for development.
- **Trigger:** The Curator skill detects a repeating pattern (2+ occurrences) in `.kiro/knowledge_base/EVOLUTION_LOG.md`.
- **Location:** `.kiro/knowledge_base/incubator/<skill-name>.md`
- **Visibility:** Not discoverable by the Kiro agent. Skills in the incubator are isolated from `.kiro/skills/` and must never be auto-loaded into agent context.
- **Actions:**
  - Curator creates a skill draft following `.kiro/knowledge_base/SKILL_TEMPLATE.md`.
  - Draft may have incomplete framework compliance fields (work in progress).
  - Pattern origin is recorded: first seen date, occurrence count, related Evolution Log entries.

### Stage 2: CANDIDATE

- **Purpose:** Validate that the pattern is genuine and the skill draft is viable.
- **Trigger:** Pattern occurrence count reaches 2 or more, and initial draft exists in incubator.
- **Location:** `.kiro/knowledge_base/incubator/<skill-name>.md`
- **Visibility:** Not discoverable by the Kiro agent.
- **Actions:**
  - Curator verifies the pattern has sufficient occurrences (minimum 2).
  - Curator evaluates skill candidacy: documented execution, 50%+ toil reduction potential.
  - Skill draft is refined with clearer process steps and input/output definitions.

### Stage 3: IMPLEMENTATION

- **Purpose:** Complete the skill implementation with all required sections and compliance documentation.
- **Trigger:** Skill passes candidacy evaluation.
- **Location:** `.kiro/knowledge_base/incubator/<skill-name>.md`
- **Visibility:** Not discoverable by the Kiro agent.
- **Actions:**
  - Skill file is completed with all sections per SKILL_TEMPLATE: purpose, when to use, how it works, prerequisites, input parameters, process, output, example usage, and framework compliance.
  - YAML frontmatter is finalized with `name` (matching `^[a-z0-9]+(-[a-z0-9]+)*$`) and `description` (1–1024 characters).
  - Framework compliance fields are addressed (traceability, security, simplicity, idempotency, artifact minimalism).

### Stage 4: REVIEW

- **Purpose:** Audit the skill against the Constitution and Standards before certification.
- **Trigger:** Skill implementation is complete with all required sections.
- **Location:** `.kiro/knowledge_base/incubator/<skill-name>.md`
- **Visibility:** Not discoverable by the Kiro agent until promoted.
- **Actions:**
  - Reflector skill audits the skill file against `.kiro/steering/constitution.md` and `.kiro/knowledge_base/STANDARDS.md`.
  - Reflector validates all 5 Pillars of Integrity: Traceability, Security, Simplicity, Idempotency, Constitution Compliance.
  - If audit returns CONCERN or REJECT, the skill is revised and re-audited.
  - All 6 promotion criteria (see below) are evaluated.

### Stage 5: CERTIFIED

- **Purpose:** The skill is proven, audited, and discoverable by the Kiro agent.
- **Trigger:** All 6 promotion criteria are met and Reflector returns PASS.
- **Location:** `.kiro/skills/<skill-name>.md`
- **Visibility:** Fully discoverable. The Kiro agent can load certified skills via `discloseContext`.
- **Actions:**
  - Skill file is moved from `.kiro/knowledge_base/incubator/` to `.kiro/skills/`.
  - All 5 framework compliance fields must be `true`.
  - Skill is available for use in future task executions.

---

## Promotion Criteria

All 6 criteria must be satisfied before a skill can advance to CERTIFIED. These are evaluated during the REVIEW stage.

| # | Criterion | Description |
|---|---|---|
| 1 | **Adoption Demonstrated** | The skill's underlying pattern has been used successfully across multiple tasks, confirming real-world applicability. |
| 2 | **Reflector Audit Passed** | The Reflector skill has audited the skill file and returned PASS across all 5 Pillars of Integrity. No security regressions from incubation. |
| 3 | **Feedback Positive** | User feedback on the skill's outputs and recommendations has been positive. No unresolved user objections. |
| 4 | **Operational Value Demonstrated** | The skill provides measurable value: 50%+ toil reduction, consistent quality improvement, or significant time savings. |
| 5 | **Maintenance Owner Identified** | A clear owner (human or process) is identified for ongoing maintenance, updates, and bug fixes. |
| 6 | **Zero Blocking Issues** | No open blocking issues, unresolved security concerns, or known defects that would prevent safe operation. |

---

## Stage Transition Rules

1. **Sequential progression only.** Skills must follow the stage order: INCUBATOR → CANDIDATE → IMPLEMENTATION → REVIEW → CERTIFIED. No stage may be skipped.

2. **Recorded transitions.** Every stage transition must be recorded with:
   - The stage being entered
   - An ISO 8601 timestamp (`entered_at`)
   - A reason describing why the transition occurred

3. **Minimum occurrence threshold.** A skill cannot enter CANDIDATE stage unless the pattern origin has an `occurrence_count` of 2 or more.

4. **All criteria required for certification.** A skill cannot enter CERTIFIED stage unless all 6 promotion criteria are `true`.

5. **Reflector re-audit on promotion.** When a skill transitions to CERTIFIED, the Reflector must perform a fresh audit to ensure no security regressions were introduced during incubation.

6. **Demotion allowed.** A certified skill may be moved back to the incubator if a bug report or major refactoring need arises. The stage history preserves the full record including demotions.

7. **Incubator isolation enforced.** Skills in INCUBATOR, CANDIDATE, or IMPLEMENTATION stages must reside in `.kiro/knowledge_base/incubator/` and must not be present in `.kiro/skills/`.

---

## Skill Lifecycle Data Model

Each skill's lifecycle state is tracked with the following structure:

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

---

## Maintenance

- **Trigger:** Bug report, new requirement, or performance degradation in a certified skill.
- **Action:** The Curator updates the skill in place for minor fixes. For major refactoring, the skill is moved back to `.kiro/knowledge_base/incubator/` and re-enters the lifecycle at INCUBATOR.
- **Record:** All maintenance actions are recorded in `.kiro/knowledge_base/EVOLUTION_LOG.md` with the skill name and reason for the change.
