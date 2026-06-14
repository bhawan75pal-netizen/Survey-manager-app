# SurveyPro — Field Operations Manager (PWA)

This folder is a ready-to-host **Progressive Web App (PWA)** built from your
Stitch design. It has 4 connected screens with a working bottom nav bar:

- `index.html`    — Home / Business Dashboard
- `projects.html` — Projects
- `finance.html`  — Finance
- `team.html`     — Team / Attendance

Plus PWA setup files:
- `manifest.json`      — app name, colors, icons (lets the browser install it)
- `service-worker.js`  — basic offline caching of the app shell
- `icons/`              — app icon (192px and 512px)

## 1. Put it online

Phones can only "install" a web app from a real URL (not from a folder on
your computer). The easiest free option for a beginner is **GitHub Pages**:

1. Create a free account at https://github.com (if you don't have one).
2. Click **New repository**. Give it any name, e.g. `surveypro-app`.
   Make it **Public**, and don't add a README (you already have one).
3. On the new repo page, click **Add file → Upload files**.
4. Drag in *every file and folder from this project* (including the
   `icons` folder) and click **Commit changes**.
5. Go to **Settings → Pages**. Under "Build and deployment", set
   **Source: Deploy from a branch**, branch **main**, folder **/ (root)**,
   then **Save**.
6. Wait about a minute, then refresh — GitHub will show you a URL like:
   `https://yourusername.github.io/surveypro-app/`

That URL is your live app.

## 2. Install it on your phone

**Android (Chrome):**
1. Open the GitHub Pages URL above in Chrome.
2. Tap the **⋮** menu → **Add to Home screen** (Chrome may also pop up an
   "Install app" banner automatically).
3. Confirm — an app icon appears on your home screen.

**iPhone (Safari):**
1. Open the URL in Safari (must be Safari, not Chrome, for this to work).
2. Tap the **Share** icon (square with an arrow) → **Add to Home Screen**.
3. Confirm — an app icon appears on your home screen.

Open it from that icon and it runs full-screen, with no browser bar —
just like a normal app.

## Notes

- This app loads its styling (Tailwind CSS) and fonts from the internet,
  so the first open needs a connection. After that, the service worker
  caches the 4 pages so basic navigation still works offline.
- Your Stitch export also included dark-mode versions of every screen
  (in the original zip). If you'd like a light/dark toggle added to this
  app, that's a follow-up enhancement — just ask.
