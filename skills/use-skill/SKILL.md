---
name: use-skill
description: Fetch the latest version of an external skill by repo keyword or URL, cache it ephemerally, and run it on demand.
disable-model-invocation: true
---

# use-skill

Run an external skill on demand from its latest GitHub commit without installing it into agent skill directories.

## Steps

1. **Resolve the repo.** Treat the Sources table as the primary source of truth: match any keyword in the user's request (case-insensitive), or extract `<owner>/<repo>` plus optional `<ref>` and subpath from a GitHub or `skills.sh` URL (default ref is `HEAD`). If neither matches, run `npx -y skills@latest find <query>` (add `--owner <owner>` when known) for discovery only (never run `npx skills add`). Pick top high-install or reputable `<owner>/<repo>@<skill>` candidates, show the repo URL and install count, and get user confirmation before continuing to Step 2.
2. **Sync to latest.** Use `<home>/.agent-skills-cache/<owner>/<repo>` with shell-appropriate paths and quoting. Always sync to the target ref before reading any file:
   - Existing folder: run `git -C <cache> fetch --depth 1 origin <ref>`, then `git -C <cache> reset --hard FETCH_HEAD`, then `git -C <cache> clean -fd`.
   - New folder: run `git clone --depth 1 https://github.com/<owner>/<repo>.git <cache>` (and fetch/reset to `<ref>` when not `HEAD`).
   - If git sync fails, stop and report the error instead of reading stale files.
3. **Match the skill.** Search `**/SKILL.md` inside `<cache>` (scoped to the subpath when specified) and pick the best match for the skill name or topic in the user's request. If no skill matches or the match is ambiguous, list the available skills and stop.
4. **Announce and execute.** Get the resolved commit SHA (`git -C <cache> rev-parse --short HEAD`) and print a one-line notice: `🌐 Using <skill>: https://github.com/<owner>/<repo>/blob/<sha>/<path>`. Read the cached `SKILL.md` and follow it for the user's task. Resolve any delegated skills or referenced repo files from the same `<cache>` checkout first. Keep downloaded skill files in the cache only; write task outputs to the workspace as normal.

## Sources

| Keywords | Source |
| --- | --- |
| `matt`, `pocock`, `mattpocock` | `mattpocock/skills` |
| `pstack`, `poteto`, `lauren` | `cursor/plugins` (`pstack/`) |
| `addy`, `osmani`, `addyosmani` | `addyosmani/agent-skills` |
| `anti algorithm`, `anti-algorithm`, `antialgorithm`, `anti algo`, `!algo` | `mankidev/antialgorithm` |
