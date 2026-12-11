# Country Harmony — SEWB Wellbeing & Mental Health Explorer

A location-aware, Pokémon GO-style wellbeing and mental health application grounded in the **Aboriginal and Torres Strait Islander Social and Emotional Wellbeing (SEWB) Model** (Gee et al., 2014). Built with strict zero-storage compliance under the **Australian Privacy Act 1988 (Cth)**, Australian Privacy Principles (APPs 1, 2, 3, 5, 11), and the **10 December 2026 Automated Decision Transparency** rules.

## What This GitHub Repository Does Automatically
1. **Live HTTPS Web App & Installable PWA (GitHub Pages):**
   - Go to **Settings -> Pages -> Source: Deploy from a branch (`main` / `/ (root)`)**.
   - GitHub automatically serves `index.html`, `manifest.json`, and `sw.js` over HTTPS (required by mobile browsers for live GPS and rear AR Camera access).
2. **Automatic Android `.apk` Compiler (GitHub Actions):**
   - Every push to `main` (or manual run in the **Actions** tab) automatically compiles and signs **`app-debug.apk`** via `.github/workflows/build-apk.yml`.
   - Download **`CountryHarmony-APK`** from the completed workflow run and sideload `app-debug.apk` directly onto Android devices.

## Repository Structure
- `index.html` — Complete single-file application (Satellite & Street Map, Virtual Walk, Ephemeral AR Camera overlay, 7-Domain SEWB Wheel, and Town/Bioregion support directories).
- `manifest.json`, `sw.js`, `icon.svg`, `.nojekyll` — PWA installation and GitHub Pages assets.
- `.github/workflows/build-apk.yml` — Automated GitHub Actions workflow that copies root `index.html` into Android assets and builds `app-debug.apk`.
- `app/` & `build.gradle` — Native Android WebView wrapper enforcing `android:allowBackup="false"`, `setDomStorageEnabled(false)`, and `retain = false` ephemeral GPS.