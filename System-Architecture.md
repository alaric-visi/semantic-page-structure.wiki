# System Architecture

Semantic Page Structure Studio uses a unified Web-Standard `Request`/`Response` backend core paired with a modular, zero-framework TypeScript single-page application (SPA).

## Three-Runtime Request Convergence

All three deployment targets execute the exact same API dispatcher (`handleApiRequest(request: Request): Promise<Response>` in `src/lib/api-handler.ts`):

```mermaid
sequenceDiagram
  participant UI as Browser SPA (src/studio/*.ts)
  participant RT as Vite Dev / Node server.mjs / Netlify Fn
  participant NB as node-bridge.ts (Node runtimes)
  participant AH as api-handler.ts (Web Request/Response)
  participant UP as Target Site or Upstream API
  participant PSI as googleapis.com/pagespeedonline/v5

  UI->>RT: POST /api/* (JSON body <= 2 MB)
  RT->>NB: bridgeToWebHandler (Vite & server.mjs)
  NB->>AH: Web Request
  AH->>UP: SSRF-guarded fetch or stateless API proxy
  UP-->>AH: Upstream response
  AH-->>UI: JSON Response + SECURITY_HEADERS
  UI->>PSI: Direct HTTPS GET (Lighthouse, 90s timeout)
  PSI-->>UI: Full LHR JSON
```

Why **Google Lighthouse** calls PageSpeed Insights directly from the browser whilst every other third-party API goes through `/api/*`:

- A full Lighthouse run routinely takes `20` to `60` seconds and returns a multi-megabyte LHR JSON payload, which exceeds typical serverless function timeouts and response caps.
- Routing Bing, `seodata.dev`, CrUX, Jina AI (`r.jina.ai`, `s.jina.ai`, `api.jina.ai`) and multi-LLM providers through stateless `/api/*` proxies lets `Content-Security-Policy` keep `connect-src` restricted exclusively to `'self' https://www.googleapis.com`, prevents CORS failures and applies `validateSafeUrl()` SSRF protection before outbound URL fetches.

## API Route Bridge (`src/lib/node-bridge.ts`)

`node-bridge.ts` adapts Node's `IncomingMessage` / `ServerResponse` to standard Fetch API `Request` / `Response` objects:

- `API_ROUTES`: Single source of truth listing all `9` supported paths (`/api/page-structure/analyze`, `/api/analyze`, `/api/keywords/volume`, `/api/volume`, `/api/crux`, `/api/jina`, `/api/jina-search`, `/api/jina-classify` and `/api/llm`).
- `MAX_REQUEST_BYTES`: `2 * 1024 * 1024` (`2 MB`). Both `Content-Length` pre-checks and streaming byte counts abort oversized bodies with HTTP `413`.
- `isApiRoute(rawUrl)`: Matches the pathname segment (stripping query strings) strictly against `API_ROUTES`.

## Client SPA Architecture (`src/main.ts` & `src/studio/context.ts`)

Rather than introducing React or another runtime framework, the client studio uses direct typed DOM rendering orchestrated through a single shared context object (`Studio`):

1. **`createStudio(rootEl)`** creates `StudioCore` containing scoped DOM helpers (`$`, `$$`), HTML escaping (`esc`), computed CSS variable reader (`css`), locale number formatting (`fmt`) and the single mutable `state: StudioState` object.
2. Each view factory (`createOverviewView`, `createOnPageView`, `createResearchView`, `createClassifierView`, `createGraphView`, `createDetailView`, `createTableView`, `createTextView`, `createReportView`, `createCruxView`, `createLighthouseView`, `createKeysView`) receives `studio` and returns a slice of `StudioHooks`.
3. **`attachHooks(studio, hooks)`** merges those hook methods onto `studio`. Views call one another solely through hooks (for example `studio.renderTable()` or `studio.fetchJinaForCurrentPage?.(true)`), eliminating circular ES module imports.
4. **Navigation Shell & Collapsible Sidebar**: Uses a collapsible sticky `268px` left sidebar (`position: sticky; top: 0; height: 100vh; max-height: 100vh`) toggleable via `#btn-sidebar-collapse`, `#btn-mobile-menu` or `⌘\` / `Ctrl+\` (desktop preference stored in `ps_sidebar_collapsed_v1`). `html, body` keeps `overflow-y` unset (with `overflow-x: clip` on `body` only) so `html` remains the single viewport scroll container. At `<= 1024px`, the sidebar collapses into an off-canvas drawer.
5. **Standalone vs Scan-Scoped Views & Path Routing**: `src/lib/routes.ts` maps every `NavRoute` to a dedicated path URL (`pushState` / `popstate`). `analyze`, `keys`, `methodology`, `research` (**LLM Search**), `classifier` (**Intent Classifier**) and `editor` (**Markdown Editor**) remain accessible even when `state.data === null`. All other workspace views redirect to `analyze` until a URL/HTML scan or offline fixture is loaded.

## Complete Module Inventory

### Core Libraries & Handlers (`src/lib/`)

| File | Responsibility |
| :--- | :--- |
| `analyzer.ts` | `Analyzer` class, `analyzeHtml()`, `parse5` DOM sanitisation, heading tree, multi-zone scoring, clustering, alignment and co-occurrence edges. |
| `api-handler.ts` | Master dispatcher `handleApiRequest()`, `handleAnalyzeRequest()` and `handleVolumeRequest()` (Bing Webmaster & Azure Cognitive Services). |
| `api-keys.ts` | `localStorage` persistence (`ps_api_keys_v1`), `providerStore` factory and getters/setters/removers for Bing, CrUX, `seodata.dev`, Lighthouse, Jina AI and LLM providers. |
| `bing-service.ts` | Client helpers for Bing keyword volume testing and batch lookups. |
| `crux-handler.ts` | Stateless `/api/crux` proxy for Chrome UX Report v1 and History API with `canFallbackToOrigin` handling. |
| `crux-service.ts` | CrUX metric definitions (`CRUX_METRICS`), ratings, CWV verdict, 40-week SVG sparklines, Image LCP sub-parts waterfall and comparison rendering. |
| `fetch-studio-helpers.ts` | Pure utilities ported from `jina-ai-fetch-website`: Myers line/word diff (`diffLines`, `collapseRows`), stored UTF-8 ZIP writer (`createZip`), sitemap/URL extractor (`extractBatchUrls`) and `analyseJinaQuality()`. |
| `html.ts` | `escHtml()` and safe attribute/URL rendering helpers. |
| `http-json.ts` | `jsonResponse()` helper and `upstreamStatus()` HTTP code mapper. |
| `jina-classifier-handler.ts` | Stateless `/api/jina-classify` proxy supporting `/v1/classify` and `/v1/embeddings` in chunks of `64` items with `30s` per-batch timeout. |
| `jina-classifier-service.ts` | Dual scoring math (`cosineSimilarity`, `softmax`, `scoreFromEmbeddings`), CSV/TSV/JSON parser, `evaluatePredictions()`, snippet generator, CSV export and 3 SEO presets. |
| `jina-handler.ts` | Stateless `/api/jina` proxy and `fetchJinaHtmlForAnalyze()` for SPA rendering via `r.jina.ai`. |
| `jina-search-handler.ts` | Stateless `/api/jina-search` proxy calling `s.jina.ai` (search) or `r.jina.ai` (direct URL read) with SSRF checks. |
| `jina-search-service.ts` | `parseSites`, `asReadableUrl`, code-fence-aware `cleanContent`, `demoteHeadings`, safe `truncateToTokens`, `parseSearchResponse` and `buildLlmSearchOutput`. |
| `jina-service.ts` | `buildJinaRequestHeaders`, `parseJinaResponsePayload`, `formatJinaText`, `packChunks`, `toChunksJsonl`, `extractMarkdownLinksAndImages` and client calls. |
| `json-grid.ts` | `JSONGrid` interactive table/card tree renderer with `measureColumnSizing()` and `PAGE_SIZE = 100`. |
| `json-tools.ts` | Lossless recursive JSON parser (`LosslessNumber`), `formatPath()` (`js`, `jsonpath`, `jq`), `findMatches()`, `computeStats()` and formula-safe CSV export. |
| `lighthouse-service.ts` | Browser-direct PSI v5 caller (`callPageSpeed`), session cache (`LH_CACHE_LIMIT`), `.lhr.json` importer, category/lab/opportunity extractors, SVG gauges and Markdown export. |
| `lighthouse-stack-packs.ts` | 15-pack resolver (`resolveLighthouseStackPacks`), `HEURISTIC_RULES`, `isSafeStackIconUri()` and `summarizeStackPackGuidance()`. |
| `lighthouse-stack-packs-data.ts` | Lazy-loaded catalog of all 15 official Lighthouse Stack Pack definitions and audit tips (Apache-2.0, Google). |
| `llm-handler.ts` | Stateless `/api/llm` proxy for Claude, OpenAI, DeepSeek and Kimi (`test`, `count`, `run`). |
| `llm-service.ts` | `LLM_PROVIDERS` registry with exact model catalogues, `PROMPT_TEMPLATES`, `composePrompt()`, client calls and `buildDemoLlmResponse()`. |
| `node-bridge.ts` | `API_ROUTES`, `MAX_REQUEST_BYTES`, `isApiRoute()` and `bridgeToWebHandler()`. |
| `onpage-extract.ts` | Shared `parse5` AST helpers (`pickHardenedContentRoot`, `isHardenedFurniture`, `collectContentBlocks`, `collectUntouchedPageData`, `collectRootLinks`). |
| `onpage-keyword-service.ts` | Full On-Page Analysis NLP engine: `porter2()`, Zipf IDF (`idfOf`), `movingTTR()`, `analyzeReadingLevel()`, Dunning $G^2$, `louvainClusters()`, `analyseOnPage()`, `concordance()` and `compareOnPageSources()`. |
| `safe-fetch.ts` | `FetchError`, `isPublicIp()`, `validateSafeUrl()`, `createPinnedLookup()` and `safeFetch()` with redirect re-validation and gzip/brotli decoding. |
| `security-headers.ts` | `CONTENT_SECURITY_POLICY` and `SECURITY_HEADERS` applied across Vite, Node and Netlify. |
| `seodata-handler.ts` | Stateless `/api/keywords/volume` handler branch for `api.seodata.dev`. |
| `seodata-service.ts` | Client helpers for `seodata.dev` volume, CPC and competition queries. |
| `test-data.ts` | Full offline fixture payloads for analysis, CrUX, Lighthouse (8 multi-build presets) and Jina Reader. |
| `test-llm-search-data.ts` | Standalone offline fixtures (`cwv-inp`, `mcp`, `tech-seo`) for **RESEARCH -> LLM Search**. |
| `types.ts` | Shared TypeScript interfaces (`AnalysisResult`, `PageMeta`, `KeywordEntry`, `SectionEntry`, `ClusterEntry`, `OnPageScrapeSource`, etc.). |
| `url.ts` | `withHttpsScheme()`, `isHttpUrl()` and safe URL checks. |
| `vocab.ts` | `STOPWORDS`, `UNIGRAM_BLOCK`, `CONNECTORS`, `NO_STEM`, `SKIP_TAGS`, `BOILERPLATE_RE`, `ZONE_WEIGHTS`, `LENGTH_FACTOR`, `UTILITY_HEADING_RE` and regex constants. |
| `wordfreq-en.ts` | Compact `19,846`-word English Zipf frequency lookup for IDF scoring. |

### Studio Views & UI Helpers (`src/studio/`)

| File | Responsibility |
| :--- | :--- |
| `charts.ts` | Overview radial/donut SVG chart builders. |
| `classifier-view.ts` | Standalone **RESEARCH -> Intent Classifier** UI (workspace seeding, 7 result tabs, JSON Grid, exports). |
| `context.ts` | `StudioState`, `NavRoute`, `NAV_TITLES`, `StudioHooks`, `createInitialState()`, `createStudio()` and `attachHooks()`. |
| `crux-view.ts` | **UX Report (CrUX)** controller (single, Phone vs Desktop, Compare A/B, origin fallback). |
| `detail-view.ts` | Contextual inspector drawer for selected nodes/keywords in Knowledge Graph. |
| `graph-3d.ts` | 3D projection, rotation animation, pan and zoom math helpers. |
| `graph-bounds.ts` | 2D and 3D viewport containment geometry (`fitCamera3dToViewport`, `clampPanCamera3d`, `compute2dContainmentWorldBox`, `ensureNodeInViewport2D`). |
| `graph-view.ts` | **Knowledge Graph** controller (Topic clusters vs Heading hierarchy, Network vs Tree, fullscreen, SVG export). |
| `key-card.ts` | Reusable credential card helper (`createKeyCard`). |
| `keys-view.ts` | **Integrations** page controller (Bing, `seodata.dev`, CrUX, Lighthouse, Jina AI and single AI Model API card). |
| `lighthouse-sections.ts` | DOM builders for Lighthouse categories, opportunities, failing nodes, entities and Stack Packs. |
| `lighthouse-view.ts` | **Lighthouse** controller (PSI execution, `.lhr.json` import, 8 build presets, Stack Pack override). |
| `onpage-graph.ts` | Interactive HTML5 Canvas 2D Louvain topic graph with mouse-wheel zoom, node dragging and PNG export. |
| `onpage-view.ts` | **On-Page Analysis** controller (weighted audit, SERP preview, placement matrix, concordance, competitor gap). |
| `overview-view.ts` | **Overview** executive bento dashboard and Next Best Actions calculator. |
| `report-view.ts` | **Audit Report** generator combining structure, CrUX and Lighthouse findings (Markdown + Print/PDF). |
| `research-view.ts` | Standalone **RESEARCH -> LLM Search** UI (curation, token-budgeted Output Builder, JSON Grid View, history). |
| `sample-page.ts` | Built-in HTML document used by **Instant Sample HTML**. |
| `table-view.ts` | **Keywords & Volume** sortable table with Bing and `seodata.dev` batch/single fetches and CSV export. |
| `text-view.ts` | **Text Outline** controller (Plain Text, Raw JSON, JSON Grid View and full Jina Fetch Studio). |
| `utils.ts` | `download()`, `slug()` and shared formatting helpers. |

## Browser Persistence (`localStorage`)

| Key | Purpose | Retention |
| :--- | :--- | :--- |
| `ps_api_keys_v1` | Stores user-supplied credentials and defaults for Bing, CrUX, `seodata.dev`, Lighthouse, Jina AI and the selected AI Model provider/model. | Persists until cleared or removed. |
| `ps_llm_search_history_v1` | Recent standalone **LLM Search** runs and results. | Latest `15` entries. |
| `ps_classifier_history_v1` | Recent **Intent Classifier** run snapshots. | Latest `5` entries. |
| `ps_md_library_v1` | Local-first **Markdown Editor** documents and up to `50` version snapshots per document. | Persists until deleted. |
| `ps_md_custom_css_v1` | Saved Custom CSS rules for **Markdown Editor -> HTML Export**. | Persists until cleared. |
| `ps_sidebar_collapsed_v1` | Remembers desktop left-sidebar collapse state (`1` or `0`). | Persists across reloads. |
