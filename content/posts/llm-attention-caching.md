---
title: "How to miss LLM cache - The Backwards Intuition About LLM Chat History"
date: 2026-04-04
draft: false
---

When you want to save tokens and make LLM responses faster, you may start trimming chat history. Pass only the last 2–3 messages, send fewer tokens, pay less. Seems logical? It's backwards.

## How Prompt Caching Works

LLM providers cache the computation for prompt prefixes. If a request starts with the same token sequence as the last one, the provider serves cached results at a steep discount: ~90% off on Anthropic, ~50% off on OpenAI.

In a multi-turn conversation, messages 1–N are identical between turns. Only the new message changes. So a 20-message history that would cost $0.10 at full price costs ~$0.01 when cached.

## Why Trimming Backfires

Trimming history changes the prefix. The provider sees a new sequence, gets a cache miss, and charges full price.

```text
Turn 2:  [system] [msg1] [msg2]            → HIT on [system][msg1]
Turn 3:  [system] [msg1] [msg2] [msg3]     → HIT on [system][msg1][msg2]

# "Optimize" by trimming to last 2 messages:
Turn 4:  [system] [msg2] [msg3] [msg4]     → MISS (prefix changed)
Turn 5:  [system] [msg3] [msg4] [msg5]     → MISS (prefix changed again)
```

Every turn becomes a cold start. You tried to save money and made it more expensive.

## When Trimming Actually Makes Sense

Trim for *quality*, not cost: when old messages add noise, when the model loses focus on long contexts, or when you're hitting context window limits.

## Maximizing Cache Hits

Keep the stable part first and let history grow monotonically:

```text
[system prompt]       ← never changes → always cached
[msg1] [msg2] ...     ← prefix always identical → cached
[new message]         ← only this is new
```

On Anthropic, you can explicitly mark your system prompt for caching:

```python
system=[{
    "type": "text",
    "text": "Your system prompt here...",
    "cache_control": {"type": "ephemeral"}
}]
```

For message history, prefix caching is automatic.

## TL;DR

Pass the full history. The provider caches what hasn't changed. Trimming breaks the cache and costs more. Trim for relevance and focus, never to reduce token count.
