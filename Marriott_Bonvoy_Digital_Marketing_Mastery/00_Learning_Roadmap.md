# Learning Roadmap

## Goal

Build technical mastery of digital marketing for a Marriott Bonvoy-like business across acquisition, measurement, privacy, personalization, loyalty, booking, and AI.

The north star is simple:

```text
More profitable direct bookings with trustworthy measurement and better guest lifetime value.
```

## Level 1: Starter

Target outcome: You can follow business and engineering conversations without feeling lost.

### Topics

| Area | Learn |
|---|---|
| Business | OTA, direct booking, RevPAR, ADR, CPA, ROAS, CLV |
| SEO | Crawling, indexing, ranking, sitemap, robots.txt, schema |
| Performance | LCP, INP, CLS, image optimization, JS weight |
| Analytics | Page view, event, session, conversion, user |
| GTM | Tags, triggers, variables, data layer |
| Privacy | Consent, cookies, first-party data |
| Experimentation | Control, variant, sample size, significance |
| Paid media | Pixel, click ID, conversion, retargeting |
| Loyalty | Enrollment, tier, points, repeat booking |
| AI | RAG, content generation, recommendations |

### Starter Milestones

- Explain why direct bookings are more profitable than OTA bookings.
- Explain how SEO and page speed affect revenue.
- Read a basic `dataLayer.push()` event and understand what it tracks.
- Explain why consent affects analytics accuracy.
- Explain how a server-side conversion API differs from a browser pixel.

## Level 2: Medium

Target outcome: You can implement, debug, and design small-to-medium pieces of the marketing platform.

### Topics

| Area | Learn |
|---|---|
| Large-site SEO | Canonicals, crawl budget, faceted navigation, international SEO |
| Rendering | SSR, SSG, ISR, CSR SEO trade-offs |
| Schema | Hotel, Offer, Review, FAQPage, BreadcrumbList |
| Event design | Naming conventions, required fields, versioning, deduplication |
| Measurement | Attribution models, funnel analysis, drop-off debugging |
| Consent | Consent mode, tag blocking, regional rules |
| Identity | Anonymous ID, logged-in ID, loyalty ID, email hash |
| Experimentation | Bucketing, feature flags, guardrail metrics, SRM |
| Paid media | CAPI, Enhanced Conversions, audience sync, offline conversions |
| Lifecycle | Segments, journeys, churn prevention, abandoned booking recovery |

### Medium Milestones

- Design a hotel page SEO template that supports schema, canonical tags, and `hreflang`.
- Design a booking funnel event schema from search to confirmation.
- Explain why last-click attribution can mislead the business.
- Build an A/B testing plan with primary metric, guardrails, and sample size.
- Explain how consent flows affect GTM, GA4, paid media, and CDP events.

## Level 3: Pro

Target outcome: You can reason like an architect and connect technology choices to revenue, risk, and organizational scale.

### Topics

| Area | Learn |
|---|---|
| Enterprise data | Event ingestion, streaming, warehouse, CDP, CRM, governance |
| Incrementality | Holdouts, geo experiments, lift tests, media mix modeling |
| Privacy architecture | Data minimization, auditability, deletion, clean rooms |
| Experimentation platform | Assignment service, exposure logging, metric computation |
| Personalization | Real-time decisions, model serving, feature stores, fallback logic |
| Revenue integration | CRS, inventory, pricing, availability, offer eligibility |
| AI systems | RAG, vector search, content QA, hallucination checks, evaluation |
| Reliability | Idempotency, retries, observability, data quality alerts |

### Pro Milestones

- Design an end-to-end marketing data platform from web event to executive KPI.
- Design server-side conversion tracking with consent, deduplication, and retries.
- Design a personalization platform that does not break SEO or privacy requirements.
- Design an experiment platform that supports feature flags, exposure events, and guardrail metrics.
- Explain which engineering project should be prioritized by incremental margin, not just traffic.

## 12-Week Study Plan

| Week | Focus | Output |
|---|---|---|
| 1 | Marriott business model and KPIs | One-page KPI cheat sheet |
| 2 | Technical SEO basics | SEO audit checklist |
| 3 | Large-site SEO and rendering | Hotel page architecture notes |
| 4 | Core Web Vitals | Performance debugging checklist |
| 5 | Analytics and data layer | Booking funnel event schema |
| 6 | Consent, identity, and CDP | Privacy-safe tracking design |
| 7 | Attribution and incrementality | Attribution vs lift comparison |
| 8 | Experimentation | A/B test design template |
| 9 | Personalization | Segment and decisioning design |
| 10 | Paid media infrastructure | CAPI architecture diagram |
| 11 | Loyalty and lifecycle | Bonvoy lifecycle journey map |
| 12 | AI and interview prep | Two full system design answers |

## What Mastery Looks Like

You can hear a business problem like:

> OTA mix is increasing and direct booking conversion is down in mobile search traffic.

And translate it into a technical investigation:

- Is SEO traffic down for high-intent destination pages?
- Did Core Web Vitals regress on mobile?
- Are hotel pages rendering complete crawlable HTML?
- Did tracking break after a release?
- Are consent rules suppressing conversion measurement?
- Did paid media lose optimization signals?
- Is price/rate availability mismatched across channels?
- Are loyalty offers visible and eligible?
- Do experiments show funnel friction?

That translation skill is the real superpower.

