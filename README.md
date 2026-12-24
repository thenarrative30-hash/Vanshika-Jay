# Vanshika & Jay — Mobile Wedding Invitation

Complete, deploy-ready mobile-first wedding e-invitation featuring a 3D letter envelope opening with an embossed Shri Ganesha wax stamp, custom watercolor illustrations, flowing scroll animations, countdown to Hastmelap (`29 Jan 2027, 12:52 PM`), and Google Maps venue links.

## Folder Structure
- `index.html` — Main production site (fast loading with external `assets/*.jpg`).
- `assets/` — All 6 watercolor background illustrations (`hero.jpg`, `morning-ceremonies.jpg`, `kanya-pithi.jpg`, `raas-garba.jpg`, `hastmelap.jpg`, `countdown-venue.jpg`).
- `vercel.json` — Optional Vercel caching configuration.
- `standalone-single-file.html` — Offline single-file copy with all images embedded inline.

## 1. Add the Song (`ishq-hai.mp3`)
1. Place your licensed MP3 file in the root folder (next to `index.html`) and name it exactly **`ishq-hai.mp3`**.
2. To change where the main lyrics start, open `index.html` and adjust:
   ```js
   const SONG_START_SECONDS = 28;
   ```
3. If `ishq-hai.mp3` is not present, the site automatically plays the built-in slow romantic piano & flute melody without errors.

## 2. Deploy to Vercel (Recommended)
1. Push this folder to a GitHub repository, **or** drag & drop it on [vercel.com/new](https://vercel.com/new) / [app.netlify.com/drop](https://app.netlify.com/drop).
2. Framework Preset: **Other** (pure static site — no build command needed).
3. Publish and share the URL on WhatsApp!

## 3. Quick Customizations
- **Text / Dates / Venues:** Edit `index.html` directly in any code editor (VS Code, Notepad++, etc.).
- **Countdown Target:** Update `2027-01-29T12:52:00+05:30` inside the `<script>` tag.
- **Map Links:** Replace the `https://www.google.com/maps/search/...` URLs with exact venue pin links if desired.
