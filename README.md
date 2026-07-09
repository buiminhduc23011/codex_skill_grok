# Codex Review Skill for Grok CLI

Fork of [lploc94/codex_skill](https://github.com/lploc94/codex_skill), adapted for **[Grok CLI](https://grok.x.ai/)**.

Peer-debate review pack: **Grok** orchestrates (analyze / fix / rebut) while **OpenAI Codex CLI** acts as the independent reviewer.

## Skills

**Core** (default install):

| Command | Purpose |
|---------|---------|
| `/codex-plan-review` | Debate implementation plans before coding |
| `/codex-impl-review` | Review uncommitted or branch changes |
| `/codex-think-about` | Peer reasoning on technical questions |
| `/codex-commit-review` | Review committed code before push |
| `/codex-pr-review` | Review PRs (diff, commits, description) |

**Full** (`-full`):

| Command | Purpose |
|---------|---------|
| `/codex-parallel-review` | 4 Grok subagents + Codex in parallel |
| `/codex-codebase-review` | Chunked review for large codebases |
| `/codex-security-review` | OWASP Top 10 + CWE security review |

## Requirements

- Node.js >= 22
- [Grok CLI](https://grok.x.ai/)
- [OpenAI Codex CLI](https://github.com/openai/codex) (`codex`) in PATH
- OpenAI API key configured for Codex

## Install

From this fork directory:

```bash
# 5 core skills
node bin/codex-skill.js

# all 8 skills
node bin/codex-skill.js -full

# install + inject auto-suggest guidance into ~/.grok/AGENTS.md
node bin/codex-skill.js -full --auto
```

### What it does

1. Installs skills into `~/.grok/skills/` (one directory per skill)
2. Copies shared `codex-runner.js` to `~/.grok/skills/codex-review/scripts/`
3. Injects absolute runner path into each `SKILL.md`
4. Validates runner before finalizing (atomic swap + rollback)
5. With `--auto`: injects review guidance into `~/.grok/AGENTS.md`

### Verify

```bash
node ~/.grok/skills/codex-review/scripts/codex-runner.js version
```

### Reinstall / Update

```bash
node bin/codex-skill.js -full --auto
```

## Grok-specific notes

| Upstream (Claude Code) | This fork (Grok CLI) |
|------------------------|----------------------|
| Install: `~/.claude/skills/` | Install: `~/.grok/skills/` |
| Auto guidance: `~/.claude/CLAUDE.md` | Auto guidance: `~/.grok/AGENTS.md` |
| Peer agent name: Claude | Peer agent name: Grok |
| Parallel agents: Claude Task tool | Parallel agents: `spawn_subagent` |

- Slash commands keep the `codex-*` names (same as upstream).
- Internal template keys (`claude-analysis`, `CLAUDE_ANALYSIS_FORMAT`, …) are intentionally unchanged so the runner stays compatible.
- On Windows, Grok’s shell is PowerShell: prefer piping JSON into `node "$RUNNER" …` (do not use bash `echo` / fragile quoting). The runner itself is Node and cross-platform.

## Usage

In Grok CLI:

```text
/codex-impl-review
/codex-plan-review
/codex-think-about about whether we should use Redis or in-memory cache
```

Or ask naturally — descriptions trigger auto-invocation when relevant.

## License

MIT (same as upstream)
