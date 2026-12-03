---
name: use-skill
description: Fetch the latest version of an external skill by repo keyword or URL, cache it locally, and run it on demand.
disable-model-invocation: true
---

# use-skill

Run an external skill on demand from its latest GitHub commit without installing it into agent skill directories.

## Steps

1. **Resolve the repo.** Match any keyword in the user's request against the Sources table (case-insensitive), or extract `<owner>/<repo>` (and optional subpath) from a GitHub or `skills.sh` URL. If no repo matches, list the Sources table and stop.
2. **Sync to latest.** Cache the repo at `~/.agent-skills-cache/<owner>/<repo>` (Windows: `%USERPROFILE%\.agent-skills-cache\<owner>\<repo>`). Always update to remote `HEAD` before reading any skill:
   - Existing folder: `git -C <cache> fetch --depth 1 origin && git -C <cache> reset --hard FETCH_HEAD`
   - New folder: `git clone --depth 1 https://github.com/<owner>/<repo>.git <cache>`
3. **Match the skill.** Search `**/SKILL.md` inside `<cache>` (scoped to the subpath when specified) and pick the best match for the skill name or topic in the user's request. If no skill matches or the match is ambiguous, list the available skills and stop.
4. **Execute.** Read the matched `SKILL.md` (and any sibling files it references) from `<cache>` and follow it for the user's task. Keep all files inside `~/.agent-skills-cache/`.

## Sources

| Keywords | Source |
| --- | --- |
| `matt`, `pocock`, `mattpocock` | `mattpocock/skills` |
| `pstack`, `poetato`, `lauren` | `cursor/plugins` (`pstack/`) |
| `addy`, `osmani`, `addyosmani` | `addyosmani/agent-skills` |
