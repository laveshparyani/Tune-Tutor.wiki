# Getting Started

## Prerequisites

- [Node.js](https://nodejs.org/) v16 or newer
- npm (bundled with Node.js)

## Install and build

```bash
# 1. Clone the repository
git clone https://github.com/laveshparyani/Tune-Tutor.git
cd Tune-Tutor

# 2. Install dev dependencies (Tailwind, PostCSS, Autoprefixer)
npm install

# 3. Build the Tailwind stylesheet
npm run build

# Or rebuild automatically while editing
npm run watch
```

## Run the site

The shared navbar and footer are loaded at runtime with `fetch()`, so the pages
must be served over HTTP. Opening `index.html` directly with a `file://` URL will
not load those shared partials.

Use any static server, for example:

```bash
npx serve .
```

Then open the printed local URL (for example `http://localhost:3000`).

## Build scripts

| Script | What it does |
| --- | --- |
| `npm run build` | Compiles `src/styles/tailwind.css` to `dist/tailwind.css` (minified) |
| `npm run watch` | Rebuilds the stylesheet on every change |

## Deployment

The site is deployed with **GitHub Pages** from the `main` branch (root folder)
at https://laveshparyani.github.io/Tune-Tutor/. Pushing to `main` publishes the
latest version automatically.
