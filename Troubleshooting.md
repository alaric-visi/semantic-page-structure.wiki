# Troubleshooting

Use this operational runbook to diagnose common crawl, API proxy, rate-limit, timeout and security-policy errors.

## 1. Crawl & Extraction Issues

### Target URL returns `403`, Cloudflare challenge or blank SPA shell
- **Cause**: `safeFetch()` in `src/lib/safe-fetch.ts` performs a lightweight HTTP GET without executing client-side JavaScript or solving bot challenges.
- **Resolution**:
  - Enable the **Jina browser engine** option on **New Analysis** (requires a Jina AI key in **Integrations**) to render JavaScript before structural parsing.
  - Alternatively, copy the rendered DOM from browser DevTools (`Copy outerHTML`) and use **Paste HTML instead**.
  - Inside **Text Outline -> Jina Markdown**, review automated **Quality Diagnostics** banners (`bot_wall`, `low_yield` or `nav_heavy`) and click **Retry without cache** or **Retry removing nav/header/footer/aside**.

### SSRF `403` blocked errors on staging or local URLs
- **Cause**: `validateSafeUrl()` intentionally blocks `localhost`, `.localhost`, `.local`, `.internal`, dotless hostnames, RFC1918 private IPs (`10.x`, `172.16-31.x`, `192.168.x`), loopback, link-local / metadata (`169.254.x`), non-`80`/`443` ports and URLs with embedded credentials (`user:pass@host`).
- **Resolution**: Use **Paste HTML instead** for private staging environments, intranets or local development servers. Do not disable SSRF checks on public deployments.

### `413` Request body exceeds the 2 MB limit
- **Cause**: `MAX_REQUEST_BYTES` in `src/lib/node-bridge.ts` and `handleAnalyzeRequest()` in `src/lib/api-handler.ts` cap incoming API request bodies at `2 MB`.
- **Resolution**:
  - For pasted HTML containing huge inline SVGs or base64 assets, strip inline media before pasting.
  - For **Intent Classifier**, split large CSV/JSON datasets into smaller chunks before calling `/api/jina-classify` (each live batch runs `64` items at a time).

## 2. Third-Party API & Telemetry Issues

### CrUX returns `404` / No data found
- **Cause**: Google's Chrome UX Report only publishes URL-level records for pages meeting sufficient 28-day Chrome traffic thresholds.
- **Resolution**: Click the **Origin fallback** action (triggered when `/api/crux` returns `canFallbackToOrigin: true`) to switch to domain-level metrics, or change the device filter to **All Devices** to broaden eligibility.

### Lighthouse returns HTTP `429` or stalls
- **Cause**: Running PageSpeed Insights v5 anonymously shares Google's public IP rate limit, and full mobile audits can take `20` to `60` seconds.
- **Resolution**:
  - Add a Google API key under **Integrations -> Google Lighthouse API** (or toggle **Use saved Google CrUX API key**).
  - Run Lighthouse locally via Chrome DevTools or CLI and upload the saved `.lhr.json` file directly into the **Lighthouse** view using **Import LHR JSON**.

### Bing API returns `401` / `403` / Invalid key
- **Cause**: Microsoft offers two distinct API flavours with incompatible endpoints and key formats.
- **Resolution**: Open **Integrations -> Microsoft Bing Search API** and verify **Service / Endpoint Flavour** matches your key:
  - **Bing Webmaster Tools** (`GetKeywordStats`) for keys issued at `bing.com/webmasters`.
  - **Azure Cognitive Services** for keys issued in the Azure portal.

### `seodata.dev` returns empty metrics or rate-limit errors
- **Cause**: The anonymous free tier (`useAnonymousFree`) has a daily lookup cap (`20` lookups/day), and custom endpoints must pass `validateSafeUrl()`.
- **Resolution**: Add a Bearer API key in **Integrations -> seodata.dev API** for higher quotas, and verify any custom endpoint uses a public `http://` or `https://` URL.

### Jina AI returns `401`, `402` or `429`
- **Cause**: Invalid Bearer key (`401`/`403`), exhausted Jina quota/balance (`402`) or rate limiting (`429`).
- **Resolution**:
  - Verify your single Jina AI Bearer token in **Integrations -> Jina AI API** using **Test Connection**.
  - Wait briefly before re-running **Batch** extractions (which execute at concurrency `2`) or large **Intent Classifier** runs.
  - Note that offline fixtures (**Sample Output**, `LLM Search` test data and `Intent Classifier` SEO presets) continue working with zero quota usage.

## 3. Timeout Reference (`504` Errors)

| Layer / Endpoint | Timeout | Behaviour on Expiry |
| :--- | :---: | :--- |
| `safeFetch()` (`src/lib/safe-fetch.ts`) | `8s` | Aborts slow target HTML fetch and returns `FetchError`. |
| `POST /api/jina` (`src/lib/jina-handler.ts`) | `28s` | Returns HTTP `504` (`Jina Reader request timed out`). |
| `POST /api/jina-classify` (`src/lib/jina-classifier-handler.ts`) | `30s` per 64-item batch | Aborts the active batch and returns HTTP `504`. |
| `POST /api/llm` (`src/lib/llm-handler.ts`) | `45s` | Aborts long model completions and returns HTTP `504`. |
| Browser PSI v5 (`callPageSpeed()`) | `90s` | Aborts client-side Lighthouse request cleanly. |

## 4. CSP & Browser Development Issues

### Blocked network call or inline script error in console
- **Cause**: `src/lib/security-headers.ts` enforces strict `script-src 'self'` and `connect-src 'self' https://www.googleapis.com` across Vite dev, `server.mjs` and Netlify.
- **Resolution**: Never add third-party hosts directly to client `fetch()` calls (except Google PSI v5). Proxy new external APIs through a stateless handler in `src/lib/` wired via `/api/*`. Bind all DOM events in TypeScript modules rather than inline `onclick` / `onsubmit` attributes.

### Sticky sidebar or header stops sticking after CSS changes
- **Cause**: Setting `overflow-y: auto` or `overflow: hidden` on `html` or `body` (or an ancestor flex wrapper) creates a competing scroll container that breaks `position: sticky`.
- **Resolution**: Keep `overflow-y` unset on `html, body` and keep `overflow-x: clip` on `body` only. Keep main content wrappers at `overflow: visible`. See [Contributing & Extending](Contributing-and-Extending) for full CSS invariants.
