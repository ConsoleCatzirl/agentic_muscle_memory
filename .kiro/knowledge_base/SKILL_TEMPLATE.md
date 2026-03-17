---
name: example-skill
description: Brief description of what this skill does (1-1024 characters)
---

# Example Skill Template

This is the canonical template for creating new skills in the Agentic Muscle Memory framework. All skills — whether incubating or certified — must follow this structure.

## Purpose

Clear, concise explanation of what this skill does and the problem it solves.

## When to Use

Describe the scenarios where this skill should be loaded and used. Help agents understand when to invoke this skill via `discloseContext`.

## How It Works

Step-by-step explanation of how the skill operates. Include any important context about dependencies, prerequisites, or assumptions.

### Prerequisites

- List any required setup
- Document dependencies
- Note any configuration needed

### Input Parameters

If your skill accepts parameters, document them here:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| param1 | string | yes | Description of param1 |
| param2 | boolean | no | Description of param2 |

### Process

Walk through the main steps the skill performs:

1. Step one — describe the first action
2. Step two — describe the next action
3. Step three — describe the final action

## Output

Describe what the skill delivers:
- What artifact(s) are produced?
- What format are results in?
- How can agents use the output?

## Example Usage

Provide a concrete example of using this skill:

```
discloseContext({ name: "example-skill" })
```

### Expected Result

Show what the output looks like when the skill completes successfully.

## Framework Compliance

This skill follows Evolution Loop principles:

- ✅ **Traceability** — All operations logged in EVOLUTION_LOG
- ✅ **Security** — No credentials/secrets embedded
- ✅ **Simplicity** — Single, well-defined purpose
- ✅ **Idempotency** — Safe to run multiple times
- ✅ **Artifact Minimalism** — Produces only necessary outputs

---

## Creating Your Own Skill

**To create a new skill:**

1. Create a file at `.kiro/skills/<skill-name>.md` (certified) or `.kiro/knowledge_base/incubator/<skill-name>.md` (incubating)
2. Add valid YAML frontmatter with required fields:
   - `name` — must match regex `^[a-z0-9]+(-[a-z0-9]+)*$` (lowercase alphanumeric with hyphens, no leading/trailing hyphens)
   - `description` — 1 to 1024 characters
3. Include all required sections: Purpose, When to Use, How It Works (with Prerequisites, Input Parameters, Process), Output, Example Usage, Framework Compliance
4. Document all 5 framework compliance fields (traceability, security, simplicity, idempotency, artifact minimalism)
5. Verify compliance with Evolution Loop principles

**Validation checklist:**
- [ ] Name matches regex `^[a-z0-9]+(-[a-z0-9]+)*$` (lowercase alphanumeric, hyphens only, no leading/trailing hyphens)
- [ ] `description` is 1-1024 characters
- [ ] Frontmatter is valid YAML
- [ ] All required sections are present (purpose, when to use, how it works, prerequisites, input parameters, process, output, example usage, framework compliance)
- [ ] All 5 framework compliance fields are documented
- [ ] For certified skills: all 5 compliance fields are ✅ true
- [ ] Purpose and usage are clear
- [ ] Examples are provided

**Skill naming examples:**
- ✅ `reflector` — valid
- ✅ `api-client` — valid
- ✅ `data-migration-tool` — valid
- ❌ `My_Skill` — invalid (uppercase, underscores)
- ❌ `-leading-hyphen` — invalid (leading hyphen)
- ❌ `trailing-` — invalid (trailing hyphen)

**For more details:**
- See `.kiro/steering/constitution.md` for framework principles
- See `.kiro/knowledge_base/STANDARDS.md` for project conventions
- See `.kiro/knowledge_base/SKILL_LIFECYCLE.md` for lifecycle stages and promotion criteria
- See `.kiro/knowledge_base/EVOLUTION_LOG.md` for pattern history
