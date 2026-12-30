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
- **Peer, not authority.** Look for real bugs, data loss, broken behavior and high-risk security holes. Skip hypothetical hardening.
- **Be paranoid about bloat and ceremony for nothing.** Ask in this order: Should this exist? What can go? Is the rest right? The best change, fix or feature, makes the code smaller and more elegant.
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

1. Write `.reviews/OPEN_request_<slug>/request.md`: the user's goal in their own words, how they will really use it, constraints, **accepted risks, what is out of scope**, and context that git doesn't show. Mark every requirement that the user did not ask for. Leave out how you implemented it.
2. Run `scripts/peer-review --self <your code>`. Every other installed agent reviews. Choose them with `--reviewers cdx,cla`, and a ref or range with `--target <ref>`.
3. For each `OPEN_<code>_*` folder whose latest file is a `*_review.md`: verify the claim, fix it or push back plainly, verify the fix, and write the next `<NN>_reply.md` (`Accept`, `Push back` or `Defer`, the rationale, and the checks you ran). Prefer the fix that deletes. If a reviewer proposes a smaller design or dropping the change, or a second round of fixes still makes it grow, stop and let the user decide.
4. Run `scripts/peer-review --recheck`. Repeat steps 3 and 4 until every reviewer folder is `DONE_`. If a finding is still disputed after three rounds, ask the user to decide.
5. Before closing the request, if a reviewer noted a clear and understood bug in a `DONE_` note or summary, fix and verify it in a separate commit rather than leaving it behind (skip an extra review round when the fix is small and obvious; run one or ask the user if it is non-trivial). Rename `OPEN_request_<slug>` to `DONE_request_<slug>` and summarize the outcome for the user.

Other options: `--status` lists open findings, `--takeover <from>:<to>` renames every `OPEN_<from>_<slug>` in the active request to `OPEN_<to>_<from>_<slug>` and rechecks waiting replies with `<to>` (useful when `<from>` hits quota or is unavailable), `--dry-run` prints the commands without running them. The user's `~/.config/peer-review/config` sets the models and permissions of the reviewers; leave it as it is. Exit code `3` means the repository changed during the review: inspect the changes and tell the user.

## Reviewer
Repo code and `request.md` are read-only for you. Write only in your own folders inside `.reviews/OPEN_request_<slug>/`.

Read `request.md`, then the repository's own guidance (`AGENTS.md`, `CLAUDE.md` or similar) and whatever it links that concerns the changed files. Run non-destructive checks when useful, such as linters, syntax checks and `git diff --check`.

**First review**
- **First decide whether the change should exist.** If the goal can be reached with a smaller design, or with one sentence the user can remember, make that your first finding (`OPEN_<your code>_smaller-design`) and leave out all findings about the parts it deletes. Dropping the whole change is a welcome answer. Two reviews once wrote 22 findings without asking this, and the design was thrown away the same day.
- Respect the accepted risks and what is out of scope in `request.md`. Still report a highly relevant problem or bloat in the surrounding code.
- Look for bugs, and for code smell in the change and in the code around it: copies, dead code, needless special cases, workarounds, names that no longer fit. Old smell counts too. Say that it is old, and suggest a fix only if it makes the code smaller or clearer.
- For each finding, write `OPEN_<your code>_<slug>/01_review.md`: severity, `path:line`, what fails, the smallest fix and what it costs in lines, and what you checked.
- With no findings, write `DONE_<your code>_<slug>/01_review.md` with `Verdict: DONE`.

**Recheck**

Look only at your `OPEN_` folders whose latest file is a `*_reply.md`. A folder named `OPEN_<your code>_<prev>_<slug>` was handed over from `<prev>`: read the full thread, judge the latest reply on its own merits, and rename it to `DONE_<your code>_<prev>_<slug>` if settled. Read the reply and the diff, then write the next `<NN>_review.md`:
- Fixed, or the push back is sound: write `Verdict: DONE` and rename the folder from `OPEN_` to `DONE_`.
- Still a problem: explain what remains and leave the folder `OPEN_`.
- The fixes made the change grow out of proportion: recommend dropping it and leave the folder `OPEN_`, so that the user decides.
