# Agentic Research (Responses API)

Use the Responses API when you need multi-step research behavior (tool calls like web search and URL fetching) and/or when you want to run third-party models through Perplexity's platform.

## Endpoint

- `POST https://api.perplexity.ai/v2/responses`

## Presets

Perplexity exposes presets to trade off latency/cost vs depth:

- `fast-search`
- `pro-search`
- `deep-research`

Use presets for consistent behavior instead of manually tuning many low-level knobs.

## Tools

Common tools include:

- `web_search`: search the web as a tool
- `fetch_url`: fetch and read a URL as a tool

Prefer letting the model decide tool usage for research tasks; restrict or disable tools when you need deterministic behavior.

## Perplexity SDK examples

### TypeScript (Node SDK)

```ts
import Perplexity from "@perplexity-ai/perplexity_ai";

const apiKey = process.env["PERPLEXITY_API_KEY"];
if (!apiKey) throw new Error("Missing PERPLEXITY_API_KEY");

const client = new Perplexity({ apiKey });

const resp = await client.responses.create({
  model: "sonar-reasoning-pro",
  preset: "pro-search",
  input: "Compare the pros/cons of Postgres RLS vs app-layer authorization with sources.",
});

console.log(resp.output_text);
```

### Python

```py
from perplexity import Perplexity

client = Perplexity()

resp = client.responses.create(
    model="sonar-reasoning-pro",
    preset="pro-search",
    input="Compare the pros/cons of Postgres RLS vs app-layer authorization with sources.",
)

print(resp.output_text)
```

## OpenAI SDK compatibility

Perplexity supports OpenAI-compatible clients via:

- `base_url` / `baseURL`: `https://api.perplexity.ai/v2`

Example (Python):

```py
from openai import OpenAI

client = OpenAI(api_key="pplx-...", base_url="https://api.perplexity.ai/v2")

resp = client.responses.create(
    model="openai/gpt-5.2",
    input="Summarize the most important AI news this week with sources.",
)
print(resp.output_text)
```

If you need Perplexity-only fields that are not present in your SDK's types, prefer a typed `fetch` wrapper (especially in TypeScript) over `any` casts.
