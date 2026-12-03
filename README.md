# skills

[![skills.sh](https://skills.sh/b/amitse/skills)](https://skills.sh/amitse/skills)

Minimal, agent-agnostic skills repository.

## Install

Install with [skills.sh](https://skills.sh):

```bash
npx skills add amitse/skills
```

## Skills

### User-invoked

- **[use-skill](./skills/use-skill/SKILL.md)**: Fetch the latest version of an external skill by repo keyword or URL, cache it ephemerally in `~/.agent-skills-cache/`, and run it on demand.

## Usage

Invoke `use-skill` explicitly (it sets `disable-model-invocation: true` so it never auto-triggers):

```text
/use-skill matt grill-me
/use-skill pstack unslop
/use-skill https://skills.sh/addyosmani/agent-skills/debugging-and-error-recovery
```

`~/.agent-skills-cache/` is an ephemeral cache: each run hard-resets and cleans the cached repo to the latest remote commit before reading any skill.
