# Monster Protocol app: how to set it up

You end up with Monster Protocol as its own app on your GrapheneOS phone: its own icon, full screen, works offline, no Claude needed to open it.

## 1. Save your progress first

In Monster Protocol (the browser version you use now): **System** tab > **Backup and move your progress** > **Copy progress**. Paste it somewhere safe, such as a note. You'll import it into the new app in step 4.

## 2. Publish it with Claude Code

1. Go to claude.ai/code and start a new session. Connect your GitHub account when asked.
2. Attach this whole folder (the zip is fine).
3. Send this message:

   > Read CLAUDE.md and do sections 1 and 2: publish this app to GitHub Pages and verify it. Give me the URL when it's live.

Claude Code creates the repository, turns on GitHub Pages and tests the app. You get a link like `https://yourname.github.io/monster-protocol/`.

The repository is public on a free GitHub plan. That's fine: the app contains no personal data, because your progress stays on your phone.

## 3. Install it on your phone

1. Open the link in **Vanadium**.
2. Tap **⋮** > **Install app** (or **Add to Home screen**).
3. Open it from the new icon. It runs full screen, like any other app.

## 4. Bring your progress over

In the app: **System** tab > paste your saved progress into the box > **Import pasted progress** > tap again to confirm.

## 5. Coach voice

The app uses your phone's own speech engine. GrapheneOS doesn't ship one, so install **GrapheneOS Speech Services** from the GrapheneOS App Store, then turn it on in **Settings > System > Language & region > Speech > Text-to-speech output > Preferred engine**. Tap it even if it already looks selected.

If you still hear nothing, the callouts always show on screen too (Coach: text only).

## Good to know

- **Back up now and then:** System > Download backup file. Your progress lives only on your phone in this version; if you clear Vanadium's site data or uninstall the app, it's gone without a backup.
- **Updates:** start a Claude Code session on the `monster-protocol` repository and describe the change. When it's pushed, the app picks it up the next time you open it with a connection.
- **Want a real APK instead?** Ask Claude Code to do section 3 of CLAUDE.md. Most people don't need it.

## Android app (APK)

There is also a real Android app, built with Capacitor from the same `app/` folder (`android/`, `capacitor.config.json`). It's installed by hand (sideloaded), never published to any store.

- It keeps its own progress, separate from the Vanadium version. Move progress with System > Copy progress, then Import.
- In the APK, back up with **Copy progress** (the download button is hidden there).
- Updates: ask Claude Code to rebuild the APK. It must be signed with **your saved signing key** (`monster-protocol-release.jks` and its password file), which is never stored in this repository. Without that key, Android won't install an update over your current app.
