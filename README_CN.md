# migrate-to-agent-sdk

一个 Claude Code skill，自动检测项目中的 AI SDK 使用方式，并迁移到 [Claude Agent SDK](https://docs.anthropic.com/en/docs/agent-sdk)，用 OAuth 订阅认证替代 API Key。

## 为什么要迁移？

Claude Agent SDK 通过 OAuth 认证（`claude login`），这意味着：
- **无需 API Key** — 直接使用你的 Claude Pro/Team/Enterprise 订阅
- **无按量计费** — 使用订阅额度，不按 token 收费
- **内置 Agent 能力** — 文件操作、工具调用、会话管理、MCP

## 支持的 SDK

| SDK | 语言 | 迁移目标 |
|-----|------|---------|
| `@anthropic-ai/sdk` | JS/TS | → `@anthropic-ai/claude-agent-sdk` |
| `anthropic` | Python | → `claude-agent-sdk` |
| OpenAI SDK + Anthropic 端点 | JS/TS/Python | → Agent SDK |
| `@langchain/anthropic` | JS/TS | → Agent SDK |
| `langchain-anthropic` | Python | → Agent SDK |
| `@ai-sdk/anthropic` (Vercel) | JS/TS | → Agent SDK |
| `claude` CLI 子进程调用 | JS/TS/Python | → Agent SDK |

## 安装

```bash
git clone https://github.com/1546926687/migrate-to-agent-sdk.git ~/.claude/skills/migrate-to-agent-sdk
```

## 使用方式

在 Claude Code 中：

- 输入 `/migrate-to-agent-sdk` 手动触发
- 或者描述你的意图（如"我想用 Claude 订阅替代 API Key"），skill 会自动触发

## 工作流程

1. **扫描检测** — 识别项目中所有 AI SDK 的使用位置和方式
2. **兼容性评估** — 评估迁移的 trade-off，告知你可能的影响
3. **执行迁移** — 转换代码、更新依赖、迁移认证方式

## 许可证

MIT
