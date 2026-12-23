# Semantic Page Structure Studio Wiki

Technical documentation for **Semantic Page Structure Studio**, an open-source, client-first technical SEO intelligence workspace that analyses on-page topical authority, heading hierarchy, semantic keyword distribution, Core Web Vitals, Lighthouse diagnostics and standalone AI research workflows.

![Semantic Page Structure Studio Overview Dashboard](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/01-overview-dashboard.png)

## Who This Documentation Is For

This wiki is written for technical SEOs, content architects and search engineers working with, extending or deploying the platform. Every page maps conceptual behaviour directly to source modules, algorithms, API payloads and security invariants.

## Platform Capability Matrix

| Workspace / Tool | Primary Modules | External API / Engine | Offline Fixture Support |
| :--- | :--- | :--- | :--- |
| **New Analysis & Semantic Structure** | `src/lib/analyzer.ts`, `src/lib/vocab.ts`, `src/lib/safe-fetch.ts` | `parse5` + SSRF-guarded HTTP fetch (or optional `r.jina.ai` browser render) | `Instant Sample HTML` & `src/lib/test-data.ts` |
| **Overview Dashboard** | `src/studio/overview-view.ts`, `src/studio/charts.ts` | Aggregates active scan, volume, CrUX & Lighthouse state | Full offline dataset |
| **On-Page Analysis & 2D Louvain Graph** | `src/lib/onpage-extract.ts`, `src/lib/onpage-keyword-service.ts`, `src/lib/wordfreq-en.ts`, `src/studio/onpage-view.ts`, `src/studio/onpage-graph.ts` | Client-side NLP (`porter2`, Zipf IDF, Dunning $G^2$, Louvain, Ochiai) | Full offline dataset + competitor fixtures |
| **3D Knowledge Graph & Hierarchy** | `src/studio/graph-view.ts`, `src/studio/graph-3d.ts`, `src/studio/graph-bounds.ts` | D3 force simulation + 3D canvas projection | Full offline dataset |
| **Keywords & Search Volume** | `src/studio/table-view.ts`, `src/lib/bing-service.ts`, `src/lib/seodata-service.ts`, `src/lib/seodata-handler.ts` | Microsoft Bing API (`GetKeywordStats` / Azure) & `api.seodata.dev` | Sample volume metrics |
| **UX Report (CrUX)** | `src/lib/crux-service.ts`, `src/lib/crux-handler.ts`, `src/studio/crux-view.ts` | Google Chrome UX Report v1 & History API (`/api/crux`) | `getTestCruxData()` |
| **Lighthouse & Stack Packs** | `src/lib/lighthouse-service.ts`, `src/lib/lighthouse-stack-packs.ts`, `src/lib/lighthouse-stack-packs-data.ts`, `src/studio/lighthouse-view.ts`, `src/studio/lighthouse-sections.ts` | Browser-direct PageSpeed Insights v5 + local `.lhr.json` import + 15 official Stack Packs | 8 multi-build presets |
| **DataLayer & Structured Data** | `src/lib/datalayer-service.ts`, `src/lib/test-datalayer-data.ts`, `src/studio/datalayer-view.ts` | Client-side Schema.org (JSON-LD/Microdata/RDFa), GTM/GA4/Consent Mode v2, `dataLayer.push` & PII auditor (`/datalayer`) | 3 offline presets (`ecommerce`, `saas-v2`, `news-clean`) |
| **Text Outline & JSON Grid View** | `src/studio/text-view.ts`, `src/lib/json-tools.ts`, `src/lib/json-grid.ts` | Lossless recursive JSON parser & semantic grid renderer | Full offline dataset |
| **Jina Fetch Studio & Prompt Composer** | `src/lib/jina-service.ts`, `src/lib/jina-handler.ts`, `src/lib/fetch-studio-helpers.ts`, `src/lib/llm-service.ts`, `src/lib/llm-handler.ts` | `r.jina.ai` (`/api/jina`) + Claude, OpenAI, DeepSeek & Kimi (`/api/llm`) | Sample output + demo LLM run |
| **Research: LLM Search** | `src/lib/jina-search-service.ts`, `src/lib/jina-search-handler.ts`, `src/lib/test-llm-search-data.ts`, `src/studio/research-view.ts` | `s.jina.ai` & `r.jina.ai` (`/api/jina-search`) | 3 standalone fixtures (`cwv-inp`, `mcp`, `tech-seo`) |
| **Research: Intent Classifier** | `src/lib/jina-classifier-service.ts`, `src/lib/jina-classifier-handler.ts`, `src/studio/classifier-view.ts` | `api.jina.ai/v1/classify` & `/v1/embeddings` (`/api/jina-classify`) | 3 SEO presets with pre-computed scores |
| **Writing: Markdown Editor** | `src/lib/markdown-editor-service.ts`, `src/studio/markdown-editor-view.ts` | 100% client-side GFM editor, HTML converter & library (`/writing/markdown-editor`) | Built-in starter brief |
| **Audit Report** | `src/studio/report-view.ts` | Synthesises structure, CrUX & Lighthouse diagnostics to Markdown / PDF | Full offline dataset |
| **Integrations & API Keys** | `src/lib/api-keys.ts`, `src/studio/keys-view.ts`, `src/studio/key-card.ts` | Browser `localStorage` (`ps_api_keys_v1`) | Not required offline |

## High-Level Architecture

```mermaid
flowchart LR
  SPA["Browser SPA\nsrc/main.ts + src/studio/*.ts"]
  LS["Browser localStorage\nps_api_keys_v1 & History"]
  Bridge["API Dispatcher\nsrc/lib/api-handler.ts"]
  SafeFetch["SSRF-Guarded Fetch\nsrc/lib/safe-fetch.ts"]
  External["Stateless Proxies\nBing · seodata.dev · CrUX\nJina AI · Claude/OpenAI/DeepSeek/Kimi"]
  PSI["Google PageSpeed Insights v5\n(Direct HTTPS)"]

  SPA <--> LS
  SPA -->|"/api/*"| Bridge
  Bridge --> SafeFetch
  Bridge --> External
  SPA -->|"connect-src allowlist"| PSI
```

## Quick Start

```bash
git clone https://github.com/alaric-visi/semantic-page-structure.git
cd semantic-page-structure
npm install

# Local development (Vite + /api/* middleware)
npm run dev

# Production Node build & server (http://localhost:8765)
npm run build
npm start

# Run all 22 Vitest suites (130 tests)
npm test
```

## Wiki Directory

1. **[Getting Started & Deployment](Getting-Started-and-Deployment)**: Prerequisites, Vite middleware, standalone Node server (`server.mjs`), Netlify Functions deployment, offline workflow and URL deep links.
2. **[System Architecture](System-Architecture)**: Three-runtime request convergence, SPA hook-attachment design, full `src/lib/` and `src/studio/` module inventories and browser persistence schemas.
3. **[Overview, Keywords Table & Audit Report](Workspace-Views-Overview-Table-and-Report)**: Executive health thresholds, Next Best Actions scoring, Bing/`seodata.dev` batch lookups, UTF-8 BOM CSV exports, narrative report generation and the Methodology page.
4. **[Semantic Analysis Engine](Semantic-Analysis-Engine)**: `parse5` DOM sanitisation, heading tree reconstruction, exact multi-zone keyword weights, stemmer, normalisation, clustering and section support alignment.
5. **[On-Page Analysis & Knowledge Graphs](On-Page-Analysis-and-Knowledge-Graphs)**: Porter2 stemming, Zipf IDF, Dunning $G^2$, Louvain topic clustering, Ochiai links, 3D projection and 2D/3D viewport containment geometry.
6. **[CrUX & Lighthouse Telemetry](Performance-Telemetry-CrUX-and-Lighthouse)**: Real-user field metrics, 40-week trend sparklines, Image LCP sub-parts waterfall, browser-direct Lighthouse audits, `.lhr.json` import and all 15 official Stack Packs.
7. **[DataLayer & Structured Data Audit](DataLayer-and-Structured-Data-Audit)**: Automatic HTML auditing at `/datalayer` for JSON-LD (with syntax repair), Microdata, RDFa, Google Rich Results, GTM/GA4/UA/AW/DC tag IDs, Consent Mode v2 ordering, CMPs/vendors, static `dataLayer.push`/`gtag` payloads, PII scanning and Raw JSON / JSON Grid View.
8. **[Text Outline, JSON Grid & Jina Fetch Studio](Text-Outline-JSON-Grid-and-Jina-Fetch-Studio)**: Plain text, lossless JSON Grid Engine, auto-initialised `r.jina.ai` extraction, multi-LLM Prompt Composer, Myers diff comparison, sitemap batch ZIP export and quality diagnostics.
9. **[Research: LLM Search & Intent Classifier](Research-Tools-LLM-Search-and-Intent-Classifier)**: Standalone token-budgeted web research (`s.jina.ai`), zero-shot classification (`/v1/classify` and cosine-softmax `/v1/embeddings`), workspace seeding, evaluation matrices and code exports.
10. **[Writing: Markdown Editor](Writing-Markdown-Editor)**: Standalone local-first GFM editor (`/writing/markdown-editor`) with split preview, Document Outline, multi-doc library, version snapshots, HTML/CSS converter and Analyse Draft bridge.
11. **[SEO Workflows & Playbooks](SEO-Workflows-and-Playbooks)**: Five end-to-end technical SEO playbooks chaining crawling, graphs, CrUX/Lighthouse, Stack Packs, Jina Fetch Studio and Research tools.
12. **[Integrations & API Keys](Integrations-and-API-Keys)**: Client-side `ps_api_keys_v1` storage model, `providerStore` abstraction and configuration details for every active connector card including the unified Jina AI key and single AI Model API card.
13. **[API Reference](API-Reference)**: Complete endpoint contracts, request/response schemas, error mapping, body caps, timeouts and `curl` examples across all 9 routes in `API_ROUTES`.
14. **[Security, SSRF & Testing](Security-SSRF-and-Testing)**: Synchronised CSP headers, DNS-pinned IPv4/IPv6 SSRF defence, sanitisation rules and complete index of all 22 Vitest suites (130 tests).
15. **[Troubleshooting](Troubleshooting)**: Operational runbook covering bot walls, SSRF `403` blocks, CrUX `404` fallback, Lighthouse `429` limits, Bing key mismatches, `413` body caps, `504` timeouts and CSP errors.
16. **[Contributing & Extending](Contributing-and-Extending)**: Step-by-step guides for adding `/api/*` routes (3-file parity), sidebar views, API connectors, CSS/sticky-layout invariants and pre-PR verification.
