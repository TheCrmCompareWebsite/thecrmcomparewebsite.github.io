# thecrmcomparewebsite.github.io

The root of the GitHub Pages domain. The website itself, Real Estate CRM Compare, lives in its own
repository and is served at https://thecrmcomparewebsite.github.io/the-crm-compare-website/.

This repository only does two things:

- **`robots.txt`** — search engines only read robots.txt at the root of a domain, so this is the one
  place that can point them to the site's sitemap
  (`https://thecrmcomparewebsite.github.io/the-crm-compare-website/sitemap.xml`). It allows
  everything to be crawled. Do not add `Disallow` rules here without care: they apply to the whole
  domain, including the website.
- **`index.html`** — sends anyone who visits the bare domain to the website instead of GitHub's
  "Site not found" page.

If the website moves, update both files.
