# mezuzah-standard — recovered source

**This is a holding area, not part of this project.** These files belong to the
separate `mezuzah-standard` Vercel project and are staged here only so they are
not lost. Move them to their own repository and delete this directory.

## Why this exists

The Vercel project `mezuzah-standard` (team `rmbh`) has no git source. Every
deployment was made from a CLI session, so the source existed only on a machine
that no longer exists. The live site is also unreachable — the current
production deployment returns `401 Unauthorized` behind HTTP Basic auth added by
a `middleware.js` file.

The previous deployment predates that middleware and is still publicly
reachable, so the site was recovered from it over HTTP.

## Provenance

| | |
|---|---|
| Recovered from | `mezuzah-standard-1zbevxkl8-rmbh.vercel.app` |
| Deployment | `dpl_EQWpURvo2Dst87sE1EPcJbEqXcKD` |
| Deployed | 2026-06-15 |
| Recovered | 2026-08-07 |
| Files in that deployment | 17 |
| Files recovered here | 14 |

## What is here

Ten static HTML pages, each carrying three JSON-LD blocks (Article,
ItemList/HowTo, FAQPage), plus `sitemap.xml`, `robots.txt`, and `llms.txt`.

All internal links resolve within the set — no orphans, no dead links. All
canonical URLs point at `https://mezuzah-standard.vercel.app`.

## What is missing

- **`vercel.json`** — Vercel does not serve config files, so it could not be
  fetched. Clean URLs are in use (`/404.html` returns a 308), so the original
  almost certainly set `cleanUrls`. Rewrite and header rules, if any, are lost.
- **`middleware.js`** — the Basic auth layer from the 2026-06-27 deployment.
  Not served as source, and not present in this older deployment anyway.

That accounts for the 17 vs 14 file difference.

## Known staleness

This copy is from 2026-06-15. The current production deployment
(`dpl_6bAXhzMCxM4xbBAzjm61egqWrHzM`, 2026-06-27) is locked behind Basic auth and
could not be compared. If content was edited in that deploy alongside adding the
middleware, those edits are not reflected here.

To close the gap, either remove `middleware.js` and redeploy, or supply the
Basic auth credentials, then diff the live pages against these.

## Restoring

The pages are plain static HTML with no build step. To deploy, drop them in a
directory with a `vercel.json` enabling clean URLs and run `vercel deploy`. The
`.html` extensions here map to extensionless routes (`what-is-a-mezuzah.html`
serves `/what-is-a-mezuzah`).
