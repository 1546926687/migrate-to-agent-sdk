# Migration Recipes

Concrete code transformation templates for each SDK type. Apply the recipe that matches the detected SDK pattern.

---

## Recipe 1: Anthropic JS/TS SDK → Agent SDK

### 1a. Simple chat completion

```typescript
// ❌ Before: @anthropic-ai/sdk
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

async function chat(prompt: string): Promise<string> {
  const msg = await client.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1024,
    system: 'You are a helpful assistant.',
    messages: [{ role: 'user', content: prompt }],
  });
  return msg.content[0].type === 'text' ? msg.content[0].text : '';
}

// ✅ After: @anthropic-ai/claude-agent-sdk
import { query } from '@anthropic-ai/claude-agent-sdk';

async function chat(prompt: string): Promise<string> {
  let result = '';
  for await (const message of query({
    prompt,
    options: {
      model: 'sonnet',
      cwd: process.cwd(),
      systemPrompt: {
        type: 'preset',
        preset: 'claude_code',
        append: 'You are a helpful assistant.',
      },
      permissionMode: 'bypassPermissions',
      allowDangerouslySkipPermissions: true,
      allowedTools: [],  // no tools = pure text generation
    },
  })) {
    if (message.type === 'result') {
      result = message.result;
    }
  }
  return result;
}
```

### 1b. Streaming text

```typescript
// ❌ Before
const stream = await client.messages.stream({
  model: 'claude-sonnet-4-20250514',
  max_tokens: 1024,
  messages: [{ role: 'user', content: prompt }],
});
for await (const chunk of stream) {
  if (chunk.type === 'content_block_delta' && chunk.delta.type === 'text_delta') {
    process.stdout.write(chunk.delta.text);
  }
}

// ✅ After
for await (const message of query({ prompt, options: { model: 'sonnet', cwd: process.cwd() } })) {
  if (message.type === 'stream_event') {
    const event = message.event;
    if (event.type === 'content_block_delta' && event.delta?.type === 'text_delta') {
      process.stdout.write(event.delta.text);
    }
  }
}
```

### 1c. With tool use (function calling)

```typescript
// ❌ Before: manual tool loop with API SDK
const response = await client.messages.create({
  model: 'claude-sonnet-4-20250514',
  max_tokens: 1024,
  tools: [{ name: 'get_weather', description: '...', input_schema: { ... } }],
  messages,
});
// ... manual tool result loop ...

// ✅ After: use MCP tools (Agent SDK handles the tool loop automatically)
import { query, createSdkMcpServer, tool } from '@anthropic-ai/claude-agent-sdk';
import { z } from 'zod';

const mcpServer = createSdkMcpServer({
  name: 'my-tools',
  version: '1.0.0',
  tools: [
    tool(
      'get_weather',
      'Get current weather for a city',
      { city: z.string().describe('City name') },
      async ({ city }) => ({
        content: [{ type: 'text' as const, text: JSON.stringify(await fetchWeather(city)) }],
      }),
    ),
  ],
});

for await (const message of query({
  prompt,
  options: {
    model: 'sonnet',
    cwd: process.cwd(),
    permissionMode: 'bypassPermissions',
    allowDangerouslySkipPermissions: true,
    allowedTools: ['mcp__my-tools__get_weather'],
    mcpServers: { 'my-tools': mcpServer },
  },
})) {
  if (message.type === 'result') {
    console.log(message.result);
  }
}
```

### 1d. Multi-turn conversation with session persistence

```typescript
// ❌ Before: manually maintaining messages array
const messages = [];
messages.push({ role: 'user', content: 'Hello' });
const r1 = await client.messages.create({ model: '...', messages });
messages.push({ role: 'assistant', content: r1.content });
messages.push({ role: 'user', content: 'Follow up' });
const r2 = await client.messages.create({ model: '...', messages });

// ✅ After: Agent SDK manages sessions automatically
let sessionId: string | undefined;

async function chat(prompt: string): Promise<string> {
  let result = '';
  for await (const message of query({
    prompt,
    options: {
      model: 'sonnet',
      cwd: process.cwd(),
      ...(sessionId ? { resume: sessionId } : {}),
    },
  })) {
    if (message.type === 'system' && message.subtype === 'init') {
      sessionId = message.session_id;
    }
    if (message.type === 'result') {
      result = message.result;
    }
  }
  return result;
}
```

---

## Recipe 2: Anthropic Python SDK → Agent SDK

### 2a. Simple chat completion

```python
# ❌ Before: anthropic
from anthropic import Anthropic
import os

client = Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

def chat(prompt: str) -> str:
    msg = client.messages.create(
        model="claude-sonnet-4-20250514",
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}],
    )
    return msg.content[0].text

# ✅ After: claude_agent_sdk
import asyncio
from claude_agent_sdk import query

async def chat(prompt: str) -> str:
    result = ""
    async for message in query(prompt=prompt):
        if message.type == "result":
            result = message.result
    return result

# Sync wrapper if needed
def chat_sync(prompt: str) -> str:
    return asyncio.run(chat(prompt))
```

### 2b. Streaming

```python
# ❌ Before
with client.messages.stream(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": prompt}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)

# ✅ After
async for message in query(prompt=prompt):
    if message.type == "stream_event":
        event = message.event
        if getattr(event, "type", None) == "content_block_delta":
            delta = getattr(event, "delta", None)
            if delta and getattr(delta, "type", None) == "text_delta":
                print(delta.text, end="", flush=True)
```

---

## Recipe 3: OpenAI SDK (Anthropic endpoint) → Agent SDK

```typescript
// ❌ Before: openai SDK pointing to Anthropic
import OpenAI from 'openai';

const client = new OpenAI({
  baseURL: 'https://api.anthropic.com/openai/',
  apiKey: process.env.ANTHROPIC_API_KEY,
});
const resp = await client.chat.completions.create({
  model: 'claude-sonnet-4-20250514',
  messages: [{ role: 'user', content: prompt }],
});
const text = resp.choices[0].message.content;

// ✅ After: same as Recipe 1a
import { query } from '@anthropic-ai/claude-agent-sdk';
// ... (see Recipe 1a)
```

---

## Recipe 4: LangChain → Agent SDK

**Before migrating**: Check if the project uses LangChain chains, agents, or vector stores beyond just the LLM. If so, migrating only the LLM breaks the chain — consider whether migration is worth it.

```typescript
// ❌ Before: @langchain/anthropic
import { ChatAnthropic } from '@langchain/anthropic';

const model = new ChatAnthropic({
  modelName: 'claude-sonnet-4-20250514',
  anthropicApiKey: process.env.ANTHROPIC_API_KEY,
});
const result = await model.invoke([
  { role: 'system', content: 'You are helpful.' },
  { role: 'user', content: prompt },
]);
const text = result.content;

// ✅ After: same as Recipe 1a with systemPrompt.append
```

```python
# ❌ Before: langchain_anthropic
from langchain_anthropic import ChatAnthropic

model = ChatAnthropic(model="claude-sonnet-4-20250514")
result = model.invoke("Hello")

# ✅ After: same as Recipe 2a
```

---

## Recipe 5: Vercel AI SDK → Agent SDK

```typescript
// ❌ Before: @ai-sdk/anthropic
import { anthropic } from '@ai-sdk/anthropic';
import { generateText } from 'ai';

const { text } = await generateText({
  model: anthropic('claude-sonnet-4-20250514'),
  prompt: 'Hello',
});

// ✅ After: same as Recipe 1a
```

---

## Recipe 6: CLI subprocess → Agent SDK

```typescript
// ❌ Before: spawning claude CLI
import { execFile } from 'child_process';

const result = await new Promise((resolve, reject) => {
  execFile('claude', ['--print', '-p', prompt], (err, stdout) => {
    if (err) reject(err);
    else resolve(stdout);
  });
});

// ✅ After: direct SDK call (same as Recipe 1a)
// Benefits: proper error handling, streaming, session management, no subprocess overhead
```

```python
# ❌ Before
import subprocess
result = subprocess.run(['claude', '--print', '-p', prompt], capture_output=True, text=True)
text = result.stdout

# ✅ After: same as Recipe 2a
```

---

## Common Post-Migration Tasks

### Remove API key references

Search and remove from:
- `.env` / `.env.local` / `.env.production`
- `docker-compose.yml` environment sections
- CI/CD config (GitHub Actions secrets, etc.)
- README setup instructions

### Update dependencies

**JS/TS `package.json`:**
```diff
- "@anthropic-ai/sdk": "^0.x.x",
+ "@anthropic-ai/claude-agent-sdk": "*",
```

**Python `requirements.txt`:**
```diff
- anthropic>=0.x.x
+ claude-agent-sdk
```

### Add auth setup documentation

Add to README or setup guide:
```markdown
## Authentication

This project uses Claude Agent SDK with OAuth authentication.

### First-time setup
\`\`\`bash
claude login
\`\`\`

This opens your browser to authenticate with your Claude subscription.
Your credentials are saved to `~/.claude/.credentials.json` and used automatically.
```

### Token usage tracking

If the original code tracked token usage, extract it from the result message:

```typescript
if (message.type === 'result') {
  const { usage, modelUsage } = message;
  // usage.input_tokens, usage.output_tokens
  // modelUsage: per-model breakdown
}
```
