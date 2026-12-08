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
| **OpenAI** | `gpt-4o-mini` | Uses `https://api.openai.com/v1/chat/completions` |
| **Anthropic Claude** | `claude-sonnet-4-5` | Uses direct browser access header (`anthropic-dangerous-direct-browser-access: true`); temperature capped at `1.0` per Anthropic API |
| **Google Gemini** | `gemini-2.0-flash` | Uses Gemini's OpenAI-compatible endpoint |
| **OpenRouter** | `openai/gpt-4o-mini` | Uses `https://openrouter.ai/api/v1/chat/completions` |
| **Groq** | `llama-3.3-70b-versatile` | Uses `https://api.groq.com/openai/v1/chat/completions` |
| **Custom (OpenAI-compatible)** | `gpt-4o-mini` | Configurable base URL for any OpenAI-compatible endpoint |
