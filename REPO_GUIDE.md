# Repository maintenance guide

## Source of truth
- Production homepage: `/index.html`
- Deployment source: GitHub Pages, branch `main`, folder `/(root)`
- Static hosting only. No build system, package manager, backend, or database is configured.
- The live homepage is a self-contained HTML document with inline CSS/JS and an embedded writing dataset. Do not assume the root `style.css` controls it.

## File map
- `index.html`: production homepage, writing data, ticker, filters, reader, author profile and contact UI.
- `assets/`: images used by the production homepage and previews. Preserve exact paths unless every reference is updated.
- `about.html`, `archive.html`, `post.html`, `404.html`, `style.css`: legacy/support pages. They are retained; inspect their dependencies before editing.
- `previews/`: isolated design prototypes, not production.
- `archive/`: downloadable historical packages.
- `googled6ed2f73f03e0287.html`: Google Search Console verification endpoint. Keep at repository root.
- `robots.txt`, `sitemap.xml`, `favicon.svg`: deployment/SEO/site identity files. Keep stable.

## Safe change protocol
1. Read the latest branch head and recursive Git tree before every multi-file change.
2. Fetch the exact target files from the current branch. Never rely on a stale local copy or old conversation snippet.
3. Make the smallest possible edit. Do not redesign or rewrite unrelated sections.
4. For writing additions, preserve the existing item schema and verify the new item is first in the intended order. Update the ticker source if the feature requires it.
5. Before moving/deleting an asset, search every HTML/CSS/JS reference and verify the replacement path.
6. Commit logically related files together. Do not parallel-write the same path.
7. After commit, re-fetch changed files and verify their blob hashes/content markers.
8. Check GitHub Pages Actions. If deployment is pending, report that honestly rather than claiming the live site is updated.
9. Check the live URL after deployment when possible. On mobile, browser cache may need a hard refresh.

## Non-negotiable preservation rules
- Keep the original visual identity unless the owner explicitly approves a redesign.
- Preserve all existing writing content, author images, contact links, social links, and working interactions.
- Never delete unknown files, duplicate-looking images, verification files, or archives without checking usage and obtaining explicit approval when deletion is destructive.
- Keep production entry files at root while Pages deploys from root.
- Do not upload demo pages over `index.html`.

## Naming and organization
- Use lowercase English kebab-case for new file and folder names.
- Put new design prototypes in `previews/`.
- Put dated/old ZIP packages in `archive/`.
- Put reusable images in `assets/`; do not duplicate an image under a new name unless there is a concrete need.
- Keep this guide and README current when repository structure changes.
