# Start Here If You Are New To Marketing

## Technical Pre-Note

Read this like a system map, not a marketing textbook.

As an engineer, your first job is to connect business words to technical surfaces:

- "Traffic" usually maps to SEO, ads, email, app, redirects, and landing pages.
- "Conversion" usually maps to funnel UX, performance, availability, rates, payment, and confirmation.
- "Measurement" maps to events, data layer, pipelines, dashboards, and source-of-truth systems.
- "Personalization" maps to identity, consent, profiles, decisioning APIs, and fallbacks.
- "Loyalty" maps to account, member ID, tier, points, CRM, and repeat-booking data.

If a term feels fuzzy, ask: "Which system emits, stores, reads, or acts on this?"

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| Direct booking | Booking through Marriott web/app | Owned funnel, booking service, analytics |
| OTA | Third-party travel seller | Channel attribution and margin impact |
| Funnel | Steps from visit to booking | Page flow, event sequence, drop-off metrics |
| Conversion | Desired action, usually booking | `booking_complete` or signup event |
| Channel | Where user came from | Campaign params, referrer, attribution |
| Loyalty | Bonvoy relationship after booking | Member ID, tier, points, CRM |
| Personalization | More relevant experience | Consent, profile, decisioning API |
| Measurement | Knowing what happened | Events, dashboards, source of truth |

This doc is the gentle entry point.

If you feel like "I am an engineer, but marketing is new to me," start here before the roadmap.

You do not need to memorize everything on day one. Your first goal is to understand the story:

```text
Marriott wants people to discover hotels,
book directly,
join or use Bonvoy,
come back again,
and do all of this in a measurable, privacy-safe way.
```

That is the whole game.

## Marketing In One Plain Sentence

Marketing is how a business creates demand, guides users toward a valuable action, and keeps them coming back.

For Marriott Bonvoy, the valuable actions are:

- Search for a hotel.
- View a hotel page.
- Choose a room or rate.
- Book directly.
- Join or use Bonvoy.
- Return for another trip.
- Use Marriott instead of an OTA like Expedia.

## Your Role As An Engineer

You are not expected to write campaign copy or decide ad budgets.

Your job is to build the systems that make marketing work:

| Marketing Need | Engineering Work |
|---|---|
| People should find Marriott on Google | Build SEO-friendly pages |
| Pages should convert visitors | Improve speed, UX, and booking flow |
| Teams should know what works | Track events and conversions correctly |
| Ads should optimize well | Send accurate conversion signals |
| Users should get relevant experiences | Build personalization and segments |
| Data should be legal and trusted | Respect consent and privacy |
| Bonvoy should grow | Support loyalty journeys and member offers |

## The 5 Mental Models

If you remember only five things, remember these.

### 1. Direct Booking Is The Prize

If a guest books through Marriott directly, Marriott has:

- Better margin
- Better customer relationship
- Better first-party data
- Better chance to grow loyalty

If a guest books through an OTA, Marriott may pay a high commission and loses some relationship control.

### 2. Traffic Is Not Enough

Bad beginner thinking:

```text
More visitors = good.
```

Better thinking:

```text
More qualified visitors who book directly at good margin = good.
```

### 3. Measurement Is The Nervous System

If tracking is wrong, the business may spend money in the wrong place.

Example:

```text
Booking happened
  but conversion event failed
    -> ad platform thinks campaign failed
      -> bidding gets worse
```

### 4. Privacy Controls What You Can Use

Just because data exists does not mean you can use it for every purpose.

A user may allow analytics but not advertising. Your systems must respect that.

### 5. Loyalty Turns One Booking Into A Relationship

Bonvoy is valuable because it gives Marriott a reason to keep talking to the guest after one stay.

```text
One booking
  -> Bonvoy membership
    -> points and benefits
      -> repeat booking
        -> higher lifetime value
```

## The Main Funnel

Think of everything as a funnel.

```text
User has travel intent
  -> finds Marriott through Google/ad/email/app
    -> lands on page
      -> searches destination/dates
        -> views hotels
          -> selects rate
            -> books
              -> joins/uses Bonvoy
                -> returns later
```

Every doc in this pack explains one part of that funnel.

## The Same Funnel With Systems

```text
SEO / ads / email / app
  -> web or mobile app
    -> analytics and data layer
      -> search and availability
        -> CRS and pricing
          -> booking service
            -> CDP and CRM
              -> paid media conversion APIs
                -> loyalty lifecycle
```

This is why digital marketing becomes engineering-heavy at Marriott scale.

## Beginner Dictionary

| Word | Plain Meaning |
|---|---|
| Acquisition | Getting users to come to Marriott |
| Conversion | User completes the goal, usually booking |
| Funnel | Steps from visit to booking |
| Channel | Where the user came from, like Google, email, app, ad |
| Direct booking | Booking through Marriott-owned web/app |
| OTA | Third-party travel site like Expedia or Booking.com |
| SEO | Making pages show up well in Google without paying per click |
| Paid media | Ads such as Google Ads or Meta ads |
| Analytics | Measuring what users do |
| Event | A tracked action, like search or booking |
| Attribution | Deciding which channel gets credit |
| Incrementality | Proving whether marketing caused new bookings |
| Consent | User permission for tracking or personalization |
| CDP | Customer Data Platform, a unified customer profile system |
| CRM | Systems for email, push, lifecycle communication |
| Personalization | Showing different content to different users |
| Experiment | A/B test to prove whether a change works |
| Loyalty | Bonvoy membership, points, tiers, and repeat behavior |
| CLV | Customer lifetime value |
| ROAS | Revenue returned per ad dollar |
| CPA | Cost to get one booking/customer |
| RevPAR | Hotel revenue per available room |

## What To Read First

If you are brand new, do not read everything in order immediately.

Use this first pass:

| Step | Read | Your Goal |
|---|---|---|
| 1 | This doc | Understand the big picture |
| 2 | 00A Marketing Terms and Methods Cheat Sheet | Decode unfamiliar marketing words |
| 3 | README | See the full map |
| 4 | 01 Business Model | Understand why direct booking matters |
| 5 | 02 SEO, starter sections only | Understand how users find pages |
| 6 | 03 Analytics, starter sections only | Understand events and conversions |
| 7 | 08 Booking Funnel, starter sections only | Understand how marketing becomes revenue |
| 8 | 07 Loyalty, starter sections only | Understand Bonvoy as relationship engine |
| 9 | 10 Interview Playbook | Learn how to speak about it |

After that, come back for privacy, experimentation, paid media, AI, and production scenarios.

## What To Skip On First Read

It is okay to temporarily skip:

- `hreflang`
- Canonical edge cases
- Server-side tagging details
- Sample ratio mismatch
- Data clean rooms
- Media mix modeling
- Feature stores
- AI evaluation frameworks
- Production incident drills

These are important later, but not needed for your first mental model.

## First 7 Days Plan

### Day 1: Business Story

Read:

- This doc
- `01_Business_Model_KPIs_and_ROI.md`

Be able to say:

```text
Marriott wants more direct bookings because they are more profitable than OTA bookings and create a stronger loyalty relationship.
```

### Day 2: Funnel

Read:

- Starter section of `08_Booking_Funnel_Revenue_and_MarTech_Architecture.md`

Be able to draw:

```text
Landing -> Search -> Results -> Hotel detail -> Rate -> Checkout -> Confirmation
```

### Day 3: SEO

Read:

- Starter and rendering sections of `02_Technical_SEO_and_Web_Performance.md`

Be able to say:

```text
SEO helps high-intent travelers find Marriott pages on Google. Engineering affects SEO through rendering, speed, metadata, links, and structured data.
```

### Day 4: Analytics

Read:

- Starter and data layer sections of `03_Analytics_Event_Data_and_Measurement.md`

Be able to explain:

```text
An event is a recorded user action. Booking_complete is the most important conversion event.
```

### Day 5: Loyalty

Read:

- Starter sections of `07_Loyalty_Lifecycle_and_CRM.md`

Be able to say:

```text
Bonvoy turns a one-time guest into a known customer with repeat booking potential.
```

### Day 6: Paid Media And Privacy

Read:

- Starter sections of `06_Paid_Media_Attribution_and_Incrementality.md`
- Starter sections of `04_Privacy_Consent_Identity_and_CDP.md`

Be able to say:

```text
Ads need accurate conversion signals, but those signals must respect consent and privacy.
```

### Day 7: Explain The Whole System

Practice this answer:

```text
Digital marketing engineering at Marriott means helping users discover Marriott, book directly, get measured correctly, receive relevant experiences, and return through Bonvoy. The engineering systems include SEO-friendly pages, analytics events, consent-aware identity, paid media conversion APIs, experimentation, personalization, booking systems, and CRM lifecycle journeys.
```

## Tiny Exercises

### Exercise 1: Translate A Business Metric

Business says:

```text
Direct booking percent is down.
```

Translate to engineering checks:

- Did SEO traffic drop?
- Did mobile performance regress?
- Did checkout errors increase?
- Did OTA ads steal brand traffic?
- Did tracking break?
- Did member rates fail to show?

### Exercise 2: Translate A Technical Issue

Engineering says:

```text
LCP worsened on hotel detail pages.
```

Translate to business impact:

- Users wait longer.
- More users bounce.
- Fewer users select rates.
- Fewer direct bookings happen.
- Organic ranking may suffer.

### Exercise 3: Translate A Tracking Issue

Analytics says:

```text
booking_complete events dropped.
```

Ask:

- Did real bookings drop?
- Or did tracking break?
- What does backend booking system say?
- Did consent, GTM, or event schema change?

## Beginner Mistakes To Avoid

| Mistake | Better Thinking |
|---|---|
| More traffic is always good | Qualified direct traffic is what matters |
| Ads are only marketing's problem | Engineers build the tracking and conversion signals |
| SEO is only keywords | Technical SEO is rendering, speed, metadata, links, and crawl control |
| Analytics is just dashboards | Analytics starts with correct event design |
| Personalization is always good | It must respect privacy, speed, fairness, and measurement |
| AI can generate everything | AI needs trusted data, review, and evaluation |
| Loyalty means points only | Loyalty is identity, repeat behavior, and lifetime value |

## How To Know You Are Ready For The Main Docs

You are ready when these statements make sense:

- Direct bookings are usually more profitable than OTA bookings.
- SEO brings high-intent organic demand.
- Core Web Vitals affect user experience and conversion.
- Analytics events explain what users did.
- Consent decides what data can be collected or activated.
- Paid media needs conversion signals to optimize.
- Experiments prove whether a change caused improvement.
- Personalization should be measured and privacy-safe.
- Bonvoy increases customer lifetime value.
- Booking confirmation is the real revenue moment.

If these are clear, you are no longer a baby at this topic. You are ready for the starter-to-pro roadmap.

## The Comforting Truth

Marketing looks big because it has many terms.

Underneath, the logic is simple:

```text
Get the right user
  to the right page
    with the right message
      at the right time
        and measure whether it created profitable action.
```

That is learnable.
