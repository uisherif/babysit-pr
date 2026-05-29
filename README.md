# babysit-pr

A personal [Claude Code](https://claude.com/claude-code) skill that shepherds a GitHub PR all the way to merge — hands-off.

Given a PR (or your current branch), it loops on its own to:

- **Push & open the PR** (`push & babysit`): commits your working tree with an auto-generated message, pushes the current branch, and opens a ready PR against the default branch.
- **Rerun flaky CI** (up to 5×/check/SHA) and skip checks that need human action (e.g. doc bots).
- **Resolve merge conflicts** (branch update, or local merge of the base branch).
- **Handle review comments** (incl. Copilot) with a **judgment call anchored on the PR's original objective** — implement clear improvements autonomously, reject false positives with a cited reason, and **pause to ask you in-session** when it's genuinely ambiguous.
- **Nudge a stalled reviewer on Slack** after 24h (existing reviewers only), with an escalating ladder.
- **Merge when green** (merge-commit by default; `--squash` / `--rebase` on request).
- **Report quietly** — speaks up only when something actually happens.

Works on **any repo** and **auto-detects** the build/format/test toolchain.

## Install

Copy the skill into your personal Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/babysit-pr
cp SKILL.md ~/.claude/skills/babysit-pr/SKILL.md
```

## Usage

```
/babysit-pr 1234
/babysit-pr https://github.com/some-org/some-repo/pull/1234
/babysit-pr 1234 rebase when merging, check every 10 minutes

push & babysit            # commit + push current work, open PR, then babysit
```

See [`SKILL.md`](./SKILL.md) for the full procedure.
