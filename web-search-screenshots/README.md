# Web search UI verification screenshots (PR #17243)

Captured from the DBX Web build (`dbx-web` backend + Vite desktop frontend) in Chromium against local mock OpenAI-compatible and mock Tavily servers. All endpoints, models and keys shown are local test fixtures; no real credentials appear in these images.

- `01-settings-web-search-default.png` — Settings → AI → Web Search block before enabling (default disabled, keyless mode, public Tavily endpoint).
- `02-settings-web-search-enabled-saved.png` — Enabled and saved against the local mock Tavily endpoint; status reports usable.
- `03-settings-web-search-api-key-mode.png` — API key auth mode with the masked key input; saving persists the key in the encrypted secret store.
- `04-composer-globe-toggle-off.png` — AI composer Globe web-search toggle in its idle/off state.
- `05-composer-globe-toggle-on.png` — Globe toggle pressed on for the next message.
- `06-chat-web-search-result.png` — Completed `web_search` tool call with the mock Tavily result and an answer citing `[S1]`.
