# Maksym Holtsev – Portfolio

A small personal portfolio website built with plain HTML, CSS and JavaScript (no frameworks or build step). It introduces me, lists my projects, and shows how to contact me. It was created for the CSCE A490 web development course at the University of Alaska Anchorage.

## Site structure

```
.
├── index.html      Home: introduction and project cards
├── about.html      About: background, skills, interests
├── contact.html    Contact: email, GitHub, LinkedIn, location
├── css/
│   └── style.css   Shared stylesheet for all pages (light/dark colors, layout)
├── js/
│   └── main.js     Theme toggle and current-page highlight in the navigation
└── assets/
    ├── favicon.svg     Site icon ("MH" monogram)
    └── headshot.webp   Headshot on the home page
```

Every page shares the same header navigation, footer and stylesheet.

## How to open it

`js/main.js` is loaded as a JavaScript module, and browsers block modules on pages opened straight from disk (`file://`). Serve the folder with any static web server instead, for example:

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>. Other options: `npx serve .`, or the **Live Server** extension in VS Code.

Without a server the pages still display, but the theme toggle and navigation highlight will not work.

## Features

- **Light and dark theme**: a toggle button in the header switches themes. The choice is saved in `localStorage` and carries across pages. First-time visitors get their operating system's preference. A small inline script in each page's `<head>` applies the saved theme before the page is drawn, so there is no flash of the wrong theme.
- **Current page in the navigation**: the link for the page you are on is underlined and marked with `aria-current="page"` for screen readers.
- **Projects**: cards for Card Codex, Evil Dungeon Game and Pomodoro App, each linking to its GitHub repository, plus a [live demo](https://pomodoro-app-holtsev.netlify.app/) of the Pomodoro App.
- **Responsive layout**: flexbox and CSS grid adapt the pages from 320 px phones to wide desktop screens. Project cards reflow into as many columns as fit, and the contact table scrolls horizontally instead of overflowing.
- **Accessibility**: semantic landmarks (`header`, `nav`, `main`, `footer`), one `h1` per page, alt text on the image, a captioned contact table, visible keyboard focus, and a link text that names each project.

## Testing

Checked in a Chromium-based browser:

- Widths of 320 px, 640 px (equivalent to 200% zoom on a 1280 px screen) and 1440 px, with no horizontal scrolling on any page
- Keyboard-only navigation: Tab reaches every link and the theme button, Enter activates them, and focus is visible
- No errors from the site's own code in the browser console

## Known limitations

- The theme toggle and navigation highlight need JavaScript and must be served over HTTP (see "How to open it").
- The header, navigation and footer are copied into each HTML file, so a change to them has to be made in all three pages.
- Only the Pomodoro App has a live demo; the other projects link to their GitHub repositories.
- There is no contact form; visitors reach me through the links on the Contact page.
- Only tested in a Chromium-based browser.

## Sources and credits

- **Headshot** (`assets/headshot.webp`): generated with Google Gemini.
- **Fonts**: the system font stack of the visitor's device. No web fonts are loaded.
- **AI assistance**: Claude (Anthropic) was used to review the site, provide suggestions for css styling, and help write and style this README.
