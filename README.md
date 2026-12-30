# nebojsa-bozanic.github.io

One-page portfolio built with [Quarto](https://quarto.org), deployed to GitHub Pages by GitHub Actions.

## Structure

```
nebojsa-bozanic.github.io/
├── _quarto.yml                   # site config: navbar, themes, includes
├── index.qmd                     # the page — all content lives here
├── styles/
│   ├── common.scss               # font, layout, cards, timeline, light/dark images
│   ├── light.scss / dark.scss    # theme colours (same values as paleta.css)
│   ├── paleta.css                # palette copied from the Medical Image Analysis course site
│   ├── toggles.css               # theme button style
│   ├── toggle.html               # theme button
│   ├── toggle-script.html        # keeps <html data-theme> in sync with Quarto's theme
│   └── favicon.html              # light/dark favicon links
├── assets/
│   ├── cv/Nebojsa_Bozanic_CV.pdf
│   └── img/                      # card figures (WebP, light + dark) and favicons
└── .github/workflows/publish.yml # build + deploy (manual trigger)
```

## Work locally (VS Code)

```
quarto preview
```

The browser reloads on every save of `index.qmd` or a `.scss` file.

## Images

- Card figures: WebP, at most 1200 px wide, roughly 16:9.
- Light/dark pairs: `name.webp` + `name-dark.webp`, marked `.only-light` / `.only-dark` in `index.qmd`.
- `.contain` shows the whole figure instead of cropping it; `.lightbox` makes it clickable.

## Review copy (single HTML file)

```
quarto render index.qmd -M embed-resources:true -o portfolio-review.html
```

Creates `_site/portfolio-review.html` (lightbox zoom and CV download don't work in this copy).

## Deploy

1. Push to `main`.
2. Repo → Settings → Pages → Source: **GitHub Actions** (one time).
3. Actions → **Publish site** → Run workflow.

To redeploy on every push, uncomment the `push:` block in `.github/workflows/publish.yml`.
