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
2. **Links:** each button is an `<a class="link">` block. Change the `href` and the label, and copy or paste a block to add more. Each button starts with a small inline SVG logo in `<span class="link__icon">` (Spotify and YouTube come from [Simple Icons](https://simpleicons.org), CC0). Bump the `--i` numbers so the staggered entrance stays in order.
3. **Featured release:** the `<details class="release">` block. Tapping the card opens a menu of services (no JavaScript needed). Edit the title, cover and stamp text in `<summary>`, and the menu rows in `<ul class="dsp">`. Each row is a `link link--dsp` button with a logo, a name and an action label. The pre-save rows all open the Feature.fm pre-save page, which creates a fresh pre-save for each fan. Don't paste the long `api.ffm.to/...?cd=...` links from that page: they belong to whoever loaded it. On release day, swap the pre-save rows for the tracks' streaming links and change the stamp back to `OUT NOW`.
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
