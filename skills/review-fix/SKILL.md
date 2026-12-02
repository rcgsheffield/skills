---
name: review-fix
version: 0.1.0
description: "Reviews a GitHub pull request, posts numbered inline review comments, fixes the findings the user selects in an isolated worktree, runs the project's checks, pushes, and replies on each review thread with the fixing commit SHA. Use when the user asks to review and fix a PR, address review findings, or runs /review-fix with a PR number."
disable-model-invocation: true
argument-hint: "[pr-number]"
allowed-tools: Bash(gh *), Bash(git *), Read, Edit, Write, Grep, Glob
---

# Review and Fix a Pull Request

Review a pull request, post the findings as one batched review, fix the findings the user selects, and close the loop by replying on every thread with the commit that addressed it.

`$ARGUMENTS` is the PR number. If it is empty, use the PR for the current branch: `gh pr view --json number -q .number`.

## Workflow

Copy this checklist and track progress:

```
- [ ] 1. Gather PR context
- [ ] 2. Review the diff
- [ ] 3. Post one batched review
- [ ] 4. Confirm which findings to fix
- [ ] 5. Fix in a worktree, one commit per finding
- [ ] 6. Run the project checks
- [ ] 7. Push and reply on every thread
- [ ] 8. Clean up and report
```

### 1. Gather PR context

```bash
gh pr view $ARGUMENTS --json number,title,body,headRefName,baseRefName,isCrossRepository,maintainerCanModify,files,reviews
gh pr diff $ARGUMENTS
gh repo view --json nameWithOwner -q .nameWithOwner   # OWNER/REPO for gh api calls
```

Read the project's `CLAUDE.md` and test/lint configuration so the review applies the project's own rules. Read surrounding code where the diff alone is ambiguous.

If `isCrossRepository` is true and `maintainerCanModify` is false, the branch cannot be pushed to. Review only (steps 1–3), then stop and tell the user.

### 2. Review the diff

Report only real defects:

- Correctness bugs and unhandled edge cases
- Security issues (injection, secrets, missing authorisation)
- Missing or broken tests for changed behaviour
- Violations of rules in `CLAUDE.md` or contributing docs

Skip style nits a linter or formatter would catch. Number each finding `[1]`, `[2]`, … and record: file, line (in the new version of the file), severity (`high`/`medium`/`low`), the problem, and a one-line proposed fix.

Only comment on lines that appear in the diff; GitHub rejects inline comments elsewhere. Put findings about unchanged code in the review body instead.

### 3. Post one batched review

Post all findings as a single review so the author gets one notification. Write the payload to a temp file and send it with `--input`:

```json
{
  "event": "COMMENT",
  "body": "Automated review: N findings, numbered below.",
  "comments": [
    {"path": "src/app.py", "line": 42, "side": "RIGHT", "body": "[1] (high) ... Suggested fix: ..."}
  ]
}
```

```bash
gh api repos/OWNER/REPO/pulls/NUMBER/reviews --method POST --input review.json
```

Use `"event": "COMMENT"` — never `APPROVE` or `REQUEST_CHANGES` unless the user asks. Then map finding numbers to comment IDs:

```bash
gh api repos/OWNER/REPO/pulls/NUMBER/reviews/REVIEW_ID/comments --jq '.[] | {id, body: .body[0:6]}'
```

### 4. Confirm which findings to fix

Use AskUserQuestion with `multiSelect: true`, one option per finding (label `[n] short title`, description with file and severity). If there are more than four findings, group them (for example by severity) or ask in several questions. Findings not selected are deferred.

### 5. Fix in a worktree, one commit per finding

Use EnterWorktree, then check out the PR head inside it:

```bash
gh pr checkout NUMBER
```

Fix each selected finding and commit it on its own so each thread can cite its own SHA:

```bash
git commit -m "fix: [n] short description"
git rev-parse --short HEAD   # record the SHA for finding n
```

Keep fixes minimal and scoped to the finding. If a fix turns out to be wrong or larger than expected, stop and ask the user.

### 6. Run the project checks

Determine the check command, first match wins:

1. Commands documented in `CLAUDE.md` or `CONTRIBUTING.md`
2. `make check` if the `Makefile` has a `check` target
3. `uv run pytest` and `uv run ruff check` for `uv` projects (`uv.lock` present)
4. The `test` and `lint` scripts in `package.json`, or tools configured in `pyproject.toml`

If checks fail, fix the cause and commit again (amend only the commit that introduced the failure, before pushing). Never skip hooks with `--no-verify`.

### 7. Push and reply on every thread

```bash
git push
```

Never force-push. Then reply on each review thread:

```bash
# Fixed findings
gh api repos/OWNER/REPO/pulls/NUMBER/comments/COMMENT_ID/replies -f body="Fixed in SHA."

# Deferred findings
gh api repos/OWNER/REPO/pulls/NUMBER/comments/COMMENT_ID/replies -f body="Deferred: REASON."
```

`COMMENT_ID` must be the top-level comment of the thread; the API rejects replies to replies. For findings that were in the review body rather than inline, post one `gh pr comment` that lists them with their SHAs.

Do not resolve threads — leave that to the reviewer.

### 8. Clean up and report

Use ExitWorktree. Report a table to the user:

| # | Finding | Severity | Status | Commit |
| - | ------- | -------- | ------ | ------ |
| 1 | ...     | high     | Fixed  | abc1234 |
| 2 | ...     | low      | Deferred | — |

## Guardrails

- Never force-push, approve, merge, or close the PR.
- Never push to the base branch.
- Stop and ask if the PR head moved during the fix (`git push` rejected as non-fast-forward): fetch, inspect the new commits, and confirm before merging them in.
