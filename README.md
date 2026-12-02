# Product Grid Landing

A product landing page built entirely with CSS Grid, with no framework and no build step. The mosaic rearranges itself across three breakpoints with named grid areas, and every link opens an accessible detail dialog.

**Live demo:** https://malakmo7amed309.github.io/css-grid-landing/

![Screenshot](docs/screenshot.png)

## Features

- Sticky header with section jump links and a light/dark toggle (saved in `localStorage`)
- Every Learn more / Download link opens an accessible detail dialog (demo text)
- Keyboard focus styles, skip link, reduced-motion support
- Asymmetric mosaic layout with `grid-template-areas`
- Three breakpoints: mobile-first stacked, 2-column tablet, 4-column desktop
- CSS custom properties for the color palette
- Google Fonts (Montserrat, Open Sans, Arvo)

## Tech stack

- HTML5
- Vanilla JavaScript (dialog, theme)
- CSS3 (Grid, custom properties, media queries)

## Run locally

Open `index.html` in a browser. No build step.
