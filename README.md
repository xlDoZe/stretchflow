# StretchFlow — Offline Stretching App

**Live App (installable PWA):** **[https://xldoze.github.io/stretchflow/](https://xldoze.github.io/stretchflow/)**

**StretchFlow** is a 100% offline stretching workout generator and guided hold timer built as a lightweight Progressive Web App (PWA). Zero external fonts, zero trackers, zero accounts—everything runs and stays locally on your device.

---

## Install on Your Phone (100% Offline)

### Android (Chrome — Google Pixel, Samsung, etc.)
1. Open **[https://xldoze.github.io/stretchflow/](https://xldoze.github.io/stretchflow/)** **once** in **Chrome**.
2. Tap the **⋮ menu** → **Add to Home screen** → **Install**.
3. After the first load, the service worker caches the entire app on your phone—it opens full-screen like a native app and works completely offline, even in airplane mode.

### iPhone / iPad (Safari)
1. Open **[https://xldoze.github.io/stretchflow/](https://xldoze.github.io/stretchflow/)** in **Safari**.
2. Tap the **Share** icon → **Add to Home Screen**.

### Desktop or Single-File Offline Download (Zero Hosting)
- Download **`index.html`** directly from this repository and open it in any mobile or desktop browser. It contains the full app, all 59 stretches, and all 59 pose pictograms in one standalone file.
- *(Note: When opening a local file directly, browsers tie storage to that exact file path. Back up occasionally via **Settings → Export JSON**.)*

---

## Features

- **59 bilingual (English / German) stretches** across Core & Stability, Neck & Shoulders, Chest & Arms, Back & Spine, Hips & Glutes, Hamstrings & Quads, and Calves & Ankles (switchable between `EN + DE`, `Deutsch`, and `English`).
- **59 custom offline SVG pose pictograms** shown in the workout preview, library, and live player (plus category fallback icons for custom stretches).
- **Priority / Favorites (`★`) weighting & filter**: Starred stretches appear about twice as often as unstarred ones (toggleable), plus a dedicated **★ Priority Only** focus filter.
- **Smart random workout generator** (default 20 stretches, adjustable) with optional body-area balancing and avoiding repeats from your last 2 workouts.
- **One-tap Swap** on any previewed stretch to replace it without reshuffling the whole routine.
- **Guided hold timer** with drift-free countdown ring, left/right side switching, `+15s` extend button, audio chimes, offline voice cues, gentle vibration, and screen Wake Lock.
- **Built-in Library & Bulk Paste** to add, edit, enable/disable, or import stretches from notes apps (e.g., Google Keep) and back everything up as JSON.
- **100% Private Local Storage**: Your workout history, streaks, settings, and custom stretches never leave your device (`localStorage`).

---

## Importing Your Own Stretches (Bulk Paste)

1. Copy a list of stretches from your notes app (e.g., Google Keep).
2. Open StretchFlow → **Library** tab → **Bulk Paste**.
3. Supported formats (bullets and numbers are stripped automatically):
   - `Pigeon Pose - 45s (both sides)`
   - `Hamstring Stretch: 60s`
   - `Child's Pose (45 sec)`
   - `Cat-Cow` *(defaults to 30s, single hold; body area is guessed from the name)*
   - Structured pipe format: `Name | 45 | both | Hips & Glutes | Instructions`
4. Preview the parsed stretches, then choose **Add to Library** or **Replace Library**.
5. *(Tip)* Visit **Settings → Export JSON** occasionally to keep a backup of your library and workout history.

---

## Self-Hosting

The app is static HTML/CSS/JS with zero build step. To host your own copy, upload `index.html`, `manifest.webmanifest`, `sw.js`, `icon.svg`, `icon-192.png`, and `icon-512.png` to **GitHub Pages**, **Netlify Drop**, or any static web host.
