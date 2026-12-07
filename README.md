# Templatisk.no

Marketing website for [Templatisk](https://templatisk.no), a template tool for Word and Outlook.

The site is a few static pages in Norwegian (Bokmål): `index.html`, `sikkerhet.html`, `pilot.html`, `sporsmal.html` and `tilgjengelighet.html`, with shared `site.css` and `menu.js`, plus `favicon.svg`, `logo/` and `og-image.png`. There is no build step and no dependencies. To preview it, open `index.html` in a browser.

## Demo

`demo/` is the interactive product demo, served at `/demo/`. It uses fake data only.

It is a build output from the product's private repository (`npm run build:demo`) and is copied here as it is. Don't edit it by hand. Its code is bundled and minified.

The product source is closed and lives in a private repository. This repository does not contain it.

## Deployment

The site is served by GitHub Pages from the root of the `main` branch, at <https://www.templatisk.no>. There is no build step: every push to `main` is published automatically. The custom domain is set by the `CNAME` file, and `.nojekyll` turns off Jekyll processing.

DNS is at Webhuset: `www` is a CNAME to `hausvik.github.io`. GitHub Pages cannot set custom HTTP headers, so the old security headers from Azure Static Web Apps are not sent.

## Contact

[kontakt@templatisk.no](mailto:kontakt@templatisk.no)

## Copyright

© Templatisk. All rights reserved. The site content, logo and demo may not be reused or redistributed without permission. No open-source licence is granted.
