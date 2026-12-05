# cv

Dan Nater's résumé as a single web page, published with GitHub Pages at [cv.salmon.net](https://cv.salmon.net).

## What's here

- `index.html`: the whole résumé. Styles and the small theme script are inside the file, so there is nothing to build or install.
- `CNAME`: the custom domain for GitHub Pages.

## Features

- A small toolbar above the page with Print, Light mode and Dark mode buttons. The page starts in the system's color setting and remembers the visitor's choice after that.
- A single-column layout on narrow screens (under 720px).
- Print styles for US Letter: the Print button, or the browser's "Print" or "Save as PDF", produces a clean light-colored copy without the toolbar, even when the page is in dark mode.

## Editing

Open `index.html` in a browser to preview it. Each job is an `<article class="role">` block (or `class="early"` for the shorter earlier entries). Copy an existing block to add a new one. Colors and fonts are set as CSS variables at the top of the `<style>` block.

## Publishing

Push to `main`. GitHub Pages serves `index.html` from the repository root.
