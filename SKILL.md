---
name: migrate-to-agent-sdk
description: |
  Detect current AI SDK usage (Anthropic API SDK, OpenAI SDK, LangChain, Vercel AI SDK, etc.) in a project and migrate it to the Claude Agent SDK, enabling OAuth subscription-based authentication instead of API keys. Use this skill when the user wants to: switch from API key to OAuth/subscription auth, migrate to Claude Agent SDK, replace @anthropic-ai/sdk or anthropic Python SDK with Agent SDK, stop paying for API usage and use their Claude subscription instead, or when you detect code importing anthropic/openai SDKs and the user mentions wanting to use their Claude subscription.
---

# Migrate to Claude Agent SDK

This skill analyzes a project's current AI SDK usage and migrates it to the Claude Agent SDK (`@anthropic-ai/claude-agent-sdk` for JS/TS, `claude-agent-sdk` for Python), enabling OAuth subscription-based authentication instead of API keys.

## Why migrate?

The Claude Agent SDK authenticates via OAuth (the same mechanism as `claude login`), which means:
- No API key needed — uses your Claude Pro/Team/Enterprise subscription
- No per-token billing — runs on subscription quota
- Built-in agentic capabilities (file ops, tools, sessions, MCP)

## Workflow

Follow these three steps in order. Do NOT skip the assessment step — always inform the user of trade-offs before making changes.

### Step 1: Scan & Detect

Scan the project to identify all AI SDK usage. Use Grep and Glob to find:

1. **Import statements** — identify which SDK(s) are in use
2. **Client initialization** — find API key configuration
3. **API call sites** — understand the calling patterns (chat, streaming, tool use, etc.)
4. **Configuration** — env vars, config files referencing API keys

Read `references/detection-patterns.md` for the complete list of patterns to search for across 7 SDK types.

**Output a detection report** to the user:

```
## Detection Report

| File | SDK | Pattern | Line |
|------|-----|---------|------|
| src/chat.ts | @anthropic-ai/sdk | messages.create() | 42 |
| ... | ... | ... | ... |

Language: TypeScript
Current Auth: ANTHROPIC_API_KEY via .env
```

### Step 2: Assess Compatibility

Evaluate whether migration makes sense. There are three outcomes:

#### Recommended — Agentic workflows
The project uses multi-turn conversations, tool calling, file operations, or session management. Agent SDK is the natural fit.

#### Viable with trade-offs — Simple chat / text generation
The project only does basic chat completions. Migration works but comes with:
- **Startup overhead**: Agent SDK initializes a full runtime (tools, sessions, MCP). Adds ~1-2s cold start per query.
- **Code complexity**: Must iterate an async generator instead of a single API call.
- **Less parameter control**: `query()` doesn't expose `temperature`, `top_p`, `stop_sequences`.
- **Tool side effects**: Model may invoke built-in tools unless explicitly restricted via `disallowedTools`.
- **Benefit**: Saves API costs by using subscription quota.

Present these trade-offs clearly and let the user decide.

#### Not feasible
- Browser-side code (Agent SDK is Node.js / Python only, requires local filesystem)
- Projects depending on Anthropic Batch API, prompt caching, or other API-only features
- Projects where precise per-token cost tracking is required

**Output an assessment** to the user with a clear recommendation and reasoning.

### Step 3: Execute Migration

Only proceed after the user confirms. Read `references/migration-recipes.md` for framework-specific code transformation templates.

#### 3a. Update dependencies

**JS/TS:**
```bash
npm uninstall @anthropic-ai/sdk  # or the old SDK
npm install @anthropic-ai/claude-agent-sdk
```

**Python:**
```bash
pip uninstall anthropic  # or the old SDK
pip install claude-agent-sdk
```

#### 3b. Transform code

For each detected call site, apply the appropriate migration recipe from `references/migration-recipes.md`. The core transformation:

**JS/TS — API SDK → Agent SDK:**
```typescript
// Before
import Anthropic from '@anthropic-ai/sdk';
const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });
const msg = await client.messages.create({
  model: 'claude-sonnet-4-20250514',
  max_tokens: 1024,
  messages: [{ role: 'user', content: prompt }],
});
const text = msg.content[0].text;

// After
import { query } from '@anthropic-ai/claude-agent-sdk';

async function askClaude(prompt: string): Promise<string> {
  let result = '';
  for await (const message of query({
    prompt,
    options: {
      model: 'sonnet',
      cwd: process.cwd(),
      permissionMode: 'bypassPermissions',
      allowDangerouslySkipPermissions: true,
      allowedTools: [],  // empty = text-only, no tool use
    },
  })) {
    if (message.type === 'result') {
      result = message.result;
    }
  }
  return result;
}
```

**Python — anthropic SDK → Agent SDK:**
```python
# Before
from anthropic import Anthropic
client = Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
msg = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": prompt}],
)
text = msg.content[0].text

# After
from claude_agent_sdk import query
import asyncio

async def ask_claude(prompt: str) -> str:
    result = ""
    async for message in query(prompt=prompt):
        if message.type == "result":
            result = message.result
    return result
```

#### 3c. Migrate authentication

1. Remove `ANTHROPIC_API_KEY` from `.env`, environment configs, and code
2. Add setup instructions for the user:
   ```bash
   # One-time setup: authenticate with your Claude subscription
   claude login
   # This creates ~/.claude/.credentials.json (auto-read by Agent SDK)
   ```
3. If the project has a README or setup docs, update the auth section

#### 3d. Handle edge cases

- **Streaming UI**: If the original code streamed text to a UI, wire up `stream_event` handling. See the streaming recipe in `references/migration-recipes.md`.
- **System prompts**: Map to `systemPrompt: { type: 'preset', preset: 'claude_code', append: '...' }` or use the prompt parameter directly.
- **Tool use**: If the project defined custom tools via API SDK, migrate them to MCP tools using `createSdkMcpServer()` and `tool()`.
- **Error handling**: Replace API error catches with result subtype checks (`error_during_execution`, `error_max_turns`).
- **Session persistence**: If the project maintained conversation history manually, leverage Agent SDK's built-in session resume (`resume: sessionId`).

### Step 4: Verify

After migration:
1. Run the project's existing tests (if any)
2. Verify `claude login` is done and `~/.claude/.credentials.json` exists
3. Do a smoke test — run the simplest possible query to confirm Agent SDK works
4. Check that no `ANTHROPIC_API_KEY` references remain in the codebase
