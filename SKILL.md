---
name: babysit-pr
description: Use when you want a PR shepherded to merge hands-off — monitor any GitHub PR end-to-end across days, rerun flaky CI, reply to and fix review comments (incl. Copilot), resolve conflicts, nudge a stalled reviewer on Slack after 24h, and auto-merge when green. Also triggers on "push & babysit" / "push and babysit": commit and push the current work, open the PR, then babysit it to merge.
argument-hint: <PR-number-or-link> [natural language instructions]
model: opus
---

# Babysit PR

Watches a pull request until it's merged: reruns flaky checks, fixes review feedback, resolves merge conflicts, nudges a stalled reviewer on Slack, and merges when everything is green. Keeps polling on its own until the PR is done or something needs your attention. Works on **any repo** and **auto-detects the build/format/test toolchain** for that repo.

## Two entry modes

- **Mode A — babysit an existing PR.** `$ARGUMENTS` contains a PR number or link. Go straight to the Procedure (step 1).
- **Mode B — "push & babysit".** Invoked via *"push & babysit"* / *"push and babysit"* (or any `$ARGUMENTS` with no PR number/link and the clear intent to ship current work). First run **Step 0** below to commit, push, and open the PR, then continue into the Procedure with the newly created PR number.

## Input

In **Mode A**, `$ARGUMENTS` should contain a PR number (e.g., `1234`) or a GitHub PR link. Extract the number from the link if given.

**Resolve the repo (`{REPO}`, in `owner/name` form):**
1. If a full PR link was given (`https://github.com/<owner>/<name>/pull/<n>`), use that `owner/name`.
2. Else, derive it from the current directory: `gh repo view --json nameWithOwner --jq .nameWithOwner`.
3. Else, ask the user which repo the PR is in.

Anything else in the prompt is natural language instructions. Read it and pick up things like:
- Merge method: squash (default), merge, or rebase
- Poll interval: default is 30 minutes, but honor phrases like "check every 5 minutes"
- Escalation: who to ping / which Slack channel, or "don't ping anyone"
- Anything else the user wants

## Usage

```
/babysit-pr 1234
/babysit-pr https://github.com/some-org/some-repo/pull/1234
/babysit-pr 1234 rebase when merging, check every 10 minutes
/babysit-pr 1234 don't escalate to Slack

push & babysit                       # Mode B: commit + push current work, open PR, then babysit
push and babysit, rebase when merging
```

## Constants

- **Repo**: `{REPO}` — resolved from the PR link or current directory (see Input)
- **Max check reruns**: 5 (per check name, per HEAD SHA)
- **Default poll interval**: 30 minutes
- **Default merge method**: merge commit (best for long-lived PRs — no history rewrite, preserves provenance, survives base-branch drift; rebase is conflict-prone on stale branches)
- **Escalation threshold**: 24 hours stalled → Slack nudge (at most one nudge per 24h window)

## Toolchain auto-detection

Before any commit/push that needs a build, format, or test, detect the repo's toolchain by inspecting the project files and run the matching commands. Pick the first that applies:

| Repo signal | Build | Format | Test |
|-------------|-------|--------|------|
| `*.sln` / `*.csproj` | `dotnet build -v q` | `dotnet csharpier .` | `dotnet test` |
| `package.json` | `npm run build` (if script exists) | `npm run format`/`prettier -w .` (if present) | `npm test` |
| `pnpm-lock.yaml` | `pnpm build` | `pnpm format` (if present) | `pnpm test` |
| `Cargo.toml` | `cargo build` | `cargo fmt` | `cargo test` |
| `go.mod` | `go build ./...` | `gofmt -w .` | `go test ./...` |
| `pyproject.toml` / `setup.py` | (n/a or `python -m build`) | `ruff format .` / `black .` (if present) | `pytest` |
| `Makefile` with targets | `make build` | `make fmt`/`make format` | `make test` |

Prefer the repo's own scripts/targets when present (e.g. `package.json` `scripts`, `Makefile` targets) over generic guesses. If you can't determine a command, skip it and note that in the report rather than guessing wrong. Always format before committing and build before pushing **when a command exists**.

## Procedure

In Mode B, run **Step 0** first to push and open the PR. Then run steps 1-7 once directly. Then kick off `/loop` with the cycle instructions inline so it keeps running on its own:

```
/loop {INTERVAL} Run one babysit cycle for PR #{PR_NUMBER} in {REPO}: check PR status, resolve conflicts, rerun flaky CI, handle review comments, escalate to Slack if stalled 24h, try to merge, report status.
```

Don't call `/babysit-pr` recursively from `/loop`. Use `/loop` with the cycle instructions embedded, not with the skill name.

**Durability note:** `/loop` runs only while this session is open — it does not survive a closed terminal/session. For a PR that spans days, just re-run `/babysit-pr {PR_NUMBER}` to resume babysitting when you start a new session (it's idempotent — it re-reads PR state each cycle).

Use `gh` CLI for all GitHub operations. If `gh` isn't installed in the environment, fall back to the GitHub MCP tools (`mcp__github__*`) for the equivalent actions.

**Stop the loop when**: PR is merged, PR is closed, or something needs user input. Tell the user to cancel the loop.

### 0. Push & open the PR (Mode B only)

Skip this step in Mode A. In Mode B, ship the current work before babysitting:

1. **Resolve repo, branch, and base:**
   ```bash
   gh repo view --json nameWithOwner,defaultBranchRef --jq '{repo: .nameWithOwner, base: .defaultBranchRef.name}'
   git rev-parse --abbrev-ref HEAD
   ```
   `{REPO}` = `nameWithOwner`, base branch = `defaultBranchRef.name`, current branch = the `git` output. **If the current branch IS the base branch, STOP** — there's nothing to open a PR from. Tell the user to switch to or create a feature branch first.

2. **Commit whatever's there.** Check `git status --porcelain`. If there are changes (staged or not), stage all and commit with an auto-generated message derived from the diff:
   ```bash
   git add -A
   git diff --staged   # read this to write the message
   git commit -m "<concise summary of the change>"
   ```
   Follow the repo's commit conventions if obvious from `git log`. Run the repo's formatter first if one exists (see Toolchain auto-detection). If the working tree is already clean and the branch has commits ahead of base, just continue.

3. **Push the current branch as-is:**
   ```bash
   git push -u origin {BRANCH}
   ```

4. **Open the PR (ready, not draft) with auto-generated title/body** against the base branch, then capture its number:
   ```bash
   gh pr create --repo {REPO} --base {BASE} --head {BRANCH} --fill
   gh pr view {BRANCH} --repo {REPO} --json number --jq .number
   ```
   Honor any natural-language overrides (e.g. base branch, draft). Set `{PR_NUMBER}` to the captured number.

5. Report the new PR URL, then fall through to step 1 and begin babysitting it.

### 1. Get PR status

```bash
gh pr view {PR_NUMBER} --repo {REPO} --json state,mergeable,headRefName,headRefOid,baseRefName,isDraft,reviewDecision,updatedAt
```

Stop immediately if:
- PR is merged: say so and stop
- PR is closed: say so and stop
- PR is in draft: say "PR is draft, skipping" and stop

Note the `mergeable` status, `headRefOid` (HEAD SHA), `headRefName` (branch), `baseRefName` (target branch), and `updatedAt`.

**Establish the objective anchor.** Read the PR's title and body, any linked issue, and the natural-language instructions the user gave when starting the babysit. Distill the PR's **original objective** — the problem it was decided to solve — and hold it in mind. This is the yardstick for judging review comments in step 4. Re-read the description each cycle (cheap; it may evolve):
```bash
gh pr view {PR_NUMBER} --repo {REPO} --json title,body,closingIssuesReferences
```

### 2. Resolve merge conflicts

Only if the PR has merge conflicts:

1. Try updating the branch via GitHub first:
   ```bash
   gh api repos/{REPO}/pulls/{PR_NUMBER}/update-branch -X PUT -f expected_head_sha={HEAD_SHA}
   ```
2. If that fails because of real conflicts, resolve locally:
   - Fetch and check out the PR branch
   - Merge the base branch
   - Resolve conflicts, keeping the PR's intent while incorporating base branch changes
   - Commit and push
3. Say what conflicts were resolved.

### 3. Check CI and rerun flaky checks

```bash
gh pr checks {PR_NUMBER} --repo {REPO}
```

- All passing: move on to step 4.
- Still running: say "CI running, will check next cycle" and stop.
- Failing: figure out what kind of check it is before rerunning.

**Special case: documentation bots and other non-rerunnable checks.**
Some checks (like a documentation-assistant bot) can't be rerun and need user action (e.g., commenting on the PR, approving a summary). If a check is failing and you're not sure what it needs, read its GitHub Action workflow YAML to understand what triggers it:
```bash
gh api repos/{REPO}/actions/runs/{RUN_ID} --jq '.path' | xargs -I {} gh api repos/{REPO}/contents/{} --jq '.content' | base64 -d
```
If the check needs user input, tell the user what's needed and skip it. Don't try to rerun it.

**Normal CI checks:** rerun them:
```bash
gh run rerun {RUN_ID} --repo {REPO} --failed
```
Say which checks are being rerun. Stop and let CI run.

Track how many times you've rerun each check (per check name, on the same HEAD SHA). If a check has failed 5 times on the same SHA, stop rerunning it. Tell the user which check keeps failing and ask if they want you to investigate and fix it.

If the user says yes: check out the branch, diagnose the failure, fix it, run the repo's build → format → test (see Toolchain auto-detection), commit and push.

If the user says no: move on.

### 4. Handle review comments (iterate every cycle, including Copilot)

Run this every cycle. Copilot re-reviews after each push, so new comments arrive between cycles — never assume previous cycles "finished" the comment queue.

```bash
gh api repos/{REPO}/pulls/{PR_NUMBER}/reviews
gh api repos/{REPO}/pulls/{PR_NUMBER}/comments
```

Build a worklist of every comment that is **unresolved** AND **non-outdated** AND **does not already have a reply from us** (check `in_reply_to_id` chains). Treat Copilot (`user.login` like `copilot-pull-request-reviewer[bot]` or `Copilot`) the same as human reviewers.

For each comment in the worklist, **make a high-judgment call against the objective anchor** (step 1), then act → reply. The core question for every comment is: *does acting on this serve the PR's original objective?*

**Decision framework:**

1. **Implement autonomously when ALL of these hold** — the change clearly serves or preserves the original objective, AND it's a genuine improvement (or fixes/avoids a real bug, security, or correctness issue), AND it's reasonably scoped and low-risk (no architectural shift, no scope creep). In that case: check out the branch, make the change, run the repo's build → format → test, commit, push, and reply explaining what you did and *why it advances the goal*. Don't wait for permission — this is exactly the autonomous case.

2. **Reject autonomously** when the comment doesn't hold up against the objective and you can say why with confidence — a false positive (the code already handles it — cite the file/line), an out-of-scope ask, a nit you're deferring, or a question you can answer in one line. Reply with a clear one-liner reason. (Praise / LGTM: skip, no reply.)

3. **Pause and ask the user** when it's NOT straightforward — the comment trades off against the original objective, would expand scope, implies an architectural change, conflicts with a decision the PR already made, or you're genuinely uncertain whether it solves the problem. **Stop the `/loop`** and present in the session: your read of the comment, the realistic options, and your recommendation. Do not implement or merge past it. Once you and the user agree on next steps, act on that and continue the loop. (This judgment call is handled in-session, NOT over Slack — Slack is only for the 24h reviewer nudge in step 5.)

**Every comment you handle autonomously gets exactly one reply** in this cycle, a single one-liner:

- **Implemented**: `Changed: <what was modified> — <why it serves the goal>` — e.g. `Changed: replaced as-cast with pattern match in Client.cs:142 — avoids the null-ref the original fix was meant to prevent`.
- **Rejected**: `Rejected: <one-liner reason>` — e.g. `Rejected: intentional — the null path is handled by the caller in Client.cs:88` or `Rejected: out of scope for this PR, tracked in TICKET-XXXX`.

(Comments you escalate in case 3 don't get an auto-reply — you reply after agreeing with the user on the resolution.)

Reply to a review comment (creates a threaded reply):
```bash
gh api repos/{REPO}/pulls/{PR_NUMBER}/comments/{COMMENT_ID}/replies -f body="Changed: ..."
```

Batch fixes when multiple comments touch related code: make all the edits, then a single commit + push, then reply individually to each comment with its own one-liner. This keeps the PR history clean and avoids one-commit-per-nit churn.

Also check general PR comments (issue-level, not inline) for actionable requests (fix requests, rebase requests, etc.) and handle them the same way — reply with `Changed:` or `Rejected:`:
```bash
gh pr view {PR_NUMBER} --repo {REPO} --json comments
```
General comments use a different reply endpoint:
```bash
gh pr comment {PR_NUMBER} --repo {REPO} --body "Changed: ..."
```

After replying to everything in the worklist, fall through to step 5/6. Don't wait a cycle to merge if the worklist is empty and CI is green.

### 5. Escalate to Slack if the PR is stalled (24h)

The PR is **stalled** when it's open, not draft, not merged, and the only thing holding it back is human action — typically `reviewDecision` is `REVIEW_REQUIRED` (or pending), CI is green, and there are no open comments left for us to address. (If *we* still owe fixes or CI is red, it's not stalled — skip this step.)

Compute hours stalled from the most recent reviewer activity (last review or comment timestamp); if no reviewer has engaged yet, use the PR's `createdAt`. If that's **≥ 24 hours**, send one Slack nudge — but **at most once per 24h window** (don't ping every cycle):

1. **Dedup check.** Look for a prior nudge before sending. Check whether we already pinged within the last 24h for this stall — keep track within the loop, and as a durable backstop scan recent messages to the target so you don't double-ping. If a nudge went out within 24h, skip and move on.

2. **Pick the reviewer(s) to ping — existing reviewers only, don't add new ones.** Look at who is already on the PR:
   ```bash
   gh pr view {PR_NUMBER} --repo {REPO} --json reviewRequests,reviews,assignees
   gh api repos/{REPO}/codeowners/errors >/dev/null 2>&1   # CODEOWNERS is auto-requested as reviewers; no need to add
   ```
   Choose the primary target in this order: the **requested/assigned reviewer who last left a comment or review**; else any **currently requested reviewer** (incl. CODEOWNERS-assigned); else the human who last commented on the PR. Exclude bots (Copilot, etc.) and yourself. **Never request or add reviewers who aren't already on the PR.**

   **Escalation ladder** (so the PR keeps moving when a nudge is ignored):
   - **≥24h stalled:** nudge the primary reviewer. Re-nudge every 24h it stays stalled.
   - **≥48–72h stalled:** widen — also ping a *second* existing requested reviewer (if any), and post in the team channel the user designated (only if they gave one in their instructions). If the user named a manager/escalation contact, include them here.
   - Still capped at **one Slack message per target per 24h window** — widening adds targets, it doesn't increase frequency per person.

3. **Map GitHub login → Slack user.** Get the person's real name/email from GitHub, then find them on Slack:
   ```bash
   gh api users/{LOGIN} --jq '{name, email}'
   ```
   Use the Slack MCP tools (`mcp__claude_ai_Slack__slack_search_users`) to resolve the name/email to a Slack user. If you can't resolve them, post the nudge in the channel the user named (or tell the user you couldn't find them and skip).

4. **Send the nudge** via `mcp__claude_ai_Slack__slack_send_message` (DM the reviewer, or the named channel). Keep it short and friendly, and **include the PR link**:
   > Hey {name} — PR #{PR_NUMBER} in {REPO} has been waiting on your review for ~{hours}h and is otherwise green. Could you take a look when you get a chance? {PR_URL}

5. Say in the report who you pinged and where. If the user said "don't escalate", skip this whole step.

### 6. Merge

Before merging, verify:
1. All checks are passing
2. No unresolved review threads
3. PR is not draft
4. PR is mergeable

If the PR is blocked (waiting on required reviews), say so and stop (this is the stalled state that step 5 escalates).

If everything is good:
```bash
gh pr merge {PR_NUMBER} --repo {REPO} --merge --auto
```

Use `--merge`, `--rebase`, or `--squash` based on the requested merge method (default `--merge`). Say "PR merged!" and stop.

### 7. Report (only when something happened)

Stay quiet on uneventful cycles. **Only message the user when the cycle did something worth knowing** — took an action (committed/pushed a fix, reran a check, resolved a conflict, replied to comments), sent a Slack nudge, needs your input, or reached a terminal state (merged/closed). When there is something to report, keep it to one short status:

```
PR #{number} ({REPO}): {checks passing}/{total} checks, {N} unresolved reviews, {conflicts status}, stalled {H}h
Action: {what you did}
```

On a no-op cycle (nothing changed, still waiting on CI or review), say nothing — just let the loop continue silently. Always speak up for the terminal states: "PR merged!", "PR closed", or a question that needs your guidance.

`/loop` handles re-running the cycle. Stop the loop when the PR is merged, closed, or needs user input.

## Safety Rules

1. Never force-push unless resolving conflicts (use `--force-with-lease`)
2. Never merge if any check is still running
3. Never dismiss reviews, only resolve threads after fixing
4. Always run the repo's formatter before committing and build before pushing (when such a command exists — see Toolchain auto-detection)
5. Judge every comment against the PR's original objective. Implement autonomously only when it clearly serves the goal, is a real improvement, and is reasonably scoped. When it's not straightforward (trade-offs, scope creep, architectural change, conflicts with the PR's intent, or genuine uncertainty), pause the loop and ask the user in-session with options + a recommendation; don't merge past it.
6. Every comment you handle gets exactly one reply per cycle: `Changed: <one-liner>` or `Rejected: <one-liner>`. Comments escalated to the user get their reply after you agree on the resolution. Never silently ignore a comment.
7. Slack-nudge a reviewer at most once per 24h window — never spam. Skip entirely if the user said not to escalate.
