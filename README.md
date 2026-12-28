# Clearframe IQ Test Website

Clearframe is a static, client-rendered educational website with an informal 15-question reasoning assessment, public learning pages, and a browser-generated result PDF. It does not provide a validated clinical IQ score.

## Local development

No package installation or build step is required. Serve this folder with any static HTTP server, then open its local URL. For example, with Python installed:

```powershell
py -m http.server 8000
```

Open `http://localhost:8000/`. Direct clean routes are supported by Cloudflare Pages’ SPA fallback; use a local server that falls back to `index.html` when checking nested paths.

## Test behavior

The question bank in `app.js` contains exactly 15 original items: 4 pattern, 4 verbal, 4 logic, and 3 numerical. Answers are equally weighted. The score maps 0–15 correct to an illustrative 55–145 range; the percentile uses a theoretical normal curve. The result is not normed or validated. Test answers are held in tab-scoped `sessionStorage`. The optional PDF is built in the browser and is never uploaded by this app.

## Important files

- `index.html` – app shell, font loading, baseline metadata.
- `app.js` – question bank, routes, page content, scoring, and client-side PDF generation.
- `styles.css` – approved visual design and responsive behavior.
- `robots.txt`, `sitemap.xml`, `_headers`, `_redirects` – crawler, routing, and response-header configuration.
- `SEO-AUDIT.md` – current indexing and technical SEO notes.
- `CONTENT-STRATEGY.md` – evidence-aware editorial backlog and research notes.
- `PINTEREST-STRATEGY.md` – boards, pin plans, graphics, and measurement.

## Cloudflare Pages deployment

Deploy the folder as a static site with no build command and no output directory. Keep SPA fallback behavior enabled so routes such as `/blog/what-is-iq/` serve the app shell. `_headers` adds baseline security headers, disables caching for test/result routes, and sends `X-Robots-Tag` on private routes and PDF requests. HTTPS is provided by Cloudflare when a Pages or custom domain is configured.

### Production domain and sitemap

The production domain was intentionally left unset. Before launch, replace the empty `sitemap.xml` with absolute URLs using the final HTTPS hostname for the homepage, public guides, `/blog/`, and the five current articles. Keep `/test/`, `/result/`, PDFs, and temporary/private URLs out. Add the final absolute sitemap URL to `robots.txt` and submit it in Search Console. The app sets canonical URLs from the browser’s deployed origin after JavaScript runs; for a custom-domain-only canonical policy, set a single production base URL in `pageMeta` and ensure the initial HTML matches it.

## SEO and public pages

Public guides are defined in `publicPages` in `app.js`; blog posts are in `posts`. Each route gets a title, description, canonical URL, Open Graph title/description/URL/type, and Twitter title/description. Pages are rendered client-side. Keep clean URLs, unique titles, useful page text, and links between relevant guides. Article schema and breadcrumbs are emitted for articles. Google’s FAQ rich result is limited to well-known authoritative government and health sites, so FAQ schema is not added to this general educational site.

## Private result and PDF protection

`/test/` and `/result/` are marked `noindex,nofollow,noarchive` in page metadata and receive `X-Robots-Tag` plus `Cache-Control: no-store` from `_headers`. They have no canonical URL and are omitted from the sitemap. Do not add user-specific scores to URLs, analytics, metadata, or server storage. The PDF is generated as a browser Blob and has no public URL.

## Blog and Pinterest maintenance

The learning hub currently has five original articles. Use `CONTENT-STRATEGY.md` to prioritize further articles by intent and usefulness. Verify research claims against primary or authoritative sources, keep references visible, and update article dates only when content is meaningfully reviewed. Use `PINTEREST-STRATEGY.md` to prepare original vertical graphics and accurate pin copy. Add save links only after final public image and destination URLs are available; never put them on test/result screens.

## Updating the site

Preserve the current visual system and 15-item test. When editing the question bank, keep the scoring methodology page synchronized. After route or metadata changes, check internal links, page titles, canonical/noindex behavior, schema JSON, mobile layout, test navigation, scoring, result rendering, and PDF download. No external analytics or personal-data collection is currently configured.
