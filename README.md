# Tribute Page — Dr. Norman Borlaug

A tribute page honouring Dr. Norman Borlaug, the agronomist credited with saving over a billion lives through his work on high-yield, disease-resistant wheat. Built with pure HTML and CSS - dark theme, glowing animations, no JavaScript.

---

## What it does

Presents a biographical timeline of Dr. Borlaug's life from 1914 to his later years, alongside a portrait image and a quote from the Indian Prime Minister. The page links out to his Wikipedia entry for further reading.

---

## Demo

![Tribute page screenshot](screenshot.png)

> **To run locally:** open `index.html` directly in any browser. No server needed.

---

## Stack

| Layer | Tech |
|---|---|
| Structure | HTML5 - semantic `main`, `section`, `figure`, `figcaption`, `footer` |
| Styling | CSS3 - custom properties, keyframe animations, `::before` pseudo-elements |
| Fonts | Segoe UI / system font stack |

No npm. No JavaScript. No dependencies.

---

## Getting started

```bash
# Clone the repo
git clone https://github.com/dmtr-g/tribute-page.git
cd tribute-page

# Open in browser (pick your OS)
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

Or just double-click `index.html` in your file explorer.

---

## Features

- **Dark theme** - deep black background (`#0d0d0d`) with dark orange accent (`#ff8c00`) for headings and highlights
- **Glowing subtitle** - repeating `glow` keyframe animation on the subtitle and list bullet points
- **Pulsing image** - subtle `scale` pulse animation on the portrait image via CSS `@keyframes`
- **Page fade-in** - the entire body fades in on load using a CSS `fadeIn` animation
- **Custom bullet points** - `::before` pseudo-elements on list items styled and animated to match the accent colour
- **Hover glow on links** - `text-shadow` glow effect on anchor hover and focus states, no JS needed
- **Responsive** - `max-width` container with fluid image (`max-width: 100%`) works on any screen size

---

## Project structure

```
tribute-page/
├── index.html    # All markup - title, image, timeline, quote, footer
├── styles.css    # All styling - variables, animations, layout
└── README.md
```

---

## What I learned / Why I built this

This was the freeCodeCamp Responsive Web Design tribute page project. I used it to practise CSS animations and theming with custom properties.

Key things practised:

- CSS custom properties (`--accent-color`, `--bg-color`) for a consistent dark theme across all elements
- Layered `@keyframes` animations - `fadeIn` on the body, `glow` on text elements, `pulse` on the image - all running independently without interfering
- `::before` pseudo-elements to create styled, animated bullet points without touching the HTML
- `text-shadow` for glow effects on both static elements and `:hover`/`:focus` states
- `figcaption` for accessible image captioning
- Responsive image sizing with `max-width: 100%` and `height: auto`

---

## Author

**Dumitru Gafincu** - [github.com/dmtr-g](https://github.com/dmtr-g) - 115009621+dmtr-g@users.noreply.github.com

---

*Built as part of the freeCodeCamp Responsive Web Design curriculum.*
