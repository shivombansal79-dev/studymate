StudyMate 4.0 — Android-installable PWA

Files:
- index.html: your StudyMate app
- manifest.webmanifest: install/app identity settings
- sw.js: offline cache service worker
- icons/: app icons

IMPORTANT:
A PWA must be served from an HTTPS website (or localhost) for Android/Chrome installation.
Opening index.html directly from a file manager will not enable installation.

To install on Android:
1. Publish the contents of this folder to a static HTTPS host (for example, GitHub Pages or Netlify).
2. Open the published website in Chrome.
3. Tap Chrome's ⋮ menu.
4. Choose "Install app" or "Add to Home screen", then confirm.

Your StudyMate data is stored in that browser's local storage. Export a backup from Settings before clearing browser data or changing browsers/devices.
