# Implementation Plan: Agentic Muscle Memory for Kiro

## Overview

Implement the Agentic Muscle Memory framework as Kiro-native files: always-on steering, on-demand skills, event-driven hooks, and knowledge base documents. The implementation order ensures foundational files (knowledge base, steering) are created first since they are referenced by skills and hooks. Each file adapts content from the existing `.claude/` reference implementation to Kiro's primitives.

## Tasks

- [x] 1. Create knowledge base foundation files
  - [x] 1.1 Create `.kiro/knowledge_base/EVOLUTION_LOG.md` with the institutional memory structure
    - Include the header sections: Sessions & Operations, Candidate Patterns, Promotion History
    - Define the structured entry format matching the Evolution Log Entry data model (date, task_summary, execution_path, reflector_audit, curator_analysis, decisions_and_rationales, artifacts_created, git_commit)
    - File must be append-only by convention
    - _Requirements: 8.1, 8.2, 8.5, 8.6, 15.2_

  - [x] 1.2 Create `.kiro/knowledge_base/STANDARDS.md` with technical benchmarks and best practices
    - Adapt content from `.claude/knowledge_base/STANDARDS.md` to reference Kiro paths (`.kiro/` instead of `.claude/`)
    - Include sections: Developer Workflow & CLI Scripting, Skill Documentation, Evolution Loop Implementation, External System Operations
    - Update Skill Promotion Funnel to reference `.kiro/skills/` and `.kiro/knowledge_base/incubator/`
    - Update Output Artifact Standards for Kiro context
    - _Requirements: 15.2_

  - [x] 1.3 Create `.kiro/knowledge_base/SKILL_TEMPLATE.md` with the skill creation template
    - Adapt from `.claude/knowledge_base/SKILL_TEMPLATE.md` to Kiro-native format
    - Include YAML frontmatter example with required `name` and `description` fields
    - Include all required sections: purpose, when to use, how it works, prerequisites, input parameters, process, output, example usage, framework compliance
    - Update all path references to `.kiro/` namespace
    - Skill name must match regex `^[a-z0-9]+(-[a-z0-9]+)*$`
    - _Requirements: 9.3, 9.4, 15.2_

  - [x] 1.4 Create `.kiro/knowledge_base/SKILL_LIFECYCLE.md` with lifecycle stage definitions
    - Adapt from `.claude/knowledge_base/SKILL_LIFECYCLE.md` to Kiro-native paths
    - Define the 5 stages: INCUBATOR → CANDIDATE → IMPLEMENTATION → REVIEW → CERTIFIED
    - Document the 6 promotion criteria: adoption demonstrated, reflector audit passed, feedback positive, operational value demonstrated, maintenance owner identified, zero blocking issues
    - Include stage transition rules (no skipping stages)
    - Reference `.kiro/skills/` for certified and `.kiro/knowledge_base/incubator/` for incubating
    - _Requirements: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6, 15.2_

  - [x] 1.5 Create the `.kiro/knowledge_base/incubator/` directory with a `.gitkeep` file
    - This directory holds incubating skills isolated from agent discovery
    - Skills here must NOT be discoverable via `.kiro/skills/`
    - _Requirements: 10.6, 14.3, 15.2_

- [x] 2. Checkpoint — Verify knowledge base files
  - Ensure all 5 knowledge base files/directories exist and contain correct content. Ask the user if questions arise.

- [x] 3. Create always-on steering files
  - [x] 3.1 Create `.kiro/steering/constitution.md` with the 9 constitutional principles
    - Adapt from `.claude/core/CONSTITUTION.md` to Kiro steering file format (no frontmatter needed for always-on)
    - Enforce all 9 principles: Traceability, Idempotency, Security, Simplicity, Artifact Minimalism, Evolution Loop Lifecycle, User Consent, Skill Development, Continuous Evolution
    - Include `#[[file:../knowledge_base/EVOLUTION_LOG.md]]` reference to Evolution Log
    - Include `#[[file:../knowledge_base/STANDARDS.md]]` reference to Standards
    - Gate git commits behind user consent
    - Mandate Evolution Loop lifecycle for every task
    - Update all path references from `.claude/` to `.kiro/` namespace
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 11.1, 11.2, 12.1, 12.2, 12.3, 12.4, 14.1, 14.5_

  - [x] 3.2 Create `.kiro/steering/evolution-loop.md` with the Evolution Loop lifecycle rules
    - Define the phase sequence: EXECUTE → AUDIT → EVOLVE → PROMPT USER → LOG → COMMIT
    - Include instructions for invoking the Reflector skill via `discloseContext` or subagent
    - Include instructions for invoking the Curator skill via `discloseContext` or subagent
    - Define failure mode handling: re-audit on CONCERN, iterate on user rejection, max 2 remediation attempts
    - Define secondary deliverables policy (ask before creating)
    - Define speculative work policy (defer unapproved work)
    - Define agent invocation policy (Evolution Loop invocations authorized, others require user approval)
    - Include self-check instruction: verify AUDIT and EVOLVE phases executed before declaring task complete (defense-in-depth for hook failure)
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 13.1, 13.4_

- [x] 4. Checkpoint — Verify steering files
  - Ensure both steering files exist, contain correct content, and reference knowledge base files properly. Ask the user if questions arise.

- [x] 5. Create on-demand skills
  - [x] 5.1 Create `.kiro/skills/reflector.md` audit skill
    - Adapt from `.claude/agents/reflector.md` to Kiro skill format
    - Define the 5 Pillars of Integrity audit framework: Traceability, Security, Simplicity, Idempotency, Constitution Compliance
    - Define output format: overall status (PASS/CONCERN/REJECT), per-pillar status, findings, remediation actions
    - Enforce automatic REJECT on any Security pillar CONCERN or REJECT
    - Act as blocking gate — task cannot proceed to EVOLVE without PASS
    - Include YAML frontmatter with `name: reflector` and `description`
    - Include framework compliance documentation section
    - Update all path references to `.kiro/` namespace
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 14.2_

  - [x] 5.2 Create `.kiro/skills/curator.md` pattern analysis skill
    - Adapt from `.claude/agents/curator.md` to Kiro skill format
    - Define the 4-step analysis process: Pattern Detection, Skill Candidacy, Skill Promotion, Standards Updates
    - Define output format: pattern classification (NEW/REPEATING(2x)/REPEATING(3x+)/VARIANT), skill recommendation, promotion recommendations, standards updates, Evolution Log entry
    - Enforce 2x minimum for skill candidacy (never recommend for one-off tasks)
    - Enforce Reflector approval before skill promotion
    - Auto-incubate skills in `.kiro/knowledge_base/incubator/` when clear patterns detected
    - Include YAML frontmatter with `name: curator` and `description`
    - Include framework compliance documentation section
    - Reference `.kiro/knowledge_base/EVOLUTION_LOG.md` and `.kiro/knowledge_base/STANDARDS.md`
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7, 14.4_

- [x] 6. Checkpoint — Verify skill files
  - Ensure both skill files exist, have valid YAML frontmatter, contain all required sections per SKILL_TEMPLATE, and reference correct Kiro paths. Ask the user if questions arise.

- [x] 7. Create event-driven hooks
  - [x] 7.1 Create `.kiro/hooks/evolution-loop-post-task.json` (agentStop hook)
    - Configure as `agentStop` event hook
    - Action: `askAgent` prompt that triggers AUDIT phase (load reflector skill, audit 5 Pillars) then EVOLVE phase (load curator skill, analyze patterns), then update Evolution Log, then present findings to user
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

  - [x] 7.2 Create `.kiro/hooks/evolution-loop-context-prime.json` (promptSubmit hook)
    - Configure as `promptSubmit` event hook
    - Action: `askAgent` prompt that reminds agent to check `.kiro/skills/` for relevant certified skills and to complete the full Evolution Loop
    - Must be lightweight and add minimal latency
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [x] 7.3 Create `.kiro/hooks/skill-validation.json` (fileCreated hook)
    - Configure as `fileCreated` event hook with `fileMatch` condition for `.kiro/skills/**/*.md`
    - Action: `askAgent` prompt that validates skill file against SKILL_TEMPLATE (YAML frontmatter, naming conventions, Evolution Loop compliance documentation)
    - Report specific issues found
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_

- [x] 8. Checkpoint — Verify hook configurations
  - Ensure all 3 hook JSON files parse as valid JSON, reference valid Kiro hook events, and contain at least one action with a non-empty prompt. Ask the user if questions arise.

- [x] 9. Final integration verification
  - [x] 9.1 Verify complete file structure matches the design specification
    - Confirm all files exist at their specified paths under `.kiro/`
    - Verify steering files reference knowledge base files via `#[[file:...]]` syntax
    - Verify skills reference correct `.kiro/` paths (not `.claude/`)
    - Verify hooks reference correct event types and skill paths
    - Verify incubator directory exists and is isolated from `.kiro/skills/`
    - _Requirements: 15.1, 15.2, 15.3, 15.4_

  - [x] 9.2 Verify cross-file consistency and requirement coverage
    - Confirm constitution steering references Evolution Log and Standards
    - Confirm evolution-loop steering references reflector and curator skills
    - Confirm agentStop hook prompt aligns with evolution-loop steering phases
    - Confirm skill files conform to SKILL_TEMPLATE structure
    - Confirm all 15 requirements have implementing files
    - _Requirements: 1.2, 1.3, 2.2, 2.3, 9.3, 9.4_

- [x] 10. Final checkpoint — Ensure all files are correct and complete
  - Ensure all files pass validation, ask the user if questions arise.

## Notes

- This feature creates Markdown and JSON configuration files — no compiled code or programming language involved
- All content is adapted from the existing `.claude/` reference implementation to Kiro-native primitives
- The implementation order (knowledge base → steering → skills → hooks) ensures dependencies are satisfied: steering references knowledge base, skills reference both, hooks reference skills
- Checkpoints ensure incremental validation after each layer is complete
- Each task references specific requirements for traceability
