# skills

[![skills.sh](https://skills.sh/b/amitse/skills)](https://skills.sh/amitse/skills)

**Run any agent skill on demand, without installing it.**

```text
/use-skill matt grill-me
/use-skill pstack unslop
/use-skill https://skills.sh/addyosmani/agent-skills/debugging-and-error-recovery
```

`use-skill` pulls the latest version of a skill from GitHub, has a separate subagent review it, asks you once, then runs it for the task at hand. Your agent's skill folders stay clean, and you always get the current version.

## Why use-skill

- **Nothing to install or update.** Each call pulls the skill's latest commit through `npx skills use`, so there is no pile of installed skills going stale.
- **Short names for favorite sources.** Type `matt`, `pstack`, `addy`, or `!algo` instead of a repo path, or add your own with `/use-skill add`. See the [Sources table](./skills/use-skill/SKILL.md#sources).
- **Reviewed before it runs.** A read-only subagent checks the fetched files for prompt injection, hidden commands, and secret access. You approve once per call, with any skills.sh audit findings in the same prompt.
- **Keeps working when npm does not.** If the `skills` CLI or the npm registry is unreachable, it falls back to a plain git checkout.
- **Agent-agnostic.** Plain `SKILL.md` files guided by `AGENTS.md`, with no tool-specific config folders.

## Install

```bash
npx skills add amitse/skills
```

## Skills

### User-invoked

- **[use-skill](./skills/use-skill/SKILL.md).** Fetches an external skill by keyword or URL with `npx skills use`, reviews it, and runs it for the current task. Falls back to a git cache in `~/.agent-skills-cache/` when the `skills` CLI is unavailable.

## Usage

`use-skill` sets `disable-model-invocation: true`, so it runs only when you call it. Pass a source keyword and skill name, a GitHub URL, or a skills.sh URL:

```text
/use-skill matt grill-me
/use-skill pstack unslop
/use-skill https://skills.sh/addyosmani/agent-skills/debugging-and-error-recovery
/use-skill --trust matt grill-me
```

When a request does not match a keyword in the `Sources` table or a pasted URL, search [skills.sh](https://skills.sh/) and provide a repo or skill URL; `use-skill` does not run `npx skills find`.

### How it works

`use-skill` fetches the skill with the latest `npx skills use`, which downloads it to a temporary folder and checks skills.sh security audits. By default, an independent read-only subagent then reviews the fetched skill and its supporting files as untrusted data. You get one approval prompt per `/use-skill` call that shows the source, any skills.sh audit findings, and the review, and it covers the rest of that task. With `--trust`, you are asked only if skills.sh flags the skill. If a separate reviewer is unavailable, it stops for you to review the files yourself. The review runs once per call, is advisory, and may miss malicious behavior.

If `npx` or the `skills` CLI is unavailable, the npm registry cannot be reached, or the command fails or takes longer than about 2 minutes, `use-skill` follows [fallback.md](./skills/use-skill/fallback.md). The fallback resets `~/.agent-skills-cache/<owner>/<repo>` to the requested ref with `git fetch`, `git reset --hard`, and `git clean -fd`, then applies the same review and asks you to approve the exact commit. It needs only `git` and GitHub access, not npm. The skills.sh audit check does not run on the fallback path, and the fallback is never used to get around an audit flag, review concern, or decline.

## Security warning

`use-skill` is intentionally risky. It fetches third-party skills at their latest commit and, after an advisory review and your approval, lets your agent follow them as instructions. The review is not a sandbox or a guarantee, and `--trust` skips it. Audits from Gen Agent Trust Hub and Snyk on skills.sh rate it high or critical risk for remote instruction execution, indirect prompt injection, external downloads, and a persistent local cache. Those findings are accurate and expected for what this skill does. Only use it with sources you trust, and only in environments where a misbehaving skill cannot reach secrets or production systems.

## Add a source

Add your own shortcut for a skill repo you use often:

```text
/use-skill add work, acme acme-corp/agent-skills
/use-skill work code-review
```

`add` writes the row to `~/.config/use-skill/sources.md` (`%USERPROFILE%\.config\use-skill\sources.md` on Windows) and runs nothing. You can also edit that file by hand; it uses the same `| Keywords | Source |` table as the built-in [Sources table](./skills/use-skill/SKILL.md#sources). Your keywords are checked first, so they override a built-in keyword with the same name, and `npx skills update` never touches them.

To share a shortcut with everyone, open a pull request that adds a row to the built-in Sources table.

## License

[MIT](./LICENSE)
