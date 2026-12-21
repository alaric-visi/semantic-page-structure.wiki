# Text Outline, JSON Grid & Jina Fetch Studio

The **Text Outline** view (`src/studio/text-view.ts`) provides three output modes: **Plain Text** (indented ASCII topical outline), **JSON** (**Raw JSON** and interactive **JSON Grid View**) and **Jina Markdown** (the integrated **Jina Fetch Studio** adapted from `alaric-visi/jina-ai-fetch-website`).

## 1. Plain Text & Lossless JSON Grid View

![Text Outline JSON Grid View](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/09-json-grid-view.png)

Powered by `src/lib/json-tools.ts` and `src/lib/json-grid.ts` (adapted from `alaric-visi/json-grid-view`):

- **Lossless Recursive Parser (`parseJson()`)**: Preserves precision for integers exceeding IEEE-754 safe bounds via `LosslessNumber`.
- **Content-Aware Column Sizing (`measureColumnSizing()`)**: Samples up to `100` rows per column (`PAGE_SIZE = 100`) and assigns semantic classes (`jg-col-compact`, `jg-col-text`, `jg-col-wide` and `jg-col-nested`) inside `.jg-table-scroll` containers to avoid crushed wrapping on prose cells.
- **Navigation & Search**: Live key/value search (`findMatches()`) with match stepping (`Enter` / `Shift+Enter`), **Expand all**, **Collapse** and **2 levels** controls.
- **Path Inspector & Copy**: Formats clicked node paths as **JS Path** (`js`), **JSONPath** (`jsonpath`) or **jq** (`jq`) via `formatPath()`, with **Copy path**, **Copy value** and **Export CSV**.
- **Formula-Safe CSV Export**: Prefixes spreadsheet formula triggers (`=`, `+`, `-`, `@`, `\t`, `\r`) to neutralise CSV injection.

The same `JSONGrid` engine is also reused inside **RESEARCH -> LLM Search** (Output Builder -> JSON) and **RESEARCH -> Intent Classifier** (JSON tab).

## 2. Jina Fetch Studio (`r.jina.ai`)

![Text Outline Jina Fetch Studio](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/18-jina-fetch-studio.png)

When a live crawl finishes in **New Analysis** and a Jina AI key is connected in [Integrations](Integrations-and-API-Keys), `src/main.ts` automatically triggers `studio.fetchJinaForCurrentPage?.(true)` in the background so **Text Outline -> Jina Markdown** is immediately initialised with the scanned page. Loading sample data populates it offline via `getTestJinaData()`.

### Request Header Mapping (`buildJinaRequestHeaders()` in `src/lib/jina-service.ts`)

| UI Control | HTTP Header | Values / Behaviour |
| :--- | :--- | :--- |
| Return Format | `X-Return-Format` | `markdown` \| `text` \| `html` |
| Engine | `X-Engine` | Sent when not `auto`: `browser` \| `direct` |
| Keep CSS Selector | `X-Target-Selector` | CSS selector restricting extracted DOM |
| Remove CSS Selector | `X-Remove-Selector` | CSS selector stripping unwanted chrome |
| Wait-for CSS Selector | `X-Wait-For-Selector` | Waits for selector on JS-rendered SPAs |
| Images | `X-Retain-Images` | Sent when not `all`: `alt` \| `none` |
| Links | `X-Md-Link-Style` / `X-Retain-Links` | `referenced` -> `X-Md-Link-Style`; `none` -> `X-Retain-Links: none` |
| Strip Overlays | `X-Remove-Overlay` | `true` when enabled |
| Skip Cache | `X-No-Cache` | `true` when enabled or during cache-bypass retry |
| Timeout (s) | `X-Timeout` | Clamped to `1` to `180` seconds |
| Max Tokens | `X-Max-Tokens` | Sent when `>= 500` |
| Summaries | `X-With-Links-Summary`, `X-With-Images-Summary` | Always `true` |

All URLs are validated with `validateSafeUrl()` inside `src/lib/jina-handler.ts` before forwarding to `https://r.jina.ai/`.

### Output Tabs

- **Markdown**: Clean extracted Markdown with **Find in Jina output** inline highlighting.
- **Frontmatter**: Prepends YAML metadata (`title`, `source`, `description`, `fetched_at`, `provider`, `tokens`).
- **`<document>` XML**: Wraps body copy inside attribute-escaped `<document title="..." source="...">` tags for LLM context ingestion.
- **Chunks (JSONL)**: `packChunks()` splits content near a configurable token budget (`80` to `4000`, default `350`) while keeping headings paired with following paragraphs. Rendered as Prism-style syntax-highlighted cards with line numbers, token/character counters and per-card **Copy JSONL line**.
- **Links & Images**: Filterable tables normalised from Jina summaries with Markdown fallback extraction (`extractMarkdownLinksAndImages()`).

![Text Outline Jina Markdown Chunks (JSONL) View](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/14-jina-markdown-chunks.png)

### Multi-LLM Prompt Composer & Runner (`src/lib/llm-service.ts` & `src/lib/llm-handler.ts`)

The **Prompt** tab synchronises directly with the single **AI Model API** card in [Integrations](Integrations-and-API-Keys) and proxies requests statelessly via `POST /api/llm`:

| Provider ID | Name | Endpoint Host | Supported Models | Exact Token Counting |
| :--- | :--- | :--- | :--- | :---: |
| `claude` | **Claude (Anthropic)** | `api.anthropic.com` | `claude-sonnet-5-5`, `claude-opus-5-5`, `claude-haiku-5-5`, `claude-fable-5-2`, `claude-sonnet-4-6`, `claude-opus-4-6`, `claude-haiku-4-5` | Yes (`/v1/messages/count_tokens`) |
| `openai` | **OpenAI** | `api.openai.com` | `gpt-6.2-sol`, `gpt-6.3-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna`, `gpt-5.6-sol`, `gpt-5.6-terra`, `gpt-5.6-luna`, `gpt-5.4`, `gpt-5.4-mini` | Local estimate |
| `deepseek` | **DeepSeek** | `api.deepseek.com` | `deepseek-flash`, `deepseek-v4-pro` | Local estimate |
| `kimi` | **Kimi (Moonshot)** | `api.moonshot.ai` | `kimi-k3.1-pro`, `kimi-k3.1-pro-highspeed`, `kimi-k3` | Yes (`/v1/tokenizers/estimate-token-count`) |

Features include:

- **6 built-in templates (`PROMPT_TEMPLATES`)**: `Summarise`, `Extract key facts`, `Q&A flashcards`, `Translate`, `Ask a question` and `Custom`.
- **Dynamic variables**: `{{title}}`, `{{url}}`, `{{question}}` and `{{language}}`.
- **Assembly options**: `Document first` or `Instructions first` ordering and optional `<document>` XML wrapping.
- **Reasoning trace display**: Expands thinking/reasoning content returned by reasoning-capable models.
- **Offline Demo Run (`buildDemoLlmResponse()`)**: Simulates a model response from Markdown headings and word count with no API key required.

### Snapshot Diff, Batch ZIP Export & Quality Diagnostics (`src/lib/fetch-studio-helpers.ts`)

- **Compare Tab (Myers Diff)**: `diffLines()` implements Myers O((N+M)D) line diffing (`maxEdits = 2000`) with word-level highlighting (`diffWords()`, shown when line similarity is `>= 30%`) and `collapseRows()` context collapsing (`context = 3`). Compares the current extraction against the previous fetch snapshot.
- **Batch Tab**: `extractBatchUrls()` parses sitemap XML (`<loc>...</loc>` with XML entity decoding) or plain URL/hostname lists up to `100` URLs (preserving balanced Wikipedia-style parentheses). Fetches run with concurrency `2` and export either combined `<document>` Markdown or a dependency-free stored UTF-8 `.zip` archive (`createZip()` with CRC-32 `0xedb88320` and duplicate filename disambiguation).
- **Quality Diagnostics (`analyseJinaQuality()`)**:
  - **Bot wall / access block**: Detects challenge/CAPTCHA phrasing in the first `4,000` characters when word count `< 500` and offers **Retry without cache**.
  - **Low content yield**: Flags documents under `80` words.
  - **Navigation-heavy extraction**: Flags Markdown where link text exceeds `55%` of total length and offers **Retry removing nav/header/footer/aside**.
