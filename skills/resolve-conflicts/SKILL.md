---
name: resolve-conflicts
version: 0.1.0
description: "Resolves merge conflicts on a GitHub pull request by merging the base branch into the PR branch in an isolated worktree, resolving conflicts by category (additive files, sequential IDs such as decision records, lockfiles, overlapping logic), running the project's checks, pushing, and polling until GitHub reports the PR as mergeable. Use when a PR has conflicts, is out of date with main, or the user runs /resolve-conflicts with a PR number."
disable-model-invocation: true
argument-hint: "[pr-number]"
allowed-tools: Bash(gh *), Bash(git *), Read, Edit, Write, Grep, Glob
---

# Resolve Pull Request Conflicts

Bring a conflicting pull request up to date with its base branch, resolve each conflict in a way that keeps the intent of both sides, and confirm GitHub sees it as mergeable.

`$ARGUMENTS` is the PR number. If it is empty, use the PR for the current branch: `gh pr view --json number -q .number`.

## Workflow

Copy this checklist and track progress:

```
- [ ] 1. Inspect the PR
- [ ] 2. Merge the base branch in a worktree
- [ ] 3. List and understand the conflicts
- [ ] 4. Resolve each conflict by category
- [ ] 5. Verify: no markers, checks pass
- [ ] 6. Commit and push
- [ ] 7. Poll until mergeable
- [ ] 8. Clean up and report
```

### 1. Inspect the PR

```bash
gh pr view $ARGUMENTS --json number,headRefName,baseRefName,mergeable,mergeStateStatus,isCrossRepository,maintainerCanModify
```

Use `baseRefName` as the base — it is not always `main`. If `isCrossRepository` is true and `maintainerCanModify` is false, the branch cannot be pushed to: stop and tell the user.

### 2. Merge the base branch in a worktree

Use EnterWorktree, then:

```bash
gh pr checkout NUMBER
git fetch origin
git merge origin/BASE
```

Merge rather than rebase: merging keeps existing review comments attached and needs no force-push. Rebase only if the user or the project's contributing docs require it, and then confirm before force-pushing with `--force-with-lease`.

If the merge completes with no conflicts, skip to step 5.

### 3. List and understand the conflicts

```bash
git diff --name-only --diff-filter=U        # conflicted files
git log --merge --oneline -- FILE           # commits on each side touching FILE
git diff :1:FILE :3:FILE                    # what the base branch changed
git diff :1:FILE :2:FILE                    # what the PR changed
```

Understand what each side intended before editing. `:1:` is the common ancestor, `:2:` is the PR (ours), `:3:` is the base (theirs).

### 4. Resolve each conflict by category

**Additive files** — changelogs, decision logs, registries, URL or route lists, `__init__` exports, documentation indexes. Keep both sides. Order entries logically (chronologically, alphabetically, or by the file's existing convention) and remove duplicates.

**Sequential IDs** — decision records (`D001`, `D002`, …), ADR numbers, migration numbers. When both sides added the same ID:

1. Keep the IDs that are already on the base branch unchanged — they are published.
2. Renumber the PR's entries to follow the highest ID on the base.
3. Find and update every reference to the renumbered IDs (`grep -rn "D014"` across the repo), including file names and cross-links.
4. For framework migrations (Django, Alembic), regenerate or re-point the dependency chain with the framework's tools instead of renaming by hand.

**Lockfiles** — `uv.lock`, `package-lock.json`, `poetry.lock`, and similar. Never hand-merge. Take the base version, then regenerate from the merged manifest:

```bash
git checkout --theirs uv.lock && uv lock        # or: npm install, poetry lock --no-update
```

**Overlapping logic** — both sides changed the same code. Combine both intents, keeping the base's change and re-applying the PR's change on top. If the two cannot be reconciled, or the right answer depends on product intent, stop and use AskUserQuestion with the two versions as options.

Never resolve with a blanket `-X ours`, `-X theirs`, or `git checkout --ours/--theirs .` across all files.

Mark each file resolved with `git add FILE`.

### 5. Verify: no markers, checks pass

```bash
git diff --check --cached                       # whitespace errors and leftover markers
git grep -nE '^(<<<<<<<|=======|>>>>>>>)( |$)'  # any conflict markers left in tracked files
```

Then run the project checks. Determine the command, first match wins:

1. Commands documented in `CLAUDE.md` or `CONTRIBUTING.md`
2. `make check` if the `Makefile` has a `check` target
3. `uv run pytest` and `uv run ruff check` for `uv` projects (`uv.lock` present)
4. The `test` and `lint` scripts in `package.json`, or tools configured in `pyproject.toml`

Fix failures caused by the merge before continuing. Never skip hooks with `--no-verify`.

### 6. Commit and push

Commit the merge with the default message plus a short summary of how conflicts were resolved:

```bash
git commit -m "Merge origin/BASE into HEAD_BRANCH" \
  -m "Resolved: CHANGELOG.md (kept both), docs/decisions.md (renumbered D014 to D016)"
git push
```

Never force-push unless the user confirmed a rebase in step 2.

### 7. Poll until mergeable

GitHub computes mergeability in the background, so `mergeable` reads `UNKNOWN` for a short time after a push. Poll with a bounded backoff:

```bash
for delay in 5 10 20 30 60; do
  state=$(gh pr view NUMBER --json mergeable -q .mergeable)
  [ "$state" != "UNKNOWN" ] && break
  sleep "$delay"
done
echo "$state"
```

- `MERGEABLE` — done.
- `CONFLICTING` — the base moved again. Repeat from step 2 once, then report to the user rather than looping.
- Still `UNKNOWN` after about two minutes — report it and stop.

`mergeStateStatus` may still show `BLOCKED` (required reviews or checks) or `BEHIND`; those are not conflicts, so report them without acting on them.

### 8. Clean up and report

Use ExitWorktree. Report each conflicted file, the category, and how it was resolved, plus the final `mergeable` state and the pushed merge commit SHA.

## Guardrails

- Never merge the PR itself, close it, or push to the base branch.
- Never discard either side's changes without the user's confirmation.
- Abort cleanly with `git merge --abort` if the resolution goes wrong, and start again from step 2.
