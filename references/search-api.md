# Search API

Use the Search API when you want ranked results (titles/URLs/snippets) without LLM synthesis.

## Endpoint

- `POST https://api.perplexity.ai/v2/search`

## Core request fields

Common knobs (snake_case in HTTP/Python; camelCase in the Node SDK):

- `query`: string[] (batch multiple queries)
- `max_results`: integer (page size)
- `page`: integer (pagination)
- `country_code`: ISO 3166-1 alpha-2 (bias results by country)
- `location_filter`: `{ country, region, city }`
- `search_domain_filter`: string[] (max 20; exclude with `-domain.com`)
- `search_recency_filter`: `hour` | `day` | `week` | `month` | `year`
- `search_after_date_filter` / `search_before_date_filter`: `YYYY-MM-DD`
- `search_language_filter`: string[] (max 10)
- `safe_search`: boolean
- `return_images`: boolean

## SDK examples

### TypeScript (Node SDK)

```ts
import Perplexity from "@perplexity-ai/perplexity_ai";

const apiKey = process.env["PERPLEXITY_API_KEY"];
if (!apiKey) throw new Error("Missing PERPLEXITY_API_KEY");

const client = new Perplexity({ apiKey });

const search = await client.search.create({
  query: ["Perplexity API documentation", "sonar-pro web_search_options"],
  maxResults: 5,
  searchRecencyFilter: "month",
  searchLanguageFilter: ["en"],
});

for (const result of search.results) {
  console.log(`${result.title}: ${result.url}`);
}
```

### Python (Perplexity SDK)

```py
from perplexity import Perplexity

client = Perplexity()

search = client.search.create(
    query=["Perplexity API documentation", "sonar-pro web_search_options"],
    max_results=5,
    search_recency_filter="month",
    search_language_filter=["en"],
)

for result in search.results:
    print(f"{result.title}: {result.url}")
```
