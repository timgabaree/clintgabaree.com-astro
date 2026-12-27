# Clint Gabaree · Design and operations

[Overview](../README.md) · [Page guide](PAGES.md) · [Release workflow](../WEBSITE-WORKFLOW/00-START-HERE.md)

## What a visitor needs

Clint’s site introduces his interests in programming, technology, chess, soccer and creative projects. The three-page design keeps navigation simple and gives future projects a stable home.

Shared site data keeps the homepage, descriptive metadata and preview image consistent. Check the visible introduction and social preview together. Confirm permission before adding personal details, photos or project links. Do not infer training consent from a public page.

### A predictable first visit

The [home page](../src/pages/index.astro) draws on [site data](../src/data/site.json). The XML generator escapes values and includes the homepage image. A new project deserves a direct page only when there is enough public material to explain it. First check that the title, description and sharing image still describe the actual page.

## How it works

[The Worker](../worker/index.ts) normalizes production host and protocol and keeps staging behind authentication. Error responses carry a noindex instruction. The [robots endpoint](../src/pages/robots.txt.ts) advertises the XML feed. The [sitemap generator](../src/pages/sitemap.xml.ts) lists the canonical routes and an image reference. These serve different audiences from the HTML site map, which a person can browse.

Use the pinned Node version and run `npm run site:check`. Exercise the homepage, privacy controls and sitemap on a narrow screen. Verify that a missing URL returns a 404 and that redirects land on the canonical HTTPS hostname. After a release, `npm run site:verify` checks production and runs the [IndexNow comparison](../WEBSITE-WORKFLOW/indexnow.mjs). The verified snapshot lets later notifications focus on changed URLs. There is no client intake or agent service in this project.

### Tracing a redirect

A visitor may arrive through an old bookmark. Check the protocol, host and final path before interpreting the content. A permanent redirect should land on the HTTPS apex. A path that has no replacement should produce a real 404 so a search engine does not mistake an error page for a second homepage. The production and staging branches in the Worker have separate tests.

### Focused verification

Check routing and the sitemap viewer. Run from the project root with the pinned Node version and dependencies installed.

```sh
node --test tests/worker.test.mjs tests/sitemap-viewer.test.mjs
```

## What the checks establish

On December 23, 2026, all 3 entries in [the live sitemap](https://clintgabaree.com/sitemap.xml) returned 200 without following redirects. Canonical URLs matched and the HTML matched the local output after trimming surrounding whitespace. This check covers the page response. It cannot establish ranking, inbox delivery or whether an assistant will cite a page.

When a page changes, update [the page guide](PAGES.md), its inbound links, metadata and sitemap together. Verify publication before notifying search engines. Compare sitemap processing with individual URL inspection. Keep historical results dated and record any exceptions separately.

## Dependency security

Astro 7.5.3 includes fixes for [dynamic tag handling](https://github.com/advisories/GHSA-mh32-jxcr-mh9f) and [Node image paths](https://github.com/advisories/GHSA-r3h5-4585-7x3w). Overrides within SVGO keep its CSS selector dependencies on patched versions. Reassess these pins when upgrading SVGO. Verify with `npm ci --ignore-scripts`, `npm audit`, `node --test tests/svg-security.test.mjs` and the production build before release.
