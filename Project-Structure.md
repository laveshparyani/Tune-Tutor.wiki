# Project Structure

```
Tune-Tutor/
├── index.html            # Home page
├── blog.html             # Blog page
├── bookdemo.html         # Book a free demo
├── faq.html              # FAQ page
├── login.html            # Login page (illustrative)
├── navbar.html           # Shared navbar markup (injected via fetch)
├── navbar.css            # Navbar styles
├── navbar.js             # Navbar behavior
├── footer.html           # Shared footer markup (injected via fetch)
├── footer.css            # Footer styles
├── home.css              # Home page styles
├── home.js               # Home page behavior + navbar/footer injection
├── src/
│   └── styles/
│       └── tailwind.css  # Tailwind entry (@tailwind base/components/utilities)
├── dist/
│   ├── tailwind.css      # Built stylesheet
│   └── bundle.js         # Bundled script
├── tailwind.config.js    # Tailwind theme and content configuration
├── postcss.config.js     # PostCSS pipeline (tailwind + autoprefixer)
├── package.json          # Scripts and dev dependencies
└── *.png / *.jpg         # Images (logos, icons, instruments, people)
```

## How shared partials work

`home.js` (and the page scripts) fetch `navbar.html` and `footer.html` and inject
them into placeholder elements:

```js
fetch('navbar.html')
  .then(res => res.text())
  .then(html => { document.getElementById('navbar-placeholder').innerHTML = html; });
```

This keeps the navigation and footer in a single place across every page. It also
means the site must be served over HTTP (see [Getting Started](Getting-Started)).

## Styling approach

- Page-specific layout lives in dedicated CSS files (`home.css`, `navbar.css`, `footer.css`).
- Tailwind provides utility classes and design tokens (custom `primary` palette,
  `Inter` font family, and `gradient` / `fadeIn` animations) defined in
  `tailwind.config.js`.
