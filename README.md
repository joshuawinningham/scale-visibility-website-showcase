# ScaleVisibility — marketing site and free AI-visibility tools

**Live:** https://www.scalevisibility.com/
**Built and operated by:** [Joshua Winningham](https://www.joshwinningham.com)
**Companion repo:** [scale-visibility-app-showcase](https://github.com/joshuawinningham/scale-visibility-app-showcase) covers the authenticated audit application at app.scalevisibility.com.

> The source code for scalevisibility.com is private. This repository is a public showcase: a product overview, [architecture notes](ARCHITECTURE.md) derived from the real codebase, and [screenshots](screenshots/) of the live site. A code walkthrough is available on request via https://www.joshwinningham.com/#contact.

## What it is

ScaleVisibility is my web design practice: custom websites built so Google and AI assistants can read and cite the business, at a fixed price per build and hourly for changes after launch. This site is its public face: the service pages, a blog, the free AI visibility audit's landing page, and six free tools that check how ready a website is for search engines and AI assistants. The audit application, whose full report is also free, lives on a separate Next.js codebase; this site is a static Astro build with a few serverless endpoints behind the tools.

Everything on the site is built around one idea: a business should be a clearly defined entity that Google, ChatGPT, Claude, Gemini and Perplexity can read, index and cite. The site practises what it sells, with Organization and WebSite schema on every page, an `llms.txt`, per-page Open Graph cards and a sitemap.

## Who uses it

- **Small-business owners and marketers** who arrive from search or an AI answer, run a free tool or the free audit, read a post, and contact me through the "Talk to Josh" form.
- **Search engines and AI assistants**, which the site treats as a first-class audience: structured data, crawler access rules, and an `llms.txt` that summarises the practice and every tool.
- **Me**, as the operator: file-based content, no CMS, and a documented set of copy and design rules so the site can be changed safely in one sitting.

## My role

I own the practice and built the site solo: positioning and copy, design system, Astro implementation, the six React tool islands and their API routes, the MDX blog, structured data, analytics, and Vercel hosting. The site was migrated off a headless CMS (Sanity) to file-based content in May 2026.

## Key features

- **Six free tools** as React islands on an otherwise static site: Schema Markup Generator, llms.txt Generator, AI Crawler robots.txt Analyzer, Entity & Knowledge Graph Check, PageSpeed + Revenue Impact Calculator, and AI Visibility Check.
- **AI Visibility Check** runs one buyer-intent query against Claude, OpenAI and Gemini with live web-search grounding and reports whether the business is named or cited, behind a per-IP daily limit and a per-call web-search cap.
- **PageSpeed Calculator** proxies Google PageSpeed Insights for mobile and desktop and translates LCP delays into a projected revenue impact.
- **Free AI visibility audit** landing page that routes to the application, plus two service pages (custom website design and rebuilds, and websites for financial advisors), with every "Talk to Josh" link landing on one form.
- **MDX blog** rendered at root-level slugs, with custom rehype plugins for responsive tables and outbound-link handling, and a schema-validated content collection.
- **Search-ready output**: Organization (with founder) and WebSite JSON-LD on every page, Service, FAQPage, BreadcrumbList, ItemList and CollectionPage schema where relevant, designed 1200×630 OG cards per page, sitemap, `robots.txt`, `llms.txt`, and a long list of permanent redirects that preserve retired URLs.
- **Dark and light themes** with a toggle, a documented accent-colour system, and lazy-loaded GA4 so analytics never blocks the largest contentful paint.

## Tech stack

| Layer | Choice |
|---|---|
| Framework | Astro 6, static output with the Vercel adapter for the API routes |
| UI | Tailwind CSS v4, React 19 islands for the tools |
| Content | MDX content collection for the blog; page copy in `.astro` components; no CMS |
| Tool backends | Astro API routes on Vercel serverless: Claude, OpenAI and Gemini APIs; Google PageSpeed Insights |
| SEO | `@astrojs/sitemap`, JSON-LD in the layout, per-page OG cards, `llms.txt`, `vercel.json` redirects |
| Analytics | Google Analytics 4, deferred until after page load; Vercel Web Analytics and Speed Insights |
| Hosting | Vercel, auto-deploy on push |
| Testing and CI | Node's built-in test runner, GitHub Actions |

## Why it's built this way

- **Static site, serverless where it must be.** Pages are prerendered; only the two tool endpoints that call third-party APIs opt out of prerendering. Everything else is cacheable HTML.
- **Islands, not an app.** Each tool is one React component mounted on an otherwise static page, so a visitor who never touches a tool never downloads React.
- **Rate limits sized to the budget.** The AI check and the PageSpeed proxy carry best-effort per-IP daily caps and hard timeouts, chosen so a free tool cannot burn through API quota or spend even if a bot loops it.
- **Copy rules are written down.** The homepage lead order, what may and may not appear next to the free audit, the "no personal name in meta titles" rule and the OG-card colour check are all recorded in the repo so a change made months later does not drift.
- **Redirects are permanent decisions.** Retired routes keep permanent redirects in `vercel.json` forever; content components behind a retired route are reused on live pages rather than deleted.

## Screenshots

| | |
|---|---|
| ![Home](screenshots/01-home.png) | ![Free tools](screenshots/02-tools.png) |
| ![Schema generator](screenshots/03-schema-generator.png) | ![Free AI visibility audit](screenshots/04-audit.png) |
| ![Blog](screenshots/05-blog.png) | ![Web design service](screenshots/06-web-design.png) |

## Source and walkthrough

The production repository is private because it contains the practice's positioning work, tool prompts and API integrations. I am happy to walk through the islands, the endpoints and the SEO setup on a call: **https://www.joshwinningham.com/#contact**.
