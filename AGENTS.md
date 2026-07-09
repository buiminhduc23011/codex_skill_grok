# AGENTS.md — codex_skill_grok

Fork of `lploc94/codex_skill` for **Grok CLI**.

## Overview

Installer (`node bin/codex-skill.js`) installs the `codex-review` skill pack into `~/.grok/skills/`.

Skills use OpenAI Codex CLI via `codex-runner.js`. Grok is the orchestrating peer (analyze / fix / rebut); Codex is the independent reviewer.

## Install targets

- Skills: `~/.grok/skills/codex-*`
- Runner: `~/.grok/skills/codex-review/scripts/codex-runner.js`
- Optional auto-guidance: `~/.grok/AGENTS.md`

## Requirements

- Node.js >= 22
- Grok CLI
- Codex CLI in PATH + OpenAI API key

## Do not break

- Keep template keys (`claude-analysis`, `claude-staged`, …) and placeholder names (`CLAUDE_ANALYSIS_FORMAT`, `CLAUDE_ONLY_FINDINGS`) stable — the runner hardcodes them.
- Prompt section headings in `references/prompts.md` must match `TEMPLATE_MAP` values in `codex-runner.js`.
- File `references/claude-analysis-template.md` name is required by the runner.
