# Semantic Analysis Engine

The core semantic analysis pipeline lives in `src/lib/analyzer.ts` (backed by `src/lib/vocab.ts`, `src/lib/onpage-extract.ts` and `src/lib/types.ts`). It parses raw HTML with `parse5`, strips layout chrome, builds a nested heading tree, scores `1` to `4` word candidate phrases across weighted structural zones, clusters topics and evaluates heading-to-copy support alignment.

![Keywords, Bing and seodata.dev Data Table](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/04-keywords-bing-table.png)

## 1. DOM Sanitisation & Boilerplate Stripping

The engine executes `pickContentRoot(doc)` followed by `stripChrome(root)` on the `parse5` AST:

- **Hardened root selection**: Reuses `pickHardenedContentRoot()` from `src/lib/onpage-extract.ts` to prefer `<main>`, `<article>` or the highest editorial density container over full `<body>` chrome.
- **Excluded tags (`SKIP_TAGS`)**: Removes `<script>`, `<style>`, `<noscript>`, `<svg>`, `<canvas>`, `<video>`, `<audio>`, `<object>`, `<embed>`, `<map>`, `<template>`, `<iframe>`, `<form>`, `<button>`, `<select>`, `<option>`, `<input>`, `<textarea>`, `<nav>`, `<header>`, `<footer>`, `<aside>` and `<dialog>`.
- **Boilerplate patterns (`BOILERPLATE_RE`)**: Drops nodes whose `id`, `class` or `role` matches cookie/consent/GDPR modals, popups, newsletters, social share toolbars, adverts, references (`reflist`, `mw-references`), navboxes, breadcrumbs, related posts, comment lists, author bios, `noprint` and table-of-contents blocks.
- **Visibility filtering**: Drops elements carrying `hidden`, `aria-hidden="true"` or inline `display: none`.
- **Inline semantic preservation**: Extracts weighted signals from `<strong>`, `<b>`, `<a>` anchor text and `<img alt>` attributes before flattening copy.

## 2. Heading Hierarchy & Section Tree Reconstruction

The parser walks `<h1>` through `<h6>` elements in document order:

1. A virtual page root node (`id: 0`, `level: 0`, `tag: 'page'`) anchors the document `<title>` and any introductory prose appearing before the first heading.
2. Each heading becomes a `SectionEntry` linked to the nearest preceding heading with a lower level (`parent`), tracking `children`, `word_count` (direct prose) and `cumulative_word_count` (subtree total).
3. Utility headings matching `UTILITY_HEADING_RE` (such as `References`, `Related Posts`, `Leave a Reply`, `About the Author` and `Subscribe`) are excluded from editorial alignment scoring penalties.

## 3. Tokenisation, Stemming & Candidate Generation

- **`tokenize(text)`**: Lowercases text, joins hyphenated alpha pairs (`HYPHEN_JOIN`) and extracts tokens via `TOKEN_RE` (`/[a-z0-9]+(?:['&\-][a-z0-9]+)*/g`).
- **`stem(rawTok)`**: Light plural/suffix normalisation matching the Python reference implementation, preserving words in `NO_STEM` (`news`, `analytics`, `series`, `species`, `status`, `physics`, etc.) and rounding via Python-compatible half-to-even `pyRound()`.
- **`candidates(tokens)`**: Generates `1` to `4` word n-grams, allowing internal `CONNECTORS` (`of`, `and`, `for`, `to`, `in`, `on`, `with`, `the`, `a`, `&`, `vs`, `or`, `by`, `from`) while rejecting leading/trailing stopwords and generic unigrams in `UNIGRAM_BLOCK`.

## 4. Multi-Zone Relevance Scoring (`ZONE_WEIGHTS` & `LENGTH_FACTOR`)

Each candidate receives weighted evidence from every structural HTML zone defined in `src/lib/vocab.ts`:

| On-Page Zone | Key | Weight |
| :--- | :--- | :---: |
| **Document Title (`<title>`)** | `title` | `10.0` |
| **Main Heading (`<h1>`)** | `h1` | `8.0` |
| **URL Slug** | `url` | `6.0` |
| **Subheadings (`<h2>`)** | `h2` | `5.0` |
| **Meta Description** | `meta` | `5.0` |
| **Secondary Subheadings (`<h3>`)** | `h3` | `3.0` |
| **Minor Subheadings (`<h4>` to `<h6>`)** | `h4` | `2.0` |
| **Image Alt Text (`<img alt>`)** | `alt` | `1.5` |
| **Emphasis (`<strong>`, `<b>`)** | `em` | `1.5` |
| **Anchor Text (`<a>`)** | `anchor` | `1.0` |

Multi-word specificity multipliers (`LENGTH_FACTOR`):

| Phrase Length | Factor |
| :---: | :---: |
| 1 word | `1.0` |
| 2 words | `1.5` |
| 3 words | `1.8` |
| 4 words | `1.9` |

Additional adjustments applied inside `Analyzer`:

- **Body mention diminishing returns**: Scales raw copy counts by `count^0.7` to penalise keyword stuffing.
- **Early placement bonus**: Boosts candidates appearing in the first `10%` of body tokens.
- **Section spread bonus**: Rewards phrases recurring across multiple distinct sections.
- **Exact title / H1 match boost**: Amplifies candidates matching the full title or H1 headline.
- **Subphrase discounting**: Prevents shorter sub-grams that only occur inside a stronger multi-word phrase from inflating top rankings.

Scores are normalised against the top candidate using a square-root curve so supporting concepts remain legible alongside dominant terms:

$$\text{Relevance} = \min\left(100, \text{round}\left(100 \times \sqrt{\frac{\text{score}}{\max\text{score}}}\right)\right)$$

### Tier Assignment (`KeywordTier`)

| Tier | Relevance Range |
| :--- | :--- |
| **Primary** | `>= 65` |
| **Secondary** | `45` to `64` |
| **Supporting** | `25` to `44` |
| **Long-tail** | `< 25` |

## 5. Clustering, Heading Support Alignment & Co-occurrence

- **Topic Clustering (`ClusterEntry`)**: Groups keywords by their strongest shared stemmed token (preserving document-primary terms separately so sub-topics remain distinct) and computes cluster `strength` and `avg_relevance`.
- **Heading Support Alignment (`alignment` & `alignment_label`)**: Each editorial section receives a `0` to `100` score combining:
  - Heading keyword recurrence in section body copy (`50%`)
  - Supporting keyword density (`30%`)
  - Section depth and copy volume (`20%`)
  Labels map to **Strong** (`>= 70`), **Moderate** (`40` to `69`) and **Weak** (`< 40`).
- **Sentence Co-occurrence (`CooccurrenceEdge`)**: Splits body text on `SENTENCE_SPLIT` and counts pairwise keyword appearances within identical sentences to weight edges in the [3D Knowledge Graph](On-Page-Analysis-and-Knowledge-Graphs).
- **Written Diagnostics (`src/studio/report-view.ts`)**: Combines main-topic placement checks, cluster breakdowns, section alignment scores, `issues[]`, **UX Report (CrUX)** findings and **Lighthouse & Stack Pack** findings into a Markdown and print/PDF audit report.

![Written Audit Report](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/07-audit-report.png)

## Key Output Schema (`AnalysisResult`)

Defined in `src/lib/types.ts`:

```typescript
export interface AnalysisResult {
  url: string;
  requested_url: string;
  http_status?: number;
  analyzed_at: string;
  meta: PageMeta;
  main_topic: { id: string; keyword: string } | null;
  keywords: KeywordEntry[];
  sections: SectionEntry[];
  clusters: ClusterEntry[];
  cooccurrence: CooccurrenceEdge[];
  issues: PageIssue[];
  onpage_source?: OnPageScrapeSource;
}
```

## Programmatic Usage Example

```typescript
import { Analyzer, analyzeHtml } from './src/lib/analyzer';

const html = `
<!doctype html>
<html lang="en-GB">
  <head>
    <title>Technical SEO Guide | Core Web Vitals Optimisation</title>
    <meta name="description" content="Improve crawlability, heading structure and Core Web Vitals." />
  </head>
  <body>
    <h1>Technical SEO Guide</h1>
    <p>Technical SEO improves crawlability, heading structure and Core Web Vitals.</p>
    <h2>Optimising Core Web Vitals</h2>
    <p>Focus on Largest Contentful Paint, Interaction to Next Paint and Cumulative Layout Shift.</p>
  </body>
</html>`;

// Convenience helper
const result = analyzeHtml(html, 'https://example.co.uk/guide');
console.log('Main topic:', result.main_topic?.keyword);
console.log(
  'Sections:',
  result.sections
    .filter((s) => s.level > 0)
    .map((s) => `${s.tag}: ${s.alignment}/100 (${s.alignment_label})`)
);

// Direct class instantiation
const analyzer = new Analyzer(html, 'https://example.co.uk/guide');
const detailed = analyzer.analyze();
console.log('Clusters:', detailed.clusters.map((c) => `${c.label} (${c.keywords.length})`));
```
