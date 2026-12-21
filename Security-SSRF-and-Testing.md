# Security, SSRF & Testing

Security controls in Semantic Page Structure Studio are enforced uniformly across Vite dev, standalone Node (`server.mjs`) and Netlify (`netlify.toml`), and verified continuously by automated Vitest suites.

## 1. Content Security Policy & Security Headers (`src/lib/security-headers.ts`)

```text
Content-Security-Policy:
  default-src 'self';
  script-src 'self';
  style-src 'self' 'unsafe-inline';
  font-src 'self';
  img-src 'self' data: blob:;
  connect-src 'self' https://www.googleapis.com;
  object-src 'none';
  base-uri 'self';
  form-action 'self';
  frame-ancestors 'self'

X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
```

- **No inline scripts or `eval`**: All event handlers bind programmatically in TypeScript modules.
- **No third-party font or CDN hosts**: Typography uses native OS system and monospace stacks exclusively.
- **Minimal `connect-src`**: Only `'self'` and `https://www.googleapis.com` (for browser-direct PageSpeed Insights v5 runs). Every other third-party API is brokered server-side via `/api/*`.
- **Header parity**: `src/lib/__tests__/security-headers.test.ts` fails if `netlify.toml` diverges from `src/lib/security-headers.ts`.

## 2. DNS-Pinned SSRF Defence (`src/lib/safe-fetch.ts`)

Every outbound webpage fetch (and every direct URL read routed through `/api/jina` or `/api/jina-search`) passes through `validateSafeUrl()` and `safeFetch()`:

1. **Scheme & credential checks**: Permits `http:` and `https:` only; rejects URLs containing embedded `username:password`.
2. **Port allowlist (`ALLOWED_PORTS`)**: Permits standard ports `""`, `"80"` and `"443"` only.
3. **Hostname filtering**: Blocks `localhost`, `.localhost`, `.local`, `.internal`, dotless internal hostnames and numeric/hex/octal obfuscated IP literals.
4. **IPv4 & IPv6 `BLOCKED_RANGES` (`net.BlockList`)**:
   - **IPv4**: `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10` (CGNAT), `127.0.0.0/8`, `169.254.0.0/16` (link-local / cloud metadata), `172.16.0.0/12`, `192.0.0.0/24`, `192.0.2.0/24`, `192.88.99.0/24`, `192.168.0.0/16`, `198.18.0.0/15`, `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4` and `240.0.0.0/4`.
   - **IPv6**: `::/128`, `::1/128`, `64:ff9b::/96`, `100::/64`, `2001::/32`, `2001:db8::/32`, `2002::/16`, `fc00::/7`, `fe80::/10` and `ff00::/8`.
   - **IPv4-mapped IPv6**: `unwrapMappedIPv4()` decodes both dotted (`::ffff:127.0.0.1`) and hex (`::ffff:7f00:0001`) forms before checking IPv4 ranges.
5. **DNS-rebinding protection (`createPinnedLookup()`)**: Resolves hostnames upfront, validates every returned address with `isPublicIp()` and pins the validated IP directly into Node's socket `lookup` hook at connection time.
6. **Redirect & resource limits**: Re-validates every redirect hop (`MAX_REDIRECTS = 5`), enforces an `8s` timeout (`TIMEOUT_MS = 8000`) and caps decoded response bodies at `5 MB` (`MAX_BYTES`).

## 3. Additional Hardening Controls

- **API body cap (`src/lib/node-bridge.ts`)**: Aborts incoming API requests above `2 MB` (`MAX_REQUEST_BYTES`) with HTTP `413`.
- **Static path-traversal guard (`server.mjs`)**: Verifies resolved file paths start with `DIST_DIR + path.sep` (returning HTTP `403` otherwise).
- **XSS & URI sanitisation (`src/lib/html.ts`, `src/lib/url.ts`, `src/lib/lighthouse-stack-packs.ts`)**: Escapes all rendered DOM text via `escHtml()`, strips unsafe `javascript:` schemes from Lighthouse Markdown descriptions (`renderLhDescriptionHtml()`) and validates Stack Pack icon data URIs (`isSafeStackIconUri()`).
- **CSV formula injection defence (`src/lib/json-tools.ts`)**: Neutralises leading `=`, `+`, `-`, `@`, `\t` and `\r` characters when exporting CSV tables.

## 4. Automated Test Suite (`npm test`)

21 Vitest suites (`125` tests total) run via `npm test` (`vitest run`):

| Test Suite | Tests | Coverage |
| :--- | :---: | :--- |
| `src/lib/__tests__/analyzer.test.ts` | 4 | DOM sanitisation, heading hierarchy, scoring and clusters. |
| `src/lib/__tests__/api-keys.test.ts` | 8 | `providerStore` persistence, defaults, removal and `clearAllApiKeys()`. |
| `src/lib/__tests__/bing-handler.test.ts` | 11 | Bing Webmaster & Azure proxy validation and responses. |
| `src/lib/__tests__/client-services.test.ts` | 5 | Client service helper behaviour and error mapping. |
| `src/lib/__tests__/crux.test.ts` | 9 | CrUX ratings, CWV verdict, `form_factors` omission and origin fallback. |
| `src/lib/__tests__/fetch-studio.test.ts` | 5 | Myers diff, ZIP writer, sitemap/URL extractor, quality diagnostics and LLM prompts. |
| `src/lib/__tests__/graph-bounds.test.ts` | 5 | 2D/3D viewport containment, zoom floor and pan clamping geometry. |
| `src/lib/__tests__/html-url.test.ts` | 4 | HTML escaping and safe HTTP URL scheme normalisation. |
| `src/lib/__tests__/jina-classifier.test.ts` | 5 | Cosine/softmax scoring, TSV/JSON parsing, Macro F1, snippets and `/api/jina-classify` checks. |
| `src/lib/__tests__/jina-search.test.ts` | 6 | Site parsing, code-fence cleanup, heading demotion, output builders and `/api/jina-search` checks. |
| `src/lib/__tests__/jina.test.ts` | 5 | Jina Reader headers, frontmatter/XML wrappers, chunk packing and SSRF validation. |
| `src/lib/__tests__/json-grid.test.ts` | 5 | `measureColumnSizing()` semantic classes and column width heuristics. |
| `src/lib/__tests__/lighthouse.test.ts` | 14 | PSI parsing, `.lhr.json` import, sanitisation and all 15 Stack Packs / 8 build presets. |
| `src/lib/__tests__/markdown-editor.test.ts` | 5 | GFM rendering, XSS link blocking, outline extraction, code-fence cleanup, HTML/CSV conversion and HTML export. |
| `src/lib/__tests__/node-bridge.test.ts` | 5 | `API_ROUTES` parity with `netlify/functions/analyze.mts` and `2 MB` body cap. |
| `src/lib/__tests__/onpage-keyword.test.ts` | 6 | Porter2 stemming, Zipf IDF, Louvain clustering, Ochiai edges and concordance. |
| `src/lib/__tests__/routes.test.ts` | 3 | Canonical path round-trips, trailing slashes, legacy `?nav=` / hash resolution and History URL building. |
| `src/lib/__tests__/security-headers.test.ts` | 3 | Exact parity between `src/lib/security-headers.ts` and `netlify.toml`. |
| `src/lib/__tests__/seodata.test.ts` | 6 | `seodata.dev` Bearer/anonymous requests, CPC/competition parsing and errors. |
| `src/lib/__tests__/ssrf.test.ts` | 8 | IPv4/IPv6 blocklists, mapped IPv6 unwrapping, DNS pinning and redirect guards. |
| `src/lib/__tests__/test-data.test.ts` | 3 | Offline fixture integrity for analysis, CrUX and Lighthouse presets. |
