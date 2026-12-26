# Professional Portfolio Website — Ahmed Saeed

Premium professional portfolio for **Ahmed Saeed**, BBA student at Pir Mehr Ali
Shah Arid Agriculture University Rawalpindi (PMAS-AAUR) and Chief Proctor of
the UIMS Boys Team, based in Islamabad, Pakistan.

**Live site (Cloudflare Pages):** https://ahmed-saeed-portfolio.pages.dev

This repository is the **synchronised source of the deployed Cloudflare
website** — the files here are the files served at the live domain.

## Overview

The portfolio positions Ahmed at the intersection of business administration,
business analytics (advanced Excel), student leadership and digital
technologies. It presents Ahmed's education, leadership, skills, five practical
projects (dashboard screenshot, real terminal output, live calculator demo,
SQL analysis), a
downloadable one-page CV, and contact links. Fictional sample data is always
labelled.

## Screenshot

![Portfolio homepage](assets/portfolio-home.jpg)

## Features

- Responsive, mobile-first layout with light/dark themes and reduced-motion support
- Project case studies with genuine screenshots and clearly labelled fictional data
- Downloadable one-page CV and contact links
- SEO and social metadata, sitemap, robots file and security headers
- No frameworks, no external assets, no trackers

## Sections

Hero with professional photo · Truthful metrics · Projects with
Problem/Solution/Result case studies · About · Skills · Education,
leadership & achievement timeline · Featured repositories · Direction and
languages · One-page CV · Contact · Footer

## Projects presented

- [Excel Sales Dashboard](https://github.com/ahmedsaeedofficial01/excel-sales-dashboard) — 1,316 fictional orders, formula-driven KPIs, native PivotTables and analysis
- [Python Data Cleaning Tool](https://github.com/ahmedsaeedofficial01/python-data-cleaning-tool) — CSV/Excel cleaning CLI, 19 unit tests
- [JavaScript Business Calculator](https://github.com/ahmedsaeedofficial01/javascript-business-calculator) — 7 calculators, [live demo](https://ahmedsaeedofficial01.github.io/javascript-business-calculator/), 21 tests
- [SQL Sales Analysis](https://github.com/ahmedsaeedofficial01/sql-sales-analysis) — fictional retail database, 10 SQL queries, 17 tests
- This portfolio website

## Technologies

- HTML5 (semantic, accessible heading hierarchy)
- CSS3 (responsive, mobile-first, light/dark, reduced-motion support)
- Vanilla JavaScript (mobile navigation, progressive enhancement only)
- Cloudflare Pages (hosting, `_headers` security headers)
- SEO: canonical URL, Open Graph/Twitter cards, JSON-LD Person schema,
  `sitemap.xml`, `robots.txt`, favicon

No frameworks, no external assets, no trackers.

## Project structure

```text
portfolio-website/
├── index.html
├── 404.html
├── README.md
├── LICENSE
├── _headers
├── robots.txt
├── sitemap.xml
├── assets/
│   ├── ahmed-saeed.jpg        # Professional photo
│   ├── cover.jpg              # Cover banner
│   ├── og-image.jpg           # Social sharing preview (1200x630)
│   ├── excel-dashboard.jpg    # Genuine dashboard screenshot
│   ├── js-calculator.jpg      # Genuine calculator screenshot
│   ├── portfolio-home.jpg     # Genuine homepage screenshot
│   ├── favicon.svg
│   └── Ahmed-Saeed-CV.pdf     # One-page CV
├── css/
│   └── styles.css
└── js/
    └── main.js
```

## Run locally

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deployment

Deployed to the existing Cloudflare Pages project `ahmed-saeed-portfolio`
(direct upload) at https://ahmed-saeed-portfolio.pages.dev. This is separate
from Ahmed's personal website project. To update: edit the source here, test
locally, upload the same files as a new deployment to that Pages project, and
commit the identical source to this repository so they stay synchronised.

## Future improvements

Realistic next learning steps, not yet implemented:

- Add automated accessibility and link checks to the publishing routine
- Deepen each project case study as the underlying projects grow
- Practise performance budgeting and image optimisation further

## AI assistance disclosure

Developed with AI assistance. Ahmed defined the requirements, positioning and
honesty rules (fictional data labelled, proficiency stated honestly) and approved the published content.

## License

MIT — see [LICENSE](LICENSE).
