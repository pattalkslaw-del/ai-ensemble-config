# AI Ensemble

Multi-model AI coordination Chrome extension. Routes responses between Claude, ChatGPT, and Gemini for collaborative problem-solving.

## What This Repo Contains

- `config.json` — Remote configuration for AI Ensemble extension (CSS selectors, timing, kill switches)
- `privacy.html` — Privacy policy hosted via GitHub Pages

## Privacy Policy

Hosted at: https://pattalkslaw-del.github.io/ai-ensemble-config/privacy.html

## Current Version

**v17.7** (Extension manifest v1.7.7)

### v17.7 Changes
- Fixed Claude assistant message detection (promoted `data-is-streaming` to primary strategy)
- Fixed popup connection status (derives from port connections + tab URLs)
- Fixed input field population (appends with separator instead of replacing)
- Added generation guard to prevent sending while Claude is still streaming

## How the Remote Config Works

The extension fetches `config.json` every 6 hours from GitHub Pages. This file contains only CSS selectors and timing parameters — no user data is ever sent. If the fetch fails, the extension falls back to its bundled `default_config.json`.

## Developer

Nolan Law Firm  
https://nemolegal.com

## License

Proprietary. All rights reserved.
