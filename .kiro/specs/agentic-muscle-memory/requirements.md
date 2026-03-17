# Requirements Document

## Introduction

This document defines the requirements for adapting the Agentic Muscle Memory framework to Kiro's native architecture. The framework transforms repeating patterns of agent work into permanent, high-quality skills through an Evolution Loop (Execute → Audit → Evolve). The Kiro-native implementation maps the original 3-agent model (Generator, Reflector, Curator) onto Kiro primitives: always-on steering files, on-demand skills, and event-driven hooks.

## Glossary

- **Kiro_Agent**: The primary Kiro agent that executes user tasks, governed by always-on steering files
- **Constitution_Steering**: The always-on steering file (`.kiro/steering/constitution.md`) that enforces the 9 constitutional principles in every agent context
- **Evolution_Loop_Steering**: The always-on steering file (`.kiro/steering/evolution-loop.md`) that defines the step-by-step lifecycle for every task
- **Reflector_Skill**: The on-demand audit skill (`.kiro/skills/reflector.md`) that validates execution against the 5 Pillars of Integrity
- **Curator_Skill**: The on-demand pattern analysis skill (`.kiro/skills/curator.md`) that manages institutional memory and skill lifecycle
- **Evolution_Log**: The append-only institutional memory file (`.kiro/knowledge_base/EVOLUTION_LOG.md`) recording every task, decision, and pattern
- **Standards**: The technical benchmarks file (`.kiro/knowledge_base/STANDARDS.md`) defining what a certified skill looks like
- **Skill_Template**: The template file (`.kiro/knowledge_base/SKILL_TEMPLATE.md`) defining the structure for new skills
- **Skill_Lifecycle**: The lifecycle funnel stages: INCUBATOR → CANDIDATE → IMPLEMENTATION → REVIEW → CERTIFIED
- **Incubator**: The directory (`.kiro/knowledge_base/incubator/`) where skills in development are stored, isolated from agent discovery
- **Evolution_Loop**: The mandatory lifecycle every task must follow: EXECUTE → AUDIT → EVOLVE → PROMPT USER → LOG → COMMIT
- **Pillar**: One of the 5 audit dimensions: Traceability, Security, Simplicity, Idempotency, Constitution Compliance
- **AgentStop_Hook**: The hook (`.kiro/hooks/evolution-loop-post-task.json`) that fires after every agent task to automate AUDIT and EVOLVE phases
- **PromptSubmit_Hook**: The hook (`.kiro/hooks/evolution-loop-context-prime.json`) that primes agent context with skill awareness on each prompt
- **SkillValidation_Hook**: The hook (`.kiro/hooks/skill-validation.json`) that validates skill files when created or edited in the skills directory

## Requirements

### Requirement 1: Constitution as Always-On Steering

**User Story:** As a developer using Kiro, I want the constitutional principles to govern all agent behavior automatically, so that every task is executed within strict safety and quality boundaries without relying on the agent to remember to load them.

#### Acceptance Criteria

1. THE Constitution_Steering SHALL enforce the 9 constitutional principles (Traceability, Idempotency, Security, Simplicity, Artifact Minimalism, Evolution Loop Lifecycle, User Consent, Skill Development, Continuous Evolution) in every agent context
2. THE Constitution_Steering SHALL reference the Evolution_Log via `#[[file:...]]` syntax
3. THE Constitution_Steering SHALL reference the Standards via `#[[file:...]]` syntax
4. THE Constitution_Steering SHALL load into every Kiro conversation automatically without requiring explicit agent action
5. WHEN a change to the Constitution_Steering is proposed, THEN THE Kiro_Agent SHALL require explicit user approval before applying the change

### Requirement 2: Evolution Loop Lifecycle Steering

**User Story:** As a developer using Kiro, I want the Evolution Loop lifecycle to be defined as an always-on steering file, so that the agent follows the correct phase sequence for every task without manual enforcement.

#### Acceptance Criteria

1. THE Evolution_Loop_Steering SHALL define the phase sequence: EXECUTE → AUDIT → EVOLVE → PROMPT USER → LOG → COMMIT
2. THE Evolution_Loop_Steering SHALL include instructions for invoking the Reflector_Skill via `discloseContext` or subagent delegation
3. THE Evolution_Loop_Steering SHALL include instructions for invoking the Curator_Skill via `discloseContext` or subagent delegation
4. THE Evolution_Loop_Steering SHALL define failure mode handling for re-audit on CONCERN and iteration on user rejection
5. THE Evolution_Loop_Steering SHALL define the secondary deliverables policy, speculative work policy, and agent invocation policy
6. THE Evolution_Loop_Steering SHALL load into every Kiro conversation automatically without requiring explicit agent action

### Requirement 3: Reflector Audit Skill

**User Story:** As a developer using Kiro, I want an audit skill that validates every task execution against the 5 Pillars of Integrity, so that no task proceeds without meeting quality and security standards.

#### Acceptance Criteria

1. WHEN the Evolution_Loop reaches the AUDIT phase, THEN THE Reflector_Skill SHALL audit the execution against all 5 Pillars: Traceability, Security, Simplicity, Idempotency, and Constitution Compliance
2. THE Reflector_Skill SHALL produce an output containing: overall status (PASS, CONCERN, or REJECT), per-pillar status, specific findings, and remediation actions
3. WHEN the Reflector_Skill detects a Security pillar status of CONCERN or REJECT, THEN THE Reflector_Skill SHALL set the overall status to REJECT
4. WHEN the Reflector_Skill returns REJECT, THEN THE Kiro_Agent SHALL remediate the identified issues and re-invoke the Reflector_Skill
5. WHEN the Reflector_Skill returns CONCERN, THEN THE Kiro_Agent SHALL address the concerns or document them as known trade-offs in the Evolution_Log entry
6. THE Reflector_Skill SHALL act as a blocking gate, preventing the task from proceeding to the EVOLVE phase without a PASS status
7. WHEN remediation fails after 2 attempts, THEN THE Kiro_Agent SHALL present the blocking issues to the user and request guidance

### Requirement 4: Curator Pattern Analysis Skill

**User Story:** As a developer using Kiro, I want a pattern analysis skill that detects repeating work patterns and manages the skill lifecycle, so that the system continuously evolves reusable capabilities from my work.

#### Acceptance Criteria

1. WHEN the Evolution_Loop reaches the EVOLVE phase, THEN THE Curator_Skill SHALL search the Evolution_Log for similar past tasks and classify the pattern as NEW, REPEATING(2x), REPEATING(3x+), or VARIANT
2. WHEN the Curator_Skill classifies a pattern as REPEATING(2x) or higher, THEN THE Curator_Skill SHALL evaluate the pattern for skill candidacy based on: 2 or more repetitions, documented execution, Reflector approval, and 50% or greater toil reduction
3. WHEN the Curator_Skill recommends skill creation, THEN THE Curator_Skill SHALL create a skill draft in the Incubator directory
4. THE Curator_Skill SHALL review Incubator skills for promotion readiness during each EVOLVE phase
5. THE Curator_Skill SHALL identify new best practices or framework gaps and propose Standards updates
6. THE Curator_Skill SHALL produce an output containing: pattern classification, skill recommendation (with proposed name if YES), promotion recommendations, standards updates, and an Evolution_Log entry
7. WHEN a task is a one-off occurrence, THEN THE Curator_Skill SHALL classify the pattern as NEW and refrain from recommending skill creation

### Requirement 5: Post-Task Evolution Loop Hook

**User Story:** As a developer using Kiro, I want the AUDIT and EVOLVE phases to trigger automatically after every task, so that the Evolution Loop is structurally enforced rather than relying on agent compliance.

#### Acceptance Criteria

1. WHEN the Kiro_Agent completes a task, THEN THE AgentStop_Hook SHALL fire automatically
2. WHEN the AgentStop_Hook fires, THEN THE AgentStop_Hook SHALL trigger the Reflector_Skill to audit the execution against the 5 Pillars of Integrity
3. WHEN the Reflector_Skill returns PASS, THEN THE AgentStop_Hook SHALL trigger the Curator_Skill to analyze for patterns, skill candidacy, and promotion opportunities
4. WHEN the AUDIT and EVOLVE phases complete, THEN THE AgentStop_Hook SHALL update the Evolution_Log with the session record
5. WHEN the AUDIT and EVOLVE phases complete, THEN THE AgentStop_Hook SHALL present findings to the user for approval

### Requirement 6: Context Priming Hook

**User Story:** As a developer using Kiro, I want the agent to be reminded of available skills and the Evolution Loop at the start of each prompt, so that existing skills are prioritized over manual operations.

#### Acceptance Criteria

1. WHEN a user submits a prompt, THEN THE PromptSubmit_Hook SHALL fire before task execution begins
2. WHEN the PromptSubmit_Hook fires, THEN THE PromptSubmit_Hook SHALL instruct the Kiro_Agent to check `.kiro/skills/` for certified skills relevant to the request
3. WHEN the PromptSubmit_Hook fires, THEN THE PromptSubmit_Hook SHALL remind the Kiro_Agent that the task must complete the full Evolution_Loop
4. THE PromptSubmit_Hook SHALL remain lightweight and add minimal latency to prompt processing

### Requirement 7: Skill File Validation Hook

**User Story:** As a developer using Kiro, I want skill files to be validated automatically when created or edited, so that all skills conform to the template and naming conventions without manual review.

#### Acceptance Criteria

1. WHEN a file is created or edited matching the pattern `.kiro/skills/**/*.md`, THEN THE SkillValidation_Hook SHALL fire
2. WHEN the SkillValidation_Hook fires, THEN THE SkillValidation_Hook SHALL validate the skill file against the Skill_Template for required YAML frontmatter (name and description fields)
3. WHEN the SkillValidation_Hook fires, THEN THE SkillValidation_Hook SHALL validate the skill name against the naming convention: lowercase alphanumeric characters and hyphens only, no leading or trailing hyphens
4. WHEN the SkillValidation_Hook fires, THEN THE SkillValidation_Hook SHALL verify that the skill file includes Evolution_Loop compliance documentation
5. WHEN validation identifies issues, THEN THE SkillValidation_Hook SHALL report the specific issues to the Kiro_Agent

### Requirement 8: Evolution Log Data Model

**User Story:** As a developer using Kiro, I want every task session to produce a structured Evolution Log entry, so that the institutional memory is consistent, searchable, and supports pattern detection.

#### Acceptance Criteria

1. WHEN a task session completes, THEN THE Kiro_Agent SHALL append a structured entry to the Evolution_Log containing: date (ISO 8601), task summary, execution path, reflector audit results, curator analysis, decisions and rationales, artifacts created, and git commit reference
2. THE Evolution_Log entry SHALL include the reflector audit overall status for every recorded session
3. WHEN the reflector audit overall status is REJECT, THEN THE Evolution_Log entry SHALL include non-empty remediation actions
4. WHEN the Curator_Skill recommends skill creation, THEN THE Evolution_Log entry SHALL include a non-empty recommended skill name
5. THE Evolution_Log entry SHALL record the pattern classification as one of: NEW, REPEATING(2x), REPEATING(3x+), or VARIANT
6. THE Evolution_Log SHALL operate as an append-only file, preserving all historical entries

### Requirement 9: Skill Definition Data Model

**User Story:** As a developer using Kiro, I want skill files to follow a consistent structure with validated frontmatter and compliance documentation, so that skills are discoverable, auditable, and interoperable.

#### Acceptance Criteria

1. THE Kiro_Agent SHALL store certified skills as individual `.md` files in `.kiro/skills/` with a flat directory structure
2. THE Kiro_Agent SHALL store incubating skills as individual `.md` files in `.kiro/knowledge_base/incubator/`
3. WHEN a skill is created, THEN THE skill file SHALL contain YAML frontmatter with a `name` field matching the regex `^[a-z0-9]+(-[a-z0-9]+)*$` and a `description` field of 1 to 1024 characters
4. WHEN a skill is created, THEN THE skill file SHALL contain sections for: purpose, when to use, how it works, prerequisites, input parameters, process, output, example usage, and framework compliance
5. WHEN a skill reaches CERTIFIED stage, THEN THE skill file SHALL have all 5 framework compliance fields (traceability, security, simplicity, idempotency, artifact minimalism) set to true

### Requirement 10: Skill Lifecycle Management

**User Story:** As a developer using Kiro, I want skills to progress through a defined lifecycle funnel with clear promotion criteria, so that only proven, audited skills become certified and discoverable.

#### Acceptance Criteria

1. THE Skill_Lifecycle SHALL define the stages: INCUBATOR → CANDIDATE → IMPLEMENTATION → REVIEW → CERTIFIED
2. WHEN a skill transitions between stages, THEN THE Kiro_Agent SHALL record the transition in the skill's stage history with a timestamp and reason
3. WHEN a skill is evaluated for CANDIDATE stage, THEN THE Curator_Skill SHALL verify the pattern has an occurrence count of 2 or more
4. WHEN a skill is evaluated for CERTIFIED stage, THEN THE Curator_Skill SHALL verify all 6 promotion criteria are met: adoption demonstrated, reflector audit passed, feedback positive, operational value demonstrated, maintenance owner identified, and zero blocking issues
5. THE Skill_Lifecycle SHALL enforce stage ordering, preventing any skill from skipping stages in the funnel
6. WHILE a skill is in INCUBATOR, CANDIDATE, or IMPLEMENTATION stage, THE skill SHALL remain in the Incubator directory and not be discoverable via the `.kiro/skills/` directory

### Requirement 11: User Consent and Approval Gates

**User Story:** As a developer using Kiro, I want explicit approval gates for git commits and core framework changes, so that no irreversible actions occur without my knowledge and consent.

#### Acceptance Criteria

1. WHEN the Kiro_Agent proposes a git commit, THEN THE Kiro_Agent SHALL present the commit details (files changed, message, diff) and wait for explicit user approval before executing
2. WHEN a change to the Constitution_Steering or agent mandates is proposed, THEN THE Kiro_Agent SHALL require explicit user approval before applying
3. WHEN the Kiro_Agent plans to create more than 3 files or more than 100 KB of new content in a single task, THEN THE Kiro_Agent SHALL inform the user and obtain approval before proceeding
4. WHEN the user rejects proposed changes, THEN THE Kiro_Agent SHALL iterate on the task based on user feedback and re-run the AUDIT phase
5. THE Kiro_Agent SHALL update the Evolution_Log automatically without requiring user approval, as the log is an operational record

### Requirement 12: Artifact Minimalism Enforcement

**User Story:** As a developer using Kiro, I want the framework to minimize file creation and consolidate outputs into the Evolution Log, so that the workspace remains clean and the institutional memory has a single source of truth.

#### Acceptance Criteria

1. THE Kiro_Agent SHALL consolidate all analysis, evolution insights, and recommendations into the Evolution_Log rather than creating separate files
2. WHEN a task produces multiple outputs (analysis documents, reports, snapshots), THEN THE Kiro_Agent SHALL merge them into one structured Evolution_Log entry
3. WHEN the user explicitly requests a deliverable (e.g., a checklist, a report), THEN THE Kiro_Agent SHALL create the requested file without restriction
4. THE Kiro_Agent SHALL not create new files unless explicitly requested by the user or required as the core deliverable of the task

### Requirement 13: Error Handling and Recovery

**User Story:** As a developer using Kiro, I want the framework to handle failures gracefully across all phases, so that the system remains operational and institutional memory is preserved even when errors occur.

#### Acceptance Criteria

1. WHEN the Reflector_Skill returns REJECT, THEN THE Kiro_Agent SHALL remediate the issues and re-invoke the Reflector_Skill, up to a maximum of 2 remediation attempts
2. WHEN the user rejects proposed changes, THEN THE Kiro_Agent SHALL record the rejection and iteration in the Evolution_Log, preserving institutional memory for failed attempts
3. WHEN the Curator_Skill classifies a pattern as REPEATING but the user overrides the recommendation, THEN THE Evolution_Log SHALL record both the recommendation and the user override
4. IF the AgentStop_Hook fails to fire, THEN THE Evolution_Loop_Steering SHALL instruct the Kiro_Agent to verify that AUDIT and EVOLVE phases have been executed before declaring a task complete
5. WHEN a skill does not meet all 6 promotion criteria, THEN THE Curator_Skill SHALL keep the skill in the Incubator and document the unmet criteria in the Evolution_Log

### Requirement 14: Security Enforcement

**User Story:** As a developer using Kiro, I want strict security enforcement across all framework components, so that credentials, secrets, and PII are never exposed and unaudited code is never auto-loaded.

#### Acceptance Criteria

1. THE Constitution_Steering SHALL enforce that the Kiro_Agent never logs or commits credentials, secrets, or PII
2. THE Reflector_Skill SHALL apply an automatic REJECT for any security concern detected during audit
3. WHILE a skill is in the Incubator, THE Kiro_Agent SHALL never auto-load the skill into agent context
4. WHEN a skill is promoted to CERTIFIED, THEN THE Reflector_Skill SHALL re-audit the skill to ensure no security regressions were introduced during incubation
5. THE Constitution_Steering SHALL instruct the Kiro_Agent to verify hook configuration integrity when hooks produce unexpected behavior

### Requirement 15: File Structure and Knowledge Base

**User Story:** As a developer using Kiro, I want a well-defined file structure for all framework components, so that steering files, skills, hooks, and knowledge base files are organized predictably and discoverable.

#### Acceptance Criteria

1. THE Kiro_Agent SHALL maintain the following directory structure: `.kiro/steering/` for always-on steering files, `.kiro/skills/` for certified skills, `.kiro/hooks/` for hook configurations, and `.kiro/knowledge_base/` for institutional memory files
2. THE Knowledge Base SHALL contain: EVOLUTION_LOG.md, STANDARDS.md, SKILL_TEMPLATE.md, SKILL_LIFECYCLE.md, and an `incubator/` subdirectory
3. THE Kiro_Agent SHALL maintain a flat structure for certified skills in `.kiro/skills/`, with each skill as a single `.md` file
4. THE Hook configurations SHALL be stored as JSON files in `.kiro/hooks/` with valid event references and at least one action per hook
