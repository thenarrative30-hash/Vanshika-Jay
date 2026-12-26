# Vanshika & Jay — Mobile Wedding Invitation

Complete, ready-to-deploy mobile-first wedding e-invitation featuring:
- 3D letter envelope opening with an embossed **Shri Ganesha wax stamp**
- **Ishq Hai** (`ishq-hai.mp3`) pre-trimmed to start right at the main lyrics (original upload 0:40–1:55, smooth fade-in/fade-out, Netflix outro removed) — plays automatically when guests tap the Ganesh stamp!
- Cinematic auto-scroll starts 3.2 seconds after opening; guests can pause or resume it independently of the song.
- All 6 custom watercolor illustrations in `assets/`
- All 7 ceremonies properly detailed with day, tithi, dates, timings, meal notes & map links
- Live countdown to **Hastmelap** (`29 January 2027, 12:52 PM`) & venue contacts

## Deploy in 30 Seconds (Vercel / Netlify / GitHub Pages)
1. Unzip this folder.
2. Push to **GitHub** and connect to **Vercel** (Framework Preset: **Other**, no build command), **or** drag & drop the entire folder into [app.netlify.com/drop](https://app.netlify.com/drop).
3. Share your live link on WhatsApp!

## Folder Contents
- `index.html` — Production site (fast loading, uses `assets/*.jpg` and `ishq-hai.mp3`)
- `ishq-hai.mp3` — Trimmed song file (main lyrics, short fade-in/fade-out, native looping with no extended silent tail)
- `assets/` — 6 watercolor background illustrations
- `vercel.json` — Caching config for fast mobile loads
- `standalone-single-file.html` — Offline single-file preview copy with images and the same trimmed song embedded
