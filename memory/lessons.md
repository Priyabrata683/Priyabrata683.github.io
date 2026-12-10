# Lessons

<!-- Mistakes worth not repeating: what went wrong, what to do instead. -->

- Playwright's page.evaluate/waitForFunction grant user activation. To test activation or autoplay, read state with raw CDP Runtime.evaluate (userGesture:false). Headless Chromium doesn't enforce the Web Audio autoplay policy, so emulate it in an init script.
- Swiftshader runs this site at ~6 fps and timers clamp dt, so animations take 3-6x longer in tests. Keep at most 2 browser checks running at once.
- The page has html{scroll-behavior:smooth} and a 40px .reveal transition: in browser checks scroll with behavior:'instant', wait ~2 s, and click raw coordinates (page.mouse.click / touchscreen.tap).
- Reading whole big files (e.g. a 2,000-line main.js) burns tokens on every agent → grep for the part you need, then read it with offset/limit.
