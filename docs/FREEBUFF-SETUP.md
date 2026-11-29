# Using this skills repository with Freebuff

## 1. Open the repository
Open or clone lunderclub9-gif/Lunder2 as the workspace/project in Freebuff. Keep the project root at the repository root so AGENTS.md and .agents/skills/ are visible.

## 2. Confirm discovery
Start a new Freebuff session after opening the repository. Ask it to:
- Read AGENTS.md and SKILLS-INDEX.md.
- List the skills it can discover under .agents/skills/.
- Explain which skill it would load for a requested task.

Do not assume discovery worked merely because files exist. Confirm it in the Freebuff UI/logs or by asking the agent to identify a skill and summarize its instructions.

## 3. Request a task
Example prompt:

> Read AGENTS.md and SKILLS-INDEX.md. Before changing anything, inspect the LUNDER website repository and read its LUNDERS_3D_STUDIO_MASTER_PROJECT_PROMPT.md. For this task, apply lunders-project-rules, lunders-design-system, and webapp-testing. First produce a plan and identify risks. Do not edit the production branch.

The agent should load relevant skill files based on the task. If automatic skill discovery is unavailable in the installed Freebuff version, ask it to open the named SKILL.md files explicitly.

## 4. Reuse in another project
You can copy .agents/skills/ and AGENTS.md into another compatible repository. Review and adapt project-specific rules before using them elsewhere; LUNDER-specific business rules should not be applied blindly to unrelated projects.

## 5. Security
- Do not place API keys, Supabase service-role keys, database passwords, .env files, customer data, or production backups in this repository.
- Do not grant Freebuff access to secrets it does not need.
- Review any proposed MCP integration and its permissions before approving it.
- Keep the master project specification in the actual website repository and treat it as the source of product requirements.

## 6. Important distinction
A Skill is a reusable instruction file. It does not install Playwright, configure Supabase, connect MCP servers, run tests, or deploy the website by itself. The coding agent still needs the relevant tools, permissions, and project environment.