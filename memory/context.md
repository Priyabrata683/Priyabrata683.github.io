# Context: portfolio site

- Personal portfolio for Priyabrata Parida, served by GitHub Pages from the default branch (`.nojekyll` is set). No build step.
- `index.html` is the page; it loads three.js through an import map and `js/main.js` as a module.
- `js/main.js` (~2000 lines) builds every 3D model in code (no external models): an ignition gate / ECU boot screen, engine sound, turbo, clickable models, a drivable kart and 10 hidden secrets. It sets `window.__ppAlive`; a fallback in `index.html` removes the loader after 10 s if the script never ran.
- Styles: `css/style.css` (and Tailwind classes). Images: `img/portrait.jpg`, `img/portrait-depth.png`.
- `README.md` currently holds an older HTML version of the page, not documentation.
- Respect `prefers-reduced-motion` (`reduceMotion` in main.js) in any new animation.
- Project check: `node --check js/main.js` for syntax; for behaviour, serve the folder (`python3 -m http.server`) and open it in Chromium with Playwright, read console errors, take a screenshot.
- Behaviour tests route the three.js CDN URL (three@0.160.0) to a local copy from npm (`npm pack three@0.160.0`) and abort other external requests (fonts, Font Awesome). The site has 11 secrets (main.js's header comment still says 10).
