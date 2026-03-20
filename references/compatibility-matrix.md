# Compatibility Matrix

Use this matrix to assess whether a project should migrate to Claude Agent SDK.

## Decision Tree

```
Is the project browser-side only (no Node.js/Python backend)?
  → YES: Not feasible. Agent SDK requires filesystem access.
  → NO: Continue ↓

Does the project depend on Anthropic Batch API or prompt caching?
  → YES: Not feasible. These are API-only features.
  → NO: Continue ↓

Does the project require precise per-token cost tracking/billing?
  → YES: Not feasible. OAuth uses subscription quota, no per-token metering.
  → NO: Continue ↓

Is the project a LangChain/Vercel AI SDK app using multiple providers?
  → YES: Partial migration risk. Assess whether replacing just the Anthropic
         provider is worth breaking the unified interface.
  → NO: Continue ↓

Does the project do agentic work (tool calling, file ops, multi-step)?
  → YES: ★ Recommended. Agent SDK is the natural fit.
  → NO: ★ Viable with trade-offs. Inform user of overhead vs cost savings.
```

## Detailed Assessment Criteria

### Runtime Environment

| Environment | Feasible? | Notes |
|-------------|-----------|-------|
| Node.js server | Yes | Primary target |
| Python server | Yes | Use `claude-agent-sdk` (PyPI) |
| CLI tool | Yes | Great fit |
| Background worker | Yes | Mind cold start per query |
| Serverless (Lambda, etc.) | Risky | Cold start ~1-2s, runtime may exceed timeout |
| Browser (client-side) | No | Requires local filesystem |
| Edge runtime (Cloudflare Workers) | No | No filesystem, no subprocess |
| React Native / Mobile | No | No filesystem |

### Use Case Fit

| Use Case | Fit | Trade-offs |
|----------|-----|------------|
| Agentic workflows (multi-step, tools) | Excellent | None — this is what Agent SDK is built for |
| Chatbot with session memory | Good | SDK manages sessions natively |
| Code generation / review | Excellent | Built-in file tools |
| Text generation (one-shot) | Viable | Startup overhead, less parameter control |
| Embeddings | No | Agent SDK doesn't provide embeddings |
| Image generation | No | Not an Agent SDK capability |
| Batch processing (thousands of items) | Poor | Use API SDK + Batch API instead |
| Real-time streaming UI | Good | Works via stream_event, slightly more complex wiring |

### Framework Compatibility

| Framework | Migration Path | Risk |
|-----------|---------------|------|
| Direct `@anthropic-ai/sdk` | Clean replacement | Low |
| Direct `anthropic` (Python) | Clean replacement | Low |
| OpenAI SDK + Anthropic endpoint | Clean replacement | Low |
| LangChain (Anthropic only) | Replace LLM layer | Medium — may break chains |
| LangChain (multi-provider) | Replace Anthropic provider | High — unified interface breaks |
| Vercel AI SDK (Anthropic only) | Clean replacement | Low |
| Vercel AI SDK (multi-provider) | Replace Anthropic provider | High — unified interface breaks |
| Custom wrapper/abstraction | Adapt wrapper internals | Varies |

### Feature Parity

| API SDK Feature | Agent SDK Equivalent | Gap? |
|----------------|---------------------|------|
| `messages.create()` | `query()` | No — but more complex return type |
| `messages.stream()` | `query()` + `stream_event` | No |
| `temperature` / `top_p` | Not exposed | Yes — no fine-grained sampling control |
| `stop_sequences` | Not exposed | Yes |
| `max_tokens` | Not directly exposed | Yes — SDK manages internally |
| `system` prompt | `systemPrompt.append` | Partial — appends to preset, not full control |
| Tool use (functions) | MCP tools via `createSdkMcpServer()` | No — different API, same capability |
| Vision (images) | Supported in prompt content | No |
| Conversation history | `resume` session | No — actually easier |
| Token counting | `message.usage` in result | No |
| Batch API | Not available | Yes — use API SDK for batch |
| Prompt caching | Not available | Yes — use API SDK for caching |

## Trade-off Summary for Simple Chat Apps

When a project only does basic chat completions, present these trade-offs:

**Gains:**
- No API key management — `claude login` once, done
- No per-token billing — uses subscription quota
- Free session management — SDK handles conversation state
- Built-in tools available if needed later

**Costs:**
- ~1-2s cold start overhead per new query (SDK initializes runtime)
- More complex response handling (async generator vs single return)
- No `temperature`/`top_p`/`stop_sequences` control
- Model may invoke tools unless explicitly restricted
- Larger dependency footprint (SDK bundles full CLI runtime)

**Recommendation phrasing:**
> "Your project currently uses simple chat completions. Migrating to Agent SDK will save API costs by using your subscription, but adds startup overhead and code complexity. The trade-off is worth it if cost savings matter more than response latency. Want to proceed?"
