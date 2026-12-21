# SEO Workflows & Playbooks

These repeatable workflows chain multiple Semantic Page Structure Studio views together to solve common technical SEO, content architecture and AI search readiness tasks.

## Playbook 1: Search Intent Alignment & SERP Gap Audit

**Goal**: Verify that your target page's title, meta description and `<h1>` match the dominant search intent of pages actually ranking for the query.

1. **Crawl the target page**: Run the URL in **New Analysis** (or load a JS-rendered page using the Jina browser engine).
2. **Benchmark competitors**: Open **On-Page Analysis -> Competitor Gap**, add ranking competitor URLs and review missing topics and named entities.
3. **Inspect live SERP results**: Open **RESEARCH -> LLM Search**, enter the target query (with optional `site:` filters) and execute the search (or load an offline fixture to test the flow).
4. **Classify your page metadata**: Open **RESEARCH -> Intent Classifier**, choose the **Search Intent (4-way)** preset and click **Title, Meta & H1**. Review the **Items** probability bars and check whether any element is flagged as a **Close call** or disagrees with the others.
5. **Classify the SERP mix**: Click **LLM Search Results** in the same seed bar and run classification again. Compare the **Distribution** win percentages against your page metadata to confirm whether you have an intent mismatch.

## Playbook 2: Section Funnel & Heading Drift Audit

**Goal**: Detect sections inside long-form guides or landing pages whose heading intent drifts off-topic or jumps funnel stages prematurely.

1. **Inspect structural support**: Run **New Analysis**, then open **Knowledge Graph**, switch to **Heading hierarchy** (`mode=structure`) and look for thin or weakly supported `H2` / `H3` branches.
2. **Check alignment scores**: Review weak sections (`alignment < 45`) highlighted on **Overview -> Next Best Actions** and **Audit Report**.
3. **Classify heading funnel stages**: Open **RESEARCH -> Intent Classifier**, select the **Content Funnel Stage** preset (`TOFU`, `MOFU`, `BOFU` and `Support / Docs`) and click **Page Headings (H1-H3)**.
4. **Review Heatmap & Distribution**: Switch to the **Heatmap** tab to spot `BOFU` or `Support / Docs` headings interrupting educational flows and export the results CSV for editorial briefs.

## Playbook 3: Core Web Vitals & CMS-Specific Speed Remediation

**Goal**: Move from real-user Core Web Vitals failures to platform-specific engineering tickets without generic advice.

1. **Inspect field data**: Run **New Analysis**, then open **UX Report (CrUX)** and check the 28-day verdict and **40-week historical sparklines** to confirm whether regressions are recent or chronic.
2. **Diagnose LCP bottlenecks**: Inspect the **Image LCP Sub-Parts Waterfall** to identify whether latency sits in **TTFB**, **Resource Load Delay**, **Resource Load Duration** or **Element Render Delay**. Use **Phone vs Desktop** comparison to isolate mobile-specific issues.
3. **Run lab diagnostics**: Open **Lighthouse**, run a mobile audit (or import a local `.lhr.json` export from Chrome DevTools / CLI) and check **Environment, Entities & Runtime Profile** for costly 3rd-party blocking scripts.
4. **Apply platform-tailored fixes**: Review the **Active Lighthouse Stack Packs** card (for example `WordPress + WP Rocket`, `Next.js + React`, `Drupal + NitroPack` or `Magento`) to inspect actionable fixes sorted worst-first.
5. **Export the handoff report**: Open **Audit Report**, verify both the **UX Report (CrUX) findings** and **Lighthouse & Stack Pack findings** appendices are populated and click **Print / save PDF** or **Download .md**.

## Playbook 4: AI Search & RAG Readiness Workflow

**Goal**: Turn a complex webpage into clean, boilerplate-free, token-budgeted context ready for LLM pipelines or content evaluation.

1. **Auto-extract via Jina Reader**: With a Jina AI key connected in **Integrations**, crawl the target URL in **New Analysis**. `fetchJinaForCurrentPage(true)` automatically initialises **Text Outline -> Jina Markdown**.
2. **Check Quality Diagnostics**: Inspect the warning banner for **bot walls**, **low content yield (`< 80` words)** or **navigation-heavy extractions (`> 55%` link text)**. Click the one-click retry buttons if triggered.
3. **Refine selectors & diff changes**: Tighten **Keep / Remove CSS selectors**, re-fetch and open the **Compare** tab to inspect the word-level Myers diff verifying boilerplate was stripped without losing editorial copy.
4. **Chunk for retrieval**: Switch to **Chunks (JSONL)**, tune the **Chunk tokens** budget (default `350`) and copy individual JSONL records or download `.jsonl`.
5. **Evaluate with an LLM**: Switch to the **Prompt** tab, select a built-in template (for example `Extract key facts` or `Custom`), check the token count and run via your configured provider in **AI Model API** (or preview offline via **Demo Run**).

## Playbook 5: Bulk Keyword Demand & Intent Enrichment

**Goal**: Combine real search volume data with zero-shot intent tags for spreadsheet prioritisation.

1. **Extract & enrich volume**: Open **Keywords & Volume** and trigger both **Microsoft Bing** (up to `50` terms) and **seodata.dev** (top `25` terms) lookups.
2. **Export structural & demand CSV**: Click **Keywords CSV** to download `<slug>-keywords.csv` with explicit citation columns (`Source: Microsoft Bing API` and `Source: seodata.dev API`).
3. **Classify extracted keywords**: Open **RESEARCH -> Intent Classifier**, choose **Search Intent (4-way)**, click **Extracted Keywords** (pulls up to `100` keywords) and run classification.
4. **Flag ambiguous keywords**: Lower or raise **Min score** and **Close call margin** to isolate mixed-intent keywords requiring manual review, then click **Download .csv** to export probabilities, runner-ups and leads.
