# Professional Portfolio Website — Ahmed Saeed

Premium professional portfolio for **Ahmed Saeed**, BBA student at Pir Mehr Ali
Shah Arid Agriculture University Rawalpindi (PMAS-AAUR) and Chief Proctor of
the UIMS Boys Team, based in Islamabad, Pakistan.

**Live site (Cloudflare Pages):** https://ahmed-saeed-portfolio.pages.dev

This repository is the **synchronized source of the deployed Cloudflare
website** — the files here are the files served at the live domain.

## Overview

The portfolio positions Ahmed at the intersection of business administration,
business analytics (advanced Excel), student leadership and digital
technologies. It presents verified education, leadership, skills at their true
level, three practical projects with genuine evidence (dashboard screenshot,
real terminal output, live calculator demo), a downloadable one-page CV, and
contact links. No grades, certifications, clients, testimonials or results are
invented; fictional sample data is always labelled.

## Sections

Cover banner · Hero with professional photo · Introduction · Education ·
Leadership · Skills & technologies · Featured projects with case studies ·
Professional interests & languages · CV download · Contact · Footer

## Projects presented

- [Excel Sales Dashboard](https://github.com/ahmedsaeedofficial01/excel-sales-dashboard) — 1,316 fictional orders, formula-driven KPIs and analysis
- [Python Data Cleaning Tool](https://github.com/ahmedsaeedofficial01/python-data-cleaning-tool) — CSV/Excel cleaning CLI, 19 unit tests
- [JavaScript Business Calculator](https://github.com/ahmedsaeedofficial01/javascript-business-calculator) — 7 calculators, [live demo](https://ahmedsaeedofficial01.github.io/javascript-business-calculator/), 21 tests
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
commit the identical source to this repository so they stay synchronized.

## AI assistance disclosure

Developed with AI assistance. Ahmed defined the requirements, positioning and
honesty rules (verified facts only, fictional data labelled, proficiency never
exaggerated) and approved the published content.

## License

MIT — see [LICENSE](LICENSE).
