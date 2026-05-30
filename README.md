# Arkham Protocol — PWA

**Batman Arkham Daily Schedule — Workout & Rest Day Protocol**

A Progressive Web App (PWA) for managing daily workout and rest day schedules, themed around the Batman Arkham universe.

## Features

- 📱 Installable PWA (works offline)
- 🦇 Arkham-themed dark UI
- 💪 Workout & Rest Day scheduling
- ⚡ Fast, cached static assets

## Deploy to Netlify

### Option 1: Drag & Drop (No GitHub needed)
1. Go to [app.netlify.com](https://app.netlify.com)
2. Drag the project folder onto the **"Deploy manually"** drop zone
3. Done — your site is live instantly

### Option 2: Deploy via GitHub

1. **Create a GitHub repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit — Arkham Protocol PWA"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/arkham-protocol.git
   git push -u origin main
   ```

2. **Connect to Netlify:**
   - Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**
   - Select **GitHub** and authorise Netlify
   - Choose your `arkham-protocol` repository
   - Build settings are auto-detected from `netlify.toml` — no changes needed
   - Click **Deploy site**

3. **Auto-deploys:** Every `git push` to `main` automatically triggers a new deploy.

## Project Structure

```
arkham-protocol/
├── index.html          # App entry point
├── manifest.json       # PWA manifest
├── sw.js               # Service Worker (offline support)
├── netlify.toml        # Netlify configuration
├── .gitignore          # Git ignore rules
├── icons/
│   ├── icon-192.png    # PWA icon (192×192)
│   └── icon-512.png    # PWA icon (512×512)
└── assets/
    ├── index-*.css     # Compiled styles
    └── index-*.js      # Compiled JavaScript
```

## PWA Installation

- **iPhone/Safari:** Tap **Share** → **Add to Home Screen**
- **Android/Chrome:** Tap the install prompt or **⋮ menu** → **Add to Home Screen**
- **Desktop Chrome:** Click the install icon in the address bar

## Netlify Configuration Notes

- `netlify.toml` configures all headers, caching, and SPA redirects automatically
- Hashed asset files (`/assets/*.css`, `/assets/*.js`) are cached for 1 year
- `sw.js` is served with `no-cache` to ensure updates are always picked up
- All routes redirect to `index.html` for client-side routing support
