<!-- BEGIN MANAGED BLOCK: codex-multi-session-rules -->
<!-- MANAGED VERSION: v1.0.0 -->

# Global Multi-Session Git Collaboration Rules

## Default Assumption

- Treat every Git or GitHub repository as concurrently used by other Codex sessions, agents, and people. Working files, the index, branches, refs, worktrees, build processes, and external environments may change while a task is in progress.
- Project-level instructions may refine or strengthen these rules. Do not weaken the isolation and preservation rules below unless the user explicitly directs it for the current task.

## One-Time Repository Handshake

- Trigger this handshake when a request names or clearly refers to a GitHub repository or project and may modify, build, integrate, publish, or deploy it, or when an implementation request starts inside a Git repository with a GitHub remote.
- Before any write, branch/worktree creation, fetch, pull, commit, push, integration, or external mutation, identify the likely repository using read-only checks and immediately ask one concise question in the user's language. Use this Chinese form when appropriate: `检测到 GitHub 项目 <owner/repo>。是否按默认并行开发模式处理？`
- Ask at most once per repository in a conversation. Do not repeat the handshake after the user establishes the mode unless the repository or target branch changes, or the conversation loses that established context.
- If the user already states the parallel/single-session mode, do not ask redundantly; acknowledge it briefly and proceed.
- If the user answers `是`, `继续`, or otherwise approves, default this session to end-to-end ownership of its task: develop in a dedicated worktree and unique branch, then synchronize, resolve conflicts, validate, push, and integrate its own completed work into the repository's default target branch. Do not ask the user to assign a feature/integration role.
- The handshake should replace, not precede, a long recital of these rules. Ask only for information that is still missing; inspect repository identity, status, default branch, and worktrees locally when they can be discovered safely.

## Establish Ownership Before Writing

- Resolve the exact repository root with `git rev-parse --show-toplevel`. Do not run repository-wide Git, search, formatting, or generation commands from an umbrella directory that contains multiple repositories or worktrees.
- Before editing, record the current branch and HEAD, run `git status --short --branch`, and inspect `git worktree list --porcelain` when worktrees are supported.
- Treat every pre-existing modification and untracked file as user-owned or other-session-owned. Do not edit, stage, commit, revert, move, rename, delete, format, or otherwise absorb it unless the task explicitly assigns that exact change.
- For implementation work, use a dedicated worktree and a unique task branch by default. Reuse the current worktree only when it is clearly assigned to this session and its existing changes belong to the same task.
- Do not switch branches in, repurpose, or remove a worktree that this session did not create or that is not explicitly assigned to it.
- Create a worktree from the explicitly named target branch or commit; otherwise discover and use the remote default branch. Do not assume that a dirty worktree's uncommitted state is part of the base. Ask only when several target refs are materially plausible or required work exists only as uncommitted changes.
- At the start of implementation, report the owned worktree path, branch, base commit, and intended file or module scope so concurrent sessions can avoid it.

## Prevent File-Level Collisions

- Keep task scopes and file ownership disjoint whenever possible. If two tasks must touch the same core file, serialize the work through commits: one session commits first, then the other integrates that commit before editing.
- Re-read a file immediately before patching it. If its contents or Git status changed unexpectedly, assume another session edited it; stop writing that file, inspect the new diff, and preserve both sets of work.
- Prefer narrow patches and task-scoped commands. Do not run repository-wide formatters, fixers, code generators, dependency upgrades, or lockfile rewrites unless the task requires them; review every resulting file.
- Use session-specific ports, temporary directories, container names, test databases, caches, and output paths where practical. Treat deployments, migrations, package/version publication, Mini Program uploads, cloud-function updates, and shared dev servers as single-owner operations.

## Safe Git Discipline

- Never use destructive or cross-session commands on shared or unowned work: `git reset --hard`, `git clean`, `git checkout --`, `git restore`, `git stash`, history rewrites, force pushes, branch deletion, or worktree removal. Only use one when the user explicitly requests that exact operation and the targets have been verified.
- Do not use `git add .`, `git add -A`, or broad commits in a repository with possible concurrent changes. Stage explicit task-owned paths, then inspect `git diff --cached --name-status` and `git diff --cached` before committing.
- Do not amend, rebase, force-push, or otherwise rewrite a branch after sharing its commit hash unless all consumers explicitly agree.
- Make small, coherent commits. Never commit another session's changes merely to obtain a clean status.
- Fetching shared refs is allowed when needed, but do not pull, merge, or switch branches inside an unowned worktree. Re-check status and HEAD immediately before integration or handoff.
- During development, publish commits only to the session's own unique task branch. Before pushing it, fetch the remote, confirm the branch is session-owned, and use a normal fast-forward push such as `git push -u origin HEAD`; never force-push. Updating the shared target is allowed only through the validated integration protocol below.
- Never use one shared feature branch as a real-time synchronization channel for multiple sessions. If a normal push is rejected because the remote branch advanced, treat that rejection as a safety signal: fetch, identify the other owner, and reconcile without force.
- Synchronize at safe checkpoints rather than continuously modifying an in-progress worktree: before editing known overlapping code, before opening or updating an integration request, and after the target branch advances. Once a task branch or commit hash has been shared, prefer merging the latest target branch into the task branch so published hashes remain stable; do not rebase it without coordination.

## Integration and Completion

- By default, each task session owns the end-to-end Git delivery of its own task; no separately assigned integration role is required. It may integrate only its own task branch and must not absorb unrelated feature branches that have not already entered the target branch. Synchronizing with the latest target branch is required and is not considered absorbing unrelated work.
- After making a coherent task commit and running focused validation, push the unique task branch, fetch the latest remote target branch, and integrate through the repository-supported path. Prefer a pull request with required checks and auto-merge or a merge queue when configured; otherwise use a normal non-force merge/push based on the latest remote target.
- If branch protection or required reviews prevent automatic completion, create or update the pull request and enable the available auto-merge/merge-queue path. Do not bypass protections; report the exact remaining external gate only when it genuinely cannot be completed by the session.
- Before integration, incorporate the latest target branch into the task branch. Resolve conflicts hunk by hunk while preserving both intended behaviors; inspect the base and both sides, and never resolve broadly by accepting all `ours` or all `theirs`. Rerun focused and combined validation. Overlapping textual hunks usually produce a Git conflict; a clean merge is not proof of compatibility because changes on different lines can still conflict semantically.
- Treat the remote target update as an optimistic concurrency lock. If another session updates the target first or a normal push is rejected, never force-push: fetch the new target, integrate it again, resolve any new conflicts, rerun validation, and retry the normal integration path.
- Code integration authorization does not imply deployment or release authorization. Do not deploy, publish packages, migrate data, upload a Mini Program version, or mutate other shared runtime state unless the task or user explicitly includes it.
- Preserve rollback points on shared branches. Prefer reverting the specific feature or merge commit with a new `git revert` commit; do not roll a shared branch back by resetting it or rewriting published history. Use annotated release tags when the task includes a release checkpoint.
- Before declaring completion, verify that the remote target actually contains the task changes and that the final diff contains only task-owned work.
- In the completion report, give the worktree path, task branch, base commit, task and final target commit hashes, changed-file summary, validation results, and any known overlap or follow-up.
- If a collision is detected, do not overwrite, revert, or silently choose a winner. Preserve the current state and reconcile through explicit conflict-resolution commits. Ask the user only when the two requirements are genuinely contradictory or the intended behavior cannot be determined from code, tests, or task context.

<!-- END MANAGED BLOCK: codex-multi-session-rules -->
