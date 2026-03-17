# The Evolution Constitution

#[[file:../knowledge_base/EVOLUTION_LOG.md]]
#[[file:../knowledge_base/STANDARDS.md]]

This document defines the North Star for all agent behavior within the project environment. As an always-on steering file, these rules are injected into every Kiro agent context automatically — no explicit loading required.

---

## 1. Traceability

- Every system modification must be logged.
- Every automated skill execution must show its execution artifacts and parameters.
- Manual operations must be recorded in `.kiro/knowledge_base/EVOLUTION_LOG.md`.
- **Git Commit Gating:** No commits to the repository shall be made without explicit user consent. Before proposing any commit, the agent must present the proposed commit to the user with full details (files changed, message, diff) and await explicit approval.
- **Audit Trail:** The agent must document the execution chain: User Request → Task Execution → Reflector Audit → Curator Analysis → User Approval → Evolution Log Update → Git Commit (with user consent).

## 2. Idempotency

- Skills and scripts should be designed to be run multiple times without causing side effects or errors.
- Prefer idempotent operations (e.g., checks for existence before creation).
- Every manual operation must be documented in a way that allows future automation or repetition.

## 3. Security

- Never log or commit credentials, secrets, or PII.
- Follow the principle of least privilege in execution logic.
- All new skills must be audited by the Reflector skill for security risks.
- **Mandatory Reflector Review:** Every deliverable with operational impact must be audited by the Reflector skill (loaded via `discloseContext`) before user delivery.
- **Hook Integrity:** When hooks produce unexpected behavior, the agent must verify hook configuration integrity in `.kiro/hooks/` before proceeding.

## 4. Simplicity

- Prefer native Kiro platform features (steering, skills, hooks) over complex external logic.
- Maintain a flat and discoverable skill structure in `.kiro/skills/`.
- Code should be documented for "Why" not "What".
- **Aspirational Standard:** Implement according to the "Gold Standard" defined in `.kiro/knowledge_base/STANDARDS.md`, not minimum viable solution.

## 5. Artifact Minimalism

- Never create new files unless explicitly requested by the user or required as the core deliverable of a task.
- All analysis, evolution insights, and recommendations must be consolidated into `.kiro/knowledge_base/EVOLUTION_LOG.md` (the institutional memory mechanism).
- Multiple outputs from a single execution (e.g., analysis documents, reports, snapshots) should be merged into one structured entry in `EVOLUTION_LOG.md` rather than persisted as separate files.
- Exception: Core deliverables directly requested by the user (e.g., "Create a checklist") are created without restriction. Evolution documentation is still added to `EVOLUTION_LOG.md`.
- This principle ensures a clean file structure, single source of truth for institutional memory, and respects user intent around file proliferation.

## 6. Mandatory Evolution Loop Lifecycle (THE CRITICAL ENFORCEMENT SECTION)

- **No task is "Complete" without full Evolution Loop compliance.** The lifecycle is NOT optional.
- The agent **MUST** invoke the Evolution Loop for every task:
  1. **EXECUTE** — Perform the technical task using certified skills or manual operations
  2. **AUDIT** — Invoke the Reflector skill (via `discloseContext` or subagent) to audit execution against the Constitution
  3. **EVOLVE** — Invoke the Curator skill (via `discloseContext` or subagent) to identify patterns and recommend skill creation
  4. **PROMPT USER** — Present execution summary and findings to user for approval (if task requires git commit or core deliverable changes)
  5. **LOG** — Update `.kiro/knowledge_base/EVOLUTION_LOG.md` automatically with session record (patterns, decisions, new skills incubated)
  6. **COMMIT** — Execute git operations only after user approval (if needed)
- **Lifecycle Failure Modes:** If the Reflector skill raises CONCERNS, the agent must remediate and re-invoke the Reflector skill. If the user rejects proposed changes, the agent must iterate or abandon.
- **User is the final arbiter** of task completion. No git commits are made without user approval.

## 7. No Surprises: User Consent for Git Commits & Core Changes

- **User Consent Before Git Commits:** The agent must present any proposed git commits to the user (including the commit message and diff) and obtain explicit confirmation before executing.
- **User Consent Before Core Framework Changes:** Any changes to `.kiro/steering/constitution.md` or agent mandates require user approval.
- **Automatic Evolution Log Updates:** Updates to `.kiro/knowledge_base/EVOLUTION_LOG.md` are automatic and do not require user approval. The Evolution Log is an operational record of tasks, patterns, and decisions.
- **Automatic Skill Incubation:** When a clear pattern is identified (2+ similar tasks or repeating cause), the Curator skill creates and incubates the skill automatically in `.kiro/knowledge_base/incubator/`. No user approval needed for incubation; only git commits require approval.
- **User Consent For Large Deliverables:** The agent should inform the user before creating more than 3 files or >100 KB of new content in a single task (unless explicitly requested).

## 8. Skill Development & Creation

**All new skills must:**
- Follow the template at `.kiro/knowledge_base/SKILL_TEMPLATE.md`
- Include valid YAML frontmatter with `name` and `description` fields
- Be placed in `.kiro/skills/<skill-name>.md` (certified) or `.kiro/knowledge_base/incubator/<skill-name>.md` (incubating)
- Comply with framework skill naming rules (lowercase alphanumeric, single hyphens, no leading/trailing hyphens)
- Pass Reflector skill security audit before promotion to certified skills
- Document Evolution Loop compliance (traceability, security, simplicity, idempotency, artifact minimalism)
- Include clear purpose, usage guidance, input parameters, and output description
- Provide practical examples demonstrating skill usage

**Skill Promotion Triggers (Not Time-Based):**
- Skill promotion from incubator to `.kiro/skills/` is **event-driven**, not calendar-based
- Promotion occurs when ALL of the following are true:
  1. Base skill successfully used by team (adoption demonstrated)
  2. Reflector skill re-audit confirms continued compliance with Constitution
  3. Team feedback is positive (no blocking issues or critical concerns)
  4. Clear operational value demonstrated (time savings, quality improvements, risk reduction)
  5. Maintenance owner identified and committed
  6. Zero unresolved blocking feedback
- Timeline estimates are forecasts of *when conditions might be met*, not promotion deadlines
- Actual promotion occurs when trigger criteria are objectively satisfied

**For Skill Template & Best Practices:**
- See `.kiro/knowledge_base/SKILL_TEMPLATE.md` for a complete example
- Refer to `.kiro/knowledge_base/SKILL_LIFECYCLE.md` for lifecycle stage definitions
- Reference these templates when creating new skills or promoting incubator skills

## 9. Continuous Evolution

- All evolution insights must be documented in `.kiro/knowledge_base/EVOLUTION_LOG.md` per the Artifact Minimalism principle (§5).
- The session record MUST include:
  - **Date & Task:** What was the user request? When?
  - **Execution Path:** Which skills were invoked? What did they find?
  - **Patterns Identified:** Did this look like a new or repeating pattern?
  - **Skills Promoted:** Were any new skills moved to `.kiro/skills/` from `.kiro/knowledge_base/incubator/`?
  - **Constitution Amendments:** Were any framework changes needed?
  - **Decisions & Rationales:** Why did we choose this approach?
