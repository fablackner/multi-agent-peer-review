# multi-agent-peer-review

An [Agent Skill](https://agentskills.io) that lets one coding agent have its work reviewed by others. Claude Code can ask Codex and Antigravity, Codex can ask Claude Code, and so on.

The agents exchange numbered Markdown files in a local `.reviews/` folder. The implementor fixes a finding or pushes back, the reviewer checks the reply, and the loop ends when every finding is closed. All reviews stay on disk as plain text.

## Install

```sh
npx skills add fablackner/multi-agent-peer-review -g
```

Or clone the repository and link the skill into your agent's skill folder:

```sh
git clone https://github.com/fablackner/multi-agent-peer-review
mkdir -p ~/.agents/skills
ln -s "$PWD/multi-agent-peer-review/skills/multi-agent-peer-review" ~/.agents/skills/
```

Claude Code uses `~/.claude/skills` instead of `~/.agents/skills`.

Requirements: bash, git, and at least one reviewer CLI, installed and logged in.

| Code  | Agent       | CLI      |
|-------|-------------|----------|
| `cdx` | Codex       | `codex`  |
| `cla` | Claude Code | `claude` |
| `agy` | Antigravity | `agy`    |

## Use

Tell your agent:

> Get a peer review of the current work.

The skill describes the full loop in [`SKILL.md`](skills/multi-agent-peer-review/SKILL.md). The runner also works by hand; see `scripts/peer-review --help`.

## Choose models and permissions

By default each reviewer uses the model from its own settings and the permissions listed under [Before you run it](#before-you-run-it). To change that, create `~/.config/peer-review/config`. It is a bash file, and each line replaces the default options of one agent:

```sh
CDX_ARGS=(-s workspace-write -m gpt-6.3-astra --effort high)
CLA_ARGS=(--permission-mode acceptEdits --permission-prompts none --allowedTools "Read,Glob,Grep,Write,Edit,Bash" --model opus)
AGY_ARGS=(--mode auto --model gemini-4-neon-high)
```

If you leave out the permission options, the permissions from the agent's own user settings apply. `peer-review --dry-run` prints the resulting commands.

## Before you run it

- Reviewers run unattended. By default, Codex runs in its `workspace-write` sandbox, Claude Code may use `Bash` and edit files without asking, and Antigravity runs in `auto` mode. Only review repositories you trust.
- The runner compares the git state before and after each review and exits with `3` if anything changed. It cannot prevent a change, and it does not see ignored files or anything outside the repository.
- Each reviewer sends code to its provider and uses your account there.
- On its first run in a repository, the runner adds `.reviews/` to `.git/info/exclude` unless it is already ignored.

## Add an agent

Add its code to `AGENTS`, its options, and a line each in `agent_info` and `agent_cmd` at the top of [`scripts/peer-review`](skills/multi-agent-peer-review/scripts/peer-review), then to `usage` and the code list in `SKILL.md`. The CLI needs a non-interactive mode that can read the repository and write files.

## License

MIT
