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

`use-skill` is intentionally risky. It fetches third-party skills from GitHub at their latest commit and, after an advisory review and your approval, lets your agent follow them as instructions. The review is not a sandbox or a guarantee, and `--trust` skips it. Audits from Gen Agent Trust Hub and Snyk on skills.sh rate it high or critical risk for remote instruction execution, indirect prompt injection, external downloads, and a persistent local cache. Those findings are accurate and expected for what this skill does. Only use it with sources you trust, and only in environments where a misbehaving skill cannot reach secrets or production systems.

## Usage

`use-skill` sets `disable-model-invocation: true`, so agents never load it on their own. Invoke it by name with a source keyword, a GitHub URL, or a skills.sh URL:

```text
/use-skill matt grill-me
/use-skill pstack unslop
/use-skill https://skills.sh/addyosmani/agent-skills/debugging-and-error-recovery
/use-skill --trust matt grill-me
```

By default, `use-skill` asks an independent read-only subagent to review the matched skill and referenced repository files as untrusted data. It presents the review and asks you to approve the exact commit before following its instructions. If a separate reviewer is unavailable, it stops for you to review the commit yourself. The review runs every time, is advisory, and may miss malicious behavior. A leading `--trust` explicitly skips review and approval.

When a request does not match a keyword in the `Sources` table or a pasted URL, search [skills.sh](https://skills.sh/) and provide a repo or skill URL; `use-skill` does not run `npx skills find`.

Each run resets `~/.agent-skills-cache/<owner>/<repo>` to the requested ref with `git fetch`, `git reset --hard`, and `git clean -fd` before reading any skill. Downloaded skill files stay in that cache directory.
