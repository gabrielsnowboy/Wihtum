# Wihtum – Free grammar checker

Wihtum checks English writing for spelling, grammar, clarity, engagement and tone, and it includes a paraphraser. It runs entirely in the browser. Nothing is saved, and closing the page clears everything.

## Files

| File | What it is |
|---|---|
| `index.html` | The app |
| `words.txt` | English word list for the spell checker |
| `custom-words.txt` | Your own words that are built into the app (edit this one) |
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

The app opens full-screen from its own icon. After the first visit it also works without an internet connection using the built-in rules. The online grammar check needs a connection, and so does importing Word (.docx) files the first time.

## Updating the app

After you upload changed files, open `sw.js` and raise the version number in `wihtum-v6` (to v7, v8, and so on). Commit that change too, so installed copies fetch the new version. You don't need to do this when you only edit `custom-words.txt`.

## Adding your own words

In the app, open the **Words** tab and type a word (or several, separated by commas), then tap **Add**. You can also tap **Add to dictionary** on a spelling suggestion. These words last until you close the page.

To make words a permanent part of the app:
1. In the **Words** tab, tap **Copy list for GitHub**.
2. On GitHub, open `custom-words.txt`, click the pencil icon, paste the words on new lines (one per line), and commit.
3. Reload Wihtum. The words appear under **Built into the app** for everyone who uses your copy.

## Smarter checking and rewriting (free)

- **Online grammar check (LanguageTool):** on by default. A few seconds after you stop typing, Wihtum sends your text to the free LanguageTool service to catch grammar mistakes the built-in rules miss. These suggestions are marked “LanguageTool”. You can turn this off under **Goals** if you want everything to stay on your device. The free service allows about 20 checks a minute and 20,000 characters per check.
- **On-device AI for paraphrasing:** in the **Paraphrase** tab, pick a model. **Standard** (Qwen2.5-0.5B-Instruct, about 500 MB) works on most devices but is small and sometimes gives weak rewrites. **Better quality** (Qwen2.5-1.5B-Instruct, about 1.2 GB) writes much better rewrites but needs a browser with WebGPU (recent Chrome, Edge or Safari) and a device with enough memory. Each downloads once, and your browser keeps it so it starts faster next time. Both run entirely on your device, so your text never leaves it, and both unlock the Creative and Your-own-voice styles. Wihtum checks every AI answer; if it's garbled or too long, it uses the built-in rules for that part instead.
- Without the AI turned on, the paraphraser uses built-in rules, which only swap words and phrases.

## Note about the Claude features

"Deep check with Claude" and the Creative and Your-own-voice paraphrase styles only work when Wihtum is opened inside claude.ai. On GitHub, the on-device AI and LanguageTool take their place.
