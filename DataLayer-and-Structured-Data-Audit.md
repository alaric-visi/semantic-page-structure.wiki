# DataLayer & Structured Data Audit

The **DataLayer** workspace (`/datalayer`, alias `/data-layer`), adapted from [`alaric-visi/audit-datalayer`](https://github.com/alaric-visi/audit-datalayer), audits Schema.org structured data, Google Tag IDs, Google Consent Mode v2, CMPs, third-party vendors, static `dataLayer.push()` / `gtag()` payloads and PII exposure directly from raw HTML source — with zero API keys required.

![DataLayer & Structured Data Audit](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/20-datalayer-audit.png)

---

## Automatic Execution & Entry Points

- **Triggered on Every Scan**: `analyzeHtml(html, url)` in `src/lib/analyzer.ts` automatically calls `auditDataLayerHtml(html, url)` and attaches `result.datalayer` for every live URL crawl, pasted HTML audit, **Instant Sample HTML** run and **Load Test Data** session.
- **Direct Paste Auditing**: Click **Audit Pasted HTML** in the DataLayer toolbar to inspect any raw HTML snippet independently of the active workspace scan.
- **Offline Test Presets (`src/lib/test-datalayer-data.ts`)**: Switch between three built-in fixtures from the **Test Preset** dropdown:
  - `ecommerce` (**E-commerce Store**): Demonstrates trailing-comma JSON-LD syntax repair, retired `FAQPage` rich result warning, missing `Product` recommended properties, retired Universal Analytics (`UA-`), incomplete Consent Mode v2, missing GA4 `transaction_id` and exposed PII (`email`).
  - `saas-v2` (**SaaS Consent v2 + 1st-Party GTM**): Demonstrates a server-side first-party GTM proxy (`metrics.metricflow.io`), custom `mfDataLayer` variable name and complete Consent Mode v2 declared before tag loaders.
  - `news-clean` (**Clean News Publisher**): Demonstrates valid `NewsArticle` JSON-LD and clean consent/tagging posture.

---

## Audit Engine (`src/lib/datalayer-service.ts`)

### 1. Structured Data & Rich Results Validation
- **JSON-LD Forgiving Parser (`parseJsonLdForgiving`)**: Parses `<script type="application/ld+json">` blocks, automatically repairs common trailing commas and JS comments so entities can still be inspected, and logs warnings noting that strict crawlers may ignore malformed blocks.
- **Microdata & RDFa Extraction (`extractSchemaEntities`)**: Extracts `itemscope`/`itemtype`/`itemprop` and `vocab`/`typeof`/`property` entities alongside JSON-LD `@graph` items.
- **Rich Results Eligibility**: Validates entities against Google Rich Results rules (`Product`, `Article`, `NewsArticle`, `BlogPosting`, `BreadcrumbList`, `Organization`, `LocalBusiness`, `Event`, `Recipe`, `VideoObject`, `JobPosting`, `SoftwareApplication`, `FAQPage`, `HowTo`), classifying each as `eligible`, `warnings`, `invalid` or `retired`.
- **Starter JSON-LD Generator**: Generates copyable starter JSON-LD templates with explicit `REPLACE_*` placeholders whenever key schema is missing; never fabricates review ratings or counts.

### 2. Google Tag IDs, Consent Mode v2 & Vendors
- **Tag ID Detection**: Scans `<script src>`, inline scripts and `<noscript>` iframes for `GTM-`, `G-` (GA4), `GT-`, retired `UA-`, `AW-` (Google Ads) and `DC-` (Floodlight) IDs while filtering placeholder IDs (`GTM-XXXX`, `G-XXXXXXXXXX`).
- **Server-Side / Custom GTM Detection**: Identifies first-party GTM proxy hostnames (non-`googletagmanager.com` hosts serving `gtm.js`) and custom `dataLayer` names passed via the `?l=` query parameter.
- **Consent Mode v2 & Ordering Check**: Inspects `gtag('consent', 'default', ...)` calls for all four required v2 signals (`ad_storage`, `analytics_storage`, `ad_user_data` and `ad_personalization`) and compares exact character offsets (`firstConsentOffset < firstTagLoadOffset`) so minified single-line HTML is evaluated accurately.
- **CMP & Vendor Detection**: Flags 14+ Consent Management Platforms (OneTrust, Cookiebot, CookieYes, Didomi, Usercentrics, Quantcast, TrustArc, Axeptio, Complianz, Klaro, Osano, Ketch, iubenda, Sourcepoint) and third-party marketing/analytics tags.

### 3. Static `dataLayer.push()` / `gtag()` & PII Scanner
- Extracts balanced-parenthesis payloads from `dataLayer.push(...)` (including custom `*dataLayer` variable names) and `gtag(...)` calls, tracking load timing (`load`, `deferred`, `consent-gated`).
- Validates GA4 ecommerce payloads (e.g., missing `transaction_id` on `purchase`, missing `currency`/`value`/`items`).
- Flags potential PII leaks (email addresses, phone patterns, postcodes and sensitive key names such as `email`, `user_email`, `phone`, `ssn`, `password`).

---

## Workspace UI (`src/studio/datalayer-view.ts`)

| Tab | Capabilities |
| :--- | :--- |
| **Issues** | Severity-ranked (`error`, `warning`, `info`) findings with area tags, source line numbers, schema paths and concrete remediation hints. |
| **Structured Data** | Per-entity cards showing format (`JSON-LD`, `MICRODATA`, `RDFA`), line number, rich result status badge, syntax repair notes, formatted JSON and starter JSON-LD copy button. |
| **Tracking & Consent** | Detected Google Tag IDs table (platform, source, line, 1st-party host / custom `dataLayer` notes), Consent Mode v2 signal matrix + ordering verdict, detected CMPs and 3rd-party vendors. |
| **dataLayer Pushes** | Toggle between **Raw JSON** push cards (with event name, timing and PII badges) and **JSON Grid View** (`JSONGrid`). |
| **JSON** | Full DataLayer audit JSON with **Raw JSON** (syntax-highlighted, Copy JSON, Download `.json`) and **JSON Grid View** (live search with next/prev navigation, Expand all / Collapse / 2 levels, `JS Path` / `JSONPath` / `jq` path inspector, Copy path, Copy value and array Export CSV). |
| **Report & Export** | Preview and copy Markdown report (`buildDataLayerMarkdown`), download `.md`, download full `.json`, or export UTF-8 BOM issues `.csv`. |

---

## Automated Tests

`src/lib/__tests__/datalayer.test.ts` (5 unit tests) covers forgiving JSON-LD syntax repair, the E-commerce preset (PII, retired UA, missing Consent Mode v2, retired `FAQPage`), the SaaS Consent v2 + 1st-party GTM preset, automatic execution inside `analyzeHtml()` + Markdown export, and character-offset Consent Mode ordering on minified HTML.
