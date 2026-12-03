---
name: use-skill
description: Fetch the latest version of an external skill by repo keyword or URL, cache it locally, and run it on demand.
disable-model-invocation: true
---

# use-skill

Run an external skill on demand from its latest GitHub commit without installing it into agent skill directories.

## Steps

1. **Resolve the repo.** Treat the Sources table as the primary source of truth: match any keyword in the user's request (case-insensitive), or extract `<owner>/<repo>` (and optional subpath) from a GitHub or `skills.sh` URL. If neither matches, search GitHub or `skills.sh` for the requested skill repository; if still not found or ambiguous, list candidates and stop.
2. **Sync to latest.** Cache the repo at `~/.agent-skills-cache/<owner>/<repo>` (Windows: `%USERPROFILE%\.agent-skills-cache\<owner>\<repo>`). Always update to remote `HEAD` before reading any skill:
   - Existing folder: `git -C <cache> fetch --depth 1 origin && git -C <cache> reset --hard FETCH_HEAD`
   - New folder: `git clone --depth 1 https://github.com/<owner>/<repo>.git <cache>`
3. **Match the skill.** Search `**/SKILL.md` inside `<cache>` (scoped to the subpath when specified) and pick the best match for the skill name or topic in the user's request. If no skill matches or the match is ambiguous, list the available skills and stop.
4. **Announce and execute.** Print a one-line notice with the skill name, GitHub link, and short commit SHA (for example: `🌐 Using <skill>: https://github.com/<owner>/<repo>/blob/main/<path> (<sha>)`), then read the cached `SKILL.md` (and any sibling files it references) and follow it for the user's task. Keep all files inside `~/.agent-skills-cache/`.

## Sources

| Keywords | Source |
| --- | --- |
| `matt`, `pocock`, `mattpocock` | `mattpocock/skills` |
| `pstack`, `poetato`, `lauren` | `cursor/plugins` (`pstack/`) |
| `addy`, `osmani`, `addyosmani` | `addyosmani/agent-skills` |
