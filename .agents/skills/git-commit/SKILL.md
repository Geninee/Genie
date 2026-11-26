---
name: git-commit
description: Draft or validate a Conventional Commit message from actual Git changes, or create and verify an authorized local commit. Use when asked to prepare a commit, write or check a message for current changes, or commit intended changes.
---

# Git Commit

## 1. Inspect the repository

Run from the repository root returned by `git rev-parse --show-toplevel`. Identify the branch, whether HEAD exists, and any merge, conflict, or other in-progress operation. Use these commands to inventory changes and inspect both patches.

```sh
git status --short --branch --untracked-files=all
git status
git --no-pager diff --no-ext-diff --no-textconv --find-renames --ignore-submodules=none
git --no-pager diff --cached --no-ext-diff --no-textconv --find-renames --ignore-submodules=none
```

Inspect status and changed paths before printing patches. For suspected credential files, use a redacting check that reports only the path and category. Use path filters and targeted reads for large diffs. Inventory with `--stat` or `--name-status`, then cover every candidate path in batches. If tool output truncates a patch, inspect it in smaller pieces. For untracked candidates, inspect their contents directly because Git diff omits them. If an opaque or binary change matters to classification or safety, use available metadata and ask for clarification if it remains uncertain.

Use the staged patch as the commit candidate unless the user specifies a different set. If nothing is staged, draft from a clearly intended set of unstaged or untracked changes and identify it as pending staging. If the intended set is ambiguous, ask which paths or hunks belong. For an execution request, record the repository, branch, HEAD (or absence of HEAD), merge parents if any, and staged tree ID from `git write-tree` before reviewing any staged candidate that could be committed. Verify the snapshot still matches after review. For partially staged files, read the staged and unstaged hunks independently. Use the content on both sides of deletions and renames to distinguish moved code, removed behavior, and edits. On an unborn branch, `git diff --cached` shows staged files as additions against an empty tree.

For a merge, stop on unresolved entries reported by `git ls-files -u`. When resolved, inspect the staged result against HEAD and the incoming parent or parents, using `MERGE_HEAD` and explicit parent comparisons as needed. Distinguish integration from conflict-resolution changes. Confirm that completing the merge is intended before using the ordinary commit command. If a cherry-pick, revert, rebase, or other sequencer operation is active, identify it and clarify how the user wants to proceed before mutating Git state. For detached HEAD, confirm the user intends a commit there.

## 2. Check the candidate

Account for every candidate path or hunk. Identify the shared purpose from actual behavior, tests, documentation, and configuration changes. Include supporting tests and documentation with the change they support. If staged changes have independent purposes, explain the groups and recommend separate commits. Wait for the user to resolve the split before creating a commit. If intent or compatibility remains ambiguous after reviewing the evidence, ask for clarification.

Check for backward-incompatible changes to public APIs, function signatures, database schemas, persisted data, configuration formats, and other public interfaces. Identify who is affected and the migration required. Report potential breaks as uncertain until confirmed.

Screen staged and prospective changes for secrets and unwanted files. In changed content, check for API keys, tokens, passwords, private keys, and other credentials. Use the repository's redacting secret scanner if available. Pay special attention to `.env`, `.env.local`, credential files, `node_modules/`, output such as `dist/`, `build/`, and `coverage/`, logs, temporary files, editor artifacts, temporary debugging code, commented-out code, and stray debug statements. Check context before treating a path as disposable. A placeholder-only example or an intentionally tracked fixture may belong in the commit.

If you detect sensitive information, warn the user immediately with the affected path and the kind of secret. Keep values out of tool output where possible and out of all user-facing messages and commit text. Block any commit containing the affected changes. Flag unwanted content in the candidate and ask how to exclude it before proceeding. Preserve user changes and suggest `.gitignore` when appropriate.

## 3. Write and validate the message

Choose exactly one type by the purpose of the reviewed changes.

| Type | Use for |
| --- | --- |
| `feat` | A new capability |
| `fix` | A bug fix |
| `refactor` | Code restructuring that preserves behavior |
| `docs` | Documentation changes |
| `style` | Formatting that leaves code logic intact |
| `perf` | A performance improvement |
| `test` | Adding, updating, or fixing tests |
| `chore` | Maintenance, dependency updates, or general project configuration |
| `ci` | CI/CD pipelines and configuration |
| `build` | Build systems and build-specific configuration |

Use `<type>(<scope>): <description>` or `<type>: <description>`. Choose a concise module or component name such as `auth`, `api`, or `workflow`. Omit scope when no single area describes the change. Begin the description with a lowercase letter and use an imperative verb. Describe the concrete change, omit the final period, and aim for fewer than 50 characters in the description. Reject vague descriptions such as `update code` or `fix bug`.

Keep the subject on one line. Add a body after a blank line when motivation or an important implementation decision needs explaining. Add footers after a blank line below the body, or below the subject if there is no body. Use a verified issue reference when relevant, such as `Refs: #123`. For a confirmed backward-incompatible change, use `BREAKING CHANGE: <description>` in the footer and explain the impact and migration. Keep the subject in the requested format for breaking changes as well.

Before presenting the message, check the type, optional scope, single colon followed by a space after the type or scope, description rules, blank lines, and footer syntax. Check every claim against the reviewed changes or known context.

## 4. Present the proposal

**Change Summary:**

- Summarize the intended changes and main modules.
- Note actual or potential breaking changes, or say none identified.
- Call out any required staging, unrelated changes, or blockers.

**Proposed Commit Message:**

```text
feat(workflow): add workflow validation

Implement validation for workflow nodes and connections
to prevent invalid workflow configurations.
```

**Commit Type:** `feat`

**Scope:** `workflow`

**Reason:** Introduces a new workflow validation capability.

If scope is omitted, show “None”. If no coherent candidate can be identified, report the blocker and withhold the proposal. For a message-only request, finish with the proposal. For execution, present the proposal before committing and wait for confirmation unless the user explicitly authorized committing without another confirmation.

## 5. Commit and verify

- Stage only explicitly intended and authorized paths or hunks. Use `git --literal-pathspecs add -- <path> ...` for explicit file paths and selective staging for mixed files. Stage both sides of a rename, or verify Git already has both sides staged. Never use `git add .`, `git add -A`, or `git commit -a`. If unrelated changes remain staged, wait until the index contains only the intended changes.
- Review the resulting staged diff and repeat the content checks. If it differs from the proposal, update the proposal and obtain confirmation for the revised candidate unless the existing automatic authorization covers it. Record and verify the resulting index snapshot as in step 1. Recheck the approved snapshot immediately before committing. If the snapshot differs, review it again and apply the confirmation rule for a revised candidate. If the worktree supplied the proposal, also recheck the intended content before staging and compare it to what actually entered the index. Treat a changed branch or operation as a new candidate.
- Confirm that `git diff --cached --quiet --exit-code --ignore-submodules=none` returns 1 for a staged change. A return of 0 means the candidate is empty. Stop on either an empty result or a command error. Commit from the index with an ordinary `git commit --cleanup=verbatim -F` and supply the reviewed message verbatim through a temporary file outside the worktree or via standard input. Give Git no commit path arguments. Honor hooks and signing settings. Preserve staged and unstaged user changes on failure, inspect the new state for hook edits, and report the failure. Reserve amend, reset, rebase, and other history rewrites for explicit requests.
- Run `git status` and `git log -1`. Verify the new commit's tree and message against the reviewed candidate and check its parents if completing a merge. Report the hash, subject, and any remaining worktree changes or discrepancies. Surface discrepancies without rewriting the commit.
