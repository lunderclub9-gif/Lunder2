---
name: skill-creator
description: Create, audit, and improve Agent Skills using the SKILL.md format. Use when adding project-specific skills, reusable workflows, or skill metadata and references.
---
# Skill Creator

## Required structure
- Folder name is lowercase kebab-case.
- Each skill has a SKILL.md at its root.
- YAML frontmatter contains name and description.
- The frontmatter name exactly matches the folder name.
- Description states both the skill's capability and when it should activate.

## Authoring rules
- Keep one primary domain per skill.
- Write direct, actionable instructions.
- State prerequisites, workflow, constraints, and verification.
- Separate mandatory rules from recommendations.
- Avoid vague wording, duplicate rules, and contradictory instructions.
- Link to reference files for long material instead of bloating the main skill.
- Do not include secrets, personal data, or machine-specific paths.
- Do not claim a skill is supported by an agent until tested in that agent.

## Validation checklist
1. Parse the YAML frontmatter.
2. Confirm name matches the directory.
3. Confirm description is specific and useful for discovery.
4. Check for conflicting rules with AGENTS.md and related skills.
5. Check referenced files and links.
6. Ensure examples are safe and do not contain real credentials.
7. Test activation with a realistic task prompt.

## Editing existing skills
Preserve the original purpose and useful rules. Explain substantial scope changes in the skill index or changelog. Never silently remove an owner's non-negotiable constraint.