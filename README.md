# Wihtum – Free grammar checker

Wihtum checks English writing for spelling, grammar, clarity, engagement and tone, and it includes a paraphraser. It runs entirely in the browser. Nothing is saved, and closing the page clears everything.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `words.txt` | English word list for the spell checker |
| `logo.png` | Logo shown in the app |
| `manifest.webmanifest` | Lets phones install Wihtum as an app |
| `sw.js` | Makes the app open offline after the first visit |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` | Home-screen icons |

Keep all of these files together at the top level of the repository.

## Put it on GitHub Pages

1. On GitHub, create a new **public** repository, for example `wihtum`.
2. Click **Add file → Upload files**, drag in every file from this folder, then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set **Source** to *Deploy from a branch*. Then choose the branch `main` and the folder `/ (root)`, and click **Save**.
4. Wait a minute or two. The app will be at `https://YOUR-USERNAME.github.io/wihtum/`.

## Install it on your phone

**Android (Chrome):** open the link and tap the **Install app** button at the top of Wihtum. If there's no button, use the ⋮ menu and choose **Install app** or **Add to Home screen**.

**iPhone / iPad (Safari):** open the link, tap the **Share** button, then **Add to Home Screen**. (In Wihtum, tapping **Install app** shows this reminder.)

The app opens full-screen from its own icon. After the first visit it also works without an internet connection, except for importing Word (.docx) files, which needs a connection the first time.

## Updating the app

After you upload changed files, open `sw.js` and change `wihtum-v1` to `wihtum-v2` (then v3, and so on). Commit that change too, so installed copies fetch the new version.

## Note about the Claude features

"Deep check with Claude" and the Creative and Your-own-voice paraphrase styles only work when Wihtum is opened inside claude.ai. On GitHub, the built-in rule checker and the other five paraphrase styles work on their own, and those AI-only options stay turned off.
