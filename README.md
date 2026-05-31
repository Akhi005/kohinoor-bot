# Kohinoor Akther Akhi — Portfolio + AI Assistant 🪄

My personal portfolio with an embedded AI chat assistant that can tell you about me.
Live on GitHub Pages. The chat bubble (bottom-right) runs entirely in your browser —
no server, no cost.

## Files
- `index.html` — the portfolio page
- `kohinoor-widget.js` — the embeddable AI chat bubble

## Want full free-form AI for visitors?
The bubble answers about me client-side by default. To let visitors chat about *any*
topic, deploy the companion server (the `personal-bot` Python app) on a free host and
set `backend: "https://your-host/api/chat"` in `index.html`.
