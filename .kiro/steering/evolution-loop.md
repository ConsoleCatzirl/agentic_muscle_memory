# Evolution Loop Lifecycle

This steering file defines the mandatory lifecycle that the agent must follow for every task. The Evolution Loop is non-negotiable — no task is complete without executing all phases.

> **Defense-in-depth:** The `agentStop` hook automates the AUDIT and EVOLVE phases after every task. This steering file serves as a fallback — if the hook fails to fire, the agent still knows to run these phases manually.

---

## Phase Sequence

Every task must proceed through all 6 phases in order:

**EXECUTE → AUDIT → EVOLVE → PROMPT USER → LOG → COMMIT**

---

## Phase 1: EXECUTE

1. Check `.kiro/skills/` for certified skills relevant to the current request. Prioritize existing skills over manual operations.
2. Execute the task using certified skills or raw tools for manual operations.
3. Document execution internally for audit trail (users don't need to see this).

## Phase 2: AUDIT (Invoke the Reflector Skill)

4. After execution, load the Reflector skill via `discloseContext` (name: `reflector`) or delegate to a subagent with the Reflector skill loaded.
5. The Reflector skill performs a mandatory audit on all 5 Pillars of Integrity: Traceability, Security, Simplicity, Idempotency, Constitution Compliance.
6. Pass execution logs and artifacts to the Reflector skill for review.
7. **On REJECT:** Remediate the specific issues identified, then re-invoke the Reflector skill. Maximum 2 remediation attempts — if still failing after 2 attempts, present the blocking issues to the user and request guidance.
8. **On CONCERN:** Address the concerns if feasible, or document them as known trade-offs in the Evolution Log entry. The loop may continue to the EVOLVE phase.
9. **On PASS:** Proceed to the EVOLVE phase.
10. **Blocking gate:** The task cannot proceed to the EVOLVE phase without a PASS status from the Reflector skill.

## Phase 3: EVOLVE (Invoke the Curator Skill)

11. After Reflector approval, load the Curator skill via `discloseContext` (name: `curator`) or delegate to a subagent with the Curator skill loaded.
12. Pass the Reflector findings and execution context to the Curator skill.
13. The Curator skill performs: pattern detection, skill candidacy evaluation, skill promotion review, and standards update analysis.
14. Gather the Curator skill's recommendations (pattern classification, skill recommendations, promotion recommendations, standards updates).

## Phase 4: PROMPT USER

15. Present a concise summary to the user:
    - What was accomplished (1-2 sentences)
    - Any audit concerns addressed (if applicable)
    - Curator recommendations (pattern classification, skill proposals)
    - Proposed changes requiring approval (if any)
16. Wait for explicit user approval before proceeding to commit.
17. **On user rejection:** Iterate on the task based on user feedback, then re-run the AUDIT phase (Phase 2). Record the rejection and iteration in the Evolution Log.

## Phase 5: LOG

18. Append a structured session record to `.kiro/knowledge_base/EVOLUTION_LOG.md` with: date, task summary, execution path, reflector audit results, curator analysis, decisions and rationales, artifacts created, and git commit reference.
19. Evolution Log updates are automatic and do not require user approval.

## Phase 6: COMMIT

20. Execute git commit only with explicit user approval.
21. Present the commit details (files changed, message, diff) and await confirmation before executing.
22. If the user declines the commit, the task is still complete — the Evolution Log has been updated.

---

## Agent Invocation Policy

### Evolution Loop Invocations (AUTHORIZED)
- ✅ Invoke the Reflector skill as part of the AUDIT phase (mandatory after execution)
- ✅ Invoke the Curator skill as part of the EVOLVE phase (after Reflector approval)
- ✅ These invocations are part of the mandatory framework — do not ask user permission

### Non-Evolution Loop Invocations (REQUIRE USER APPROVAL)
- ❌ Do NOT invoke additional agents or sub-agents outside the Evolution Loop workflow without explicit user request
- ❌ Do NOT autonomously trigger pattern analysis, skill decomposition, or secondary audits
- Example: User asks for "a checklist" → do NOT auto-invoke the Curator skill for pattern analysis. Present the checklist first, then ask if the user wants analysis.

---

## Secondary Deliverables Policy

When execution creates a primary deliverable, ask before creating secondary documentation:
1. **Identify what secondary work *could* be done** (README, roadmap, implementation guide, etc.)
2. **Present to user with rationale:** "I can create a README.md with implementation guidance (adds ~300 lines) to help with development planning. Want me to?"
3. **Wait for explicit user approval** before creating secondary deliverables
4. **Exception:** If the user's original request explicitly asked for secondary deliverables ("Create a checklist AND documentation"), proceed without asking.

---

## Speculative Work Policy

- ❌ Do NOT create detailed implementation plans, multi-phase roadmaps, or development timelines for work that hasn't been explicitly approved for development
- ✅ Mark speculative sections as "TODO for development phase" and defer
- ✅ Example: If incubating a skill, include section stubs but don't write a full 3-phase implementation roadmap until the user approves skill development

---

## Self-Check Before Completion

Before declaring any task complete, the agent must verify:

1. **Did I execute the AUDIT phase?** (Invoked the Reflector skill and received PASS)
2. **Did I execute the EVOLVE phase?** (Invoked the Curator skill and gathered recommendations)
3. **Did I present findings to the user?**
4. **Did I update the Evolution Log?**
5. **Did I ask about secondary deliverables?** (if applicable)

If the answer is NO to any of the above, the task is **incomplete**. Execute the missing phases before proceeding.

> This self-check is defense-in-depth for hook failure. The `agentStop` hook normally automates the AUDIT and EVOLVE phases, but if the hook fails to fire, this instruction ensures the agent still completes the full lifecycle manually.

---

## User-Facing Communication

Be direct and concise. Focus on what was done and next steps, not implementation details. Save internal reasoning for subagent contexts, not user display.
