# Business Model, KPIs, and ROI

## Technical Pre-Note

Read this doc as the "why should engineering care?" layer.

For every KPI, train yourself to ask:

- Which user action changes this metric?
- Which system captures that action?
- Which service or page can improve it?
- How would we know the change was real?
- What is the margin impact, not just the traffic impact?

The main technical habit: never describe an engineering improvement only as a technical win. Translate it into direct booking, conversion, measurement quality, loyalty value, or acquisition efficiency.

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| Demand | People who may book a hotel | Traffic, search volume, campaign reach |
| Direct booking | Owned-channel booking | Web/app funnel and booking events |
| OTA mix | Share of bookings from OTAs | Channel attribution and margin analysis |
| CPA | Cost to get one booking/customer | Paid media and conversion tracking |
| ROAS | Revenue per ad dollar | Campaign measurement and CAPI quality |
| CLV/LTV | Long-term customer value | Loyalty, CRM, repeat bookings |
| RevPAR/ADR | Hotel revenue and rate metrics | Revenue reporting and market performance |
| ROI | Return from investment | Prioritization of engineering work |

## Marketing Warm-Up

Before the business metrics, understand the marketing goal:

```text
Find the right guest
  -> bring them to Marriott-owned channels
    -> help them book
      -> make them more likely to return
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| Demand | People who want or may want a hotel |
| Acquisition | Getting those people to Marriott |
| Margin | Money kept after costs and commissions |
| Retention | Getting customers to come back |
| Channel mix | Split of bookings across direct, OTA, ads, email, app |

When reading KPIs, do not treat them as finance vocabulary. Treat them as scoreboards for how well the user journey and marketing systems are working.

## Core Intuition

For Marriott Bonvoy, digital marketing is not just about traffic. It is about profitable demand.

The best demand is:

- Direct: users book through Marriott-owned channels.
- Measurable: the business can attribute and optimize it.
- Loyal: the guest joins or returns through Bonvoy.
- Profitable: acquisition cost is lower than the margin saved or revenue created.

## The Business Model

Marriott is closer to a brand, technology, distribution, and loyalty company than a classic hotel owner.

### Major Revenue Streams

| Stream | What It Means | Why Digital Matters |
|---|---|---|
| Franchise fees | Hotel owners pay to use Marriott brands | More demand makes the brand more valuable |
| Management fees | Marriott manages properties for owners | Better digital demand helps managed properties perform |
| Loyalty and credit cards | Partners pay for Bonvoy-linked card economics | More active members make the loyalty ecosystem stronger |
| Owned/leased hotels | Marriott operates some properties directly | Digital conversion directly affects revenue |

## The Direct Booking War

Online travel agencies, or OTAs, aggregate hotels and charge commissions. Direct bookings avoid much of that cost.

```text
OTA booking
  -> customer books on Expedia/Booking.com
  -> Marriott/hotel pays commission
  -> weaker direct relationship with guest

Direct booking
  -> customer books on marriott.com/app
  -> lower acquisition cost
  -> stronger loyalty and first-party data
```

## Why This Matters To Engineering

An engineer working on SEO, analytics, page speed, booking flow, personalization, or conversion tracking can influence:

- Acquisition cost
- Direct booking rate
- Conversion rate
- Loyalty enrollment
- Repeat bookings
- Measurement accuracy
- Paid media efficiency
- Guest lifetime value

## Key KPIs

| KPI | Definition | Engineering Link |
|---|---|---|
| RevPAR | Revenue per available room | SEO, paid media, conversion, rate visibility |
| ADR | Average daily rate | Pricing display, offer strategy, segmentation |
| Occupancy | Percent of rooms filled | Demand generation and availability accuracy |
| Direct booking percent | Share of bookings through owned channels | SEO, app/web funnel, loyalty offers |
| CPA | Cost per acquisition | Paid media tracking and conversion optimization |
| ROAS | Revenue per ad dollar | Conversion APIs, attribution, landing page quality |
| CLV/LTV | Customer lifetime value | Loyalty, personalization, lifecycle marketing |
| Loyalty enrollment | New Bonvoy signups | Funnel placement, incentive design, UX |
| Repeat rate | How often members return | CRM journeys, personalization, service quality |
| Conversion rate | Visitors who book | Performance, UX, offers, trust, availability |

## Starter: How To Talk About ROI

Use this pattern:

```text
Technical improvement
  -> user or crawler behavior improves
  -> business metric improves
  -> financial outcome improves
```

Examples:

- Faster hotel pages -> higher mobile conversion -> more direct bookings.
- Better schema -> richer Google results -> higher organic CTR.
- Server-side conversion tracking -> more complete conversion data -> smarter ad bidding.
- Better loyalty personalization -> higher repeat booking -> higher CLV.

## Medium: ROI Math Patterns

### Direct Booking Savings

```text
Bookings shifted from OTA to direct
  x avoided commission per booking
  = margin improvement
```

Use this when discussing SEO, brand search defense, app adoption, and loyalty.

### Conversion Lift

```text
Monthly visitors
  x conversion-rate lift
  x average booking value
  = incremental booking revenue
```

Use this when discussing Core Web Vitals, booking funnel UX, and A/B testing.

### Paid Media Efficiency

```text
Incremental revenue from ads / ad spend = ROAS
Cost per booking = ad spend / attributed bookings
```

Use this when discussing pixels, CAPI, enhanced conversions, audience syncing, and attribution.

### Loyalty Value

```text
More enrolled members
  x repeat-rate improvement
  x average annual spend
  x retention years
  = lifetime value growth
```

Use this when discussing Bonvoy enrollment, CRM, personalization, and credit card partnership growth.

## Pro: How Leaders Decide What To Fund

Senior leaders do not fund technology because it is interesting. They fund it when it changes one of these:

| Investment | Business Question |
|---|---|
| Technical SEO | Will we capture more high-intent organic demand? |
| Core Web Vitals | Will faster pages convert more users? |
| Analytics platform | Can we trust the numbers used to make decisions? |
| CAPI/server-side tagging | Can ad platforms optimize with better signals? |
| CDP/identity | Can we recognize users and personalize responsibly? |
| Experimentation | Can we prove causality before scaling changes? |
| Loyalty lifecycle | Can we turn one-time guests into repeat members? |
| AI content/search | Can we scale relevance without losing quality or trust? |

## Common Business Phrases And Translation

| Business Phrase | What It Means | Engineering Translation |
|---|---|---|
| OTA mix is too high | Too many bookings through costly third parties | Improve direct acquisition, SEO, loyalty, and conversion |
| ROAS is down | Ads are less efficient or measurement is broken | Check landing pages, tracking, audience quality, attribution |
| RevPAR is down | Revenue per available room declined | Investigate demand, price, occupancy, visibility, availability |
| Funnel drop-off increased | Users are abandoning booking | Debug UX, performance, rate display, payment, errors |
| We need more first-party data | Third-party tracking is weaker | Improve consented identity, loyalty login, CDP |
| Brand terms are under attack | OTAs bid on Marriott-related searches | Paid search defense plus organic and direct retention |
| Loyalty activation is weak | Members are not becoming repeat bookers | Lifecycle journeys, personalization, offer relevance |

## Common Mistakes

| Mistake | Why It Is Wrong | Better Approach |
|---|---|---|
| Optimizing only traffic | Traffic without conversion can waste money | Optimize profitable traffic and funnel quality |
| Treating all bookings equally | OTA and direct bookings have different margin | Segment by channel and acquisition cost |
| Believing attribution blindly | Attribution can over-credit non-incremental channels | Pair attribution with lift and holdout tests |
| Shipping tracking without consent logic | Creates legal and trust risk | Build privacy-aware tracking from the start |
| Personalizing without measurement | You cannot prove impact | Tie decisions to experiments and guardrails |

## Executive Summary To Memorize

Marriott Bonvoy digital marketing engineering is about shifting demand into owned channels, measuring it accurately, converting it efficiently, and turning guests into loyal repeat customers.
