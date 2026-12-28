# Clearframe SEO audit

Audit date: December 28, 2026. Scope: current static project files. Production domain is intentionally unset until launch.

## Current structure

The site is a single-page application served from `index.html`; `app.js` renders the homepage, public educational routes, the learning hub, article routes, and temporary test/result screens. Public content includes free test, adults/kids guidance, reasoning topics, score/percentile guides, testing methodology, FAQ, privacy/legal pages, and five blog articles. Cloudflare Pages clean-route fallback is assumed.

## Indexing policy

- **Public:** homepage, informational guides, `/blog/`, and known `/blog/{slug}/` articles.
- **Private:** `/test/` and `/result/`. Both receive `noindex,nofollow,noarchive` in page metadata and `X-Robots-Tag` headers, plus `Cache-Control: no-store`. They have no canonical URL.
- **PDF:** generated locally as a Blob; there is no hosted report URL. `/*.pdf` receives `X-Robots-Tag: noindex,noarchive` if a PDF is ever served from the site.
- **Unknown blog slugs:** now render a noindex not-found page rather than incorrectly showing the first article.

Crawler access remains allowed so crawlers can see noindex directives. Do not disallow private routes in `robots.txt`; a robots disallow could prevent crawlers from reading those directives.

## Metadata and structured data

`pageMeta` sets a unique title, description, canonical, Open Graph title/description/URL/type, and Twitter title/description per route. The canonical uses the deployed origin. The static shell no longer contains a fake `.example` canonical. Private route handling removes canonicals. Article pages include Article and BreadcrumbList schema. The homepage and guide routes emit WebSite/WebPage schema. Do not add FAQ schema for a hoped-for Google FAQ rich result: Google currently limits that feature to well-known, authoritative government and health sites. Structured data never guarantees a rich result.

Current limitation: metadata and schema are populated after JavaScript runs. Google documents JavaScript SEO but recommends server-rendered or pre-rendered pages where practical. Many non-Google crawlers may not run the app. Consider static prerendering only if crawl/indexing evidence justifies a deployment change; preserve the current appearance and test behavior.

## Sitemap and robots

The old sitemap used a fake placeholder host. It has been replaced with a valid empty sitemap until the real hostname is known. `robots.txt` allows crawling and does not advertise a fake sitemap. Before launch, populate `sitemap.xml` with absolute HTTPS URLs for intended public routes and add the absolute sitemap URL to `robots.txt`. Never list `/test/`, `/result/`, or PDFs. Verify it in Search Console after deploy.

## Internal linking and content

Navigation and footer link to key public pages; guide sidebars and article CTAs connect related topics and the assessment. The five existing articles have expanded explanations, examples, tables or FAQs, and relevant source links. Continue adding depth only where editorial research can add real value; the priority backlog and target intents are in `CONTENT-STRATEGY.md`. Avoid near-duplicate doorway pages for every suggested keyword.

## Images and social sharing

Existing article visuals are original inline SVG illustrations with accessible labels. They are not standalone crawlable image URLs and cannot be used as reliable Open Graph/Pinterest media. A first original 1000 × 1500 SVG Pinterest graphic is in `assets/pinterest/`; export a public raster version after the final destination host is set. There are no external article images, image sitemap, or image payloads to optimize. Route-specific social titles and descriptions are present, but a real share image should be configured after production assets exist. Add descriptive `alt` text, dimensions, captions where useful, and lazy loading only for actual `<img>` assets. Pinterest save controls are not active because a publicly reachable raster media URL is not yet available.

## Performance and accessibility

The app has no image downloads, analytics, or third-party scripts beyond Google Fonts. Existing CSS includes responsive layouts, visible focus styling, and reduced-motion handling. Native buttons support keyboard activation. Review the radio-group keyboard interaction and `aria-current` route behavior during an accessibility pass. No design changes were made. The largest avoidable network request is the external Google Fonts stylesheet; self-hosting fonts could improve privacy and connection resilience but needs licensed font files.

## Cloudflare and security

`_headers` now applies `nosniff`, strict-origin referrer policy, frame denial, and a restrictive Permissions-Policy. Private routes are no-store and noindex. No CSP is set because current HTML uses inline styles extensively and fonts are loaded from Google; a useful CSP needs a separate compatibility pass. The only user-controlled values are fixed option indexes. Answers remain in sessionStorage and PDF content is assembled locally. No secrets or server-side result store were found.

## Remaining launch work

1. Configure the production HTTPS hostname.
2. Populate sitemap absolute URLs and add its absolute URL to `robots.txt`.
3. Create and host a real Open Graph image and per-article Pinterest raster graphics; then add `og:image` and `twitter:image`.
4. Consider pre-rendering public routes if crawl testing shows the client-rendered pages are not being indexed.
5. Check deployed response headers and Search Console after publication.

## References

- [Google JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics)
- [Google image SEO best practices](https://developers.google.com/search/docs/appearance/google-images)
- [Google structured data policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies)
- [Google FAQ rich result changes](https://developers.google.com/search/blog/2023/08/howto-faq-changes)
