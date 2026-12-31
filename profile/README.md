# Spec-Driven Development & Context Engineering for AI Coding Agents

**Archcore is a git-native context layer for AI coding agents.** It keeps your project's specs, decisions, and rules in the repo. Your coding agent reads them before it writes, so it builds by this repo's rules instead of the ones it happens to know.

Claude Code · Cursor · Codex CLI · GitHub Copilot · OpenCode · Gemini CLI · any MCP agent

## Start

```bash
curl -fsSL https://archcore.ai/install.sh | bash   # Windows: irm https://archcore.ai/install.ps1 | iex
archcore init                                      # in your project
```

Then ask your agent: `/archcore:plan` before you build, `/archcore:review` before merge. Between the two you need no command: say "we decided to use X", and the agent records the document.

[Website](https://archcore.ai) · [Docs](https://docs.archcore.ai) · [Quick start](https://docs.archcore.ai/start/quick-start/) · [Source](https://github.com/archcore-ai/archcore) · [Learn](https://archcore.ai/learn/)
