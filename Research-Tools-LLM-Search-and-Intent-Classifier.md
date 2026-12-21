# Research: LLM Search & Intent Classifier

The **RESEARCH** group in the sidebar houses two standalone tools that operate independently of any URL crawl while still bridging cleanly back into the main workspace. Both tools share the single **Jina AI API** key configured in [Integrations](Integrations-and-API-Keys).

## 1. LLM Search (`s.jina.ai` & `r.jina.ai`)

Adapted from `alaric-visi/jina-ai-llm-search` (`src/lib/jina-search-service.ts`, `src/lib/jina-search-handler.ts`, `src/lib/test-llm-search-data.ts` and `src/studio/research-view.ts`).

![Research LLM Search](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/16-llm-search-research.png)

### Query Modes & Routing

- **Web Search (`mode: 'search'`)**: Sends queries to `https://s.jina.ai` with optional `site:` domain filters (`parseSites()`), `X-Respond-With: no-content` (quick snippet mode) and `X-No-Cache` (bypass cache).
- **Direct URL Reader (`mode: 'read'`)**: When the user enters a public `http://` or `https://` URL (`asReadableUrl()`), validates it with `validateSafeUrl()` SSRF checks and routes through `https://r.jina.ai/`.

### Cleanup & Token-Budgeted Output Builder

- **Code-Fence-Aware Cleanup (`cleanContent()`)**: Strips repetitive navigation/cookie/footer boilerplate and deduplicates repeated paragraphs while preserving fenced code blocks intact.
- **Heading Demotion (`demoteHeadings()`)**: Shifts source headings down two levels when bundling multiple pages under a single prompt heading.
- **Safe Truncation (`truncateToTokens()`)**: Truncates near paragraph or line boundaries and automatically closes any open Markdown code fence.
- **Output Formats (`buildLlmSearchOutput()`)**:
  - **Markdown**: Clean titled sections with source URLs.
  - **XML Tags**: Structured `<source>` documents ideal for Claude/LLM grounding.
  - **JSON**: Structured payload viewable as either **Raw JSON** or interactive **JSON Grid View** (reusing `JSONGrid` with search, expand/collapse, path inspector and CSV export).
- **Budgets & Prompt Presets**: Total budget presets (`4k` to `1M` tokens), per-source caps (`Unlimited` to `8k`) and instruction presets (`none`, `citations`, `quote_first` and `summarise`).
- **Workspace Bridge**: Every result card includes an **Analyse URL** button that loads that URL into **New Analysis** for a full semantic structure crawl.
- **Offline Fixtures & History**: Ships with three standalone test datasets (`cwv-inp`, `mcp` and `tech-seo`) in `src/lib/test-llm-search-data.ts` and stores the latest `15` sessions in `localStorage` (`ps_llm_search_history_v1`).

## 2. Intent Classifier (`api.jina.ai/v1/classify` & `/v1/embeddings`)

Adapted from `alaric-visi/jina-ai-classifier` (`src/lib/jina-classifier-service.ts`, `src/lib/jina-classifier-handler.ts` and `src/studio/classifier-view.ts`). Designed specifically for short, discrete SEO texts such as title tags, meta descriptions, `H1`-`H3` headings, keyword lists and SERP snippets.

![Research Intent Classifier](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/17-intent-classifier.png)

### Dual Scoring Engines & Model Matrix

| Model ID | Classifier API (`/v1/classify`) | Embeddings + Cosine Softmax (`/v1/embeddings`) | Task Adapter |
| :--- | :---: | :---: | :---: |
| `jina-embeddings-v3` | Yes | Yes | `classification` |
| `jina-embeddings-v4` | Yes | No | `-` |
| `jina-embeddings-v5-text-small` | No | Yes | `classification` |
| `jina-embeddings-v5-text-nano` | No | Yes | `classification` |

When running in **Embeddings + Cosine Softmax** mode (`scoreFromEmbeddings()`), each input vector is compared against every label vector via `cosineSimilarity()`, scaled by `10` and passed through numerically stable `softmax()` to produce calibrated probability distributions summing to `1.0`.

Live requests are chunked into batches of `64` items inside `src/lib/jina-classifier-handler.ts` with a `30s` per-batch `AbortController` timeout (capped at `5,000` inputs and `50` labels per run).

### Seeding Inputs from the Workspace

Four one-click buttons populate the **Texts to Classify** editor directly from active workspace data:

1. **Title, Meta & H1**: Checks whether `<title>`, meta description and `<h1>` communicate consistent search intent.
2. **Page Headings (H1-H3)**: Classifies every outline heading to spot funnel-stage or intent drift across sections.
3. **Extracted Keywords**: Pulls up to `100` keywords from **Keywords & Volume** for bulk intent tagging and CSV export.
4. **LLM Search Results**: Pulls titles and descriptions from the latest **RESEARCH -> LLM Search** run to measure SERP intent mix.

Users can also paste line-delimited text, tab-separated `text<TAB>ExpectedLabel` pairs, JSON arrays or import `.csv`, `.tsv`, `.json`, `.jsonl`, `.txt` and `.md` files (`parseClassifierInputs()`).

### Custom Label Descriptions & SEO Presets

Labels support optional descriptions passed to Jina as `"Label: Description"`, improving zero-shot accuracy while keeping displayed charts concise. Three built-in presets include pre-computed offline scores:

- **Search Intent (4-way)**: `Informational`, `Commercial`, `Transactional` and `Navigational`.
- **Content Funnel Stage**: `TOFU (Awareness)`, `MOFU (Consideration)`, `BOFU (Decision)` and `Support / Docs`.
- **SERP / Page Type**: `Guide / Tutorial`, `Comparison / Listicle`, `Product / Landing` and `Reference / Docs`.

### Result Views, Evaluation & Exports

1. **Items**: Per-item probability bars, runner-up lead, filter by predicted label and sort by order, highest score, lowest score or closest calls.
2. **Heatmap**: Full input × label score matrix shaded by confidence.
3. **Distribution**: Clear winner vs close-call vs low-score counts, label win distribution bars and most frequently confused runner-up pairs.
4. **Table**: Compact tabular breakdown ready for review.
5. **JSON**: **Raw JSON** and interactive **JSON Grid View** (`JSONGrid`).
6. **Evaluate (`evaluatePredictions()`)**: Computes Accuracy, Macro F1, per-label precision/recall/F1 and a full Confusion Matrix whenever expected labels are supplied.
7. **Code (`buildClassifierSnippets()`)**: Generates ready-to-run `cURL`, `Python` and `JavaScript` snippets matching the active engine, model, labels and sample inputs.

Live review thresholds (**Min score** slider and **Close call** margin `5%`, `10%`, `20%` or `30%`) flag ambiguous predictions across views. Results export as RFC 4180 CSV (`classifierRunToCsv()`) or JSON, with the latest `5` runs persisted in `localStorage` (`ps_classifier_history_v1`).
