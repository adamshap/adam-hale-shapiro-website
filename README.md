# Adam Hale Shapiro's website

Academic website hosted on GitHub Pages at adam-hale-shapiro.com.
The publishable website is in `docs/`. No paid hosting or production dependencies
are required. The site includes responsive navigation, topic filters, paper
abstracts, dashboards, and downloadable research assets.

## Sharing previews and link monitoring

The homepage includes Inflation Data alongside ISMI and Supply & Demand, with
aligned desktop previews and text-only dashboard cards on mobile.
All three preview assets use a common 1000 × 660 frame with matched controls,
legend space, plot bounds and action rows. Preview framing is separate from the
interactive dashboards' chart sizes; data, scales and colors are retained.
The Inflation Data entry on Code & Data links to the dashboard and full Excel download. Its
freshness label reads the public dashboard manifest automatically and versions
the download link so newly published data are fetched.

Every generated page includes its own canonical URL and Open Graph title,
description, and image, plus equivalent Twitter card tags. The shared
1200 × 630 JPEG is `docs/assets/social-preview.jpg`, using the existing trees
and Source Sans 3. These tags do not change the rendered website. Rebuild
after replacing the image so its cache version updates. LinkedIn may cache
older cards; its Post Inspector can refresh a URL without publishing a post:
https://www.linkedin.com/post-inspector/

The image's HTML source is `content/social-preview.html`. Serve the repository
root and render that page at 1200 × 630 to replace the JPEG. It uses the website's
banner opacity and fade, with an edge-to-edge image and the existing typography.

`Check website links` runs weekly on Mondays at 15:23 UTC, after relevant
pushes, and on demand under GitHub Actions. Pull requests check local references
only. It validates published files, page anchors, sharing-image references,
and public external links without credentials. Confirmed HTTP 404/410 links
are checked twice with GET; paywalls, bot protection, and temporary network
failures are reported separately as verification limits.

Each run saves JSON and Markdown reports for 30 days and adds a job summary.
Confirmed broken links fail the check and open or update one issue in this
repository; unchanged findings do not create duplicate issues. The issue closes
when those failures are resolved. Repository notification preferences determine
GitHub's email notifications. The workflow never rewrites site links or edits
Google Drive files. GitHub may disable schedules on a public repository after
60 days without repository activity; re-enable the workflow in Actions if needed.

Run manually:

```powershell
py -m unittest discover -s scripts/tests -v
py scripts/audit_links.py --output link-report.json --fail-on-broken
```

Use `--local-only` to skip external network checks. Keep local report output
outside the published `docs/` directory.

## Edit the website

- Home: `docs/index.html`
- Research: `docs/research/index.html`
- Economic Letters: `docs/blank-1/index.html`
- Code & Data: `docs/blank-2/index.html`
- Individual paper pages retain their existing paths in `docs/`.
- Shared appearance: `docs/assets/style.css`

Paper information is maintained in `content/papers.json`; `content/site.json`
holds the remaining static page content. The shared HTML layouts are in
`scripts/build_site.py`, with paper view models in `scripts/paper_data.py`.
The reviewed CV is hosted at `docs/CV-Shapiro.pdf`. Replace that file and rebuild
to update the CV throughout the site. Navigation links automatically include the
PDF's content hash so a new version gets a fresh URL for browser caches.
Edit the source content or layout and regenerate the pages:

```powershell
py scripts/build_site.py
node --check docs/assets/site.js
py -m http.server 8766 --bind 127.0.0.1 --directory docs
```

The renderer uses Python's standard library. Preview the result, then commit the
content, renderer, and generated `docs/` changes together. GitHub Pages publishes
from the `main` branch's `/docs` folder. The checks rebuild the site and reject
generated pages that differ from their source. Edit the source, not generated HTML.

The site uses locally hosted Source Sans 3, local assets, and a small progressive-enhancement
script. All pages, abstracts, and downloads remain accessible without JavaScript;
JavaScript adds topic filters, citation copying, and dashboard update dates.

## Domain migration

First verify `adam-hale-shapiro.com` under the GitHub account's Pages settings.
Then set this repository's Pages custom domain to `adam-hale-shapiro.com` and
update the website DNS records at Wix. Preserve all email-related DNS records.
Follow current GitHub Pages DNS documentation rather than assuming saved IP
addresses remain current. Enable Enforce HTTPS when the certificate is ready.

Wix can remain the domain registrar. Domain registration must be renewed before
its 2029 expiration, or transferred to a different registrar before expiration.
GitHub Pages provides hosting, not free registration of the custom domain.

## Migration records

`migration/inventory.json` records the captured pages, original source hashes,
downloaded Wix assets and any capture failures. Original HTML snapshots are in
the local ignored `migration/source/` directory. They are not published.

The one-time `migration/migrate.py` importer captures the old public Wix site.
Do not rerun it after editing the new site: maintain the current `content/`
sources and shared renderer instead.

## Analytics

All 26 pages use the asynchronous GoatCounter script in `scripts/build_site.py`.
The endpoint is `https://adam-hale-shapiro.goatcounter.com/count`.
View the private dashboard at https://adam-hale-shapiro.goatcounter.com/ using the
existing GoatCounter login. This website has separate statistics from ISMI and
Supply & Demand. Do not replace its endpoint with either dashboard's endpoint.

GoatCounter skips localhost and other local previews by default. Keep that
behavior so development visits do not pollute the website's statistics.
Documentation: https://www.goatcounter.com/help/start

## Dashboard update dates

The Code & Data page reads the public CSV used by each dashboard on page load,
with cache revalidation. "Updated" comes from the CSV's Last-Modified header
(the GitHub Pages publication time); "Data through" is the latest populated
month in that CSV. Both ISO dates and Stata monthly dates are supported.
Publishing new dashboard data updates these labels without rebuilding this site.
If the source is unavailable, visitors are directed to the dashboard for the
latest data rather than seeing an old hard-coded date.

## Shared paper records and citations

`content/papers.json` holds one record per paper: authors, publication details,
revision date, abstract, resource links, media coverage, topic assignments and
figure framing. Research, featured homepage papers, individual pages and BibTeX
are generated from those records. Existing page URLs and citation filenames stay
stable. `featured` selects homepage papers independently of acceptance status.

`match_title` is the shared web heading; `fields.title` preserves publisher
spelling/capitalization for the citation. `fields.author` supplies the ordered
author list for both views and BibTeX. The structured `date` supplies all displayed
dates and the citation year/revision note; `citation_year` is an explicit exception
for reports conventionally cited by their original year despite a later revision.
Resource `views` control which links appear in Research and detail pages, while
each URL is stored once. A paper with no topic assignments appears under All.

Published papers use final journal records, including print year, volume, issue
and pages; chapters cite the published book. Working papers retain their report
number and any revision or conditional acceptance note. When a paper changes,
update its single record and rebuild. Do not use temporary Scholar export URLs.

`python scripts/build_site.py` generates stable `docs/citations/*.bib` downloads
and matching expandable citations on Research, the homepage and paper detail pages.
Each citation provides selectable text, a Copy button and a Download .bib link;
the text and download remain available without JavaScript. The build
needs no external API. `python -m unittest discover -s scripts/tests` checks
coverage, propagation of paper edits, download targets, final-version examples,
link ordering and accessibility markup. `node --test scripts/tests/test_controls.js`
checks citation copying, its fallback and accessible topic controls.

## Accessibility and stylesheet maintenance

The stylesheet retains the existing cascade and responsive breakpoints, with
unused components and superseded declarations removed. Keep related rules with
their component; check desktop and phone layouts after styling changes. Source
line endings are fixed to LF so asset hashes match on Windows and in CI.

Keyboard skip navigation targets a focusable main landmark. Paper resource and
copy controls have contextual accessible names, and topic filtering announces its
result in a screen-reader-only status without adding visible counts. Native
disclosures keep abstracts and downloads usable without JavaScript.

The November 2026 maintenance review compared computed styles on all 26 pages
at 320, 390, 768, 1280 and 1600 pixels. Accessibility was checked with axe-core
4.14.1 (WCAG A/AA and best-practice rules), plus manual keyboard and disclosure
checks. These checks support ongoing maintenance; they are not a certification.
