# Interview Playbook

## Technical Pre-Note

Use this doc to practice translation.

A strong answer should move smoothly through four layers:

```text
Business problem
  -> user journey
    -> system/data design
      -> metric, risk, and trade-off
```

If you sound only technical, you may miss the business goal. If you sound only business-focused, you may miss the engineering depth. The winning pattern is to connect both in every answer.

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | How To Use It In Answers |
|---|---|---|
| Acquisition | Bringing users in | Discuss SEO, paid, email, app |
| Conversion | Desired user action | Tie to booking/signup metrics |
| Retention | Users return later | Tie to Bonvoy and CRM |
| ROAS/CPA | Paid media efficiency | Mention conversion signal quality |
| Personalization | Relevant experience | Mention consent and measurement |
| Attribution | Credit assignment | Contrast with incrementality |
| Incrementality | Causal lift | Mention holdouts/lift tests |
| Guardrails | Safety metrics | Revenue, privacy, performance, errors |

## Marketing Warm-Up

Interviewers may use marketing language to test whether you can translate business goals into engineering systems.

Quick decoder:

| If They Say | They Usually Mean |
|---|---|
| Improve acquisition | Bring more qualified users in |
| Improve conversion | More users complete the desired action |
| Improve retention | More users return later |
| Improve ROAS | Paid media should generate more revenue per dollar |
| Improve personalization | Show more relevant experiences to the right users |
| Improve measurement | Make data trustworthy enough for decisions |

Method to remember: always answer with business goal, user journey, system design, measurement, and trade-offs.

## The Core Story

Use this as your default framing:

> For a Marriott Bonvoy-like business, digital marketing engineering is about increasing profitable direct demand. I would focus on SEO discoverability, fast and trustworthy booking experiences, privacy-safe first-party data, accurate measurement, experimentation, paid media signal quality, loyalty lifecycle growth, and AI-driven relevance.

## The Senior Engineer Translation Skill

| Business Ask | Technical Interpretation |
|---|---|
| Increase direct bookings | Improve SEO, app/web funnel, loyalty offers, paid efficiency |
| Reduce OTA dependency | Capture demand earlier and convert through owned channels |
| Improve ROAS | Fix conversion tracking, landing pages, audiences, incrementality |
| Grow Bonvoy | Improve enrollment, activation, personalization, lifecycle journeys |
| Improve personalization | Build identity, consent, decisioning, and measurement |
| Better analytics | Event taxonomy, pipelines, dashboards, quality checks |
| Use AI | Apply RAG/recommendations/content with evaluation and guardrails |

## 30-Second Answer

> I think about digital marketing engineering as a revenue system. Users discover Marriott through SEO, ads, email, or app channels. The site needs to render fast, be crawlable, capture accurate events, respect consent, and guide users through search, rates, checkout, and loyalty enrollment. Downstream, those events power analytics, CDP, paid media conversion APIs, CRM journeys, experiments, and personalization. The final goal is more profitable direct bookings and higher Bonvoy lifetime value.

## System Design Prompt 1: Design Marketing Analytics

### Strong Answer

1. Define business goals: direct bookings, revenue, loyalty enrollment, CPA, ROAS.
2. Create event taxonomy across landing, search, hotel detail, rate, checkout, booking, and loyalty.
3. Implement a data layer for web/app events.
4. Use tag manager/SDK plus server-side collection.
5. Store raw events in a warehouse and activate profiles in a CDP.
6. Respect consent and avoid raw PII.
7. Add deduplication using booking ID or event ID.
8. Monitor event volume, missing fields, conversion anomalies, and vendor failures.

### Trap To Avoid

Do not say "just add GA4." Enterprise measurement needs contracts, data quality, consent, pipelines, and business definitions.

## System Design Prompt 2: Improve Technical SEO For Marriott

### Strong Answer

1. Audit crawlability, indexability, canonical tags, and sitemap coverage.
2. Ensure hotel and destination pages render important content in initial HTML.
3. Add structured data for Hotel, Offer, Review, FAQPage, and BreadcrumbList.
4. Fix Core Web Vitals by template, especially mobile LCP and INP.
5. Control faceted navigation and URL parameters to avoid crawl waste.
6. Implement correct `hreflang` for international pages.
7. Measure rankings, impressions, CTR, organic sessions, direct bookings, and revenue.

### Trap To Avoid

Do not focus only on keywords. For large sites, technical architecture often matters more than keyword tweaks.

## System Design Prompt 3: Design Server-Side Conversion Tracking

### Strong Answer

1. Capture campaign IDs and click IDs on landing.
2. Persist IDs through the booking journey where allowed.
3. Emit backend booking-complete events from the source of truth.
4. Check consent and regional rules before sending to platforms.
5. Send conversion payloads through platform APIs.
6. Deduplicate with shared event IDs.
7. Retry failed API calls with idempotency.
8. Monitor match rate, API errors, event lag, and conversion volume.

### Trap To Avoid

Do not send every booking to every platform. Consent and eligibility matter.

## System Design Prompt 4: Design A/B Testing Platform

### Strong Answer

1. Define experiment config: eligibility, allocation, variants, metrics.
2. Use deterministic bucketing so users see consistent variants.
3. Log exposure only when the user actually sees the experience.
4. Join exposure to downstream outcomes like bookings or signup.
5. Track guardrails such as revenue, errors, and Core Web Vitals.
6. Detect sample ratio mismatch.
7. Support kill switches and gradual rollout.
8. Report results with confidence, sample size, and business impact.

### Trap To Avoid

Do not measure only clicks. For Marriott, bookings, revenue, loyalty, and guardrails matter.

## System Design Prompt 5: Design Personalization For Bonvoy

### Strong Answer

1. Define placements: homepage, hotel detail, rate page, email, app.
2. Use first-party signals: loyalty tier, search intent, booking history, location, preferences.
3. Check consent and eligibility before decisions.
4. Start with rules and segments, then add ML ranking where useful.
5. Use a decisioning service that returns content and logs exposure.
6. Provide fallback content for anonymous or opted-out users.
7. Measure impact with A/B tests or holdouts.
8. Guard against latency, privacy issues, and unfair targeting.

### Trap To Avoid

Do not personalize SEO-critical pages in a way that hides important crawlable content.

## System Design Prompt 6: Design Loyalty Lifecycle Marketing

### Strong Answer

1. Model lifecycle stages from anonymous visitor to loyal repeat guest.
2. Connect web/app behavior, booking history, loyalty profile, and CRM engagement.
3. Build consent-aware segments such as new member, lapsed member, high-value member.
4. Activate across email, push, app, web, and paid media.
5. Add suppression for already-booked or opted-out users.
6. Use frequency caps to prevent fatigue.
7. Measure enrollment, activation, repeat booking, direct booking, and CLV.
8. Use holdouts to prove lifecycle campaigns are incremental.

### Trap To Avoid

Do not optimize only email opens. A campaign can get opens and still fail to drive profitable bookings.

## System Design Prompt 7: Use AI In Marriott Digital Marketing

### Strong Answer

1. Pick a concrete use case: RAG concierge, semantic search, content generation, or recommendations.
2. Identify trusted data sources such as CMS, hotel facts, policies, offers, and loyalty rules.
3. Use RAG for factual answers and avoid unsupported generation.
4. Add safety, brand, and compliance checks.
5. For personalization, check consent and eligibility before using profile data.
6. Evaluate quality with golden datasets and production feedback.
7. Measure business impact with experiments: conversion, engagement, support deflection, or content velocity.

### Trap To Avoid

Do not pitch AI as magic. Tie it to retrieval, evaluation, guardrails, and ROI.

## Senior-Level Phrases

Use these naturally:

- "I would separate attribution reporting from incrementality measurement."
- "I would make booking confirmation the source of truth for revenue events."
- "I would treat consent state as part of the event contract, not just a UI banner."
- "I would monitor tracking like production infrastructure because bad data creates bad spend."
- "I would start rules-based for personalization, then graduate to ML once measurement and identity are reliable."
- "I would optimize by page template and market, not only site-wide averages."
- "I would use holdouts to prove lifecycle or retargeting impact."

## Red Flags In Your Own Answers

Avoid saying:

- "Just add tracking."
- "Just use GA4."
- "AI can generate all the pages."
- "Last-click tells us what works."
- "More traffic is always better."
- "Personalization always improves conversion."
- "Consent is handled by the cookie banner."

Better replacements:

- "I would define an event contract and validate data quality."
- "GA4 can be one destination, but the source event pipeline should be owned."
- "AI content needs grounding, QA, and performance monitoring."
- "Attribution is directional; incrementality proves causal lift."
- "Traffic quality and margin matter more than volume alone."
- "Personalization needs experiments and guardrails."
- "Consent must flow through collection, storage, activation, and deletion."

## Final Memory Map

```text
SEO brings demand.
Performance keeps users.
Analytics explains behavior.
Consent protects trust.
Identity enables relevance.
Experiments prove causality.
Paid media buys demand.
Incrementality proves value.
Loyalty creates repeat demand.
Booking systems realize revenue.
AI scales relevance.
```

## Best Closing Line

> I would prioritize the projects that increase profitable direct bookings, improve measurement trust, and grow Bonvoy lifetime value while staying privacy-safe and operationally reliable.
