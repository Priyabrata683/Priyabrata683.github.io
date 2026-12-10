# Decisions

<!-- Append newest last: date, decision, why. -->

- 2026-12-08: Bug sweep fixed: the CDN-failure fallback now reveals the cards; keyboard "Skip intro" works; phone audio resumes when the finger lifts; the ignition gate scrolls on short (landscape) screens; drive mode has a 1.5 s grace before auto-park. Left to the user: Space as turbo on focused controls, reduced-motion turbo/warp, phone drive/hero overlaps, section centres only measured on resize, touch drag on the thesis model, self-hosting three.js, stale "10 secrets" comment (there are 11).
- 2026-12-10: Added Sculta (sculta-3d@0.4.6, pinned) as a project MCP server for 3D prototyping only. The site keeps building every model in three.js code: no .glb/.stl assets, no Sculta code in the page; output goes to .sculta/ (git-ignored). Why: the owner chose "tool only"; the package is 3 days old, GPL-3.0, and npm 0.4.6 lacks the repo's later --root write limit.
