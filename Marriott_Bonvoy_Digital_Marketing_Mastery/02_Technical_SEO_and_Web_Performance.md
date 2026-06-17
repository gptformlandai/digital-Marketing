# Technical SEO and Web Performance

## Technical Pre-Note

This is the most naturally engineering-heavy marketing topic.

Before reading deeply, map SEO to things you already know:

- Crawlers are automated clients reading your HTML.
- Indexing depends on status codes, metadata, links, rendering, and directives.
- Rankings can be affected by content quality, speed, structure, and trust signals.
- Large-site SEO problems are often template, routing, caching, and data problems.
- Core Web Vitals are production performance metrics, not marketing fluff.

Your engineer instinct should be: "Can a bot and a mobile user both load, understand, and act on this page quickly?"

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| SEO | Getting organic search visibility | HTML, routing, metadata, performance |
| Search intent | What user wants from query | Page content and landing page match |
| Keyword | Search phrase | Content targeting and reporting |
| SERP | Search results page | Title, meta, schema influence click behavior |
| Organic CTR | Click rate from search result | Metadata and rich result quality |
| Crawl/index/rank | Search engine discovery path | Status codes, SSR, links, directives |
| Schema markup | Machine-readable page meaning | JSON-LD in page template |
| Core Web Vitals | Google/user experience metrics | LCP, INP, CLS performance work |

## Marketing Warm-Up

SEO is marketing through discoverability.

The marketing idea is simple:

```text
User has intent
  -> searches Google
    -> sees Marriott result
      -> clicks
        -> books directly
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| Search intent | What the user really wants |
| Keyword | Words the user types |
| SERP | Google results page |
| Organic traffic | Free search traffic |
| CTR | Percent who click after seeing the result |
| Rich result | Enhanced Google result with ratings, price, FAQ, etc. |

Marketing method to remember: SEO is not only "rank for keywords." It is matching user intent with a useful, trustworthy, fast, crawlable page.

## Core Intuition

SEO is how search engines discover, understand, trust, and rank your pages.

For a Marriott-scale site, SEO is not a blog trick. It is large-scale software architecture.

```text
Crawlable pages
  -> indexable content
    -> relevant rankings
      -> organic traffic
        -> direct bookings
          -> avoided OTA commissions
```

## Starter: Search Engine Basics

| Concept | Meaning |
|---|---|
| Crawling | Search bots fetch URLs and read HTML |
| Indexing | Search engines store pages in their search database |
| Ranking | Search engines decide which indexed pages best answer a query |
| Sitemap | A file listing important URLs |
| robots.txt | A file guiding crawlers on what not to crawl |
| Canonical tag | Points to the preferred version of duplicate-like pages |
| Noindex | Allows crawling but prevents indexing |
| Schema | Machine-readable structured data |

## Marriott-Relevant SEO Surfaces

| Page Type | SEO Purpose |
|---|---|
| Hotel detail page | Rank for property and local hotel searches |
| Destination page | Rank for "hotels in city" and travel-planning queries |
| Offer page | Rank for seasonal deals and package searches |
| Brand page | Rank for brand-specific searches like Ritz-Carlton or Moxy |
| Loyalty page | Rank for Bonvoy points, tiers, credit cards |
| FAQ/support page | Capture high-intent informational queries |

## Medium: Rendering Strategy

| Strategy | How It Works | SEO Fit |
|---|---|---|
| SSR | Server returns complete HTML per request | Strong for dynamic SEO pages |
| SSG | Pages built ahead of time | Strong for mostly static content |
| ISR | Static pages refresh incrementally | Strong for large catalogs with updates |
| CSR | Browser JavaScript builds content | Risky if important content is not in initial HTML |

### Rule Of Thumb

Important SEO content should be present in the initial HTML:

- Hotel name
- Address
- Destination
- Main description
- Amenities
- Review summary
- Breadcrumbs
- Canonical URL
- Structured data
- Important internal links

## Structured Data

Structured data helps Google understand entities like hotels, offers, reviews, FAQs, and breadcrumbs.

### Common Types

| Schema Type | Use |
|---|---|
| Hotel | Property-level details |
| Offer | Price, availability, package, rate |
| AggregateRating | Review score and count |
| Review | Individual reviews when allowed |
| FAQPage | Frequently asked questions |
| BreadcrumbList | Navigation hierarchy |
| LocalBusiness | Local entity signals |

### Example

```json
{
  "@context": "https://schema.org",
  "@type": "Hotel",
  "name": "Example Marriott Downtown",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "100 Main Street",
    "addressLocality": "Chicago",
    "addressRegion": "IL",
    "addressCountry": "US"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "reviewCount": "2340"
  },
  "offers": {
    "@type": "Offer",
    "price": "299",
    "priceCurrency": "USD",
    "availability": "https://schema.org/InStock"
  }
}
```

## Large-Site SEO Architecture

Marriott-scale SEO is hard because the site may have:

- Thousands of properties
- Many brands
- Many destination pages
- Many languages and regions
- Many filters
- Many offers and packages
- Many duplicate or near-duplicate URLs

## Pro: Crawl Budget

Crawl budget is the search engine's practical limit on how many URLs it crawls from your site in a period.

### Crawl Waste Sources

| Source | Example | Fix |
|---|---|---|
| Faceted navigation | `?pool=true&pet=true&sort=price` | Block, canonicalize, or limit indexable combinations |
| Duplicate parameters | Tracking query strings | Canonical tags and parameter handling |
| Infinite calendars | Endless date combinations | Disallow or noindex low-value URLs |
| Thin pages | Empty destination pages | Improve content or noindex |
| Internal search pages | Site search result URLs | Usually noindex |
| Outdated offers | Expired promotion pages | Redirect, update, or noindex |

## International SEO

International hotel sites need language and region targeting.

### Key Concepts

| Concept | Purpose |
|---|---|
| `hreflang` | Tells Google equivalent pages for language/region |
| Regional URLs | `/en-us/`, `/en-gb/`, `/ja-jp/` |
| Canonical consistency | Avoid pointing every language to one English canonical |
| Localized content | Currency, address format, language, local search intent |

### Common Trap

Do not treat translation as international SEO. A Japanese page needs correct language, regional URLs, local content, localized schema, and valid `hreflang`.

## Core Web Vitals

| Metric | Measures | Common Causes | Fixes |
|---|---|---|---|
| LCP | Main content load speed | Large images, slow server, blocking CSS/JS | Image optimization, CDN, SSR, caching |
| INP | Responsiveness to interaction | Long JS tasks, heavy hydration | Code splitting, reduce main-thread work |
| CLS | Visual stability | Missing image dimensions, late ads, font shifts | Reserve space, preload fonts, stable layouts |

## Performance Checklist

- Use modern image formats and responsive sizes.
- Preload the hero image only when it is truly the LCP element.
- Avoid shipping unnecessary JavaScript to SEO landing pages.
- Cache content aggressively where safe.
- Use CDN and edge caching for static assets.
- Reserve layout space for images, banners, and widgets.
- Measure mobile separately from desktop.
- Track performance by page template, not just site average.

## SEO Release Checklist

Before launching a new page template:

- Page returns `200` for canonical URL.
- Important content exists in initial HTML.
- Canonical tag is correct.
- Robots directives are correct.
- Structured data validates.
- Sitemap includes important URLs.
- Internal links point to the page.
- `hreflang` is correct for localized pages.
- Mobile performance is acceptable.
- Page does not create crawl traps through filters or parameters.

## Failure Modes

| Failure | User/Search Impact | Business Impact |
|---|---|---|
| CSR-only hotel content | Google may not index key content | Organic traffic loss |
| Bad canonical tags | Wrong page ranks or pages disappear | Direct booking loss |
| Broken `hreflang` | Wrong region/language shown | Lower conversion |
| Slow LCP | Users bounce and rankings can suffer | Lower conversion |
| Bad CLS | Users misclick or lose trust | Funnel drop-off |
| Unbounded filters | Crawl budget wasted | Important pages missed |

## Interview Answer Pattern

If asked how to improve SEO for Marriott:

1. Start with crawlability and indexability.
2. Ensure hotel and destination pages render complete HTML.
3. Add structured data for hotels, offers, ratings, FAQs, and breadcrumbs.
4. Control crawl budget with sitemaps, canonicals, robots, and faceted navigation rules.
5. Improve Core Web Vitals by template.
6. Validate international SEO with `hreflang` and localized content.
7. Measure impact through rankings, organic sessions, CTR, direct bookings, and revenue.
