# use-skill fallback: git cache

Use this flow only when `SKILL.md` Step 2 sends you here because the `skills` CLI is unavailable or failed. Never use it to get around a skills.sh audit flag, a review concern, or a user decline. Keep the source, skill, and `--trust` choice from `SKILL.md` Step 1.

1. **Sync the source.** Use `<home>/.agent-skills-cache/<owner>/<repo>` with shell-appropriate paths and quoting. Sync the requested ref (default `HEAD`) before reading any file:
   - Existing folder: run `git -C <cache> fetch --depth 1 origin <ref>`, then `git -C <cache> reset --hard FETCH_HEAD`, then `git -C <cache> clean -fd`.
   - New folder: run `git clone --depth 1 https://github.com/<owner>/<repo>.git <cache>` (and fetch/reset to `<ref>` when not `HEAD`).
   - If sync fails, stop and report the error instead of reading stale files. Do not run scripts, hooks, package managers, or other code from the fetched repo during sync or review.
2. **Match the skill.** Search `**/SKILL.md` inside `<cache>` (scoped to the subpath when specified) and pick the best match for the skill name or topic in the user's request. If no skill matches or the match is ambiguous, list the available skills and stop. Record the full commit SHA with `git -C <cache> rev-parse HEAD`; use this exact commit for review and execution.
3. **Review before execution.** Follow `SKILL.md` Step 3 against the cached checkout. The single approval must name this exact full SHA and say that the skills.sh audit check did not run on this path. With `--trust`, do not ask; just say the audit check and review were skipped.
4. **Announce and execute.** For an approved source, print a one-line notice with the exact commit: `🌐 Using <skill> (git fallback): https://github.com/<owner>/<repo>/blob/<full-sha>/<path>`. Only now read and follow the matched `SKILL.md` for the user's task. The approval covers this whole `/use-skill` call; do not ask again on later turns. Resolve any delegated skills or referenced repo files from the same checkout first. Keep downloaded skill files in the cache only; write task outputs to the workspace as normal. If `--trust` was supplied, clearly say that review and approval were skipped.
