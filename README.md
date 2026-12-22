# madeleinehoffman — personal website

A personal site that lives on GitHub Pages. The home page is a grainy
film sky that follows the time of day (dusk oranges, blue-hour indigo,
hazy daylight, stars at night) with a few lines of text on it. Every
other page is a journal lying on that sky: textured paper, a strip of
film across it, and notes scattered on the page.

No frameworks, no build step. Four files do all the work:

| File | What it is |
| --- | --- |
| `index.html` | The content: Home, Currently, Projects, Dance, Contact. |
| `style.css` | Typography (Courier Prime, EB Garamond, Caveat for marginalia, VT323 for date stamps), the journal paper, film strips, notes. |
| `sky.js` | The sky: the day-cycle palette, slow noise, stars, the horizon silhouette, grain. Also switches the text colour when the sky is bright. |
| `pages.js` | Shows one page at a time by URL hash. |

## Editing the words

Open **`/edit/`** on the live site (`https://madeleinehoffman.com/edit/`).
It shows every piece of text on the site with a Markdown toolbar and a
live preview, and **Publish** commits the change straight to `main`;
GitHub Pages picks it up within a minute or two.

One-time setup: it needs a GitHub fine-grained personal access token
limited to this repository with **Contents: Read and write**. The page
walks through creating one. The token is kept in that browser's local
storage and only ever sent to `api.github.com`.

Under the hood the words live in `content.json`; `content.js` fills the
marked elements of `index.html` from it at load, rendering Markdown with
`vendor/marked.umd.js`. The text baked into `index.html` is only a
fallback. You can also edit `content.json` by hand.

## Editing the layout

After changing `style.css`, `sky.js` or `pages.js`, bump the `?v=`
number on their links in `index.html`. Browsers and GitHub Pages cache
those files, and without the bump a visitor can get new HTML with an old
stylesheet, which looks badly broken.

Everything you'd normally edit is plain HTML in `index.html`. Each
`<section class="page">` is one page. Inside a journal page:

- `<article class="note">` is one note on the paper. Add or remove them freely.
- `<div class="strip">` is the film strip. Each `<figure class="frame">`
  holds one `<img>` from the `photos/` folder; add `class="frame portrait"`
  for an upright photo. Photos are resized to 1600px on the long side
  and saved without metadata before they go in.
- `.hand` is handwriting, for short asides only.

The Dance strip holds the three performance videos as frames.

### The advice pile editor

Open **`/edit/advice.html`** on the live site. It shows the pile exactly
as the site lays it out. Drag a page to move it (the others flow around
it), hover a page for **crop** and **remove**, and **Add pages** to
upload photos. The crop is four draggable corners: put them on the
corners of the page and the result is straightened (a perspective warp)
and evened out. Publish commits the changed images and
`advice/entries.json`, using the same token as the text editor.

### The advice page (by hand)

The Advice page scatters pages from the green notebook across the paper
and opens one when clicked. To add entries:

1. Save each page as a JPG (around 1200px on the long side is plenty)
   into the `advice/` folder.
2. Add its filename to the list in `advice/entries.json`.

The order in `entries.json` is the pile order (top to bottom, filling the shortest column each time), and nothing is labelled. The
"upload your own" link currently opens an email; a static site can't
accept uploads directly.

The pages were straightened and cropped from phone photos with a small
script (it finds the angle at which the ruled lines run flat, rotates,
crops to the paper and evens out the exposure). Ask and I'll run it on
new ones.

## Previewing locally

Any static file server works. For example:

```sh
python3 -m http.server 8000
```

then open <http://localhost:8000>. To preview the sky at a specific
time of day, add `?hour=19.5` (0–24) to the URL. To watch the whole day
go by in two minutes, add `?cycle=120`.

## Publishing on GitHub Pages

1. In the repository, go to **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, pick
   `main` and the `/ (root)` folder, and save.
3. After a minute the site is live at
   `https://mnhoffman.github.io/personal-website/`.

Every merge into `main` republishes the site automatically.

The site is served at **https://madeleinehoffman.com**; the old
`mnhoffman.github.io/personal-website/` address redirects there. The
domain is set under **Settings → Pages → Custom domain**, which keeps it
in the `CNAME` file at the root of the repository: don't delete that
file. DNS is on Cloudflare: four `A` records on `@` (185.199.108–111.153)
and a `CNAME` from `www` to `mnhoffman.github.io`, all **DNS only** (grey
cloud), never proxied, or GitHub can't renew the HTTPS certificate.

The `.nojekyll` file tells Pages to publish the files exactly as they are.

## Tuning the sky

Everything lives near the top of `sky.js`:

- `KEYS` — the palette through the day. Each row is
  `[hour, horizon, middle, zenith, glow, night]` with colours as 0–1 RGB
  and `night` from 0 to 1 fading the stars in.
- `currentHour()` — the sky wanders about twenty minutes either side of
  the real time so the colour is never quite still.
- In the shader: `t = u_time * 0.012` sets how fast the colour bands
  drift; `gf = u_time * 1.1` how fast the grain changes and the `0.06`
  how heavy it is; the `hz` line draws the horizon silhouette.
- The text colour switch happens in `updateInk()`.

The site respects `prefers-reduced-motion`: the sky holds still and only
refreshes its colours with the clock.
