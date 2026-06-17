# Scenario-Based Mastery Drills

## Technical Pre-Note

Use each scenario as a debugging simulation.

For every scenario, force yourself to separate:

- Real user behavior vs broken measurement
- Acquisition issue vs conversion issue
- Frontend issue vs backend issue
- Source-of-truth data vs dashboard data
- Temporary mitigation vs permanent fix
- Business impact vs technical symptom

The goal is not to memorize answers. The goal is to build a diagnostic reflex.

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Scenario Use |
|---|---|---|
| OTA mix | Share of bookings through OTAs | Margin and direct booking diagnosis |
| Organic traffic | Free search visits | SEO and tracking diagnosis |
| ROAS | Revenue per ad dollar | Paid media quality diagnosis |
| Retargeting | Ads to prior visitors | Incrementality and waste diagnosis |
| Funnel drop-off | Users leaving before booking | UX, performance, checkout diagnosis |
| Enrollment | Joining Bonvoy | Loyalty activation diagnosis |
| Suppression | Excluding users from messages/ads | CRM and audience freshness diagnosis |
| Source of truth | Most reliable business record | Analytics vs finance reconciliation |

## Marketing Warm-Up

Most scenarios start with a marketing symptom, not a technical stack trace.

Quick decoder:

| Symptom | Marketing Meaning | Technical Angle |
|---|---|---|
| OTA mix up | More bookings through costly third parties | SEO, paid search, direct funnel, loyalty |
| ROAS down | Ads appear less efficient | CAPI, attribution, landing pages, audiences |
| Conversion down | Users are not completing action | Performance, UX, rates, checkout, errors |
| Enrollment up, repeat flat | Signups are not becoming loyalty value | Activation, CRM, lifecycle, cohorts |
| Organic traffic down | Search visibility or tracking changed | SEO template, indexation, analytics |

Method to remember: translate the symptom before debugging. Marketing symptoms often have both a user-behavior path and a data-quality path.

This doc stresses the concepts that separate beginner knowledge from real technical judgment.

Use it like interview practice and production debugging practice. Each scenario gives you the business signal, what it probably means, what to inspect, and how to answer like a senior engineer.

## The Most Important Concepts To Stress

| Concept | Why It Matters |
|---|---|
| Direct booking economics | Every channel decision should connect to margin, not just traffic. |
| Measurement trust | Bad data creates bad budget decisions. |
| Incrementality | Attribution can say a channel worked even when users would have booked anyway. |
| Consent-aware identity | Modern marketing depends on first-party data used legally and ethically. |
| Large-scale SEO architecture | Marriott-scale SEO is about templates, crawl control, rendering, and internationalization. |
| Booking funnel reliability | Marketing succeeds only when availability, rates, payment, and confirmation work. |
| Experiment validity | A/B tests can mislead if assignment, exposure, or metrics are wrong. |
| Personalization guardrails | Relevance must not break privacy, speed, fairness, or SEO. |
| Paid media signal quality | Ad platforms optimize based on the conversion data you send them. |
| AI grounding and evaluation | AI must be tied to trusted data, quality checks, and measurable ROI. |

## Scenario 1: OTA Mix Is Increasing

### Business Signal

More users are booking Marriott properties through Expedia, Booking.com, or other OTAs instead of Marriott-owned channels.

### What It Means

Marriott may be losing margin and first-party customer relationships.

### What To Investigate

- Did organic rankings drop for hotel or destination pages?
- Are OTAs outbidding Marriott on brand terms?
- Did direct booking conversion decline?
- Are member rates visible and compelling?
- Is mobile performance worse than OTA landing pages?
- Are paid campaigns sending traffic to weak landing pages?
- Are loyalty login or signup flows adding friction?

### Strong Response

I would break this into acquisition and conversion. On acquisition, I would compare SEO visibility, brand search coverage, paid search impression share, and OTA bidding pressure. On conversion, I would inspect mobile Core Web Vitals, rate visibility, member-rate placement, checkout drop-off, and tracking quality. The goal is to recover profitable direct demand, not just total booking volume.

### Concepts Tested

- Direct booking economics
- SEO
- Paid search defense
- Conversion rate optimization
- Loyalty value

## Scenario 2: Organic Traffic Drops Suddenly

### Business Signal

Organic sessions to hotel or destination pages decline sharply.

### What It Means

Search engines may not be crawling, indexing, ranking, or trusting key pages as before.

### What To Investigate

- Recent deployments to page templates
- Robots.txt changes
- Canonical tag changes
- Sitemap generation
- SSR/CSR rendering changes
- Structured data errors
- Core Web Vitals regressions
- `hreflang` mistakes
- Internal linking changes
- Google Search Console crawl/indexing issues

### Strong Response

I would first determine whether the problem is crawling, indexing, ranking, or measurement. If Google Search Console impressions also dropped, it is likely SEO visibility. If impressions are stable but analytics sessions dropped, tracking may be broken. For Marriott-scale pages, I would inspect template-level changes because one template bug can affect thousands of hotel or destination URLs.

### Concepts Tested

- Crawling vs indexing vs ranking
- Template-level SEO
- Technical release risk
- Analytics validation

## Scenario 3: Mobile Conversion Drops But Desktop Is Stable

### Business Signal

Mobile users still arrive, but fewer complete bookings.

### What It Means

The problem is likely experience, performance, layout, payment, or mobile-specific tracking.

### What To Investigate

- Mobile LCP, INP, and CLS
- Search and rate selection UX
- Login and loyalty signup friction
- Payment method failures
- Field validation errors
- Sticky buttons or broken CTAs
- Experiment variants running only on mobile
- Device/browser-specific JavaScript errors
- Mobile tracking event loss

### Strong Response

I would segment the funnel by device and step. If the drop is before rate selection, I would focus on performance, search results, and hotel detail UX. If the drop is in checkout, I would inspect form errors, payment failures, and login friction. I would also check recent experiments and mobile-only releases before assuming demand quality changed.

### Concepts Tested

- Funnel segmentation
- Core Web Vitals
- Checkout reliability
- Experiment guardrails

## Scenario 4: ROAS Drops After Browser Privacy Changes

### Business Signal

Paid media platforms report fewer conversions and campaigns optimize poorly.

### What It Means

Browser pixels may be losing signal because of cookie restrictions, ad blockers, consent changes, or tracking prevention.

### What To Investigate

- Pixel firing rate
- Consent opt-in rate
- Server-side conversion coverage
- Click ID persistence
- Conversion API failures
- Event deduplication
- Match rate in ad platforms
- Conversion lag
- Campaign landing URL redirects

### Strong Response

I would not assume the ads suddenly became worse. I would separate true performance decline from measurement loss. The fix is usually better first-party measurement: preserve click IDs, emit backend booking events, send eligible conversions through CAPI or Enhanced Conversions, deduplicate events, and monitor match rate and API errors.

### Concepts Tested

- Server-side conversion tracking
- Consent-aware advertising
- Measurement loss
- Paid media optimization

## Scenario 5: A Retargeting Campaign Looks Amazing

### Business Signal

Retargeting shows high ROAS and low CPA.

### What It Means

It may be genuinely effective, or it may be taking credit for users who were already going to book.

### What To Investigate

- Incrementality holdout results
- New vs returning customer mix
- Time from ad exposure to booking
- Audience recency
- Frequency
- Suppression of recent bookers
- View-through attribution rules
- Brand search overlap

### Strong Response

I would treat attribution ROAS as directional. Retargeting often reaches users already close to conversion, so I would run a holdout or conversion lift test to measure incremental bookings. If lift is weak, I would reduce spend or narrow the audience to users who need persuasion rather than users already likely to return.

### Concepts Tested

- Attribution vs incrementality
- Holdout tests
- Retargeting waste
- Budget quality

## Scenario 6: A/B Test Shows A Win, But Revenue Drops

### Business Signal

Variant improves clicks or signups, but revenue per visitor declines.

### What It Means

The test optimized a shallow metric and hurt a deeper business outcome.

### What To Investigate

- Primary metric choice
- Revenue guardrail
- Booking completion rate
- Average booking value
- Cancellation rate
- Sample ratio mismatch
- Exposure logging quality
- Segment-level effects
- Interaction with other experiments

### Strong Response

I would not ship based only on click or signup lift. For Marriott, the primary metric should usually be direct booking conversion, revenue per visitor, or loyalty activation with booking guardrails. I would inspect SRM, exposure logging, and downstream revenue before calling the experiment a real win.

### Concepts Tested

- Guardrail metrics
- Metric hierarchy
- Experiment validity
- Revenue impact

## Scenario 7: Personalization Improves Conversion But Slows Pages

### Business Signal

Personalized content converts better, but page performance worsens.

### What It Means

The personalization service may be adding latency or layout instability.

### What To Investigate

- Decisioning service latency
- Client-side blocking calls
- Layout shifts from late content
- Cache strategy
- Fallback behavior
- Consent checks
- SEO impact on crawlable content
- Experiment guardrails for LCP, INP, CLS

### Strong Response

I would keep the base page fast and stable, then layer personalization in a non-blocking way. SEO-critical content should remain server-rendered or statically available. Personalized modules should have reserved layout space, fast fallbacks, and exposure logging. If personalization hurts Core Web Vitals enough, the conversion gain may not survive at scale.

### Concepts Tested

- Personalization architecture
- Performance guardrails
- SEO-safe rendering
- Fallback design

## Scenario 8: Hotel Prices Differ Between Ad, Search, And Checkout

### Business Signal

Users see one price in ads or search results, then another price during checkout.

### What It Means

Rate freshness, eligibility, taxes/fees, caching, or inventory integration may be inconsistent.

### What To Investigate

- Rate service cache TTL
- CRS availability freshness
- Taxes and fees display rules
- Member-rate eligibility
- Currency and locale conversion
- Search result vs checkout pricing source
- Promotions and package rules
- Google Hotel Ads feed freshness

### Strong Response

I would identify the source of truth for rates and compare each surface against it. Price mismatch damages trust and conversion, so the architecture needs clear rate ownership, freshness guarantees, eligibility checks, and monitoring for mismatches by hotel, market, channel, and rate plan.

### Concepts Tested

- CRS integration
- Rate eligibility
- Feed quality
- Trust and conversion

## Scenario 9: Bonvoy Enrollment Is Up But Repeat Booking Is Flat

### Business Signal

More people join Bonvoy, but they do not come back more often.

### What It Means

The program may be acquiring low-intent members or failing activation after signup.

### What To Investigate

- Enrollment source quality
- First booking after enrollment
- Profile completion
- Points earning visibility
- Welcome journey engagement
- Member-rate usage
- App adoption
- Repeat booking by segment
- Holdout impact of lifecycle campaigns

### Strong Response

I would separate enrollment from activation. A loyalty program creates value when members book direct, earn or redeem points, and return. I would measure cohorts from signup to first booking to second booking, then personalize lifecycle journeys based on intent, tier, destination interest, and inactivity risk.

### Concepts Tested

- Loyalty lifecycle
- Activation
- Cohort analysis
- CLV

## Scenario 10: International Pages Rank In The Wrong Country

### Business Signal

Users in one region see another region's hotel or destination pages in search results.

### What It Means

International SEO signals may be misconfigured.

### What To Investigate

- `hreflang` correctness
- Canonical tags across languages
- Localized URL structure
- Currency/language rendering
- Country-specific sitemaps
- Duplicate translated content
- Regional redirects
- Google Search Console international reports

### Strong Response

I would audit `hreflang`, canonicals, and localized URL structure together. A common mistake is canonicalizing all language versions to one default page, which can suppress local pages. Each localized page should point to its own canonical and declare alternates correctly.

### Concepts Tested

- International SEO
- Canonical strategy
- Localization
- Search intent by region

## Scenario 11: AI-Generated Hotel Descriptions Cause Complaints

### Business Signal

AI-generated content includes inaccurate amenities, policies, or location claims.

### What It Means

The AI pipeline is generating unsupported facts or publishing without enough quality control.

### What To Investigate

- Source of hotel facts
- RAG grounding
- Prompt constraints
- Content QA checks
- Human review thresholds
- CMS approval workflow
- Hallucination evaluation
- Rollback process

### Strong Response

I would not let AI invent hotel facts. For property-specific content, I would use trusted CMS and property data as sources, generate drafts with grounding, run rule-based and model-based QA, require human review for high-impact pages, and monitor complaints, SEO performance, and conversion after publish.

### Concepts Tested

- RAG grounding
- AI evaluation
- Content governance
- Brand trust

## Scenario 12: Analytics Says Bookings Are Down, Finance Says They Are Stable

### Business Signal

Marketing dashboards show fewer bookings, but financial systems do not show the same decline.

### What It Means

Analytics tracking may be broken, delayed, deduplicated incorrectly, or filtered differently.

### What To Investigate

- Backend booking counts
- Analytics purchase event volume
- Tag manager changes
- Consent changes
- Event schema changes
- Deduplication logic
- Bot filtering
- Timezone differences
- Cancellation/modification handling
- Dashboard definitions

### Strong Response

I would trust the booking system or finance system as the revenue source of truth, then reconcile analytics against it. I would compare raw backend booking events, client-side events, warehouse records, and dashboard logic to find where the count diverges. Marketing analytics is for decisioning, but it must be reconciled with source-of-truth revenue.

### Concepts Tested

- Source of truth
- Data reconciliation
- Event pipeline quality
- Dashboard governance

## Scenario 13: Search Results Show Too Many Irrelevant Hotels

### Business Signal

Users search for specific needs but do not click or book from results.

### What It Means

Search ranking may not understand intent, availability, geography, filters, or loyalty relevance.

### What To Investigate

- Query understanding
- Location matching
- Availability filtering
- Price sorting
- Amenity filters
- Loyalty/member rate visibility
- Semantic search coverage
- Search zero-result rate
- Click-through and booking by rank position

### Strong Response

I would treat hotel search as hybrid ranking. Exact location, dates, availability, and filters are hard constraints. Semantic intent, loyalty relevance, brand preference, price, and user behavior can influence ranking. I would measure success by search-to-booking conversion, not just result clicks.

### Concepts Tested

- Search relevance
- Hybrid search
- Ranking metrics
- Booking intent

## Scenario 14: Data Pipeline Delay Breaks Personalization

### Business Signal

Users receive irrelevant messages, such as an abandoned booking email after they already booked.

### What It Means

Profile updates, suppression lists, or lifecycle triggers are delayed or incomplete.

### What To Investigate

- Booking event latency
- CDP update frequency
- CRM trigger timing
- Suppression list refresh
- Idempotency of lifecycle events
- Retry and dead-letter queues
- Segment freshness SLAs

### Strong Response

I would make suppression events, especially booking completion, high priority and near real time. Lifecycle systems need freshness guarantees because stale data creates bad guest experiences and wasted spend. I would also add idempotency, retries, and monitoring for delayed or failed segment updates.

### Concepts Tested

- CDP freshness
- Lifecycle suppression
- Event-driven architecture
- Guest experience risk

## Scenario 15: Marketing Wants A New Vendor Tag Added Quickly

### Business Signal

A team asks engineering to add third-party JavaScript to all pages.

### What It Means

This may create performance, privacy, security, and data leakage risk.

### What To Investigate

- Business purpose
- Consent category
- Data collected
- Pages where it fires
- Performance impact
- Security review
- Vendor contract and privacy terms
- Whether server-side tagging is better
- Data minimization options

### Strong Response

I would not add a vendor tag globally without review. I would ask what business decision or activation it supports, map it to consent purpose, limit where it fires, inspect payloads, measure performance impact, and prefer server-side routing if we need more control over data shared with the vendor.

### Concepts Tested

- Tag governance
- Privacy
- Performance
- Vendor risk

## Scenario 16: Leadership Asks Which Project To Prioritize

### Options

- Improve Core Web Vitals.
- Add AI-generated destination content.
- Build CAPI.
- Redesign loyalty signup.
- Fix hotel page canonicals.

### How To Think

Prioritize by:

- Revenue impact
- Margin impact
- Confidence
- Time to value
- Risk reduction
- Dependency unlock
- Reversibility
- Measurement quality

### Strong Response

I would score each project by expected incremental profit and confidence. If measurement is broken, fixing CAPI or analytics may unlock better decisions across all campaigns. If SEO pages are not indexed, canonical fixes may recover high-margin organic demand. If mobile pages are slow across the booking funnel, Core Web Vitals may directly lift direct conversion. I would avoid prioritizing novelty, including AI, unless it has a clear path to measurable business impact.

### Concepts Tested

- Roadmap judgment
- ROI
- Engineering leverage
- Executive communication

## The Diagnostic Ladder

When any digital marketing metric moves, climb this ladder:

1. Is the metric real or is tracking broken?
2. Which segment changed: device, channel, market, brand, loyalty tier, page type?
3. Which funnel step changed?
4. Did a release, campaign, experiment, consent change, or vendor change happen?
5. Is the issue acquisition, experience, availability, pricing, payment, or measurement?
6. What is the margin impact?
7. What is the safest reversible fix?
8. How will we prove recovery or lift?

## The One Pattern To Master

For almost every scenario, answer in this structure:

```text
1. Clarify the business metric.
2. Segment the problem.
3. Separate real behavior from measurement issues.
4. Trace the user journey and data journey.
5. Identify likely systems involved.
6. Propose fixes with trade-offs.
7. Add monitoring and experiment/holdout measurement.
8. Tie the answer back to direct bookings, margin, loyalty, or trust.
```

## Fast Recall

| If You Hear | Think |
|---|---|
| Traffic down | SEO, campaigns, tracking, seasonality |
| Conversion down | Performance, UX, availability, pricing, checkout |
| ROAS down | Measurement, CAPI, audience quality, landing pages |
| Loyalty up but revenue flat | Activation and repeat booking |
| Experiment won | Check guardrails, SRM, revenue, segment effects |
| Personalization request | Consent, identity, decisioning, exposure logging |
| AI request | Grounding, evaluation, governance, ROI |
| Vendor tag request | Consent, performance, security, data minimization |
| International issue | `hreflang`, canonicals, localization |
| Finance disagrees | Source-of-truth reconciliation |
