# SDK Detection Patterns

Use these patterns with Grep to identify AI SDK usage in a project. Search for **all** patterns — projects may use multiple SDKs.

## 1. Anthropic JS/TS SDK (`@anthropic-ai/sdk`)

**Imports:**
```
@anthropic-ai/sdk
```

**Call patterns:**
```
client.messages.create
client.messages.stream
client.beta.messages.create
new Anthropic(
```

**Config patterns:**
```
ANTHROPIC_API_KEY
apiKey:.*sk-ant-
```

## 2. Anthropic Python SDK (`anthropic`)

**Imports:**
```
from anthropic import
import anthropic
```

**Call patterns:**
```
client.messages.create
client.messages.stream
client.beta.messages.create
Anthropic(api_key=
AsyncAnthropic(
```

**Config patterns:**
```
ANTHROPIC_API_KEY
api_key=
```

## 3. Claude Agent SDK — Already Migrated

**JS/TS imports:**
```
@anthropic-ai/claude-agent-sdk
```

**Python imports:**
```
from claude_agent_sdk import
import claude_agent_sdk
```

**Call patterns:**
```
query(
createSdkMcpServer(
```

If detected: inform the user the project already uses Agent SDK. No migration needed.

## 4. OpenAI SDK with Anthropic Endpoint

**Imports:**
```
openai
from openai import
```

**Config patterns (look for both together):**
```
api.anthropic.com
baseURL.*anthropic
base_url.*anthropic
```

**Call patterns:**
```
client.chat.completions.create
```

This pattern indicates the project uses OpenAI's SDK but points to Anthropic's OpenAI-compatible endpoint. Migration is straightforward.

## 5. LangChain with Anthropic

**JS/TS imports:**
```
@langchain/anthropic
```

**Python imports:**
```
from langchain_anthropic import
from langchain.chat_models import ChatAnthropic
langchain_anthropic
```

**Call patterns:**
```
ChatAnthropic(
.invoke(
.stream(
.batch(
```

Migration from LangChain means leaving the LangChain abstraction layer. Assess whether the project uses other LangChain features (chains, vector stores, agents) — if so, migrating just the LLM layer may break the chain.

## 6. Vercel AI SDK with Anthropic

**Imports:**
```
@ai-sdk/anthropic
```

**Call patterns:**
```
anthropic(
generateText(
streamText(
generateObject(
streamObject(
```

Similar to LangChain — the project may depend on Vercel AI SDK's unified interface for multi-provider support. Assess whether the project only uses Anthropic or multiple providers.

## 7. Claude CLI Subprocess Calls

**JS/TS patterns:**
```
exec.*claude
spawn.*claude
execFile.*claude
child_process.*claude
```

**Python patterns:**
```
subprocess.*claude
os.system.*claude
Popen.*claude
```

CLI calls already use OAuth auth. Migration to Agent SDK is recommended for better error handling, streaming, and programmatic control — but functionally equivalent.

## Search Strategy

Run these searches in order:

1. First, check package manifests:
   - `package.json` for JS/TS deps
   - `requirements.txt`, `pyproject.toml`, `setup.py`, `Pipfile` for Python deps

2. Then search source code for import patterns (use Grep with the patterns above)

3. Finally, search for config files:
   - `.env`, `.env.*` for API keys
   - Config files referencing `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`
   - Docker/docker-compose files with environment variables

Report all findings grouped by file, with line numbers.
