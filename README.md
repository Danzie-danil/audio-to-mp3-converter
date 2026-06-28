# Audio to MP3 Converter (PWA)

Convert audio files to MP3 entirely on-device. No uploads, no server, no
internet required once the app is installed. Works as an installable app on
iOS, Android, and desktop.

## What's in this folder

```
index.html              The app itself (HTML/CSS/JS, includes the LAME MP3 encoder inlined)
manifest.webmanifest     PWA manifest (name, icons, theme colors, display mode)
sw.js                    Service worker — caches the app shell for offline use
icons/                   All icon sizes for iOS, Android, and desktop
README.md               This file
```

## Hosting on GitHub Pages

1. Create a new GitHub repository (e.g. `audio-to-mp3-converter`).
2. Upload all the files in this ZIP to the **root** of that repository,
   keeping the `icons/` folder structure intact. Easiest way:
   - On the repo's GitHub page, click **Add file → Upload files**.
   - Drag in `index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, and
     the entire `icons` folder.
   - Commit directly to `main`.
3. Go to **Settings → Pages** in your repository.
4. Under **Build and deployment → Source**, choose **Deploy from a branch**.
5. Under **Branch**, choose `main` and `/ (root)`, then **Save**.
6. GitHub will give you a URL after a minute or two, typically:
   ```
   https://<your-username>.github.io/<repo-name>/
   ```
7. Open that URL. The app should load, and you should be able to install it
   (see below).

> **Important:** all paths in this app are relative (`./icons/...`,
> `./sw.js`, etc.) specifically so it works correctly whether you host it at
> a domain root or in a GitHub Pages project subfolder like
> `username.github.io/audio-to-mp3-converter/`. Don't rename or move `index.html` relative to
> the other files, or the relative paths will break.

### Custom domain (optional)

If you point a custom domain at GitHub Pages, no changes are needed — the
relative paths work the same way at any URL depth.

## Installing the app

### Android (Chrome)
Visit the hosted URL. After a few seconds, an **Install** banner appears
in-app, or you can use Chrome's menu → **Add to Home screen** / **Install
app**.

### iOS / iPadOS (Safari)
iOS does not allow any website to trigger an install prompt — Apple requires
the user to do this manually. The app detects this and shows instructions in
a banner, but the steps are: open the site in **Safari** (not Chrome — iOS
Chrome can't install PWAs), tap the **Share** icon, then **Add to Home
Screen**.

### Desktop (Chrome, Edge)
Visit the hosted URL. An install icon appears in the address bar, or use the
in-app install banner.

Once installed on any platform, the app opens in its own window without
browser UI, has its own home screen / dock icon, and works fully offline —
the first visit caches everything it needs.

## Updating the app later

Browsers cache service workers aggressively. If you push changes to
`index.html` or anything else cached by `sw.js`, **bump `CACHE_VERSION` at
the top of `sw.js`** (e.g. `audio-to-mp3-v1` → `audio-to-mp3-v2`). This forces installed
apps to fetch the new version instead of silently keeping the old cached
copy. Without this step, users who already installed the app may not see
your update for a long time.

## Notes on format support

The app decodes audio using the browser's built-in Web Audio API, so it
handles whatever formats your browser can natively play — MP3, WAV, M4A/AAC,
OGG, and FLAC in all modern browsers. Encoding to MP3 is done locally using a
bundled copy of the LAME encoder (via `lamejs`), so no internet connection or
server is ever involved, even for the conversion itself.
