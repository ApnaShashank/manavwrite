# Manavwrite

A minimal, single-file AI text humanizer that runs completely in your browser (BYOK — Bring Your Own Key). Supports large texts, multiple PDF uploads (including 200+ page documents with live page progress), and exporting humanized output as `.txt` or `.pdf`. No server, no build step, and no account required.

## How to Open

1. Download or clone this folder.
2. Double-click `index.html` to open it directly in any modern browser (Chrome, Edge, Safari, Firefox) — or upload `index.html` to any static host (GitHub Pages, Cloudflare Pages, Netlify, Vercel).

## How to Add Your API Key

1. Click the **Settings** gear icon in the top-right corner (or click the provider/model line under the **Humanize** button).
2. Choose your **Provider** and enter your **Model** (or keep the default).
3. Paste your **API key** (stored only in your browser's `localStorage`; it never leaves your browser except to call your selected provider directly).
4. Optionally adjust **Tone** (`Natural`, `Casual`, `Academic`, `Formal`), **Strength** (`Light`, `Standard`, `Strong`), and **Temperature** (`0.7–1.2`).
5. Click **Test connection** to verify, then click **Save**.

## Supported Providers

| Provider | Default Model | Notes |
| --- | --- | --- |
| **OpenAI** | `gpt-4o-mini` | Uses `https://api.openai.com/v1/chat/completions` + preset & live model list |
| **Anthropic Claude** | `claude-sonnet-4-5` | Uses direct browser access header (`anthropic-dangerous-direct-browser-access: true`); temperature capped at `1.0` |
| **Google Gemini** | `gemini-2.5-flash` | Free-tier friendly via Gemini's OpenAI-compatible endpoint + preset & live list |
| **OpenRouter** | `openrouter/free` | Free Auto-Router (`$0` balance) + `:free` presets & live model list refresh |
| **Groq** | `llama-3.3-70b-versatile` | Free-tier ultra-fast LPU presets (`llama-3.1-8b-instant`, `gpt-oss-120b`) + live list |
| **Custom (OpenAI-compatible)** | `gpt-4o-mini` | Configurable base URL for any OpenAI-compatible endpoint |
