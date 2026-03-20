# migrate-to-agent-sdk

[中文文档](./README_CN.md)

A Claude Code skill that detects current AI SDK usage in your project and migrates it to the [Claude Agent SDK](https://docs.anthropic.com/en/docs/agent-sdk), enabling OAuth subscription-based authentication instead of API keys.

## Why?

The Claude Agent SDK authenticates via OAuth (`claude login`), which means:
- **No API key needed** — uses your Claude Pro/Team/Enterprise subscription
- **No per-token billing** — runs on subscription quota
- **Built-in agentic capabilities** — file ops, tools, sessions, MCP

## Supported SDKs

| SDK | Language | Migration |
|-----|----------|-----------|
| `@anthropic-ai/sdk` | JS/TS | → `@anthropic-ai/claude-agent-sdk` |
| `anthropic` | Python | → `claude-agent-sdk` |
| OpenAI SDK + Anthropic endpoint | JS/TS/Python | → Agent SDK |
| `@langchain/anthropic` | JS/TS | → Agent SDK |
| `langchain-anthropic` | Python | → Agent SDK |
| `@ai-sdk/anthropic` (Vercel) | JS/TS | → Agent SDK |
| `claude` CLI subprocess | JS/TS/Python | → Agent SDK |

## Install

```bash
git clone https://github.com/1546926687/migrate-to-agent-sdk.git ~/.claude/skills/migrate-to-agent-sdk
```

## Usage

In Claude Code, either:

- Type `/migrate-to-agent-sdk` to trigger manually
- Describe your intent (e.g., "I want to use my Claude subscription instead of an API key") and the skill triggers automatically

## How it works

1. **Scan & Detect** — identifies all AI SDK usage in your project
2. **Assess Compatibility** — evaluates trade-offs and tells you what to expect
3. **Execute Migration** — transforms code, updates deps, migrates auth

## License

MIT
