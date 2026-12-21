# Getting Started & Deployment

This guide covers local development, offline operation, route deep links, standalone Node.js hosting and Netlify serverless deployment for Semantic Page Structure Studio.

![New Analysis Screen](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/06-new-analysis-input.png)

## Prerequisites

- **Node.js**: `20.19.0` or higher (recommended LTS `v22+`)
- **npm**: `9.0.0` or higher
- **Runtime dependencies**: `@netlify/functions`, `d3` (`^7.9.0`), `parse5` (`^7.2.1`) and `tsx` (`^4.19.2`)
- **Development dependencies**: `typescript` (`^5.6.3`), `vite` (`^5.4.11`), `vitest` (`^3.2.7`), `@types/d3` and `@types/node`

## Available npm Scripts

| Script | Command | Purpose |
| :--- | :--- | :--- |
| `npm run dev` | `vite` | Starts the Vite dev server on port `5173` with `/api/*` middleware and production security headers. |
| `npm run build` | `vite build` | Bundles the static SPA into `dist/` with `sourcemap: false` and `emptyOutDir: true`. |
| `npm run preview` | `vite preview` | Previews the built `dist/` bundle with matching `SECURITY_HEADERS`. |
| `npm start` | `node server.mjs` | Serves `dist/` and all `/api/*` routes on `PORT` (default `8765`). |
| `npm test` | `vitest run` | Executes all 19 Vitest unit and integration suites (117 tests). |

For strict TypeScript verification prior to building:

```bash
./node_modules/.bin/tsc --noEmit -p . && npm run build
```

## Local Development (`vite.config.ts`)

No Netlify CLI or separate backend process is required during development. `vite.config.ts` registers `pageStructureApiPlugin()`, which intercepts every path matched by `isApiRoute(req.url)` from `src/lib/node-bridge.ts` and forwards it through `bridgeToWebHandler(req, res, handleApiRequest)`.

Both `server.headers` and `preview.headers` apply `SECURITY_HEADERS` from `src/lib/security-headers.ts` so Content Security Policy violations surface immediately in local development rather than after deployment.

## Standalone Node.js Server (`server.mjs`)

For self-hosting, Docker containers or local production inspection:

```bash
npm install
npm run build
PORT=8765 npm start
```

`server.mjs` is a zero-framework Node HTTP server that:

1. Registers `tsx/esm/api` (`register()`) so it can import TypeScript modules from `src/lib/` directly without a separate backend compile step.
2. Applies `SECURITY_HEADERS` on every page and API response.
3. Dispatches any path passing `isApiRoute(urlPath)` to `bridgeToWebHandler(req, res, handleApiRequest, 'http://localhost:' + PORT)`.
4. Resolves static assets strictly inside `dist/` (`path.resolve(DIST_DIR, ...)` with trailing `path.sep` check) to block path-traversal and sibling-directory escape (`dist-old/`), returning HTTP `403` on escape attempts.
5. Sets `Cache-Control: no-store` on `.html` responses and falls back to `dist/index.html` for SPA routes.

## Netlify Deployment (`netlify.toml`)

Connect the GitHub repository directly to Netlify. `netlify.toml` configures:

- **Build command**: `npm run build`
- **Publish directory**: `dist`
- **Functions directory**: `netlify/functions` (bundled with `esbuild`)
- **Global security headers**: Identical header values to `src/lib/security-headers.ts` (parity is enforced by `src/lib/__tests__/security-headers.test.ts`).

The single serverless entry point `netlify/functions/analyze.mts` wraps `handleApiRequest(req)` and declares `config.path` literally because Netlify parses function route configs statically. `src/lib/__tests__/node-bridge.test.ts` asserts exact parity between `API_ROUTES` in `src/lib/node-bridge.ts` and `config.path` in `netlify/functions/analyze.mts`.

No server environment variables or secrets are required on Netlify or Node.js because every external API credential is supplied by the user in browser `localStorage`.

## Offline Development Workflow

Every analytical view works offline with zero external network calls or API keys:

1. **Instant Sample HTML** (homepage): Parses the built-in HTML guide (`src/studio/sample-page.ts`) and automatically hydrates **CrUX** and **Lighthouse** sample telemetry.
2. **Load Test Data** (sidebar): Populates the complete workspace instantly from `src/lib/test-data.ts` including keywords, volume metrics, CrUX history, Lighthouse LHR JSON, Stack Packs and Jina sample output.
3. **Standalone Research Fixtures**: **LLM Search** provides three offline fixtures (`cwv-inp`, `mcp`, `tech-seo`) in `src/lib/test-llm-search-data.ts`, and **Intent Classifier** ships three pre-computed SEO presets (`search-intent`, `funnel-stage`, `serp-type`) in `src/lib/jina-classifier-service.ts`.

## URL Query-String Deep Links & Hash Routes

Append query parameters to jump straight into a configured view for repeatable testing, demos or documentation captures:

| Query / Hash | Effect |
| :--- | :--- |
| `?url=https://...` | Pre-fills the URL input and triggers a live analysis on load. |
| `?test=1` or `?demo=test` | Loads the offline test dataset and opens **Overview**. |
| `&nav=overview` / `onpage` / `graph` / `data` / `text` / `report` / `ux` / `lighthouse` / `research` / `classifier` / `methodology` / `keys` | Activates the specified sidebar route on load. |
| `&mode=clusters` or `&mode=structure` | Selects **Topic clusters** or **Heading hierarchy** in Knowledge Graph. |
| `&layout=network` or `&layout=tree` | Selects **Network** or **Tree** layout in Knowledge Graph. |
| `&cooc=1` | Enables sentence co-occurrence edges in Knowledge Graph. |
| `&labels=1` | Displays all node labels in Knowledge Graph. |
| `&lhBuild=<id>` | Loads a specific Lighthouse Stack Pack preset (`wordpress-rocket`, `nextjs-react`, `angular`, `drupal-nitropack`, `magento`, `nuxt`, `wix`). |
| `&lhFilter=<tab>` | Jumps to a Lighthouse tab (`overview`, `performance`, `accessibility`, `best-practices`, `seo`, `diagnostics`). |
| `&textFormat=json&jsonView=grid` | Opens **Text Outline** directly in **JSON Grid View**. |
| `&textFormat=jina` | Opens **Text Outline** directly in **Jina Fetch Studio** with offline sample output. |
| `?nav=research&demo=1` | Opens standalone **RESEARCH -> LLM Search** with the `cwv-inp` fixture loaded. |
| `?nav=classifier&demo=1` | Opens standalone **RESEARCH -> Intent Classifier** with the **Search Intent (4-way)** preset loaded. |
| `#api-keys` | Opens the **Integrations** API key management page directly. |
| `#about-semantic-page-structure` | Opens the standalone **Methodology** page (also reachable via `?nav=methodology`). |
