# petermaffei.com

Personal GIS portfolio. Plain HTML/CSS/JS, no build step, hosted on GitHub Pages.

## Structure

```
index.html            homepage: hero map, featured work, cartography, toolkit, contact
resume.pdf            add your resume here (linked from nav + hero)
projects/             one case-study page per featured project (to build)
  drive-time-tools.html
  ndvi-explorer.html
  tibetan-hydrology.html
  wine-atlas.html
img/                  map exports and project screenshots (to add)
CNAME                 (add back after the domain points to GitHub: contains petermaffei.com)
```

## Before going live

- Replace the sample email (`hello@petermaffei.com`) and LinkedIn URL in `index.html`
- Add `resume.pdf`
- Swap the placeholder cartography plates for real map exports in `img/`
- Fill in the two `Open the app` links (`href="#"`)

## Deploy

1. Create a public repo named `petermaffei.com` (any name works) and push these files to `main`.
2. Repo → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Settings → Pages → Custom domain: `petermaffei.com`, then tick *Enforce HTTPS* once the certificate is issued.

## DNS (Squarespace Domains)

Domains → petermaffei.com → DNS. Delete the Squarespace default website records, then add:

| Type  | Host | Value                |
|-------|------|----------------------|
| A     | @    | 185.199.108.153      |
| A     | @    | 185.199.109.153      |
| A     | @    | 185.199.110.153      |
| A     | @    | 185.199.111.153      |
| CNAME | www  | p-maffei.github.io   |

DNS changes can take up to a day to propagate.
