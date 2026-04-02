# GlucoTrack — Omar's Health Dashboard

A Progressive Web App (PWA) for tracking glucose, insulin, and steps.

## Files
- `index.html` — the entire app
- `manifest.json` — PWA config (makes it installable on phones)
- `sw.js` — service worker (enables offline use)

## Deploy to Vercel (5 minutes)

### Step 1 — Get the files onto your computer
Download the zip from Claude and unzip it somewhere easy to find (e.g. your Desktop).

### Step 2 — Create a GitHub repository
1. Go to github.com and sign in
2. Click the **+** button (top right) → **New repository**
3. Name it `glucotrack`, leave everything else as default
4. Click **Create repository**
5. On the next screen, click **uploading an existing file**
6. Drag all 3 files (`index.html`, `manifest.json`, `sw.js`) into the upload area
7. Click **Commit changes**

### Step 3 — Deploy on Vercel
1. Go to vercel.com and sign in
2. Click **Add New → Project**
3. Find your `glucotrack` repo and click **Import**
4. Leave all settings as default and click **Deploy**
5. Wait ~30 seconds — Vercel gives you a URL like `glucotrack.vercel.app`

### Step 4 — Install on your iPhone
1. Open Safari on your iPhone
2. Go to your Vercel URL
3. Tap the **Share** button (box with arrow) → **Add to Home Screen**
4. Tap **Add** — GlucoTrack is now on your home screen!

## Adding your Anthropic API key (for screenshot reading)
1. Go to console.anthropic.com
2. Sign up / sign in
3. Go to API Keys → Create new key
4. Copy the key (starts with `sk-ant-`)
5. Open GlucoTrack → Settings → paste the key → Save

## Updating with new data
- Open GlucoTrack → Upload tab
- Take a screenshot of LibreLink's summary screen or Samsung Health steps
- Tap the upload zone and select your screenshot
- Claude reads the numbers automatically and updates your dashboard

## Privacy
All your health data stays on your device. Nothing is sent to any server except screenshots sent to the Anthropic API for reading (which are not stored).
