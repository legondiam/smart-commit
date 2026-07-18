---
name: smart-commit
description: Create a safe, context-aware local Git commit at the end of a development stage by combining the current conversation, repository changes, relevant documentation, project guidance, validation results, and commit history. Use when the user explicitly invokes $smart-commit or asks to commit the current work. Never push.
---

# Smart Commit

Create one safe, atomic local commit from the current stage of work. Treat the current conversation as the source of intent and the repository as the source of truth.

## Preserve the current context

- Work in the current conversation. Do not launch `codex exec`, spawn subagents, or delegate the commit.
- Use the user's goal, rationale, corrections, design decisions, behavior changes, and visible validation results.
- Do not inspect Codex session, rollout, or transcript files to reconstruct context.
- Treat explicit invocation as authorization for a normal local commit when scope is clear and validation passes. Do not ask for routine confirmation.
- If conversation and repository state disagree, trust the repository state and pause for clarification.

## Inspect the repository progressively

1. Confirm the current directory is inside a non-bare Git repository and locate its root.
2. Record the current `HEAD`; handle an unborn branch without assuming a commit exists.
3. Stop for unresolved conflicts, detached `HEAD`, or an in-progress merge, rebase, cherry-pick, or similarly unsafe operation. Do not repair repository state.
4. Inspect lightweight summaries first:
   - `git status --short`
   - `git diff --stat` and `git diff --name-status`
   - `git diff --cached --stat` and `git diff --cached --name-status`
   - `git log --no-merges -n 20 --pretty=format:"%s"` when history exists
5. Use the summaries to select relevant detailed diffs. Do not indiscriminately read the whole repository, large generated files, lockfiles, or binary content.
6. Account for staged, unstaged, untracked, deleted, renamed, binary, generated, submodule, and Git LFS changes. Inspect untracked content separately because ordinary diffs omit it.

## Determine intent and scope

- Use the conversation to explain why the change exists; use diffs and files to verify what changed.
- Follow applicable `AGENTS.md` instructions for commit style, file boundaries, builds, tests, and validation. Project rules override this skill's style fallback, but never its safety boundaries.
- Treat staged content as a candidate, not proof that it belongs to the current task. Compare it with the conversation and diff.
- Stage an unstaged or untracked file only when its entire relevant content has been inspected, clearly belongs to the task, and is safe to commit.
- Never run `git add -A`, `git add .`, or another command that stages the entire worktree indiscriminately.
- If one file mixes task-related hunks with user or uncertain hunks, do not stage the whole file or guess at a split. Ask the user to determine or prepare the staged scope.
- If the index already contains unrelated or uncertain content, do not unstage, rearrange, or bypass it. Pause and explain the conflict.
- Default to one atomic commit. If changes represent independent tasks, ask whether to split before creating any commit.
- Do not edit code, documentation, or configuration merely to make the prospective commit appear complete. Report omissions or inconsistencies first.

## Read relevant documentation

- Consider changed `README.md`, `CHANGELOG.md`, `docs/**`, tests, configuration, and other task-relevant Markdown files when determining semantics and writing the message.
- When documentation changed, inspect its diff and nearby sections and verify that it agrees with implemented behavior.
- When unchanged documentation is necessary to understand feature intent, read only relevant sections rather than the full document.

## Stop on ambiguity or risk

Pause before staging or committing when any of these applies:

- Change ownership cannot be inferred reliably from the conversation and repository.
- Staged content conflicts with the task or a file contains mixed-origin hunks.
- The scope contains unrelated tasks or cannot form a clear atomic commit.
- Documentation and behavior disagree.
- Required validation fails or cannot run.
- Content may include secrets, tokens, passwords, certificates, private keys, `.env` data, databases, unexpected binaries, unusually large files, or uncertain generated output.

Do not reveal suspected secret values. Report only the path and risk category. Use an existing project secret scanner when required, but do not install tools or access the network for this workflow.

## Validate proportionately

- Run the checks required by `AGENTS.md` and checks proportionate to the changed behavior and risk.
- Reuse a prior successful result only when the exact command and result are visible in the current conversation, it ran after the last relevant code, configuration, dependency, or test change, and no later change invalidated it.
- For documentation-only changes, avoid unrelated code tests but run applicable documentation checks.
- Do not commit when required validation fails. Report the failed command and concise error evidence.

## Compose the message

- Match the repository's recent non-merge commit language, Conventional Commit usage, scope conventions, title length, and body style. Ignore obvious bot or anomalous commits.
- If history is absent or inconclusive, use Chinese Conventional Commits:

  `<type>(<scope>): <简洁标题>`

  Omit the scope when it cannot be inferred reliably; never invent one.
- Describe the atomic outcome rather than listing filenames or using vague phrases such as "update code".
- Add a body when useful to explain rationale, behavioral changes, important boundaries, documentation updates, or compatibility impact.
- Immediately before committing, inspect the final `git diff --cached` and ensure the message describes exactly that content.

## Commit safely

Commit only when the scope is clear, every staged change matches the task, risks are resolved, required validation passes, and the message matches the final index.

- Create a normal local commit without routine reconfirmation.
- Do not create an empty commit.
- Do not use `--no-verify`; do not bypass Git hooks.
- If a hook fails, preserve the state and report the failure. If a hook modifies files, re-inspect status and do not stage the hook's changes automatically.
- Never run push, force push, reset, rebase, amend, checkout, switch, stash, clean, restore, or `restore --staged`.
- Never modify global Git configuration, delete files, overwrite changes, or attempt destructive recovery.

## Verify and report

After a successful commit:

1. Confirm that `HEAD` advanced from the recorded value.
2. Inspect the new commit's hash, title, and file scope.
3. Run `git status --short` and leave remaining changes untouched.
4. Report the commit hash, title, committed files, checks run or reused with results, remaining uncommitted changes, and that no push occurred.

If nothing is safe and eligible to commit, report the state without creating an empty commit. If the commit fails, report the failed stage, concise reason, and current repository state without claiming success.
