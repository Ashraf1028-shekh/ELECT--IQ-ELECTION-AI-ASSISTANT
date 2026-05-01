# ElectIQ — Election Process Guide

A fully interactive, non-partisan election education app built with vanilla HTML, CSS, and JavaScript. No frameworks, no build tools — just open `index.html` in a browser.

---

## Features

| Section | Description |
|---|---|
| **Overview** | Hero landing with stats and quick navigation |
| **Timeline** | 9-step interactive election timeline with phase filters |
| **Key Concepts** | 8 expandable concept cards (electoral college, gerrymandering, etc.) |
| **Voting Systems** | 4 systems compared with pros/cons (FPTP, PR, RCV, MMP) |
| **FAQ** | 10 accordion Q&A covering common voter questions |
| **Ask AI** | Claude-powered chat assistant for any election question |

---

## Folder Structure

```
election-assistant/
├── index.html              # Main entry point
├── README.md               # This file
│
├── css/
│   ├── reset.css           # Browser reset
│   ├── variables.css       # Design tokens (colors, fonts, spacing)
│   ├── layout.css          # Sidebar, main content, responsive
│   ├── components.css      # Hero, cards, buttons, stats, FAQ, systems
│   ├── timeline.css        # Timeline-specific styles
│   ├── chat.css            # Chat interface styles
│   └── animations.css      # Keyframes and transitions
│
├── js/
│   ├── app.js              # Core: tab switching, sidebar toggle
│   ├── timeline.js         # Timeline renderer + phase filter
│   ├── concepts.js         # Concept cards renderer
│   ├── systems.js          # Voting systems renderer
│   ├── faq.js              # FAQ accordion renderer
│   ├── chat.js             # AI chat module (Claude API)
│   └── init.js             # Bootstrap — calls all render functions
│
└── data/
    ├── timeline.js         # 9 election stage objects
    ├── concepts.js         # 8 key concept objects
    ├── systems.js          # 4 voting system objects
    └── faq.js              # 10 FAQ question/answer pairs
```

---

## Running Locally

No server required for most features. Simply:

```bash
# Option 1: Open directly
open index.html

# Option 2: Use a simple local server (recommended for API calls)
npx serve .
# or
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.

---

## AI Chat Setup

The AI assistant uses the **Anthropic Claude API**. By default it works when opened via claude.ai (API key is injected automatically).

To use standalone, add your API key:

1. Open `js/chat.js`
2. In the `fetch` call, add to headers:
   ```js
   'x-api-key': 'YOUR_API_KEY_HERE',
   'anthropic-version': '2023-06-01',
   'anthropic-dangerous-direct-browser-access': 'true'
   ```

> **Important**: Never commit API keys to public repositories. Use environment variables or a backend proxy for production deployments.

---

## Customisation

- **Add timeline steps**: Edit `data/timeline.js` — add a new object following the existing schema.
- **Add concepts**: Edit `data/concepts.js`.
- **Change colours**: All design tokens live in `css/variables.css`.
- **Change fonts**: Update the Google Fonts link in `index.html` and `--font-display` / `--font-body` in `variables.css`.

---

## Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Custom properties, Grid, Flexbox, animations
- **Vanilla JavaScript** — No frameworks or build tools
- **Google Fonts** — DM Serif Display + DM Sans
- **Anthropic Claude API** — AI chat assistant

---

*Built for civic education. Free, open, and non-partisan.*
