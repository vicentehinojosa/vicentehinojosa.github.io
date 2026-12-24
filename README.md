# Vicente Hinojosa

Professional website for Vicente Hinojosa, artist, writer, independent researcher and MA Philosophy student at Gonzaga University. The site presents public working papers in AI philosophy and Process-Centered Accountability (PCA), and a contact route for project consulting and research collaboration.

- `index.html` — homepage, research, framework, consulting, about and contact
- `the-framework.pdf` — existing foundational resource
- `diagnostic.html` — notice redirecting visitors to the current professional practice
- `llms.txt` — plain-text research and project-fit index for humans and compatible agents

This is a static GitHub Pages site. Preview locally by serving the repository directory with a static HTTP server. No backend or API credentials are needed.

Live site: https://vicentehinojosa.github.io/

Research profile: https://github.com/vicentehinojosa

[Working-paper bibliography](https://github.com/vicentehinojosa/vicentehinojosa/blob/main/PUBLICATIONS.md) · [BibTeX](https://github.com/vicentehinojosa/vicentehinojosa/blob/main/publications.bib)

## Search and link previews

- `robots.txt` and `sitemap.xml` advertise the canonical public homepage and research lab; the retired diagnostic remains crawlable with a noindex directive.
- The homepage includes descriptive metadata, Open Graph and Twitter card tags, and JSON-LD linking Vicente's public profile to the four SSRN working papers.
- `social-card.png` is the 1200 × 630 link preview image. `favicon.svg` is the site icon.

After deployment, verify the live homepage, sitemap, robots.txt and share image; then add the URL-prefix property in Search Console, verify ownership, submit the sitemap, and request an inspection of the homepage. Establishing search tools and linking other profiles are separate from this code change.

## Agent-readable overview

- `llms.txt` is an optional, human-readable index of the public research and project-fit information, linked from the homepage. It is a convenience for agents that support the convention, not a search ranking claim.
- Structured data includes three services and their direct section links. Contact context is visible to users as well as agents; no automated contracting or booking is provided.
- The overview and the public site should stay consistent when research or services change. Search crawlers remain allowed by robots.txt.


## Institute research journal

- `research/index.html` — public research lab, presentation of completed experiments.
- `research/experiments/pca-001.json` — stable machine-readable record of the historical paper simulation.
- Each approved completed experiment receives a new record with a stable ID, protocol version, date, question, hypothesis, method, results, limitations, validation and attribution. Update the index and agent-readable overview in the same substantive commit. Preserve negative results; corrections get new documented commits, not rewritten history.
- Only approved public summaries belong here. Do not include private lab URLs, source materials, credentials, personal data or raw private logs; do not publish unfinished results as completed studies. Automated record creation must retain accurate attribution.
