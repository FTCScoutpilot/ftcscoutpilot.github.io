# Cyber Mustangs Scouting — deploy

Static files. No build step, no backend. Works offline after the first load.

## GitHub Pages
1. New repo (e.g. `scouting`), put these files at the root.
2. Settings → Pages → Source: "Deploy from a branch" → `main` / `(root)`.
3. Site appears at `https://<user>.github.io/scouting/`.

## Vercel
1. `vercel.com/new` → import the repo, or drag this folder onto the page.
2. Framework preset: **Other**. No build command, output directory = root.

Either way the URL must be **https** — the service worker (and therefore offline
mode) will not run over plain http, and not from a `file://` copy.

## At the event
- Each scout opens the URL **once while online**, then taps "Add to Home Screen"
  (iOS: Share → Add to Home Screen; Android: menu → Install app).
- After that it opens with no signal at all.
- Data is per device. Merge at the end: each scout exports a .json from
  Save / Load, and one device imports them all (import merges by team number).

## Shipping a new version
1. Edit `index.html`.
2. Bump `CACHE` in `sw.js` (`cms-scout-v1` → `v2`).
3. Deploy.

Devices pick it up on next launch and show a "newer version is ready" bar —
they keep running the old version until they tap Reload, so nobody gets a
new build mid-match. **Don't deploy during an event.**
