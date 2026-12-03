---
name: use-skill
description: Fetch the latest version of a skill from GitHub or skills.sh by catalog key or URL, cache it locally, and run it on demand.
disable-model-invocation: true
---

# use-skill

Load and run an external skill on demand without permanently installing it into agent skill directories.

## Steps

### 1. Resolve the skill source

Inspect the user's argument (a catalog key, a GitHub URL, or a `skills.sh` URL):

- **Catalog key**: Look up the key in the Catalog table below and use its mapped source.
- **`skills.sh` URL** (`https://skills.sh/<owner>/<repo>/<skill>`): Map to `https://github.com/<owner>/<repo>` and locate `<skill>/SKILL.md` (check `skills/<skill>/SKILL.md`, `skills/*/<skill>/SKILL.md`, or `<skill>/SKILL.md` on the default branch).
- **GitHub URL**: Parse `<owner>/<repo>`, optional ref (default branch when omitted), and the skill folder path (strip trailing `/SKILL.md` if a file URL was passed).

Completion criterion: you have an exact `<owner>/<repo>`, ref, skill folder path, and local slug. If the argument is neither a URL nor a known catalog key, stop and print the available keys from the Catalog table.

### 2. Fetch the latest version to the user cache

Target directory:

- macOS / Linux: `~/.agent-skills-cache/<slug>/`
- Windows: `%USERPROFILE%\.agent-skills-cache\<slug>\`

Always fetch fresh files from GitHub and overwrite any existing cached copy in that folder:

1. Create or clear the target cache folder for `<slug>`.
2. Download `SKILL.md` and every sibling file in the skill folder (using `gh api` when authenticated, or raw GitHub URLs / `git` shallow fetch as fallback).
3. Verify `SKILL.md` exists and is non-empty in the cache folder. If fetching fails, report the exact URL and error and stop.

### 3. Run the cached skill

Read the cached `SKILL.md` (and any sibling files it references) from `~/.agent-skills-cache/<slug>/` and execute its instructions for the user's task. Keep the skill inside `~/.agent-skills-cache/` only so it stays temporary and never auto-triggers in future sessions.

## Catalog

Add or edit key-value pairs here. Keys are the short names you pass to `/use-skill <key>`.

| Key | Source |
| --- | --- |
| `grill-me` | `https://github.com/mattpocock/skills/tree/main/skills/productivity/grill-me` |
| `tdd` | `https://github.com/mattpocock/skills/tree/main/skills/engineering/tdd` |
| `writing-for-agents` | `https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents` |
| `debugging` | `https://github.com/addyosmani/agent-skills/tree/main/skills/debugging-and-error-recovery` |
