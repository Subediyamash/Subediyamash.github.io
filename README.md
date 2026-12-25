# Yamash Subedi: portfolio

Personal portfolio site. Plain HTML and CSS, no build step, served by GitHub Pages.

## Structure

```
index.html                  homepage: intro + featured projects
projects/index.html         all projects
projects/cricscout/         CricScout case study + link to scout.yamashsubedi.com
projects/bikeshare-lakehouse/  Bike-share case study + dashboard screenshot
about/index.html            about, skills, contact
404.html                    GitHub Pages serves this for any missing path
assets/site.css             the one stylesheet
assets/img/                 screenshots and social images
```

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000. Use a server rather than opening the files directly: `404.html` uses root-relative links.

## Adding a project

1. Copy `projects/cricscout/` to `projects/<slug>/` and rewrite it.
2. Add a row to `projects/index.html`, and a card to `index.html` if it should be featured.

## Deploy

Live at **https://yamashsubedi.com**, served by GitHub Pages from `main` (root). Every push to `main` redeploys
in about a minute.

- `CNAME` holds the custom domain. Don't delete it, or Pages falls back to `subediyamash.github.io`.
- DNS lives at IONOS: four `A` and four `AAAA` records on `@` pointing to GitHub Pages, and `www` as a
  `CNAME` to `subediyamash.github.io`.

CricScout itself is separate: https://scout.yamashsubedi.com is a static site on Cloudflare Pages (IONOS `CNAME`
`scout`), and the full app runs on Streamlit Community Cloud. Both are deployed from the private `Cric-Dashboard` repo.
