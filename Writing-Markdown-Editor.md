# Writing: Markdown Editor

Located under **WRITING -> Markdown Editor** (`/writing/markdown-editor`), this standalone, local-first GitHub Flavored Markdown (GFM) studio is adapted from `alaric-visi/markdown-text-editor` (`src/lib/markdown-editor-service.ts` and `src/studio/markdown-editor-view.ts`). It runs 100% client-side with zero API keys required and stays fully compliant with the application's strict Content Security Policy.

![Writing Markdown Editor Studio](https://raw.githubusercontent.com/alaric-visi/semantic-page-structure/main/docs/screenshots/19-markdown-editor.png)

## 1. Editing Layouts & Formatting Toolbar

Switch between four layouts:

- **Split**: Monospace Markdown editor alongside a live XSS-sanitised GFM preview.
- **Editor**: Full-width drafting pane.
- **Preview**: Full-width rendered reading view.
- **HTML Export**: Standalone HTML / Fragment converter with source code view, Custom CSS editor and live responsive `<iframe>` preview.

The formatting toolbar provides one-click insertion for `H1`-`H3`, bold, italic, strikethrough, inline code, fenced code blocks, blockquotes, unordered lists, task lists (`- [ ]`), links and `3x3` GFM tables, alongside **Find & Replace** and live telemetry (**words**, **characters**, **headings**, **reading time at `238` WPM** and **estimated tokens**).

## 2. Side Panels: Library, Outline & Snapshots

- **Document Outline (`extractMarkdownOutline()`)**: Parses `H1`-`H6` headings (ignoring fenced code blocks) with 1-based line numbers for instant cursor jumps. Closing the side panel surfaces a highlighted **`+ Show Outline`** button directly at the left of the formatting toolbar for one-click reopening.
- **Document Library (`ps_md_library_v1`)**: Stores multiple documents in browser `localStorage` with Create, Rename and Delete actions, `.md`/`.html`/`.csv`/`.tsv`/`.txt` file ingestion and full-library **Backup `.zip`** export powered by `createZip()`.
- **Version Snapshots**: Saves up to `50` restore points per document with timestamps, reason labels, one-click Restore and inline Myers diff counts (`diffLines()`).

## 3. Code-Fence-Safe Cleanup, Importers & HTML Export

- **Cleanup & AI Prep (`applyMarkdownCleanup()`)**: Preserves fenced code blocks verbatim while running `strip_images`, `strip_links`, `strip_emphasis`, `normalise_headings` (demoting duplicate H1s to H2) or `collapse_blanks`, automatically saving a snapshot beforehand.
- **Format Converters**:
  - `htmlToMarkdown()`: Converts uploaded `.html`/`.htm` files into clean GFM.
  - `csvToMarkdownTable()`: Converts `.csv`/`.tsv` spreadsheets into escaped GFM tables.
- **HTML Export Studio (`buildHtmlExport()`)**:
  - Outputs either a complete `<!doctype html>` document or an embeddable HTML fragment.
  - Offers **Dark Document**, **Light Document** or **None (Custom CSS only)** base styles plus `5` self-contained code block themes (`One Dark`, `Dracula`, `GitHub Light`, `Nord` and `Synthwave '84`) with toggleable line numbers.
  - Includes a persistent Custom CSS editor (`ps_md_custom_css_v1`) with starter presets (`Editorial Serif`, `Compact Docs` and `Accent Headings`) and a sandboxed `<iframe>` preview with **Desktop (`100%`)**, **Tablet (`768px`)** and **Mobile (`390px`)** viewport toggles.

## 4. Workspace Bridges

- **Import from Jina Markdown**: Pulls `state.jinaData.content` directly from **Text Outline -> Jina Fetch Studio**.
- **Import from LLM Search Sources**: Compiles all included sources from **RESEARCH -> LLM Search** into a single structured research draft.
- **Analyse Draft in Studio**: Converts the current Markdown draft into full HTML and sends it directly into **New Analysis** to run a complete semantic structure, keyword placement and On-Page audit before publishing.
