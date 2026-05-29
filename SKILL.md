---
name: babysit-pr
description: Use when you want a PR shepherded to merge hands-off — monitor any GitHub PR end-to-end across days, rerun flaky CI, surface NEW review comments with a suggested fix for your approval (incl. Copilot, never auto-implements), resolve conflicts, nudge a stalled reviewer on Slack after 24h, and auto-merge when green. Ignores everything pre-existing on the PR at invocation. Also triggers on "push & babysit" / "push and babysit": commit and push the current work, open the PR, then babysit it to merge.
argument-hint: <PR-number-or-link> [natural language instructions]
model: opus
---

# Babysit PR

Watches a pull request until it's merged: reruns flaky checks, surfaces review feedback for your approval, resolves merge conflicts, nudges a stalled reviewer on Slack, and merges when everything is green. Keeps polling on its own until the PR is done or something needs your attention. Works on **any repo** and **auto-detects the build/format/test toolchain** for that repo.

## Operating principles (read first — these override everything below)

1. **Baseline on invocation — ignore all pre-existing state.** The moment you start babysitting an existing PR, snapshot what's already there: every existing review/comment, every check that's already failing or alerting, and the current HEAD SHA. Treat **all of it as out of scope** — do not fix it, reply to it, or rerun it. You are only responsible for what happens *after* you start watching. (Only merge conflicts and the final merge apply to the PR as a whole; everything else is gated by the baseline.) If a pre-existing failure blocks the merge, report it **once** and ask — never fix it yourself.

2. **Never implement on your own — always ask first.** For anything new that arises during the babysit (a new review comment, a new CI failure), you do **not** decide to make code changes. Surface it to the user, ideally with a concrete **suggested fix**, and ask what they want. The user will tell you to fix it (and how) or to ignore it. Only act after they say so. Rerunning a flaky check is fine (it changes nothing); **editing code, committing, pushing, or replying to a reviewer always needs the user's explicit go-ahead.**

   Three carve-outs are part of babysitting itself and don't need a fresh go-ahead: the **Mode B "push & babysit" push** (the invocation *is* the go-ahead to ship the current work), a **clean branch-update** with no code changes (step 2), and the **final merge** when the PR is green. A merge conflict that needs real code edits is *not* a carve-out — it's a code change like any other, so step 2 surfaces it and asks first.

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
/loop {INTERVAL} Run one babysit cycle for PR #{PR_NUMBER} in {REPO}: check PR status, resolve conflicts, rerun flaky CI on NEW failures only, surface any NEW review comments or failures to me with a suggested fix and wait for my go-ahead (never auto-implement; ignore everything pre-existing from the baseline), escalate to Slack if stalled 24h, try to merge, report status.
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

**Establish the baseline (first cycle only) — then ignore everything pre-existing.** On your very first cycle for this PR, snapshot the state that already exists *before* you started watching, and treat all of it as out of scope for the entire babysit:
```bash
gh pr view {PR_NUMBER} --repo {REPO} --json headRefOid                                  # current HEAD SHA — the baseline boundary
gh api repos/{REPO}/pulls/{PR_NUMBER}/comments --jq '[.[].id]'                          # pre-existing inline comment IDs
gh api repos/{REPO}/pulls/{PR_NUMBER}/reviews  --jq '[.[].id]'                          # pre-existing review IDs
gh pr checks {PR_NUMBER} --repo {REPO}                                                  # pre-existing check states
```
Record the baseline HEAD SHA, the set of existing comment/review IDs, and which checks are already failing/alerting. **Everything in this baseline is permanently ignored** — you never fix it, reply to it, or rerun it, no matter how it looks. From here on you only act on activity that appears *after* the baseline: comments posted later, and check failures on commits made after the baseline SHA. If a pre-existing (baseline) failure is a required check that blocks the merge, mention it **once** in your report and ask the user whether they want it addressed — but never touch it on your own. (In Mode B the baseline is effectively empty: you just opened the PR, so everything that arrives is new.)

### 2. Resolve merge conflicts

Only if the PR has merge conflicts:

1. Try the clean branch-update via GitHub first — this makes no code changes, so it's safe to do on your own:
   ```bash
   gh api repos/{REPO}/pulls/{PR_NUMBER}/update-branch -X PUT -f expected_head_sha={HEAD_SHA}
   ```
2. If that fails because of real conflicts that need code edits, **don't resolve them on your own** — resolving a conflict edits code, which is gated by principle 2. Surface it to the user: name the conflicting files, outline how you'd resolve them (keeping the PR's intent while incorporating base-branch changes), and ask for the go-ahead. Only after they approve: fetch and check out the branch, merge the base, resolve as agreed, run build → format → test, commit, and push.
3. Say what conflicts were resolved — or that you're paused waiting on the user's go-ahead.

### 3. Check CI and rerun flaky checks

```bash
gh pr checks {PR_NUMBER} --repo {REPO}
```

- All passing: move on to step 4.
- Still running: say "CI running, will check next cycle" and stop.
- Failing: **first decide whether it's pre-existing.** If the check was already failing/alerting in your baseline (step 1), it's out of scope — **ignore it.** Don't rerun it, don't diagnose it, don't fix it. (If it's a required check blocking the merge, that's the one-time "ask the user" note from step 1 — nothing more.) Only the rest of this step applies to a **new** failure: a check that started failing on a commit made *after* the baseline SHA.

For a new failure:

**Rerunning is allowed without asking** — it changes nothing on the PR. It's the one CI action you take on your own. Documentation bots and other non-rerunnable checks that need user action can't be reran — read the workflow YAML to understand what they need, then tell the user and skip:
```bash
gh api repos/{REPO}/actions/runs/{RUN_ID} --jq '.path' | xargs -I {} gh api repos/{REPO}/contents/{} --jq '.content' | base64 -d   # inspect a non-rerunnable check
gh run rerun {RUN_ID} --repo {REPO} --failed                                                                                    # rerun a normal (possibly flaky) check
```
Say which checks are being rerun. Stop and let CI run.

Track reruns per check name on the same HEAD SHA, capped at 5. If a new check has failed 5 times on the same SHA, it isn't flaky — **stop and surface it to the user**: name the check, summarize the failure, and offer a concrete **suggested fix**. **Do not fix it yourself.** Wait for the user to tell you to fix it (and how) or to ignore it; only then act (check out the branch, make the approved change, build → format → test, commit, push).

### 4. Handle review comments (iterate every cycle, including Copilot)

Run this every cycle. Copilot re-reviews after each push, so new comments arrive between cycles — never assume previous cycles "finished" the comment queue.

```bash
gh api repos/{REPO}/pulls/{PR_NUMBER}/reviews
gh api repos/{REPO}/pulls/{PR_NUMBER}/comments
```

Build a worklist of every comment that is **posted after your baseline (step 1)** AND **unresolved** AND **non-outdated** AND **does not already have a reply from us** (check `in_reply_to_id` chains). **Pre-existing (baseline) comments are never in the worklist** — they're out of scope and you neither act on them nor reply to them. Treat Copilot (`user.login` like `copilot-pull-request-reviewer[bot]` or `Copilot`) the same as human reviewers.

For each comment in the worklist, judge it against the objective anchor (step 1) — but **never implement on your own.** Your job is to triage and surface, not to change code or reply unprompted.

**What to do with each new comment:**

1. **Praise / LGTM / pure approval:** skip — no reply, no action.

2. **Anything actionable** (a fix request, a question, a suggestion, a possible bug — from a human or Copilot): **do not implement it and do not reply yet.** Stop the `/loop` and bring it to the user in-session:
   - Quote or summarize the comment and say who left it.
   - Give your read of it against the PR's objective — is it in scope, a real issue, or a nit?
   - Offer a concrete **suggested fix** (or a suggested reply, if you'd push back). This is a suggestion only — not an applied change.
   - Ask the user what they want: apply your suggestion, do something else, or ignore it.

   Only after the user decides do you act — make the change they approved (build → format → test → commit → push), and/or post the reply they approved, or leave it alone. **Never edit code, commit, push, or reply to a reviewer before the user has told you to.** This is handled in-session, NOT over Slack (Slack is only for the 24h reviewer nudge in step 5).

There are no auto-replies. A reply goes out only with the user's go-ahead, after you've agreed on the resolution; word it however the agreed outcome calls for. Reply endpoints, once approved:
```bash
gh api repos/{REPO}/pulls/{PR_NUMBER}/comments/{COMMENT_ID}/replies -f body="..."   # threaded reply to an inline comment
gh pr comment {PR_NUMBER} --repo {REPO} --body "..."                                 # general (issue-level) comment
```
When the user approves fixes for several related comments at once, batch them: make all the edits, one commit + push, then post each approved reply. This keeps PR history clean.

Also scan general PR comments (issue-level, not inline) for **new** actionable requests and handle them the same way — surface + suggest + ask, never auto-act:
```bash
gh pr view {PR_NUMBER} --repo {REPO} --json comments
```

If the worklist is empty (no new comments since the baseline) and CI is green, fall through to step 5/6.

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
5. Ignore everything pre-existing. All comments and CI alerts captured in the baseline (step 1) are out of scope — never fix, reply to, or rerun them. A required baseline failure that blocks merge gets one report-and-ask, nothing more.
6. Never implement on your own. For any NEW comment or NEW CI failure, surface it to the user with a suggested fix and ask first; only edit code, commit, push, or reply after they explicitly say so. Rerunning a flaky check is the only CI action you take without asking. Don't merge past an unaddressed new comment.
7. Slack-nudge a reviewer at most once per 24h window — never spam. Skip entirely if the user said not to escalate.
