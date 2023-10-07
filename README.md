# Prompt Hero — Workshop DIY

A kid-friendly interactive web application that teaches young learners how to write effective GPT/AI prompts, with hands-on hardware coding labs for micro:bit and ESP32.

## Overview

Prompt Hero is a single-file web app designed for boys ages 7–14+. It teaches prompt engineering through progressive lessons, interactive labs, and practical tools — all themed around real hardware projects.

## Features

### Three Skill Levels
- **Newbie (Ages 7–9):** Basics of talking to AI — being specific, giving context, choosing formats
- **Explorer (Ages 10–12):** Roles, examples, chaining, constraints, and code prompting
- **Advanced (Ages 13+):** System prompts, few-shot mastery, debugging, project chaining, security

### Five Sections

| Section | Description |
|---------|-------------|
| **Home** | Level selector, feature overview, getting started |
| **Learn** | 15 progressive lessons with explanations, good/bad examples, try-it boxes, and quizzes |
| **Labs** | Guided hardware labs for micro:bit (MicroPython) and ESP32 (Arduino C++) with hint systems |
| **Tools** | Prompt Builder (step-by-step generator) and Prompt Rater (paste & score with tips) |
| **Library** | 9+ ready-made prompt templates across categories: School, Code, Creative, Science, micro:bit, ESP32, Fun |

### Multi-Language Support
- **English** (EN)
- **French** (FR)
- **Arabic** (AR) with full RTL layout

### Themes
Six visual themes — switch any time:
- Default (dark green/blue)
- Midnight (indigo/gold)
- Sunrise (warm light)
- Synthwave (purple/pink)
- Paper (light neutral)
- Arctic (ice blue)

### Hardware Labs

#### micro:bit Labs
| Level | Labs |
|-------|------|
| Newbie | Smiley Face, Display Name, Button → Emoji |
| Explorer | Temperature Display |
| Advanced | Radio Messenger |

#### ESP32 Labs
| Level | Labs |
|-------|------|
| Newbie | Blink LED, Serial Hello |
| Explorer | WiFi Connect & IP |
| Advanced | Web Dashboard with Charts |

Each lab includes:
1. Mission briefing
2. Try-it-yourself textarea
3. Progressive hint system
4. Bad prompt example (what NOT to do)
5. Strong prompt example (revealed on demand)
6. Pro tip explaining WHY it works
7. Copy buttons for prompts

## Installation

No installation required. This is a single HTML file.

### Option 1: Open Directly
```
Open index.html in any modern web browser
```

### Option 2: Serve Locally
```bash
# Python 3
python -m http.server 8000

# Node.js
npx serve .
```

Then open `http://localhost:8000` in your browser.

## File Structure

```
prompt-hero/
├── index.html      # Complete application (HTML + CSS + JS)
├── icon-512.png    # Workshop DIY logo
└── README.md       # This file
```

## Technical Details

- **Single file:** Everything in one HTML file — no build step, no dependencies
- **Pure vanilla:** HTML5, CSS3, JavaScript ES6+ — no frameworks
- **Responsive:** Works on desktop, tablet, and mobile
- **RTL support:** Full Arabic RTL layout with `dir="rtl"` and CSS logical properties
- **Themes:** CSS custom properties (`--bg`, `--accent`, etc.) swapped via `data-theme` attribute
- **Keyboard shortcuts:** Arrow keys to navigate lessons, Escape to close modals
- **No external API calls:** Everything runs locally in the browser
- **No cookies / no storage:** Stateless — all progress resets on refresh

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 14+
- Edge 80+

## Customization

### Adding Lessons
Add entries to the `lessons` object in the `<script>` section. Each lesson needs: `module`, `level`, `title`, `desc`, `explain`, `bad`, `good`, and `quiz` fields in each language.

### Adding Labs
Add entries to the `labs` array. Each lab needs: `id`, `platform`, `level`, `icon`, and localized `title`, `desc`, `badPrompt`, `goodPrompt`, `hints`, `proTip`.

### Adding Library Prompts
Add entries to the `promptLibrary` array with `cat`, `icon`, and localized `title` and `prompt`.

### Adding Themes
Add a new `[data-theme="name"]` CSS block with overridden custom properties.

### Adding Languages
1. Add a new key to the `i18n` object
2. Add translations for all lessons in the `lessons` object
3. Add translations for all labs and library items
4. Add the language option to the `<select id="lang-select">`

## Credits

- **Brand:** Workshop DIY
- **Design system:** Based on Workshop DIY component library
- **Fonts:** System UI, Fira Code, Noto Kufi Arabic, Amiri

## License

Workshop DIY — All rights reserved.
