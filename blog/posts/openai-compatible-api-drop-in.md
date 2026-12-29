---
title: Switching to an OpenAI-compatible API without rewriting your code
headline: Switching to an OpenAI-compatible API without rewriting your code.
category: Guide
date: 2026-12-29
author: The Malibu team
description: What an OpenAI-compatible endpoint actually covers, the three values you change to move a coding agent onto api.malibu.tech, and the model IDs that break first.
lede: The model string is where most migrations break. Here is what stays identical when you point an existing client at api.malibu.tech, what you have to edit, and how to test the swap before you commit to it.
excerpt: Change the base URL, the key and the model string. Everything else stays.
keywords: [openai compatible api, drop-in openai replacement, openai api base url change, openai compatible chat completions, switch llm provider without code changes]
heroImage: /images/brand/blog-hero-pre-beta.svg
heroAlt: A laptop at sunset with a terminal open on a base URL edit, beside a mesh of connected Macs.
ogImage: /images/brand/blog-hero-macbook-sunset-mesh.jpg
draft: false
faq: [{"q":"Do I need a new SDK to call api.malibu.tech?","a":"No. The official OpenAI SDKs accept a base_url, so you keep the same package and the same client object. You change the base URL, the API key and the model string."},{"q":"Will my tool definitions and JSON schemas still work?","a":"The request shape is the same, so tools and response_format blocks carry over unchanged. What changes is how well a given model follows them, so run one tool-calling turn and one strict schema call against the new model before you switch traffic over."},{"q":"How do I know which model actually served my request?","a":"Every response carries a signed receipt you can check with malibu-verify. It records the model that served the request, so you do not have to trust a dashboard label."}]
---

An OpenAI-compatible endpoint speaks the same HTTP contract as the chat completions API: same request body, same response body, same server-sent-event stream, same tool-call structure, same `response_format` block for JSON schema. The official SDKs work unmodified because they all take a `base_url`.

That is the whole promise. It does not mean identical model behavior, identical tokenizers, identical context limits or identical error text. Those are per-model properties, and they are where a migration actually breaks.

## The three values you change

1. `base_url` becomes `https://api.malibu.tech/v1`
2. `api_key` becomes your Malibu key
3. `model` becomes a catalog ID

Nothing else in the client changes.

```python
import os
from openai import OpenAI

client = OpenAI(
    base_url="https://api.malibu.tech/v1",
    api_key=os.environ["MALIBU_API_KEY"],
)

resp = client.chat.completions.create(
    model="moonshotai/kimi-k3.1-pro",
    messages=[{"role": "user", "content": "Explain this stack trace."}],
)
print(resp.choices[0].message.content)
```

The same swap in Node:

```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://api.malibu.tech/v1",
  apiKey: process.env.MALIBU_API_KEY,
});
```

And in a shell, if you want to prove the endpoint answers before touching application code:

```bash
curl https://api.malibu.tech/v1/chat/completions \
  -H "Authorization: Bearer $MALIBU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"deepseek/deepseek-v4.1-flash","messages":[{"role":"user","content":"ping"}]}'
```

## Model IDs are the part that actually breaks

Catalog IDs are not always shaped the way you expect. Some carry a vendor prefix, some do not. Copy the exact string from the catalog instead of guessing from a model name you saw in a benchmark table.

| Model ID | Input $/1M | Output $/1M | 1M in + 1M out |
|---|---|---|---|
| `deepseek/deepseek-v4.1-flash` | 0.042 | 0.175 | 0.217 |
| `openai/gpt-oss-120b` | 0.08 | 0.4 | 0.48 |
| `qwen2.5-coder-32b-instruct` | 0.425 | 0.85 | 1.275 |
| `moonshotai/kimi-k3.1-pro` | 0.45 | 2.95 | 3.40 |
| `anthropic/claude-sonnet-5.5` | 1.59 | 7.95 | 9.54 |
| `anthropic/claude-opus-5.5` | 2.64 | 13.2 | 15.84 |
| `gpt-6.2-astra` | 3.99 | 19.99 | 23.98 |

Those are list prices per million tokens. The last column is just the two added together, which is a rough way to compare models on a workload that reads and writes about the same volume. Coding agents usually read far more than they write, so weight the input column accordingly.

## Streaming keeps the same shape

Server-sent events, `data:` lines, a `[DONE]` sentinel at the end. If your client already handles OpenAI streams, it handles this one.

```python
stream = client.chat.completions.create(
    model="deepseek/deepseek-v4.1-flash",
    messages=[{"role": "user", "content": "Write a changelog entry for this diff."}],
    stream=True,
)

for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="", flush=True)
```

Two things to check on your first long run: that your terminal or UI flushes each chunk instead of buffering the whole response, and that your timeout is set for generation time rather than time-to-first-token. A slow first token and a stalled stream look identical if you only measure the total.

## Tool calls and structured output

Tool definitions travel unchanged. The `tools` array, the `tool_calls` field on the assistant message, the `tool` role for results: all the same keys.

```python
tools = [{
    "type": "function",
    "function": {
        "name": "read_file",
        "description": "Read a file from the repository",
        "parameters": {
            "type": "object",
            "properties": {"path": {"type": "string"}},
            "required": ["path"],
        },
    },
}]
```

Strict JSON schema works the same way, through `response_format`:

```python
resp = client.chat.completions.create(
    model="qwen2.5-coder-32b-instruct",
    messages=[{"role": "user", "content": "Return a patch plan."}],
    response_format={
        "type": "json_schema",
        "json_schema": {"name": "patch_plan", "strict": True, "schema": {...}},
    },
)
```

What you should verify per model, not per provider: whether tool-call IDs round-trip correctly through your loop, whether the model respects `strict` on nested objects, and whether it emits a refusal or a malformed object when the schema is impossible to satisfy. Those are model behaviors, and they differ across the catalog even when the wire format is identical.

## What is different on purpose

**A signed receipt on every response.** Each response carries an Ed25519-signed receipt you can verify with `malibu-verify`, so you can check which model served a request instead of trusting a label in a dashboard. The [signed inference receipt post](/blog/signed-inference-receipt) covers the field list and the verification steps.

**Error bodies you have to read.** A 4xx from this endpoint is not guaranteed to be word-for-word the same as a 4xx from another provider, and the model-not-found case in particular is worth handling explicitly, because a typo in a catalog ID is the single most common migration failure. The [custom API errors in coding agents](/blog/custom-api-errors-coding-agents) post walks through the shapes worth catching.

**A different pricing model.** The [Pricing](/pricing) page is the umbrella. Member Tiers (Starter, Builder, Pro, Max) apply a deposit discount to metered usage, and the Unlimited Plan is a flat rate for coding agents that would otherwise burn through metered tokens. If your workload is a single agent running all day, price it both ways before you pick.

## A migration checklist

- [ ] `base_url` points at `https://api.malibu.tech/v1`
- [ ] the key comes from an environment variable, not source
- [ ] every `model` string is copied from the catalog, not typed from memory
- [ ] one streaming call with a long output, checked for per-chunk flushing
- [ ] one full tool-calling turn, checked for ID round-tripping
- [ ] one strict JSON schema call, checked for a valid object
- [ ] one deliberate failure, checked against your error handling
- [ ] one receipt verified with `malibu-verify`

Run those eight checks against a single model before you move traffic. Then swap the model string, not the code, when you want to compare a cheaper option against the one you started with.
