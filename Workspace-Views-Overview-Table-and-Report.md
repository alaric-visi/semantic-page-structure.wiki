# Overview, Keywords Table & Audit Report

This page documents the executive summary, tabular demand exploration, diagnostic report export and standalone Methodology page that tie every analysis engine together.

## 1. Overview Dashboard (`src/studio/overview-view.ts` & `src/studio/charts.ts`)

![Overview Bento Dashboard](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/01-overview-dashboard.png)

The **Overview** view renders a two-tier bento layout summarising the active scan across semantic health, keyword concentration, cluster breadth, search demand and performance telemetry.

### Structural Health Gauge & Headline Thresholds

Using `heroArcGaugeSvg()`, `gaugeRingSvg()` and `clusterDonutSvg()` from `src/studio/charts.ts`, the dashboard plots the average section alignment score (`avgAlign`, computed across all sections with `level > 0`):

| Average Alignment (`avgAlign`) | Status Headline |
| :---: | :--- |
| `>= 75` | `Heading Structure Is Healthy` |
| `50` to `74` | `Structure Needs Reinforcement` |
| `< 50` | `Heading Support Is At Risk` |

Additional overview telemetry cards surface:

- **Core Focus Share**: Percentage of total extracted keywords classified as `Primary` or `Secondary`.
- **Topic Cluster Count**: Number of distinct semantic clusters excluding the residual `c_other` bucket.
- **Analysed Page Snapshot**: Displays Microsoft Bing impressions, `seodata.dev` monthly volume, Chrome UX Report (CrUX) pass/fail verdict (`getCwvVerdict()`) and Google Lighthouse category scores.

### Next Best Actions Scoring Logic

`renderSummary()` builds a prioritised remediation queue sorted by estimated impact:

| Condition | Action Generated | Estimated Gain | Tone |
| :--- | :--- | :---: | :---: |
| Main topic missing from `<title>` | Add primary keyword to Page Title | `+12 pts` | `good` |
| Main topic missing from `<h1>` | Align H1 with primary entity | `+10 pts` | `good` |
| Main topic missing from meta description | Include primary topic in Meta Description | `+5 pts` | `good` |
| Section `alignment < 45` (top 3 weak headings) | Strengthen weak heading with supporting copy | `+8 pts` | `warn` |
| Structural `issues[]` (until 4 items filled) | Surfaces remaining audit issue message | `+10 pts` (`high`) / `+4 pts` (other) | `warn` / `good` |

The dashboard displays the top `4` actions (`displayActions`) and estimates a projected structure score:

- `projectedGain = Math.min(28, displayActions.length * 7)`
- `projectedScore = Math.min(98, avgAlign + projectedGain)`

## 2. Keywords & Volume Table (`src/studio/table-view.ts`)

![Keywords, Bing and seodata.dev Data Table](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/04-keywords-bing-table.png)

The **Keywords & Volume** tab renders every scored keyword with sortable columns (relevance, Bing volume, `seodata.dev` volume, density, section spread and HTML placement flags across `Title`, `H1`, `URL`, `Meta`, `H2`, `H3` and `Bold`).

### Multi-Facet Filtering

- **Tier filter**: Filter by `Primary`, `Secondary`, `Supporting`, `Long-tail` or all tiers.
- **Cluster filter**: Isolate a specific discovered topic cluster or `Main topic`.
- **Text search**: Instant substring filter across keywords.

### Single-Keyword & Batch Volume Lookups

| Provider | Trigger | Batch Limit | Notes |
| :--- | :--- | :---: | :--- |
| **Microsoft Bing API** | Batch button or per-row `data-action="fetch-one"` | `50` (`MAX_BING_KEYWORDS` in `src/lib/api-handler.ts`) | Supports Webmaster `GetKeywordStats` and Azure Cognitive Services. Always tagged `Source: Microsoft Bing API`. |
| **seodata.dev API** | Batch button or per-row `data-action="fetch-one-seodata"` | Top `25` keywords per batch in `table-view.ts` | Supports Bearer API key or anonymous free tier (`useAnonymousFree`) plus SSRF-checked custom endpoints. Always tagged `Source: seodata.dev API`. |

Both providers update `state.data.keywords` and `state.kwById` in place and refresh **Overview**, **Keywords & Volume**, **Audit Report** and the **Knowledge Graph** inspector drawer immediately.

### UTF-8 BOM CSV Exports

Both downloads prepend `\uFEFF` (UTF-8 BOM) so Microsoft Excel renders international characters cleanly:

- **`<slug>-keywords.csv` (`29` columns)**: Exports `rank`, `keyword`, `bing_search_volume_impressions`, `bing_data_source_citation`, `seodata_monthly_volume`, `seodata_cpc_usd`, `seodata_competition`, `seodata_data_source_citation`, `relevance`, `tier`, `cluster`, `words`, `frequency`, `body_count`, `density_pct`, `section_count`, `in_title`, `in_h1`, `in_url`, `in_meta_description`, `h2_count`, `h3_count`, `heading_count`, `emphasis_count`, `alt_count`, `anchor_count`, `first_position_pct`, `targeted_by_headings` and `supports_sections`.
- **`<slug>-sections.csv` (`11` columns)**: Exports `section_id`, `level`, `heading`, `parent_heading`, `words`, `words_incl_subsections`, `heading_keywords`, `supporting_keywords`, `alignment_score`, `alignment` and `notes`.

## 3. Written Audit Report (`src/studio/report-view.ts`)

![Written Audit Report](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/07-audit-report.png)

The **Audit Report** tab compiles a human-readable diagnostic brief suitable for engineering handoffs and stakeholder sign-off:

- **Narrative Section Summaries (`sectionSentence()`)**: Converts raw heading keyword matches, copy repeat counts and the top `5` supporting terms into plain English (or Markdown bold when exporting `.md`) for every `H1` to `H6` section.
- **Report Structure**:
  1. Executive summary header (URL, title, main topic, word count, section count and average alignment).
  2. Main-topic placement checklist (`<title>`, `<h1>`, URL slug, meta description and subheadings).
  3. Top keyword breakdown and topic clusters (excluding `c_other`).
  4. Section-by-section alignment breakdown (`Strong`, `Moderate` or `Weak`).
  5. Structural `issues[]` and active API data source citations.
  6. **UX Report (CrUX) findings**: Appends 28-day Core Web Vitals percentiles, Good / Needs Work / Poor shares and LCP sub-part timings when CrUX data is loaded.
  7. **Lighthouse & Stack Pack findings**: Appends category scores, lab timings, top speed opportunities and active Stack Pack recommendations when a Lighthouse report is loaded.
- **Exports**:
  - **Download .md**: Saves a clean Markdown version of the complete report including CrUX and Lighthouse appendices.
  - **Print / save PDF**: Invokes `window.print()`, styled by `@media print` rules in `src/styles.css` that hide navigation chrome and format report tables cleanly across pages.

## 4. Methodology Page (`MANAGE -> Methodology` / `#page-methodology`)

Accessible via the sidebar button `#nav-methodology` (`data-nav="methodology"`), `?nav=methodology` or the legacy URL hash `#about-semantic-page-structure` (wired in `src/main.ts`), the standalone full-width `#page-methodology` view provides an in-app reference covering the **Output Views** table (all 10 workspace and research views), the 5-item **Methodology FAQ** accordion (`<details>`) and a direct link to this Wiki. Because it is a standalone route, it can be opened without running a URL scan first.
