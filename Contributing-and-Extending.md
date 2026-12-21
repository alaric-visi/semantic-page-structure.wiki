# Contributing & Extending

This guide gives developers concrete recipes and architectural invariants for adding new endpoints, workspace views, API connectors and styles to Semantic Page Structure Studio.

## 1. Adding a New Stateless `/api/*` Route (3-File Parity Rule)

Every runtime target (Vite dev middleware, `server.mjs` and Netlify Functions) shares one dispatcher. Register every new route in all three files:

1. **Create the handler**: Add `src/lib/<feature>-handler.ts` exporting an async `(request: Request) => Promise<Response>` handler using `jsonResponse()` and `upstreamStatus()` from `src/lib/http-json.ts`. Guard remote user-supplied URLs with `validateSafeUrl()` from `src/lib/safe-fetch.ts`.
2. **Register in `src/lib/node-bridge.ts`**: Append the path to `API_ROUTES`.
3. **Register in `netlify/functions/analyze.mts`**: Append the exact same literal string to `config.path` (Netlify parses function configs statically).
4. **Dispatch in `src/lib/api-handler.ts`**: Branch on `url.pathname === '/api/<feature>'` inside `handleApiRequest()`.
5. **Verify parity**: Run `npm test`. `src/lib/__tests__/node-bridge.test.ts` fails immediately if `API_ROUTES` and `config.path` diverge.

## 2. Adding a New Sidebar View or Standalone Route

The SPA avoids circular imports by connecting views solely through `StudioHooks` on the shared `Studio` context (`src/studio/context.ts`):

1. **Declare route & hooks (`src/studio/context.ts`)**:
   - Add the route key to `NavRoute` and its header title to `NAV_TITLES`.
   - Add any cross-view state fields to `StudioState` and `createInitialState()`.
   - Add exported view methods (for example `renderMyView(): void`) to `StudioHooks`.
2. **Add navigation & mount container (`index.html`)**:
   - Add a sidebar button (`<button type="button" class="nav-item" data-nav="myview">`).
   - For scan-scoped views, add `<section class="view-panel" id="p-myview">` inside `#panel-output`.
   - For standalone tools (accessible without a crawled URL), add `<section class="page-research" id="page-myview" hidden>` as a sibling of `#panel-input`, `#panel-output` and `#page-api-keys`.
3. **Create the view factory (`src/studio/myview-view.ts`)**:
   - Export `createMyView(studio: Studio)` returning the hook methods declared in `StudioHooks`.
   - Escape all untrusted DOM text with `studio.esc()` and validate links with `isHttpUrl()` before rendering `<a href>`.
4. **Wire into the shell (`src/main.ts`)**:
   - Call `attachHooks(studio, createMyView(studio))`.
   - If standalone, add `target !== 'myview'` to the empty-state guard in `setActiveNav()` and toggle `#page-myview` visibility explicitly.

## 3. Adding a New API Key Connector

1. **Persist config (`src/lib/api-keys.ts`)**:
   - Define the config interface (for example `MyApiConfig`) and add it to `StoredApiKeys`.
   - Instantiate `providerStore('myapi', defaults, isUsable)` and export `getMyApiConfig`, `saveMyApiConfig` and `removeMyApiConfig`.
2. **Add card markup (`index.html`)**:
   - Reuse `.api-card.api-card-active`, `.api-card-header`, `.api-provider-brand`, `.api-card-status`, `.form-group` and `.input-with-tools` / `.btn-icon-inline` so show/hide key toggles align consistently across all cards.
3. **Wire behaviour (`src/studio/keys-view.ts`)**:
   - Use `createKeyCard()` from `src/studio/key-card.ts` to bind Save, Test Connection and Remove actions.
   - Update `updateKeyIndicator()` and the `btnClearAllKeys` click handler.

## 4. Design System & Layout Invariants (`src/styles.css`)

### Colour Tokens

| Token | Value | Role |
| :--- | :--- | :--- |
| `--bg-base` | `#141517` | Main canvas background |
| `--bg-sidebar` | `#111214` | Left sticky navigation rail |
| `--bg-surface` | `#1a1b1e` | Cards and panels |
| `--bg-surface-2` | `#222327` | Subtle hover and control wells |
| `--accent` | `#3fb3a6` | Primary interactive teal accent |
| `--danger` / `--warn` / `--ok` | `#e5534b` / `#d0a035` / `#9cc14a` | Status indicators |

Graph keyword tiers use a colour-vision-deficiency (CVD) validated ordinal teal ramp (`--t-primary: #7fd8cc`, `--t-secondary: #3fb3a6`, `--t-supporting: #2b8a80`, `--t-longtail: #2a6b65`), with distinct hub colours (`--n-root: #ece8df`, `--n-cluster: #e2775a`, `--n-section: #d0a035`).

### Typography Rules

- Standard body paragraphs (`<p>`) and sidebar navigation items use native OS system sans (`--font-sans`) at `16px`.
- Headings scale upwards from `18px` (`h4`) to `32px` (`h1`).
- Monospace (`--font-mono`) is reserved strictly for codeblocks, JSON inspectors, HTML input textareas and Lighthouse DOM snippets.

### Sticky Sidebar & Full-Page Scroll Invariant

- **Never** add `overflow-y: auto` or `overflow: hidden` to `html, body`. Keep `overflow-x: clip` on `body` only so `html` remains the single viewport scroll container.
- `.app-sidebar` uses `position: sticky; top: 0; height: 100vh; max-height: 100vh; overflow: hidden;` with internal scrolling inside `.sidebar-scroll` (`flex: 1; min-height: 0; overflow-y: auto;`).
- Main content panels must keep `overflow: visible` so tall tables, reports and research views scroll naturally with the page without cut-off viewports.
- Mobile drawer breakpoint triggers at `@media (max-width: 1024px)`.
- Print styling lives under `@media print` (hiding sidebar/toolbars for clean PDF output).

## 5. Pre-PR Verification Checklist

Run these checks before committing:

```bash
# Strict type checking and production bundle
./node_modules/.bin/tsc --noEmit -p . && npm run build

# All 19 Vitest suites (including API route and security header parity)
npm test
```

Ensure `src/lib/__tests__/security-headers.test.ts` and `src/lib/__tests__/node-bridge.test.ts` both pass whenever headers or routes change.
