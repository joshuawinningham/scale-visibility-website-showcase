# ScaleVisibility website — architecture notes

These notes describe the real site as of December 2026. They are derived from the private codebase; nothing here is aspirational. The authenticated audit application (app.scalevisibility.com) is a separate Next.js codebase and is documented in [scale-visibility-app-showcase](https://github.com/joshuawinningham/scale-visibility-app-showcase).

## 1. System overview

scalevisibility.com is one Astro 6 project deployed to Vercel with the Vercel adapter. Output is static: every page is prerendered at build time. Two API routes set `prerender = false` and run as serverless functions because they call third-party APIs on the visitor's behalf.

```mermaid
flowchart LR
    subgraph Repo["Astro 6 project"]
        L[Layout.astro<br/>head, Organization + WebSite JSON-LD,<br/>per-page schema, GA4, theme]
        P["Pages<br/>home, web-design, websites-for-financial-advisors,<br/>audit, talk, tools/*, blog, [slug]"]
        I[React islands<br/>six tools]
        C[MDX blog collection<br/>src/content/blog]
        R[rehype plugins<br/>table wrapper, external links]
        A[API routes<br/>ai-visibility-check, psi-proxy]
    end

    B[astro build] --> V[Vercel<br/>static pages + 2 serverless functions]
    Repo --> B
    V --> U[Visitor]
    U -->|island fetch| A
    A --> AI[Claude, OpenAI, Gemini<br/>with web-search grounding]
    A --> PSI[Google PageSpeed Insights]
    U -->|Formspree| F[Talk to Josh form]
    U -->|deferred gtag.js| GA[GA4]
    U --> VA[Vercel Web Analytics<br/>and Speed Insights]
    V --> SE[Search engines and AI crawlers<br/>sitemap, robots.txt, llms.txt, JSON-LD]
    U -->|free audit CTA| APP[app.scalevisibility.com]
```

## 2. Routes

| Route | Purpose |
|---|---|
| `/` | Homepage: hero, work-with-Josh block, SEO advantage, AI-search-ready, free-tools callout, about, contact form |
| `/web-design/` | Website design and rebuild service page with Service and FAQ schema and embedded work, case-study and studio sections |
| `/websites-for-financial-advisors/` | Vertical build page for independent financial advisors with Service, FAQ and Breadcrumb schema |
| `/audit/` | Free AI visibility audit landing page; CTAs hand off to the application |
| `/talk/` | The single conversation door: short Formspree form with `?want=` preselection and a GA4 event on success |
| `/tools/` and `/tools/<tool>/` | Tools index (ItemList + Breadcrumb schema) and six tool pages |
| `/blog/` and `/<slug>/` | Blog listing and posts; posts render at root-level slugs |
| `/privacy/`, `/terms/` | Legal pages |
| `/api/tools/ai-visibility-check` | Serverless: runs the AI Visibility Check |
| `/api/tools/psi-proxy` | Serverless: proxies PageSpeed Insights |

Trailing slashes are enforced in both `astro.config.mjs` and `vercel.json`. Retired routes (`/services/`, `/web-design-scottsdale/`, `/ai-seo-phoenix/`, `/work/`, `/agency/`, `/case-studies/`, `/about-us/`, `/monitoring/`, `/quote/`, `/contact/`, `/fractional-*`, `/tools/entity-audit/`, `/blog/<slug>`) keep permanent redirects in `vercel.json`.

## 3. Layout and head

`Layout.astro` takes a title, description, OG image, optional `noindex` and an `extraSchema` array. It emits canonical and Open Graph tags, an **Organization** schema (with founder as a Person and a ContactPoint) and a **WebSite** schema on every page, then any page-specific schema objects passed in (Service, FAQPage, BreadcrumbList, ItemList, CollectionPage). GA4 is bootstrapped inline but `gtag.js` is appended only after the window `load` event. Fonts (Inter, Outfit) are preloaded from Google Fonts. A theme toggle switches light and dark palettes driven by CSS custom properties, with one accent token that every OG card and gradient is checked against. Vercel Web Analytics and Speed Insights render at the end of the layout, alongside GA4.

## 4. Content

- **Page copy** lives in the `.astro` pages and their `components/content/*` components. There is no CMS; the site migrated off Sanity in May 2026.
- **Blog** is an Astro content collection loaded from `src/content/blog/` (Markdown or MDX files) with a zod schema: title, excerpt, publish date, cover image, categories, per-post SEO overrides, an optional closing-CTA variant and a draft flag. Eighteen published posts as of December 2026.
- Two custom rehype plugins run on Markdown and MDX: one wraps tables for horizontal scrolling on phones, one marks outbound links with `rel` and `target` attributes.

## 5. The free tools

Each tool is a React 19 island with its logic split into a pure builder module (`schemaBuilders.ts`, `llmsTxtBuilder.ts`, `robotsTxtAnalyzer.ts`, `entityBuilder.ts`, `psiBuilder.ts`) and a component that owns the form state. Four tools run entirely in the browser; two call an API route.

| Tool | Where the work happens |
|---|---|
| Schema Markup Generator | Browser: builds LocalBusiness, Organization, Service and FAQ JSON-LD |
| llms.txt Generator | Browser: assembles a spec-conformant `llms.txt` |
| AI Crawler robots.txt Analyzer | Browser: parses the file, reports which AI crawlers are allowed or blocked, and generates a corrected file that keeps sitemaps and custom rules |
| Entity & Knowledge Graph Check | Browser: scores entity clarity and generates Organization schema with `sameAs` and `knowsAbout` |
| PageSpeed + Revenue Impact Calculator | `/api/tools/psi-proxy` calls PageSpeed Insights for mobile and desktop; the browser converts LCP into projected revenue loss |
| AI Visibility Check | `/api/tools/ai-visibility-check` runs one buyer-intent query against Claude, OpenAI and Gemini with web-search grounding and detects mentions and citations of the business |

A shared `RelatedTools` component appears on every tool page, and a closing `ServiceCTA` block on every tool page and blog post leads with the free audit.

## 6. API routes and abuse controls

Both serverless routes share the same pattern:

- `export const prerender = false` so they run on Vercel functions.
- A best-effort in-memory per-IP daily limit (3 runs for the AI check, 15 calls for the PageSpeed proxy, which fires two calls per use). Cold starts reset it; the limit exists to bound cost, not to be unbeatable.
- Hard timeouts per upstream call (30 s for grounded AI calls) and a cap on web-search uses per call.
- Request validation before any upstream call, and JSON error responses the island can render.

The AI check reads the surface list and mention-detection rules from a shared types module so the island and the endpoint agree on the response shape.

The AI check's query builder and source matching have unit tests (Node's built-in test runner): the buyer question uses the visitor's own service term, a national question carries no city, bad input is rejected before any upstream call, and a cited source counts only when its hostname really is the business's domain. Since December 2026 a GitHub Actions workflow runs those tests and a full site build on every pull request and every push to `main`. It uses no secrets; Vercel still builds and deploys on its own.

## 7. Search and social plumbing

- `@astrojs/sitemap` generates the sitemap; `robots.txt` points at it; `llms.txt` summarises the practice, services and every tool with absolute URLs.
- Every page has a dedicated 1200×630 JPG OG card under `public/images/og/`; cards are versioned by filename when LinkedIn's Featured cache needs busting.
- Google Search Console is verified and GA4 is installed as described in §3.

## 8. Operating rules recorded in the repo

The private repo carries a long project notes file that records decisions rather than code: the homepage lead order and its history, which surfaces may show the free audit, that no personal name appears in meta titles, the OG-card hue check and its known false positives, the redirect list and why `/services/` now redirects to `/web-design/`, and which content components are still rendered by live pages. Those notes are why the site can be edited months apart without regressing earlier decisions.
