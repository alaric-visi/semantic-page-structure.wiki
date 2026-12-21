# CrUX & Lighthouse Telemetry

Semantic Page Structure Studio correlates on-page semantic structure with real-user field performance (**Google Chrome UX Report**) and synthetic lab audits (**Google Lighthouse** plus all **15 official Stack Packs**).

## 1. Chrome UX Report (CrUX) Field Performance

Implemented across `src/lib/crux-service.ts`, `src/lib/crux-handler.ts` and `src/studio/crux-view.ts` (adapted from `alaric-visi/crux-api`), the **UX Report (CrUX)** panel queries 28-day field records and 40-week historical timeseries through the stateless `/api/crux` proxy.

![Chrome UX Report (CrUX) Field Performance](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/08-ux-report-crux.png)

### Tracked Metrics & Thresholds (`CRUX_METRICS`)

| Metric Key | Short Name | Tier | Unit | Good Threshold | Poor Threshold |
| :--- | :--- | :--- | :---: | :---: | :---: |
| `largest_contentful_paint` | **LCP** | Core | `s` | `<= 2500 ms` | `> 4000 ms` |
| `interaction_to_next_paint` | **INP** | Core | `ms` | `<= 200 ms` | `> 500 ms` |
| `cumulative_layout_shift` | **CLS** | Core | unitless | `<= 0.1` | `> 0.25` |
| `first_contentful_paint` | **FCP** | Diagnostic | `s` | `<= 1800 ms` | `> 3000 ms` |
| `experimental_time_to_first_byte` | **TTFB** | Diagnostic | `ms` | `<= 800 ms` | `> 1800 ms` |
| `round_trip_time` | **RTT** | Diagnostic | `ms` | `<= 75 ms` | `> 275 ms` |

### Key Capabilities

- **40-Week Historical Sparklines (`renderCruxSparklineSvg()`)**: Plots weekly p75 values against Good and Poor threshold bands.
- **Image LCP Sub-Parts Waterfall (`renderCruxLcpBreakdownHtml()`)**: Splits p75 LCP latency into Time to First Byte, Resource Load Delay, Resource Load Duration and Element Render Delay alongside resource-type fraction strips (`renderCruxFractionStripHtml()`).
- **Comparison Modes (`CruxViewMode`)**: Switch between `single`, `device-compare` (**Phone vs Desktop**) and `url-compare` (**Compare A / B** across arbitrary URLs or origins).
- **Automatic Origin Fallback**: When a URL lacks field traffic (`404`), `/api/crux` returns `canFallbackToOrigin: true` so users can seamlessly inspect origin-level metrics. When a single form factor is requested, `form_factors` is omitted cleanly per CrUX API requirements.
- **Exports**: Generates Markdown summaries (`buildCruxMarkdown()`) and raw JSON exports, and feeds findings into the bottom of the **Audit Report**.

## 2. Google Lighthouse Audit Report

Implemented in `src/lib/lighthouse-service.ts`, `src/studio/lighthouse-view.ts` and `src/studio/lighthouse-sections.ts`, the **Lighthouse** panel runs full 4-category audits (**Performance**, **Accessibility**, **Best Practices** and **SEO**) directly from the browser against Google PageSpeed Insights v5 (`https://www.googleapis.com/pagespeedonline/v5/runPagespeed`).

![Google Lighthouse Audit Report](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/10-lighthouse-audit.png)

### Execution Model & Caching

- **Browser-Direct PSI v5 (`callPageSpeed()`)**: Queries Google directly (`connect-src 'self' https://www.googleapis.com`) with a `90s` timeout so serverless timeouts and payload limits never truncate full LHR JSON.
- **Anonymous or Keyed Execution**: `resolveEffectiveLighthouseKey()` uses a dedicated Lighthouse key if set, otherwise reuses the saved CrUX Google key when `reuseCruxKey !== false`, or runs anonymously against PageSpeed Insights public quota.
- **Session Cache**: Retains the latest `6` Lighthouse results in memory (`lhSessionCache`) with `clearLighthouseCache()`.
- **Local `.lhr.json` Import (`parseImportedLhrJson()`)**: Drag or upload raw `.lhr.json` exports produced by the Lighthouse CLI or Chrome DevTools.

### Lab Metrics (`LAB_METRIC_DEFS`) & Diagnostics

| Audit ID | Short Name | Title |
| :--- | :--- | :--- |
| `first-contentful-paint` | **FCP** | First Contentful Paint |
| `largest-contentful-paint` | **LCP** | Largest Contentful Paint |
| `total-blocking-time` | **TBT** | Total Blocking Time |
| `cumulative-layout-shift` | **CLS** | Cumulative Layout Shift |
| `speed-index` | **SI** | Speed Index |
| `interactive` | **TTI** | Time to Interactive |
| `server-response-time` | **TTFB** | Initial Server Response Time |

Diagnostics views surface opportunities ranked by millisecond and byte savings (`extractOpportunities()`), failing DOM node tables with monospace snippets, passed checks, runtime throttling profiles and **1st Party vs 3rd Party** entity blocking durations. Markdown links inside LHR descriptions are sanitised via `renderLhDescriptionHtml()`.

## 3. Official Lighthouse Stack Packs (`src/lib/lighthouse-stack-packs.ts`)

Bundling all **15 official packs** from `GoogleChrome/lighthouse-stack-packs` (lazy-loaded from `src/lib/lighthouse-stack-packs-data.ts`, Apache-2.0):

`amp`, `angular`, `drupal`, `ezoic`, `gatsby`, `joomla`, `magento`, `next.js`, `nitropack`, `nuxt`, `octobercms`, `react`, `wix`, `wordpress` and `wp-rocket`.

![Lighthouse Entities and Active Stack Packs Panel](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/11-lighthouse-stack-packs.png)

### Three-Stage Resolution Precedence (`resolveLighthouseStackPacks()`)

1. **Manual override**: When the user selects a specific pack in **Stack: Auto-detect**, returns `{ ...chosen, source: 'manual' }`.
2. **Native `lhr.stackPacks`**: Hydrates packs returned by Chrome or PageSpeed Insights (`source: 'lhr'`), merging bundled fallback icons and descriptions.
3. **Heuristic corpus scan (`HEURISTIC_RULES`)**: Scans URLs, `lhr.entities` and up to `40,000` characters per audit item table (`collectLhrCorpus()`) against deterministic regex rules (for example `/_next/static/`, `/wp-content/`, `wp-content/cache/wp-rocket/`, `/_nuxt/`, `mage/cookies`, `wixstatic.com`, `/sites/default/files/`, `ng-version`, `nitrocdn`, `ezojs.com`, `cdn.ampproject.org` and `react-dom`).

Every pack icon URI is validated through `isSafeStackIconUri()` (`data:image/(svg+xml|png|jpeg|webp)[;,]` only).

### Grouped Guidance (`summarizeStackPackGuidance()`)

Partitions tips across all active packs into:

- **`actionable`**: Audit present in LHR with `score === null || score < 0.9`, sorted worst-first.
- **`passed`**: Audit present in LHR with `score >= 0.9`.
- **`reference`**: Pack rules not triggered in the current scan.

In the UI, the **Active Lighthouse Stack Packs** card sits directly beneath **Environment, Entities & Runtime Profile** (on Summary and Diagnostics) and beneath the standard audit list on each category tab, while inline tips appear inside matching audits.

### 8 Multi-Build Offline Sample Presets

Switch via the **Sample Build** selector in the Lighthouse toolbar or `&lhBuild=<id>` deep link:
`wordpress`, `wordpress-rocket`, `nextjs-react`, `angular`, `drupal-nitropack`, `magento`, `nuxt` and `wix`.
