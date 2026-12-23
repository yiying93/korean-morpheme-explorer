# Korean Morpheme Explorer

A single-file, zero-build web app for studying Korean through granular morpheme analysis, irregular stem shifts, Sino-Korean Chinese character roots (`zh`), and natural example sentences with English and Simplified Chinese translations.

**Live site:** [git.yiying-yang.com](https://git.yiying-yang.com)

## Features

- **Generate mode** — Enter a Korean word, particle, or grammar pattern to generate contextual example sentences with dictionary form (`기본형`), part-of-speech/type, stem-change notes, register, tense, and English + Simplified Chinese translations.
- **Analyze mode** — Paste a Korean sentence to break it into granular functional morphemes (`stem`, `particle/maker`, `patterns`, `conjugations`, `endings`).
- **Interactive morpheme inspector** — Hover or click any morpheme inline to view its surface form, dictionary base form, functional role, meaning, grammatical effect on the stem, and historical Chinese characters (`zh`) for Sino-Korean vocabulary.
- **Study toggles**
  - **Role Cues** — Subtle color underlines distinguishing particles, endings, and target morphemes.
  - **Active Recall** — Blurs translations until you want to check your understanding.
- **Built-in presets** — Works immediately without an API key using preloaded examples:
  - Generate: `듣다`, `준비하다`, `-아/어서`
  - Analyze: `어제 친구가 도서관에서 책을 조용히 읽었어요.`
- **History & Saved** — Tracks explored items and lets you bookmark sentences for review.
- **Bring your own Gemini API key** — Live generation and analysis call the Gemini API (`gemini-3.5-flash-lite`) directly from the browser with structured JSON output. Your key, cache, history, and saved sentences are stored only in `localStorage`.

## Usage

1. Visit [git.yiying-yang.com](https://git.yiying-yang.com) or open [`index.html`](index.html) directly in a browser—no build step or server required.
2. Explore the built-in presets right away, or click the key icon in the top bar to save your Gemini API key for live queries.
3. Toggle **Generate**, **Analyze**, **History**, or **Saved** in the header to move between workflows.

## Project Structure

- `index.html` — Current standalone application (HTML, CSS, Tailwind CDN, and vanilla JS).
- `skills/` — Prompt/methodology reference specs:
  - `korean-morpheme-analyzer.md`
  - `korean-sentences-generator.md`
- `design-system/DESIGN-claude.md` — Visual design tokens and editorial styling reference.
- `old-versions/` — Archived earlier builds (`v1.html`, `v2.html`, `old-index.html`).
- `CNAME` — Custom domain configuration for GitHub Pages.

## Previous Versions

- [v1](old-versions/v1.html)
- [v2](old-versions/v2.html)
- [old-index](old-versions/old-index.html)
