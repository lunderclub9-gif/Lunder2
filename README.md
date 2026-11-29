# LUNDER Agent Skills

A reusable Agent Skills library for building and maintaining LUNDER'S 3D STUDIO with Freebuff and other compatible coding agents.

## What is included

- 19 skills from the supplied `LUNDERS_SKILLS_PACKAGE.md` (6 foundational/technical skills and 13 LUNDER-specific skills).
- 4 additional LUNDER skills: database architecture, visual QA, SEO & growth, and deployment operations.
- `AGENTS.md` with repository-wide operating rules.
- Freebuff setup and activation guide.

## Freebuff location

Skills are stored in `.agents/skills/<skill-name>/SKILL.md`. Open this repository as the project in Freebuff. The agent should discover skill folders and load relevant skills when their descriptions match the task. The skills are instructions, not executable plugins and do not change a website by themselves.

## Important

The Master Project Prompt remains the source of truth for product requirements. This repository contains working methods and quality rules; it does not replace the master specification. Keep secrets and production environment files out of this repository.

## Skill groups

See [SKILLS-INDEX.md](./SKILLS-INDEX.md) for the full inventory and [docs/FREEBUFF-SETUP.md](./docs/FREEBUFF-SETUP.md) for setup instructions.

## License and upstream references

The six foundational skills are project-focused adaptations based on the supplied LUNDER skills specification and its referenced upstream projects. Consult each upstream project's license before redistributing its original files:
- [Anthropic Skills](https://github.com/anthropics/skills)
- [Code Review Skill](https://github.com/awesome-skills/code-review-skill)

The 17? Actually 13 LUNDER-specific skills plus 4 additional skills are original LUNDER project instructions in this repository.
