# On-Page Analysis & Knowledge Graphs

Semantic Page Structure Studio ships two complementary graph and editorial-analysis engines: **On-Page Analysis** (with a 2D Louvain topic graph) and the **3D Knowledge Graph** (covering both topic clusters and heading hierarchy), both governed by shared viewport containment geometry in `src/studio/graph-bounds.ts`.

![On-Page Analysis Audit and Scoring Panel](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/12-on-page-analysis-audit.png)

## 1. On-Page Analysis Engine (`src/lib/onpage-keyword-service.ts`)

Driven by `analyseOnPage()` and rendered in `src/studio/onpage-view.ts`, this module isolates editorial prose via `src/lib/onpage-extract.ts` and scores editorial SEO readiness across five subtabs: **Audit, SERP & Outline**, **Keywords & Knowledge Graph**, **Placement & Secondary**, **Source Text** and **Competitor Gap**.

### Key Constants & Scoring Weights

| Constant / Weight | Value | Purpose |
| :--- | :---: | :--- |
| **Content score group** | `40%` | Readability, lexical diversity, length, structure and media alt quality. |
| **On-Page score group** | `35%` | Title, meta description, canonical, robots, headings, links, schema and Open Graph. |
| **Target score group** | `25%` | Target keyword placement and density across structural zones. |
| `MAX_SECONDARY` | `4` | Maximum secondary target keywords evaluated alongside the primary target. |
| `LONG_SENTENCE_WORDS` | `25` | Sentence length threshold highlighted in **Source Text**. |
| `MAX_LONG_SENTENCES` | `5` | Top long sentences surfaced in diagnostic checks. |
| `READING_WPM` | `238` | Reading time calculation baseline. |
| `SPREAD_BINS` | `40` | Histogram bins tracking term dispersion across the document. |
| `GRAPH_NODES` | `min: 10`, `default: 30`, `max: 60` | Node count range for the 2D Louvain graph. |

### NLP & Statistical Algorithms

- **Porter2 Stemming (`porter2()`)**: Optional Snowball English stemming for grouping morphological variants during frequency and placement analysis.
- **English Zipf IDF (`idfOf()` & `src/lib/wordfreq-en.ts`)**: Compares page term frequencies against a compact `19,846`-word English Zipf reference list so domain-specific terms outrank everyday filler.
- **Readability & Variety (`analyzeReadingLevel()` & `movingTTR()`)**: Uses syllable counting (`countSyllables()`) for Flesch readability grading and a `50`-token moving-average type-token ratio (`movingTTR(tokens, 50)`) to measure lexical variety independent of document length.
- **Related Terms (Dunning Log-Likelihood $G^2$)**: Ranks statistically significant co-occurring terms around target phrases without being skewed by raw count.
- **Intent Classification (`classifySearchIntent()` & `classifyPageIntent()`)**: Pattern-matches keywords and document signals (`INTENT_PATTERNS`) to infer primary intent across informational, commercial, transactional and navigational signals.
- **Seven-Zone Placement Matrix (`PLACEMENT_COLUMNS`)**: Evaluates `exact`, `variant`, `partial`, `none` or `na` status across `Title`, `Meta`, `H1`, `H2-H6`, `URL`, `Lead` and `Body`.
- **Sentence Concordance (`concordance()` & `markTerm()`)**: Clicking any term or graph node surfaces every sentence where it appears with inline highlighting.
- **Competitor Gap Comparison (`compareOnPageSources()`)**: Compares the active page against competitor URLs or offline fixtures to uncover missing topics and named entities.

## 2. 2D Louvain Canvas Knowledge Graph (`src/studio/onpage-graph.ts`)

![On-Page Analysis Louvain Topic Knowledge Graph](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/13-on-page-knowledge-graph.png)

Inside **On-Page Analysis -> Keywords & Knowledge Graph**, terms switch between sortable tables (`frequency`, `phrase`, `related` and `entities`) and an HTML5 Canvas Knowledge Graph:

- **Deterministic Modularity Clustering (`louvainClusters()`)**: Partitions co-occurring terms into semantic communities rendered inside rounded `d3.polygonHull` boundaries.
- **Ochiai Similarity Edges**: Draws curved links weighted by Ochiai co-occurrence similarity with an interactive minimum-strength filter.
- **Fluid Direct Manipulation**:
  - Mouse-wheel zoom centred on the pointer.
  - Drag any node smoothly to reposition without jumping or snapping away.
  - Filter by live search query, isolate clusters via legend pills, toggle fullscreen and export high-DPI PNG images.
  - Clicking a node opens its **Sentence Concordance** panel in place without resetting camera zoom or coordinates.

## 3. 3D Knowledge Graph & Heading Hierarchy (`src/studio/graph-view.ts` & `src/studio/graph-3d.ts`)

![3D Knowledge Graph Topic Clusters](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/02-knowledge-graph-clusters.png)

The standalone **Knowledge Graph** route operates in two analytical modes and two layouts:

- **Topic clusters (`mode=clusters`)**: Displays the root page topic connected to discovered entity clusters and scored keywords (`Primary`, `Secondary`, `Supporting` and `Long-tail`), with optional sentence co-occurrence edges (`cooc=1`).
- **Heading hierarchy (`mode=structure`)**: Maps `H1`, `H2` and `H3` sections to their heading keywords and supporting body-copy keywords to reveal thin or drifted sections.
- **Network vs Tree layouts (`layout=network` / `layout=tree`)**: Switch between a 3D canvas force projection and a collapsible hierarchical tree with SVG export and fullscreen toggles.
- **3D Navigation Controls**: Drag nodes to pull clusters apart, drag empty canvas to rotate in 3D space, `Shift`-drag to pan and scroll to zoom towards the cursor. Clicking a distant node smoothly animates and rotates it to the front whilst opening `src/studio/detail-view.ts`.

![Heading Hierarchy 3D Network](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/03-heading-hierarchy-graph.png)

## 4. Viewport Containment Geometry (`src/studio/graph-bounds.ts`)

Both graph engines share pure geometric functions (unit-tested in `src/lib/__tests__/graph-bounds.test.ts`) to prevent clicked or dragged nodes from disappearing off-screen:

| Helper / Constant | Purpose |
| :--- | :--- |
| `GRAPH_3D_MIN_READABLE_ZOOM` (`0.58`) | Floor preventing dense 3D graphs from zooming out until labels become unreadable. |
| `GRAPH_3D_DEFAULT_INSETS` | Safe HUD margins around the canvas so nodes stay clear of floating controls. |
| `projectPoint3D()` & `measureProjectedBounds3D()` | Projects 3D world coordinates (`x`, `y`, `z`) into screen coordinates and measures bounding boxes. |
| `computeSafeScreenShift()` | Computes minimal viewport translation keeping a focus node and neighbours visible. |
| `fitCamera3dToViewport()` | Adjusts zoom and offset to frame the active focus node and connected neighbourhood inside safe insets. |
| `clampPanCamera3d()` | Restricts 3D pan gestures to bounded screen extents. |
| `compute2dContainmentWorldBox()` | Computes the world-space bounding box matching the visible 2D canvas viewport. |
| `ensureNodeInViewport2D()` | Nudges the camera only when a selected 2D node falls outside visible margins. |
