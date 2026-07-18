---
name: smart-commit
description: Create a safe, context-aware local Git commit at the end of a development stage by combining the current conversation, repository changes, relevant documentation, project guidance, validation results, and commit history. Use when the user explicitly invokes $smart-commit or asks to commit the current work. Never push.
---

# Smart Commit

Create one safe, atomic local commit for the completed development stage.

## Use current context

- Work in the current conversation. Do not read session, rollout, or transcript files; start another `codex exec`; or delegate to sub-agents.
- Use the conversation to understand the goal, rationale, decisions, behavior changes, and visible validation results. Use Git and file contents to confirm what actually changed.
- Treat repository state as authoritative. If it conflicts with the conversation, stop and ask.
- Treat explicit invocation as authorization to create a normal local commit when scope and validation are clear. Never push.

## Inspect progressively

1. Confirm the current directory belongs to a non-bare Git repository, locate its root, and record HEAD before changing the index. Handle an unborn branch explicitly.
2. Stop for unresolved conflicts, detached HEAD, or an in-progress merge, rebase, cherry-pick, or other state that makes a normal commit unsafe. Do not repair it automatically.
3. Run:
   - `git status --short`
   - `git diff --stat` and `git diff --name-status`
   - `git diff --cached --stat` and `git diff --cached --name-status`
   - `git log --no-merges -n 20 --pretty=format:"%s"` when history exists
4. Use those summaries to select detailed diffs. Cover staged, unstaged, untracked, deleted, renamed, binary, generated, submodule, and Git LFS changes. Inspect untracked files separately because ordinary diffs omit them.
5. Check path, type, and size before reading large generated files, lock files, binaries, or broad parts of the repository.

## Select the commit scope

- Follow applicable `AGENTS.md` rules for boundaries, commit style, tests, and builds. Project rules override general style, but not this Skill's safety limits.
- Treat staged content as a candidate, not proof of ownership. Compare every staged change with the current task.
- Stage an unstaged or untracked file only after confirming its entire content belongs to the task and is safe. Never use `git add -A`, `git add .`, or another indiscriminate staging command.
- Stop when a file mixes task changes with unknown changes, or when the index contains unrelated or uncertain content. Do not guess, split hunks speculatively, unstage, or rearrange the index.
- Default to one atomic commit. Ask before creating any commit when independent tasks should be split.
- Do not modify code, documentation, or configuration merely to make the commit appear complete; report omissions or inconsistencies first.

## Check semantics and risks

- Inspect detailed diffs for changed code, configuration, tests, `README.md`, `CHANGELOG.md`, `docs/**`, and other relevant Markdown files.
- For changed documentation, read the diff and nearby sections, then verify it matches actual behavior. Read unchanged documentation only when a relevant section is necessary to understand the feature.
- Stop before committing for unclear ownership, scope mismatch, mixed changes, unrelated tasks, a non-atomic scope, documentation/behavior disagreement, failed or unavailable required validation, or suspected secrets, credentials, `.env` files, databases, unexpected binaries, large files, or uncertain generated files.
- Never repeat secret values in output. Use an existing project secret scanner when required, but do not install tools or access the network for this purpose.

## Validate

- Run the applicable checks required by `AGENTS.md` and the project, choosing validation proportional to the changes and risk.
- Reuse a previous result only when the exact successful command and result are visible in this conversation, it ran after the last relevant code, configuration, dependency, or test change, and no later change invalidated it.
- For documentation-only changes, run relevant documentation checks rather than unrelated code tests.
- Do not commit after a failed required check. Report the command and key error accurately.

## Compose and create the commit

- Match recent non-merge history: language, Conventional Commits usage, type, scope, title length, and usual body style. Ignore merges and obvious anomalous or robotic messages.
- When style is unclear or history is absent, use Chinese Conventional Commits:

  `<type>(<scope>): <简洁标题>`

  Omit scope when it cannot be determined reliably. Add a body only as useful to explain rationale, behavior, boundaries, documentation, or compatibility.
- Describe the atomic outcome; avoid vague titles or file lists. Recheck `git diff --cached` and ensure the message matches the final index.
- Create a normal local commit only when the scope is clear, safe, validated, and non-empty. Do not use `--no-verify` or bypass hooks.
- If a hook fails, preserve the state and report it. If a hook changes files, inspect the new status and do not stage them automatically.
- Never run push, force push, reset, rebase, amend, checkout, switch, stash, clean, restore, `restore --staged`, destructive recovery, or Git global configuration changes. Never delete, overwrite, or undo user changes.

## Verify and report

- Confirm HEAD advanced from the recorded value, then inspect the new hash, title, and file list.
- Run `git status --short` and leave any remaining changes uncommitted.
- Report the commit hash, title, committed files, checks run or validly reused and their results, remaining changes, and that no push occurred.
- If nothing is eligible, report the current state without an empty commit. If commit creation fails, report the failed stage, key reason, and current repository state without claiming success.
