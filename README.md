# Artist Links

A self-hosted link-in-bio page. Dark and bone-white with a gritty film look: grain, dust, drifting haze, a slowly zooming background photo and a "developing photo" entrance. All of it is plain HTML + CSS. No JavaScript, no frameworks, no build step.

```
artist-links/
├── index.html      ← your content (name, links, release)
├── styles.css      ← design + all the animations
├── 404.html        ← "wrong turn" page
└── assets/
    ├── hero.webp   ← background photo behind the name
    ├── cover.jpg   ← cover art for the featured release
    └── favicon.svg ← browser tab icon
```

## Make it yours

Every spot to edit in `index.html` is marked with `✎ EDIT`.

1. **Name:** it's set to `reggii`. To change it, find and replace `reggii` in `index.html` and `404.html`. In the `<h1>`, change both the text and the `data-text="…"` attribute, because the glitch effect copies it.
2. **Icon links:** the row of square icons under the name (`<nav class="icons">`): Spotify, YouTube, Instagram and e-mail. Each is an `<a class="icon">` with an inline SVG logo (Spotify, YouTube and Instagram from [Simple Icons](https://simpleicons.org), CC0). Change the `href` to change where it goes; copy one to add another, and give it an `aria-label` naming the service. Their colours are the platforms' official brand colours, set in `styles.css` (`.icon--spotify`, `.icon--youtube`, `.icon--instagram`, `.icon--mail`); Instagram uses its gradient logo. They're slightly muted at rest (`filter: saturate(0.7) brightness(0.9)` on `.icon`; raise either number towards 1 for stronger colour) and show in full colour on hover.
3. **Featured release:** the `<details class="release">` block. Tapping the card opens a small menu (no JavaScript needed): the video on YouTube, then one **Streaming links** button to the Feature.fm page (`reggii.ffm.to/money`), where fans pick their service. Edit the title, cover and stamp text in `<summary>`, and the rows in `<ul class="dsp">`. For an upcoming release, use the Feature.fm pre-save link, call the button **Pre-save links** and set the stamp to `PRE-SAVE`.
4. **Photos:** the background photo is `assets/hero.webp` (landscape works best; the page keeps the upper-middle of the shot, where a face usually is, in frame). For a new release, replace `assets/cover.jpg` (square). The background photo is turned black and white by the CSS; the release cover keeps its original colours.
5. **Favicon:** `assets/favicon.svg` is a lowercase "r" in the heading font.

### Tweak the look (top of `styles.css`)

| Variable | What it does |
|---|---|
| `--bg`, `--ink` | Background black and the bone-white |
| `--font-display` | The name font (Instrument Serif italic) |
| `--grain-opacity` | Film grain strength (`0` turns it off) |
| `--ghost-opacity` | The giant outlined name in the background |
| `--hero-opacity` | How strong the background photo is (`0.8` default) |

People who turn on "Reduce motion" on their device get a still version automatically.

## Preview locally

Open `index.html` in a browser, or run a tiny server from this folder:

```bash
npx serve .
```

## Deploy to Vercel

**Option A: GitHub (easiest, auto-redeploys on every change)**
1. Create a new repo on GitHub and upload the contents of this folder (drag and drop works in GitHub's "Add file → Upload files").
2. In Vercel: **Add New → Project →** import the repo.
3. Framework preset: **Other**. Leave the build command empty and the output directory as the root. Click **Deploy**.

**Option B: Vercel CLI**
```bash
npm i -g vercel
```
```bash
vercel --prod
```
(Run the second command from inside this folder. The first run asks a few setup questions; the defaults are fine.)

**Custom domain:** in Vercel go to Project → Settings → Domains and add `yourname.com`.

### Link previews
To get a nice image when the link is shared, add a 1200×630 `assets/og.jpg`, then uncomment the `og:image` line in `index.html` and set your real domain.
