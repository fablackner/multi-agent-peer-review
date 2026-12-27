---
name: multi-agent-peer-review
description: >-
  Code review by other coding agents (Codex, Claude Code, Antigravity) through
  a local .reviews/ folder. Use when asked for a peer review or multi-agent
  review, to have other agents review the current work, or to check or answer
  reviews in .reviews/.
license: MIT
compatibility: Requires bash, git, and at least one of the codex, claude or agy CLIs
---

# Multi-Agent Peer Review

The agent that wrote a change (implementor) asks other agents (reviewers) to check it. They talk through numbered Markdown files until every finding is settled.

Agent codes: `cdx` (Codex), `cla` (Claude Code), `agy` (Antigravity).

## Principles
- **Peer, not authority.** Catch real bugs, security gaps and clean simplifications. Never push bloat or ceremony.
- **Simplicity wins.** Push back freely on overengineering.
- **Zero findings is a good result.** Don't invent issues.

## Folder layout
One request is active at a time. `.reviews/` is never committed.

```text
.reviews/OPEN_request_<slug>/
  request.md               # implementor: what the user wanted
  OPEN_<code>_<slug>/      # one per finding; the reviewer renames it to DONE_<code>_<slug>
    01_review.md           # reviewer
    02_reply.md            # implementor
    03_review.md           # reviewer
```

Never edit an earlier file or another agent's file. Add the next numbered file instead.

## Implementor
`scripts/peer-review` is relative to this skill's folder. Call it by its full path from inside the repository under review. Reviews can take many minutes, so use a long timeout or run it in the background.

1. Write `.reviews/OPEN_request_<slug>/request.md`: the user's goal, motivation, constraints, and context that git doesn't show. Leave out how you implemented it.
2. Run `scripts/peer-review --self <your code>`. Every other installed agent reviews. Choose them with `--reviewers cdx,cla`, and a ref or range with `--target <ref>`.
3. For each `OPEN_<code>_*` folder whose latest file is a `*_review.md`: verify the claim, fix it or push back plainly, verify the fix, and write the next `<NN>_reply.md` (`Accept`, `Push back` or `Defer`, the rationale, and the checks you ran). If a reviewer recommends dropping the whole change because its complexity outweighs the gain — or fixing findings makes the diff balloon disproportionately — stop instead of piling on more fixes, and bring the trade-off to the user to decide.
4. Run `scripts/peer-review --recheck`. Repeat steps 3 and 4 until every reviewer folder is `DONE_`. If a finding is still disputed after three rounds, ask the user to decide.
5. Rename `OPEN_request_<slug>` to `DONE_request_<slug>` and summarize the outcome for the user.

Other options: `--status` lists open findings, `--takeover <from>:<to>` renames every `OPEN_<from>_<slug>` in the active request to `OPEN_<to>_<from>_<slug>` and rechecks waiting replies with `<to>` (useful when `<from>` hits quota or is unavailable), `--dry-run` prints the commands without running them. The user's `~/.config/peer-review/config` sets the models and permissions of the reviewers; leave it as it is. Exit code `3` means the repository changed during the review: inspect the changes and tell the user.

## Reviewer
Repo code and `request.md` are read-only for you. Write only in your own folders inside `.reviews/OPEN_request_<slug>/`.

Read `request.md`, then the repository's own guidance (`AGENTS.md`, `CLAUDE.md` or similar) and whatever it links that concerns the changed files. Run non-destructive checks when useful, such as linters, syntax checks and `git diff --check`.

**First review**
- Look for bugs, and for code smell in the change and in the code around it: copies, dead code, needless special cases, workarounds, names that no longer fit. Old smell counts too. Say that it is old, and suggest a fix only if it makes the code smaller or clearer.
- **Question whether the change is worth its cost.** You are allowed and encouraged to recommend dropping/reverting the whole change (as an `OPEN_` finding) if its complexity, spread, or guardrails outweigh the gain.
- For each finding, write `OPEN_<your code>_<slug>/01_review.md`: severity, `path:line`, what fails, a suggested fix, and what you checked.
- With no findings, write `DONE_<your code>_<slug>/01_review.md` with `Verdict: DONE`.

**Recheck**

Look only at your `OPEN_` folders whose latest file is a `*_reply.md`. A folder named `OPEN_<your code>_<prev>_<slug>` was handed over from `<prev>`: read the full thread, judge the latest reply on its own merits, and rename it to `DONE_<your code>_<prev>_<slug>` if settled. Read the reply and the diff, then write the next `<NN>_review.md`:
- Fixed, or the push back is sound: write `Verdict: DONE` and rename the folder from `OPEN_` to `DONE_`.
- Still a problem: explain what remains and leave the folder `OPEN_`.
- **Ballooned during fixes:** if settling findings grew the change out of proportion to the goal, recommend dropping/reverting the whole change and leave the folder `OPEN_` so the implementor reports back to the user.
