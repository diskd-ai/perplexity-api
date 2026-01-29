# Chat Completions (Sonar)

Use Chat Completions for grounded Q&A and concise research answers with citations.

## Endpoints

- Sync: `POST https://api.perplexity.ai/v2/chat/completions`
- Async (deep research): `POST https://api.perplexity.ai/v2/async/chat/completions`

## Models

- `sonar`: general grounded Q&A
- `sonar-pro`: higher quality, best default for "answer with citations"
- `sonar-reasoning-pro`: harder reasoning tasks (often higher latency/cost)
- `sonar-deep-research`: long-running research via the async endpoint

## Core request fields

- `model`: Sonar model name
- `messages`: OpenAI-style chat messages
- `max_tokens`: cap output size
- `temperature`, `top_p`: sampling controls
- `presence_penalty`, `frequency_penalty`: repetition controls
- `stop`: stop sequences
- `seed`: deterministic sampling (when supported)
- `stream`: stream via SSE
- `stream_mode`: control streaming format (when supported)

## Web search controls (`web_search_options`)

Common knobs (snake_case in HTTP/Python; camelCase in the Node SDK):

- `search_context_size`: `low` | `medium` | `high`
- `search_mode`: `web` | `academic` | `sec`
- `search_recency_filter`: `hour` | `day` | `week` | `month` | `year`
- `search_domain_filter`: string[] (max 20). Exclude a domain by prefixing with `-` (for example `-reddit.com`).
- `search_after_date_filter` / `search_before_date_filter`: `MM/DD/YYYY`
- `last_updated_after_filter` / `last_updated_before_filter`: `MM/DD/YYYY`
- `safe_search`: boolean
- `enable_search_classifier`: boolean
- `user_location`: `{ country, region, city }`
- `return_related_questions`: boolean

## Structured outputs (`response_format`)

Use `response_format` to constrain the output:

- `type: "json_schema"` with a JSON Schema
- `type: "regex"` with a regular expression

Validate the model output at the boundary and convert it into your typed domain models.

## Attachments (files + images)

Use content parts inside a message `content` array.

### Image input

```json
{
  "model": "sonar-pro",
  "messages": [
    {
      "role": "user",
      "content": [
        { "type": "text", "text": "What is in this image?" },
        { "type": "image_url", "image_url": { "url": "https://example.com/photo.jpg" } }
      ]
    }
  ]
}
```

### File input (URL or base64 bytes)

```json
{
  "model": "sonar-pro",
  "messages": [
    {
      "role": "user",
      "content": [
        { "type": "text", "text": "Summarize this PDF." },
        { "type": "file_url", "file_url": { "url": "https://example.com/report.pdf", "file_name": "report.pdf" } }
      ]
    }
  ]
}
```

For file base64, Perplexity expects **only the base64 string** (no `data:...` prefix). Check Perplexity docs for file-count/size limits and supported types.

## Returning images and videos

Perplexity can include media results in the response:

- Images: enable `return_images` (optionally filter by `image_domain_filter` and `image_format_filter`)
- Videos: enable `return_videos` via `media_response.overrides.return_videos`

See Perplexity docs for the exact request shapes and response fields (`images` / `videos`).

## Streaming (SSE)

### TypeScript (Node SDK)

```ts
import Perplexity from "@perplexity-ai/perplexity_ai";

const apiKey = process.env["PERPLEXITY_API_KEY"];
if (!apiKey) throw new Error("Missing PERPLEXITY_API_KEY");

const client = new Perplexity({ apiKey });

const stream = await client.chat.completions.create({
  model: "sonar-pro",
  messages: [{ role: "user", content: "Give me 3 bullet points about Rust 2024." }],
  stream: true,
});

for await (const streamChunk of stream) {
  process.stdout.write(streamChunk.content ?? "");
}
process.stdout.write("\n");
```

### Python

```py
from perplexity import Perplexity

client = Perplexity()

stream = client.chat.completions.create(
    model="sonar-pro",
    messages=[{"role": "user", "content": "Give me 3 bullet points about Rust 2024."}],
    stream=True,
)

for chunk in stream:
    delta = chunk.choices[0].delta.content
    if delta:
        print(delta, end="")
print()
```

## Async deep research (`sonar-deep-research`)

Use the async endpoint for long requests (can take up to ~15 minutes). Results are stored for a limited time (for example, 30 days), so persist what you need.

Workflow:

1. `POST /async/chat/completions` to start a request. Save `id`.
2. `GET /async/chat/completions/{id}` until `status` is `COMPLETED` (or `FAILED`).

## SDK examples

### TypeScript (Node SDK)

```ts
import Perplexity from "@perplexity-ai/perplexity_ai";

const apiKey = process.env["PERPLEXITY_API_KEY"];
if (!apiKey) throw new Error("Missing PERPLEXITY_API_KEY");

const client = new Perplexity({ apiKey });

const chunk = await client.chat.completions.create({
  model: "sonar-pro",
  messages: [{ role: "user", content: "List 5 recent changes in JavaScript." }],
  web_search_options: {
    searchContextSize: "medium",
    searchRecencyFilter: "month",
    searchDomainFilter: ["developer.mozilla.org", "-reddit.com"],
  },
});

console.log(chunk.content);
```

### Python (Perplexity SDK)

```py
from perplexity import Perplexity

client = Perplexity()

completion = client.chat.completions.create(
    model="sonar-pro",
    messages=[{"role": "user", "content": "List 5 recent changes in JavaScript."}],
    web_search_options={
        "search_context_size": "medium",
        "search_recency_filter": "month",
        "search_domain_filter": ["developer.mozilla.org", "-reddit.com"],
    },
)

print(completion.choices[0].message.content)
print(completion.citations)
```
