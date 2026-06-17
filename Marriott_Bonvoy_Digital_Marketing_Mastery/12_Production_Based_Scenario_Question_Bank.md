# Production-Based Scenario Question Bank

## Technical Pre-Note

Read these questions like on-call drills.

Your production instincts should be:

- Protect revenue first.
- Protect guest trust and privacy always.
- Confirm source of truth before trusting dashboards.
- Segment impact before guessing root cause.
- Look for recent changes.
- Mitigate quickly when blast radius is high.
- Add prevention after root cause.

Good production answers are calm, scoped, measurable, and reversible.

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Production Risk |
|---|---|---|
| Booking event | Recorded booking action | Revenue reporting and CAPI |
| Campaign | Marketing push with budget/goal | Bad links or tracking waste spend |
| Pixel/CAPI | Browser/server conversion signals | Paid optimization can break |
| CMP/consent | Permission control | Illegal or missing tracking |
| Suppression | Excluding users | Wrong messages or wasted ads |
| Deep link | App link to specific screen | Campaign routing failure |
| Feed | Data sent to external platform | Rate mismatch or bad ads |
| Backfill | Repair missing data later | Measurement recovery |

## Marketing Warm-Up

Production marketing incidents are dangerous because they can affect both revenue and decision-making.

Quick decoder:

| Incident Type | Marketing Risk | Technical Risk |
|---|---|---|
| Tracking broken | Teams make wrong decisions | Event loss, schema break, pipeline lag |
| Paid conversion loss | Ad platforms optimize poorly | Pixel/CAPI failure, click ID loss |
| SEO directive bug | Pages disappear from search | Robots, canonical, rendering, sitemap |
| CRM suppression failure | Users receive wrong messages | Stale segments, delayed events |
| Rate mismatch | User loses trust | Cache, feed, eligibility, CRS mismatch |
| AI wrong answer | Brand and guest trust damage | Retrieval, grounding, evaluation failure |

Method to remember: marketing incidents often require two recoveries: restore the user/business flow and repair or backfill the measurement flow.

This doc is for production-style interview practice and real-world debugging drills.

Use it to practice answering:

```text
Something changed in production.
What do you check?
How do you isolate it?
How do you mitigate it?
How do you prevent it from happening again?
```

## Golden Production Answer Structure

For almost every production scenario, answer in this order:

1. Clarify the symptom and business impact.
2. Check scope: device, market, channel, brand, page type, user segment.
3. Check recent changes: deploys, experiments, vendor changes, consent changes, campaigns.
4. Validate whether it is real user behavior or a measurement issue.
5. Inspect logs, metrics, traces, dashboards, and source-of-truth systems.
6. Mitigate first if revenue, privacy, or trust is at risk.
7. Find root cause.
8. Add prevention: alerts, tests, dashboards, runbooks, ownership.

## Severity Model

| Severity | Example | Response |
|---|---|---|
| SEV1 | Booking checkout broken globally | Immediate rollback or kill switch |
| SEV2 | Mobile conversion down in a major market | War-room, targeted mitigation |
| SEV3 | One campaign missing CAPI conversions | Fix pipeline, backfill if possible |
| SEV4 | Schema warning on low-traffic pages | Schedule fix |

## Question 1: Booking Complete Events Drop 80 Percent

### Prompt

The analytics dashboard shows `booking_complete` events dropped by 80 percent in the last hour, but there are no customer complaints.

### What Is Being Tested

- Source-of-truth thinking
- Analytics debugging
- Event pipeline investigation
- Business impact triage

### Strong Answer Should Cover

- Compare analytics bookings with backend booking system and finance/order records.
- Segment by web/app, device, market, browser, channel, and release version.
- Check recent tag manager, data layer, schema, consent, and deploy changes.
- Inspect collector logs, event validation failures, queue lag, and warehouse ingestion.
- If bookings are actually stable, treat it as measurement incident, not revenue incident.
- Backfill events if raw source exists.
- Add alerting for event volume and required fields.

## Question 2: Booking Revenue Drops But Booking Count Is Stable

### Prompt

Booking count is normal, but revenue per booking is down sharply.

### What Is Being Tested

- KPI interpretation
- Pricing/rate plan analysis
- Segmentation

### Strong Answer Should Cover

- Segment by brand, market, property, room type, rate plan, channel, and loyalty tier.
- Check whether low-rate promotions or member rates are overexposed.
- Check currency conversion and revenue reporting logic.
- Compare gross revenue, net revenue, taxes, fees, cancellations, and modifications.
- Inspect revenue management/rate service changes.
- Validate whether analytics revenue fields changed type or currency.

## Question 3: Checkout Error Rate Spikes On iOS Safari

### Prompt

Checkout errors spike only for iOS Safari users.

### What Is Being Tested

- Browser-specific debugging
- Funnel instrumentation
- Mitigation judgment

### Strong Answer Should Cover

- Segment error by checkout step: guest info, login, payment, confirmation.
- Inspect frontend JavaScript errors, payment SDK errors, and network failures.
- Check recent frontend deploys, third-party script changes, and browser updates.
- Reproduce on iOS Safari with same flow.
- Roll back or disable the problematic feature if booking impact is high.
- Add browser/device-specific synthetic tests for checkout.

## Question 4: Google Ads Spend Continues But Conversions Are Zero

### Prompt

Paid search spend is normal, clicks are normal, but Google Ads reports zero conversions today.

### What Is Being Tested

- Paid media measurement
- CAPI/pixel troubleshooting
- Vendor API thinking

### Strong Answer Should Cover

- Check whether backend bookings are normal.
- Check browser pixel firing and server-side conversion API delivery.
- Inspect click ID capture and persistence.
- Check consent mode changes.
- Inspect Google API errors, auth/token expiry, rate limits, payload validation.
- Verify dedupe event IDs.
- Backfill eligible conversions if platform supports it.
- Alert on conversion volume, API failure rate, and match rate.

## Question 5: Organic Landing Page Traffic Drops After Release

### Prompt

A new hotel page template shipped yesterday. Organic traffic to hotel pages is down today.

### What Is Being Tested

- Technical SEO incident response
- Template-level blast radius
- Crawl/indexing reasoning

### Strong Answer Should Cover

- Check whether analytics tracking changed or SEO visibility changed.
- Inspect rendered HTML for title, meta, canonical, robots, schema, and internal links.
- Compare SSR output before and after release.
- Check robots.txt, sitemaps, and canonical logic.
- Use Google Search Console for impressions, indexing, and crawl errors.
- Roll back template if canonical/noindex/rendering bug affects many pages.
- Add SEO snapshot tests for critical templates.

## Question 6: Hotel Pages Accidentally Emit `noindex`

### Prompt

Thousands of hotel pages are discovered with a `noindex` directive.

### What Is Being Tested

- SEO risk assessment
- Fast mitigation
- Prevention controls

### Strong Answer Should Cover

- Treat as high severity because indexed pages can disappear from search.
- Identify source: CMS flag, template logic, environment config, experiment.
- Remove `noindex` and redeploy quickly.
- Regenerate and resubmit sitemaps if needed.
- Monitor index coverage and organic impressions.
- Add automated tests blocking `noindex` on production hotel templates.

## Question 7: Canonical Tags Point To The Wrong Country

### Prompt

US hotel pages canonicalize to UK pages after an international SEO update.

### What Is Being Tested

- Canonical and `hreflang` judgment
- International SEO
- Template testing

### Strong Answer Should Cover

- Stop rollout if still in progress.
- Inspect canonical generation logic by locale and region.
- Confirm each localized page self-canonicalizes unless intentionally consolidated.
- Validate `hreflang` alternates.
- Monitor affected markets in Search Console.
- Add locale matrix tests for canonical and `hreflang`.

## Question 8: Core Web Vitals Regress On Hotel Detail Pages

### Prompt

Mobile LCP worsens from 2.4 seconds to 5.8 seconds after adding a new personalization module.

### What Is Being Tested

- Performance debugging
- Personalization trade-offs
- Business impact thinking

### Strong Answer Should Cover

- Identify LCP element and whether personalization blocks rendering.
- Check JS bundle size, API latency, image loading, and hydration.
- Add fallback or lazy-load non-critical personalized content.
- Reserve layout space to avoid CLS.
- Compare conversion lift vs performance loss.
- Add Core Web Vitals guardrails to experiments and releases.

## Question 9: Consent Banner Change Reduces Analytics By 40 Percent

### Prompt

After a CMP update, analytics sessions drop 40 percent in Europe.

### What Is Being Tested

- Privacy-aware measurement
- Region segmentation
- Consent debugging

### Strong Answer Should Cover

- Confirm whether traffic dropped or only measured analytics dropped.
- Segment by region, consent choice, browser, and page type.
- Check CMP configuration, purpose mapping, tag firing rules, and consent mode.
- Ensure no tags fire before consent where prohibited.
- Report expected measurement loss separately from real demand loss.
- Add monitoring for consent opt-in rate and tag suppression rate.

## Question 10: Audience Sync Sends Recent Bookers To Acquisition Campaign

### Prompt

Users who already booked are still seeing acquisition ads.

### What Is Being Tested

- Suppression design
- CDP freshness
- Paid media waste

### Strong Answer Should Cover

- Check booking event latency into CDP.
- Check suppression segment refresh schedule.
- Check audience upload success and platform processing delay.
- Prioritize near-real-time suppression for recent bookers.
- Use booking ID and loyalty ID to update profile.
- Add SLA and alerting for suppression freshness.

## Question 11: Abandoned Booking Emails Go To Users Who Completed Booking

### Prompt

Customers complain they received abandoned booking emails after successful bookings.

### What Is Being Tested

- Lifecycle trigger correctness
- Event ordering
- Guest trust

### Strong Answer Should Cover

- Pause the campaign if impact is high.
- Check event ordering between `booking_started`, `booking_abandoned`, and `booking_complete`.
- Check CRM delay windows and suppression logic.
- Ensure `booking_complete` cancels pending abandoned journey.
- Handle delayed/retried events idempotently.
- Add tests for journey exit criteria.

## Question 12: A/B Test Assignment Changes Mid-Session

### Prompt

Users report seeing variant A on one page and variant B later in the same booking journey.

### What Is Being Tested

- Experiment assignment stability
- Bucketing
- User experience risk

### Strong Answer Should Cover

- Check bucketing key: anonymous ID, login ID, session ID, or request ID.
- Ensure deterministic assignment across pages and devices where expected.
- Inspect cache and edge behavior.
- Check login transition from anonymous to known user.
- Stop experiment if booking journey consistency is harmed.
- Add assignment consistency tests.

## Question 13: Experiment Has Sample Ratio Mismatch

### Prompt

An experiment configured as 50/50 is receiving 70/30 traffic.

### What Is Being Tested

- Experiment validity
- Statistical discipline

### Strong Answer Should Cover

- Do not trust results until SRM is explained.
- Check eligibility logic, bucketing, logging, bots, caching, and variant errors.
- Segment SRM by browser, market, device, logged-in status.
- Check whether one variant crashes or redirects.
- Restart or relaunch experiment after fix.
- Add automated SRM detection.

## Question 14: Personalization Service Times Out

### Prompt

The homepage personalization service latency spikes, causing page load delays.

### What Is Being Tested

- Resilient architecture
- Fallbacks
- Performance protection

### Strong Answer Should Cover

- Use timeout and fallback default content.
- Ensure personalization is not on the critical rendering path.
- Check dependency health, cache hit rate, and recent model/rules changes.
- Degrade gracefully for anonymous users or low-value placements.
- Log fallback exposure separately.
- Add SLOs for decision latency.

## Question 15: CRM Sends Wrong Language Email

### Prompt

Japanese users receive English promotional emails.

### What Is Being Tested

- Localization
- Profile data quality
- Campaign governance

### Strong Answer Should Cover

- Pause affected campaign if widespread.
- Check locale preference source and fallback rules.
- Check CDP-to-CRM field mapping.
- Check template selection rules.
- Segment affected users by region, language, and loyalty profile.
- Add campaign preflight tests by locale.

## Question 16: Rate Mismatch Between Google Hotel Ads And Checkout

### Prompt

Google Hotel Ads shows `$199`, but checkout shows `$249`.

### What Is Being Tested

- Feed freshness
- Rate source-of-truth
- Trust and conversion risk

### Strong Answer Should Cover

- Compare ad feed, search result, hotel detail, and checkout against rate service.
- Check cache TTL, feed update frequency, taxes/fees, currency, and eligibility.
- Check whether `$199` is member-only, unavailable, or date-specific.
- Fix feed rules or rate display logic.
- Monitor mismatch rate by property and market.

## Question 17: Payment Provider Outage During Campaign Peak

### Prompt

A major campaign is driving traffic, but payment authorization failures spike.

### What Is Being Tested

- Incident response
- Revenue protection
- Vendor dependency handling

### Strong Answer Should Cover

- Confirm provider health and error codes.
- Identify impacted payment methods, regions, and devices.
- Switch provider route if available.
- Show clear user messaging and preserve cart/session.
- Pause or reduce paid spend if users cannot complete booking.
- Reconcile failed attempts and recovery emails after resolution.

## Question 18: Search Results Return Zero Hotels For Popular Cities

### Prompt

Searches for major cities return zero results.

### What Is Being Tested

- Search and availability debugging
- Dependency isolation

### Strong Answer Should Cover

- Check query parser, destination mapping, geocoding, availability API, and filters.
- Determine if zero results happen before or after availability filtering.
- Check recent city/destination index updates.
- Check date defaults and occupancy constraints.
- Roll back index or use fallback destination mapping.
- Alert on zero-result rate for top destinations.

## Question 19: AI Concierge Gives Wrong Amenity Information

### Prompt

The AI assistant tells users a hotel has an airport shuttle, but it does not.

### What Is Being Tested

- RAG grounding
- AI safety
- Trust protection

### Strong Answer Should Cover

- Disable or restrict the problematic answer path if high impact.
- Check source documents and retrieval results.
- Ensure the model answers only from trusted hotel facts.
- Add confidence thresholds and fallback responses.
- Add evaluation cases for critical amenities.
- Route uncertain booking-impacting questions to official hotel details or support.

## Question 20: AI-Generated Meta Descriptions Are Duplicated Across Pages

### Prompt

Thousands of destination pages have nearly identical AI-generated meta descriptions.

### What Is Being Tested

- AI content governance
- SEO quality

### Strong Answer Should Cover

- Stop publishing generated descriptions until QA is fixed.
- Add duplicate detection and uniqueness checks.
- Use page-specific facts such as destination, brand, amenities, and intent.
- Human-review high-traffic templates.
- Monitor indexation, CTR, and ranking impact.
- Version prompts and generated content.

## Question 21: Data Warehouse Is Delayed Six Hours

### Prompt

Executive dashboards and CRM segments are stale because warehouse ingestion is delayed.

### What Is Being Tested

- Data pipeline reliability
- Business dependency mapping

### Strong Answer Should Cover

- Identify whether real-time systems are also affected.
- Check ingestion queues, failed jobs, schema changes, and upstream event volume.
- Communicate dashboard freshness clearly.
- Prioritize high-impact pipelines such as booking, suppression, and paid conversions.
- Backfill missing data.
- Add freshness SLAs and alerts.

## Question 22: Vendor Tag Causes JavaScript Errors

### Prompt

A newly added marketing vendor tag causes JavaScript errors on hotel pages.

### What Is Being Tested

- Tag governance
- Frontend resilience
- Vendor risk

### Strong Answer Should Cover

- Disable the tag through GTM or feature flag.
- Confirm booking path is not blocked.
- Check tag loading mode, error isolation, and CSP violations.
- Review vendor payload and performance impact.
- Add approval process for new tags.
- Prefer server-side routing where possible.

## Question 23: Login Service Degradation Hurts Member Rates

### Prompt

The login service is slow, and fewer users see member rates.

### What Is Being Tested

- Loyalty dependency
- Graceful degradation
- Conversion impact

### Strong Answer Should Cover

- Segment conversion by logged-in and anonymous users.
- Check auth latency and error rates.
- Provide fallback: show member-rate teaser without blocking page.
- Preserve booking path for anonymous users.
- Avoid hiding rates behind slow auth calls.
- Add SLOs for loyalty/auth services used in booking.

## Question 24: Campaign Landing Page Returns 404

### Prompt

An email campaign went out to millions of members, but the landing page returns 404.

### What Is Being Tested

- Fast mitigation
- Campaign operations
- Redirect strategy

### Strong Answer Should Cover

- Create immediate redirect to the correct live offer or fallback page.
- Check CMS publish status, URL slug, locale, and environment.
- Inform CRM/marketing team.
- Monitor traffic, conversion, and 404 logs.
- Add pre-send link validation and synthetic checks.

## Question 25: App Deep Links Break For Paid Campaign

### Prompt

Paid app-install campaign links open the app home screen instead of the intended hotel page.

### What Is Being Tested

- Mobile attribution
- Deep link routing
- Campaign UX

### Strong Answer Should Cover

- Check deep link format, routing config, app version, and fallback URL.
- Segment by iOS/Android and installed/not installed.
- Preserve campaign parameters through app open.
- Fix routing or redirect to mobile web fallback.
- Add pre-launch deep link tests for campaign URLs.

## Question 26: Loyalty Points Balance Is Wrong On Web

### Prompt

Users report that web shows a different points balance than the app.

### What Is Being Tested

- Source-of-truth consistency
- Caching
- Loyalty trust

### Strong Answer Should Cover

- Identify source of truth for points.
- Compare web API, app API, cache, and loyalty backend.
- Check cache TTL and invalidation after earn/burn events.
- Display last-updated time if needed.
- Avoid allowing redemption decisions from stale balance.
- Add consistency monitoring.

## Question 27: Cancellation Events Are Missing From Marketing Data

### Prompt

Marketing reports high campaign revenue, but many bookings were later cancelled.

### What Is Being Tested

- Revenue quality
- Lifecycle event completeness
- Attribution realism

### Strong Answer Should Cover

- Track booking modifications and cancellations, not only bookings.
- Reconcile gross bookings with net revenue.
- Send cancellation adjustments to reporting and paid platforms where supported.
- Segment cancellation rate by channel, campaign, rate plan, and property.
- Avoid optimizing campaigns only on gross booking value.

## Question 28: CDN Cache Serves Wrong Localized Content

### Prompt

Users in Canada receive US offer pages with USD pricing.

### What Is Being Tested

- CDN caching
- Localization
- Compliance and trust

### Strong Answer Should Cover

- Check cache key: locale, country, currency, auth/member state.
- Purge incorrect cached content.
- Confirm geo and language routing.
- Ensure offers have region eligibility.
- Add cache tests for localized pages.

## Question 29: Internal Search Index Is Missing New Hotels

### Prompt

Newly opened hotels are live in CMS but do not appear in site search.

### What Is Being Tested

- Search indexing pipeline
- Content publishing integration

### Strong Answer Should Cover

- Check CMS publish event, search indexing job, and index freshness.
- Check hotel eligibility and opening date rules.
- Check whether availability exists in CRS.
- Reindex affected properties.
- Add freshness alerts from CMS publish to search visibility.

## Question 30: Leadership Wants To Keep A Broken Experiment Because It Increased Signups

### Prompt

An experiment increased Bonvoy signups but also increased checkout abandonment.

### What Is Being Tested

- Senior judgment
- Guardrail discipline
- Business communication

### Strong Answer Should Cover

- Explain that signup lift is not enough if booking conversion is harmed.
- Quantify incremental signup value vs lost booking revenue.
- Segment users to see if a safer targeting rule exists.
- Propose a revised variant with less checkout friction.
- Do not ship broadly until revenue guardrails are healthy.

## Production Readiness Checklist For MarTech Changes

Use this before launching anything that affects marketing, SEO, analytics, loyalty, or booking.

| Area | Questions |
|---|---|
| Business | What KPI should move? What is the downside risk? |
| Measurement | Are events, dashboards, and source-of-truth systems aligned? |
| Privacy | What consent purpose applies? Is PII minimized? |
| SEO | Could this affect crawl, index, canonical, schema, or performance? |
| Performance | Does it affect LCP, INP, CLS, or JavaScript weight? |
| Booking | Could it affect search, rates, checkout, payment, or confirmation? |
| Loyalty | Could it affect login, member rates, points, or tier logic? |
| Paid media | Are click IDs, conversions, and audiences preserved? |
| Experimentation | Are exposure, assignment, SRM, and guardrails handled? |
| Rollback | Is there a kill switch, feature flag, or fast rollback? |
| Monitoring | What alerts prove the launch is healthy? |

## Quick Answer Templates

### If Revenue Is At Risk

```text
I would first confirm whether bookings are actually affected using the booking system as source of truth. If revenue is at risk, I would mitigate immediately with rollback, kill switch, or vendor fallback. Then I would segment the impact, inspect recent changes, isolate the failing layer, and add monitoring or tests to prevent recurrence.
```

### If Measurement Is Broken

```text
I would separate business reality from measurement reality. I would compare analytics events against backend source-of-truth bookings, inspect event collection and schema validation, check tag/CMP changes, and backfill if raw events exist. I would also add data quality alerts for event volume and required fields.
```

### If SEO Is Broken

```text
I would inspect the rendered HTML and search directives first: status code, robots, canonical, sitemap, schema, internal links, and SSR output. For a large site, I would focus on template-level blast radius because one bug can affect thousands of pages.
```

### If Paid Media Is Broken

```text
I would check whether clicks, landing sessions, conversions, and backend bookings agree. Then I would inspect click ID persistence, pixel firing, CAPI delivery, deduplication, consent filtering, and platform API errors. I would measure true impact with incrementality where possible.
```

### If AI Is Broken

```text
I would stop or restrict the unsafe output path, verify the source data and retrieval results, add grounding and confidence thresholds, and create evaluation cases for the failure. AI systems need rollback, monitoring, and quality gates like any other production system.
```

## Final Production Mindset

In production, the best engineer is not the person who knows the most terms. It is the person who can protect revenue, guest trust, privacy, and measurement quality under pressure.
