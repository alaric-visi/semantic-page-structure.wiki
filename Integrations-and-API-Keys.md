# Integrations & API Keys

All third-party API credentials are managed on the client side under **Integrations** (`#api-keys` / `?nav=keys`), implemented by `src/lib/api-keys.ts`, `src/studio/keys-view.ts` and `src/studio/key-card.ts`. No API keys are stored in the repository, environment variables or server logs.

![API Keys and External Integrations](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/05-api-keys-integrations.png)

## Storage Model (`ps_api_keys_v1`)

`src/lib/api-keys.ts` persists one JSON object under `localStorage['ps_api_keys_v1']` using a generic `providerStore(id, defaults, isUsable)` factory that exposes `get()`, `save(patch)` and `remove()` per provider:

```typescript
export interface StoredApiKeys {
  bing?: BingApiConfig;
  crux?: CruxApiConfig;
  seodata?: SeodataApiConfig;
  lighthouse?: LighthouseApiConfig;
  jina?: JinaApiConfig;
  llm?: Partial<Record<'claude' | 'openai' | 'deepseek' | 'kimi', LlmApiConfig>>;
}
```

Form submissions on `.api-card-form` are intercepted in `src/main.ts` (`e.preventDefault()`) so pressing `Enter` never reloads the page with a key leaked into the URL query string.

## Active Connector Cards

| Connector Card | Storage Key | Proxy / Execution | Configuration Options | Citation / Attribution |
| :--- | :--- | :--- | :--- | :--- |
| **Microsoft Bing Search API** | `bing` | `POST /api/keywords/volume` (`provider: 'bing'`) | Service type (`webmaster` / `azure` / `custom`), market (`en-US`, etc.), auto-fetch toggle | `Source: Microsoft Bing API` |
| **seodata.dev API** | `seodata` | `POST /api/keywords/volume` (`provider: 'seodata'`) | Bearer key **or** anonymous free tier (`useAnonymousFree`), country code, custom endpoint, auto-fetch toggle | `Source: seodata.dev API` |
| **Google CrUX API** | `crux` | `POST /api/crux` | Default scope (`url` / `origin`), default form factor (`PHONE`, `DESKTOP`, `TABLET` or All), auto-fetch toggle | `Source: Google Chrome UX Report (CrUX) API` |
| **Google Lighthouse API** | `lighthouse` | Direct browser GET (`pagespeedonline/v5`) | Default strategy (`mobile` / `desktop`), `reuseCruxKey` toggle, optional auto-fetch, anonymous quota supported | `Source: Google Lighthouse (PageSpeed Insights v5 API)` |
| **Jina AI API (Reader, Search & Classifier)** | `jina` | `/api/jina`, `/api/jina-search`, `/api/jina-classify` | Single shared Bearer key, default engine (`auto`, `browser`, `direct`), return format, image retention, link style, overlay stripping, `useForAnalyzeFallback` SPA toggle | `r.jina.ai` / `s.jina.ai` / `api.jina.ai` |
| **AI Model API** | `llm` | `POST /api/llm` | Single card selecting provider (`claude`, `openai`, `deepseek` or `kimi`), model dropdown synced to `LLM_PROVIDERS`, show/hide key toggle, Save / Test Key / Remove | Powers Text Outline **Prompt** tab |

![Jina AI API and AI Model API Cards](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/15-jina-api-connector.png)

## Unified Jina AI & Single AI Model Design

- **One Jina AI Key**: Connecting a single Jina Bearer token in `#card-jina-api` unlocks all three Jina surfaces simultaneously: **Text Outline -> Jina Markdown** (`r.jina.ai`), **RESEARCH -> LLM Search** (`s.jina.ai`) and **RESEARCH -> Intent Classifier** (`api.jina.ai`).
- **One AI Model Card**: `#card-ai-model` replaces the legacy OpenAI placeholder card and keeps one active LLM provider configured at a time. Switching the **Provider** dropdown updates the **Model** selector, key placeholder and provider documentation link automatically. Saving or testing a new provider replaces any previously stored LLM provider entry in `ps_api_keys_v1.llm`.

## Clearing Credentials

Clicking **Clear All Stored Keys** triggers `clearAllApiKeys()` (`localStorage.removeItem('ps_api_keys_v1')`), resets every form field and badge to inactive and updates both `#header-key-dot` and `#sidebar-key-dot`.
