# API Reference

Every endpoint below is registered in `API_ROUTES` (`src/lib/node-bridge.ts`) and mirrored literally in `netlify/functions/analyze.mts`. All endpoints accept **`POST` only** (`405` otherwise), enforce a **`2 MB` request body cap** (`413`) and return JSON with `SECURITY_HEADERS`.

Upstream errors are normalised through `upstreamStatus()` in `src/lib/http-json.ts` so invalid upstream status codes do not crash the response handler.

## Route Index

| Path | Handler | Upstream Service |
| :--- | :--- | :--- |
| `POST /api/page-structure/analyze` | `handleAnalyzeRequest` (`src/lib/api-handler.ts`) | SSRF-guarded fetch or optional `r.jina.ai` |
| `POST /api/analyze` | Alias of `/api/page-structure/analyze` | Same as above |
| `POST /api/keywords/volume` | `handleVolumeRequest` (`src/lib/api-handler.ts` / `src/lib/seodata-handler.ts`) | Bing Webmaster / Azure or `api.seodata.dev` |
| `POST /api/volume` | Alias of `/api/keywords/volume` | Same as above |
| `POST /api/crux` | `handleCruxRequest` (`src/lib/crux-handler.ts`) | Google CrUX v1 & History API |
| `POST /api/jina` | `handleJinaRequest` (`src/lib/jina-handler.ts`) | `https://r.jina.ai` |
| `POST /api/jina-search` | `handleJinaSearchRequest` (`src/lib/jina-search-handler.ts`) | `https://s.jina.ai` or `https://r.jina.ai` |
| `POST /api/jina-classify` | `handleJinaClassifyRequest` (`src/lib/jina-classifier-handler.ts`) | `https://api.jina.ai/v1/classify` & `/v1/embeddings` |
| `POST /api/llm` | `handleLlmRequest` (`src/lib/llm-handler.ts`) | Anthropic, OpenAI, DeepSeek or Moonshot API |

---

## 1. Analyse Page (`POST /api/page-structure/analyze`)

Fetches a public URL with DNS-pinned SSRF protection (or uses supplied HTML directly, or optionally renders through Jina Reader when `useJina: true`) and returns a full `AnalysisResult`.

**Request fields**:
- `url`: `string` (auto-prefixed with `https://` via `withHttpsScheme()`)
- `html`: `string` (optional; skips remote fetch when provided)
- `useJina`: `boolean` (optional; requires `jinaApiKey`)
- `jinaApiKey`: `string`
- `jinaEngine`: `'browser' | 'direct'` (default `'browser'`)
- `jinaRemoveOverlay`: `boolean`

```bash
curl -X POST "http://localhost:8765/api/page-structure/analyze" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://example.com/technical-seo-guide",
    "html": ""
  }'
```

---

## 2. Search Volume (`POST /api/keywords/volume`)

Dispatches either Microsoft Bing or `seodata.dev` volume lookups based on `provider`.

**seodata.dev example**:

```bash
curl -X POST "http://localhost:8765/api/keywords/volume" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "batch",
    "provider": "seodata",
    "apiKey": "sd_live_YOUR_KEY",
    "country": "gb",
    "keywords": ["technical seo", "crawl budget"]
  }'
```

**Bing example**:

```bash
curl -X POST "http://localhost:8765/api/keywords/volume" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "batch",
    "provider": "bing",
    "serviceType": "webmaster",
    "apiKey": "YOUR_BING_KEY",
    "keywords": ["technical seo", "crawl budget"]
  }'
```

---

## 3. Chrome UX Report (`POST /api/crux`)

Proxies 28-day field records and 40-week historical timeseries. Returns `{ canFallbackToOrigin: true }` on URL-level `404` responses.

```bash
curl -X POST "http://localhost:8765/api/crux" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "query",
    "apiKey": "AIzaSyYOUR_GOOGLE_CRUX_KEY",
    "target": "https://example.com/guide",
    "scope": "url",
    "formFactor": "PHONE",
    "includeHistory": true
  }'
```

---

## 4. Jina AI Reader (`POST /api/jina`)

Supports `action: "test"` (probes `https://example.com` with `direct` engine) and `action: "extract"` (URL with SSRF validation or pasted `html`). Timeout: `28s`.

```bash
curl -X POST "http://localhost:8765/api/jina" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "extract",
    "apiKey": "jina_YOUR_KEY",
    "url": "https://example.com/article",
    "options": {
      "returnFormat": "markdown",
      "engine": "auto",
      "removeOverlay": true
    }
  }'
```

---

## 5. Jina LLM Search (`POST /api/jina-search`)

Calls `https://s.jina.ai` for search queries (supporting `site:` filters, `noCache` and `noContent` quick mode) or `https://r.jina.ai` when given a direct `http(s)` URL (guarded by `validateSafeUrl()`).

```bash
curl -X POST "http://localhost:8765/api/jina-search" \
  -H "Content-Type: application/json" \
  -d '{
    "apiKey": "jina_YOUR_KEY",
    "query": "interaction to next paint optimization",
    "sites": ["web.dev"],
    "noContent": false,
    "noCache": false
  }'
```

---

## 6. Jina Intent Classifier (`POST /api/jina-classify`)

Chunks inputs into batches of `64` items (`30s` per-batch timeout, max `5,000` inputs and `50` labels). Supports `engine: "classify"` (`/v1/classify`) and `engine: "embeddings"` (`/v1/embeddings` with cosine-softmax scoring).

```bash
curl -X POST "http://localhost:8765/api/jina-classify" \
  -H "Content-Type: application/json" \
  -d '{
    "apiKey": "jina_YOUR_KEY",
    "engine": "classify",
    "model": "jina-embeddings-v3",
    "inputs": [{ "text": "Best technical SEO crawlers compared" }],
    "labels": [
      { "name": "Informational", "description": "Guides and tutorials" },
      { "name": "Commercial", "description": "Tool comparisons and reviews" }
    ]
  }'
```

---

## 7. Multi-LLM Proxy (`POST /api/llm`)

Supports `provider: "claude" | "openai" | "deepseek" | "kimi"` and `action: "test" | "count" | "run"` (`45s` timeout). Exact upstream token counting runs for `claude` and `kimi`; `openai` and `deepseek` return a fast approximate estimate (`exact: false`).

```bash
curl -X POST "http://localhost:8765/api/llm" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "run",
    "provider": "claude",
    "model": "claude-sonnet-5-5",
    "apiKey": "sk-ant-YOUR_KEY",
    "prompt": "Summarise the following document in 5 bullets..."
  }'
```
