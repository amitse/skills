# skills

[![skills.sh](https://skills.sh/b/amitse/skills)](https://skills.sh/amitse/skills)

This repository holds agent skills with instructions in `AGENTS.md` and no tool-specific config folders.

## Install

Install with [skills.sh](https://skills.sh):

```bash
npx skills add amitse/skills
```

## Skills

### User-invoked

- **[use-skill](./skills/use-skill/SKILL.md).** Fetches the latest commit of an external skill from GitHub by keyword or URL, caches it in `~/.agent-skills-cache/`, and runs it for the current task.

## Security warning

`use-skill` is intentionally unsafe. It fetches third-party skills from GitHub at their latest commit and lets your agent follow them as instructions, with no pinning, review, or sandboxing. Audits from Gen Agent Trust Hub and Snyk on skills.sh rate it high or critical risk for remote instruction execution, indirect prompt injection, external downloads, and a persistent local cache. Those findings are accurate and expected for what this skill does. Only use it with sources you trust, and only in environments where a misbehaving skill cannot reach secrets or production systems.

## Usage

`use-skill` sets `disable-model-invocation: true`, so agents never load it on their own. Invoke it by name with a source keyword, a GitHub URL, or a skills.sh URL:

```text
/use-skill matt grill-me
/use-skill pstack unslop
/use-skill https://skills.sh/addyosmani/agent-skills/debugging-and-error-recovery
```

When a request does not match a keyword in the `Sources` table or a pasted URL, `use-skill` searches skills.sh with `npx skills find` and asks you to confirm the repository before fetching it.

Each run resets `~/.agent-skills-cache/<owner>/<repo>` to the remote `HEAD` with `git fetch`, `git reset --hard`, and `git clean -fd` before reading any skill. Downloaded skill files stay in that cache directory.
