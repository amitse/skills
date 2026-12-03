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

## Usage

`use-skill` sets `disable-model-invocation: true`, so agents never load it on their own. Invoke it by name with a source keyword, a GitHub URL, or a skills.sh URL:

```text
/use-skill matt grill-me
/use-skill pstack unslop
/use-skill https://skills.sh/addyosmani/agent-skills/debugging-and-error-recovery
```

When a request does not match a keyword in the `Sources` table or a pasted URL, `use-skill` searches skills.sh with `npx skills find` and asks you to confirm the repository before fetching it.

Each run resets `~/.agent-skills-cache/<owner>/<repo>` to the remote `HEAD` with `git fetch`, `git reset --hard`, and `git clean -fd` before reading any skill. Downloaded skill files stay in that cache directory.
