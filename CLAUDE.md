# Monster Protocol: standalone app

This folder turns the Monster Protocol page (originally a Claude artifact) into an app that runs on its own. The owner uses a Pixel running **GrapheneOS** with the **Vanadium** browser. It must look and behave exactly like the artifact.

## What's here

| Path | What it is |
| --- | --- |
| `app/index.html` | The complete app: HTML, CSS and JS in one file. Already converted from the artifact (see below). |
| `app/manifest.webmanifest` | Web app manifest: makes it installable, full screen, with its own icon. |
| `app/sw.js` | Service worker: offline cache. Network-first for the page, cache-first for fonts and icons. |
| `app/fonts/` | Chakra Petch (500, 600, 700) and Inter (400–700), latin subsets, self-hosted. |
| `app/icons/` | 192 and 512 px icons plus a 512 px maskable icon. |
| `.github/workflows/pages.yml` | Deploys the `app/` folder to GitHub Pages on every push to `main`. |
| `reference-claude-artifact.html` | The original artifact, for comparison only. Contains personal notes: **never commit it** (it's in `.gitignore`). |

### Already done in the conversion (don't redo)

- Google Fonts replaced with the bundled `app/fonts` files (`@font-face` at the top of the main `<style>`).
- Claude account sync (`window.claude.use("db")`) removed. Progress lives in `localStorage` under the key `monster-protocol-v1`, and the app asks for persistent storage.
- Claude voice (`window.claude.use("tts")`) removed. The coach voice uses the browser's Web Speech API (`speechSynthesis`), which needs a system text-to-speech engine on the phone (see the README).
- `APP=true` shows the "Download backup file" button in System > Backup. Copy/paste backup and import work as before.
- Manifest, icons, theme color and service worker registration added.
- A few personal details were made generic for a public repo.

## Your job

### 1. Publish it (required)

1. Create a GitHub repository named `monster-protocol` under the owner's account (ask which account if unsure). Public is needed for free GitHub Pages; the app contains no personal data, because progress stays on the phone.
2. Commit everything in this folder except what `.gitignore` excludes, to `main`.
3. Enable Pages with **Source: GitHub Actions** (repo Settings > Pages, or `gh api -X POST repos/{owner}/monster-protocol/pages -f build_type=workflow`).
4. Wait for the "Deploy Monster Protocol to GitHub Pages" workflow to finish and give the owner the URL, normally `https://<user>.github.io/monster-protocol/`.

### 2. Verify before handing over (required)

- Serve locally: `cd app && python3 -m http.server 8765`, then open `http://localhost:8765/`.
- Playwright smoke test at a 412 × 900 viewport:
  - no console or page errors;
  - `document.fonts.check('700 20px "Chakra Petch"')` is true;
  - after one load, `navigator.serviceWorker.controller` is set; the page still loads and works with the network offline;
  - tap Tue, Clear quest; open a timer and check that it counts and labels phases;
  - System tab > Copy progress, clear storage, paste and Import (tap twice): the cleared session comes back.
- Compare screenshots with `reference-claude-artifact.html` at the same size. Layout, colors and type must match.

### 3. Optional: a real Android APK

Only if the owner asks. A PWA installed from Vanadium is already full screen, offline and on the home screen, so most people don't need this.

- Use **Capacitor** with `webDir: "app"`.
- Android WebView does **not** support `speechSynthesis`. Add `@capacitor-community/text-to-speech` and route `webSpeak()` in `index.html` through it when `window.Capacitor` exists (keep Web Speech for the browser).
- Wake lock: add `@capacitor-community/keep-awake` and call it in `startTimer()`, release in `closeT()`.
- Build a signed release APK (`./gradlew assembleRelease`, keystore created and stored outside the repo). The owner sideloads it; GrapheneOS allows that per-app.
- Progress does not carry over between the browser PWA and the APK (different storage). Tell the owner to use System > Backup to move it.

## Rules for any future change

- **Don't restyle.** Keep the palette (`--bg #04070f`, cyan `#36c6ff`/`#8fe8ff`, violet `#a88bff`, red `#ff3d63`), Chakra Petch for titles and numbers, Inter for text, and the glowing-window look.
- **Keep it one file** (`app/index.html`) unless the owner asks otherwise; no framework, no build step.
- **Never change the storage key or break the save format.** `clean()` validates loaded data; any new field needs a default in `fresh()` and a check in `clean()`. Old saves must keep loading.
- **Bump `VERSION` in `app/sw.js`** whenever any file in `app/` changes, or phones keep the old cached files.
- The training logic lives in `plan(r,w)` (sessions per rank and week), `EX` (exercise guides), `SK` (skills), `TR`/`MINCORE` (rank gates) and `CO`/`BX`/`pool()` (coach callouts). Read them before changing workouts.
- Test with Playwright after every change (section 2).
