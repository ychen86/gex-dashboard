# GEX Pro Dashboard — PWA Deployment Guide

Deploy your dashboard as an installable app on iPhone and Android via GitHub Pages (free).

## What's in this package

| File | Purpose |
|------|---------|
| `GEX_dashboard_fixed.html` | The main app — desktop layout + mobile-responsive with tab navigation |
| `manifest.json` | Tells phones this is an installable app |
| `service-worker.js` | Enables offline support (caches app shell) |
| `icon-192.png` | Home screen icon (smaller devices) |
| `icon-512.png` | Home screen icon (larger devices / splash screen) |

---

## Part 1 — Deploy to GitHub Pages (5 minutes)

### Step 1: Create a GitHub account
If you don't have one: [github.com](https://github.com) → Sign up. Free.

### Step 2: Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Repository name: `gex-dashboard` (or whatever you like)
3. Set to **Public** (required for free GitHub Pages)
4. Check **Add a README file**
5. Click **Create repository**

### Step 3: Upload all 5 files
1. On the repo page, click **Add file** → **Upload files**
2. Drag and drop ALL 5 files from this package:
   - `GEX_dashboard_fixed.html`
   - `manifest.json`
   - `service-worker.js`
   - `icon-192.png`
   - `icon-512.png`
3. Scroll down → **Commit changes**

### Step 4: Enable GitHub Pages
1. In your repo, click **Settings** (top right of repo page)
2. In the left sidebar, click **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main**, Folder: **/ (root)**
5. Click **Save**
6. Wait ~1 minute. GitHub shows a green box with your URL:
   `https://YOUR-USERNAME.github.io/gex-dashboard/GEX_dashboard_fixed.html`

That URL is your live app. Open it in any browser to test.

---

## Part 2 — Install on iPhone (Safari)

1. Open the URL in **Safari** (not Chrome — iOS requires Safari for PWA install)
2. Tap the **Share** button (square with up-arrow at the bottom)
3. Scroll down in the menu, tap **Add to Home Screen**
4. Confirm the name "GEX Pro" → tap **Add**
5. Your home screen now has the GEX Pro icon — tap to launch fullscreen, no Safari UI

---

## Part 3 — Install on Android (Chrome)

1. Open the URL in **Chrome**
2. Chrome shows an "Install app?" banner at the bottom — tap **Install**
   - If no banner: tap the **⋮** menu (top right) → **Install app** or **Add to Home Screen**
3. Confirm — icon appears in your app drawer
4. Tap to launch fullscreen

---

## Updating the app later

Whenever you want to change anything in the dashboard:
1. Edit the file on your computer (or directly on GitHub)
2. Upload the new version to the same repo (or use GitHub's web editor)
3. Wait ~1 minute, then in your installed app: pull-to-refresh, or close and reopen
4. The service worker will fetch the new version

To **force a refresh** after an update:
- iOS: Long-press the app icon → Delete → reinstall via Safari
- Android: Settings → Apps → GEX Pro → Storage → Clear cache → reopen

To **bump the cache version** in `service-worker.js`, change `'gex-pro-v1'` to `'gex-pro-v2'` etc. Users' next visit auto-refreshes everything.

---

## Troubleshooting

**"Add to Home Screen" doesn't show the GEX icon — shows a generic screenshot instead**
The icon files didn't upload to GitHub. Verify both `icon-192.png` and `icon-512.png` are in your repo's root folder.

**The app loads but shows "Service worker registration failed"**
GitHub Pages takes 1–2 minutes to activate after first setup. Wait, then refresh.

**Chrome doesn't show "Install app" option**
Chrome requires the site to be served over HTTPS — GitHub Pages does this automatically, but only after the green checkmark appears in Settings → Pages.

**iPhone shows the wrong icon on home screen**
Clear Safari cache: Settings → Safari → Clear History and Website Data. Then revisit the URL and re-add to home screen.

**Mobile tabs not appearing on phone**
Make sure you're loading the latest `GEX_dashboard_fixed.html` (the one with mobile-responsive CSS). The desktop view never shows tabs.

---

## Local testing (before deployment)

To test on your computer before pushing to GitHub:
```bash
# Mac/Linux
python3 -m http.server 8000

# Windows
python -m http.server 8000
```
Open `http://localhost:8000/GEX_dashboard_fixed.html` — service worker and PWA features will work locally.

**Important**: PWAs require HTTPS or localhost. You can't install from `file://`.

---

## What works offline vs online

**Works offline** (after first load):
- Opening the app
- The UI / layout / charts
- Switching between mobile tabs

**Requires internet**:
- Fetching live GEX data from FlashAlpha API
- Loading new fonts/scripts on first visit

The app shell is cached; data is always live.
