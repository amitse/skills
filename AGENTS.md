# AGENTS.md

Agent-agnostic skills repository installed with `npx skills add amitse/skills`.

## Conventions

- Put each skill in `skills/<kebab-case-name>/SKILL.md` with YAML frontmatter containing `name` (matching the folder name) and `description`.
- Keep repository guidance in `AGENTS.md` only. Do not add harness-specific files or directories (such as `CLAUDE.md`, `.claude/`, `.cursor/`, `.codex/`, or `.gemini/`).
- Default new skills to user-invoked by setting `disable-model-invocation: true` and writing a one-line human-facing `description`. Omit `disable-model-invocation` only when the agent must trigger the skill autonomously.
- When adding, renaming, or removing a skill, update the skill list in `README.md`.
- Write plain prose without em dashes.
