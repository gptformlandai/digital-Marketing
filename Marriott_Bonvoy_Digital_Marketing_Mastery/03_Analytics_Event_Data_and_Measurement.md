# Analytics, Event Data, and Measurement

## Technical Pre-Note

Think of analytics as production telemetry for business behavior.

The engineering objects are familiar:

- Event names are API contracts.
- Event fields are schemas.
- Booking IDs are deduplication keys.
- Dashboards are derived views, not source of truth.
- Broken tracking is a production incident because it can misguide spend and strategy.

Before reading each analytics section, ask: "Where is this event created, validated, transported, stored, joined, and consumed?"

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| Event | Recorded user action | Data layer, collector, schema |
| Conversion | Important action | Booking/signup event and KPI |
| Funnel | Ordered journey steps | Event sequence and drop-off analysis |
| Session | One visit | Analytics identity and time windows |
| Segment | User group | Query/filter dimensions |
| Attribution | Credit for conversion | Touchpoint and conversion joins |
| Data layer | Tracking contract | Frontend-to-analytics interface |
| Dashboard | Business view of metrics | Warehouse/model output |

## Marketing Warm-Up

Analytics is how marketing learns what happened.

The marketing idea:

```text
We showed something
  -> user did or did not act
    -> we measure the action
      -> we decide what to improve
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| Event | A user action we record |
| Conversion | The important action, usually booking |
| Funnel | Steps leading to conversion |
| Segment | A group of users to compare |
| Attribution | Credit assigned to touchpoints |
| Cohort | Users grouped by time or behavior |

Marketing method to remember: measurement is not just counting. It is comparing behavior across channels, users, pages, and time so teams can make better decisions.

## Core Intuition

Marketing without measurement is guessing. Analytics is the system that turns user behavior into trustworthy business signals.

```text
User action
  -> event
    -> collection layer
      -> analytics pipeline
        -> reports and models
          -> business decision
```

## Starter: Basic Terms

| Term | Meaning |
|---|---|
| User | A person or device interacting with the site |
| Session | A visit or journey within a time window |
| Event | A specific action like search, click, view, or purchase |
| Property | A hotel or digital analytics account depending on context |
| Conversion | A business-critical event, usually booking completion |
| Funnel | Ordered steps users take toward conversion |
| Dimension | Attribute like brand, city, channel, loyalty tier |
| Metric | Number like sessions, revenue, conversion rate |

## Key Marriott Events

| Funnel Stage | Event |
|---|---|
| Acquisition | `page_view`, `campaign_landing`, `seo_landing` |
| Search | `hotel_search`, `destination_search`, `date_selected` |
| Results | `search_results_view`, `filter_applied`, `sort_applied` |
| Hotel detail | `hotel_detail_view`, `photo_view`, `amenity_click` |
| Rate selection | `rate_view`, `rate_selected`, `points_toggle` |
| Checkout | `guest_info_started`, `payment_started`, `booking_error` |
| Conversion | `booking_complete` |
| Loyalty | `bonvoy_signup_started`, `bonvoy_signup_complete`, `login_success` |
| Lifecycle | `email_click`, `push_open`, `offer_redeemed` |

## Data Layer

The data layer is a structured contract between product engineering and analytics/marketing tools.

### Example

```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "booking_complete",
  event_version: "1.0",
  booking_id: "BKG123",
  hotel_id: "H987",
  brand: "Marriott",
  destination_city: "Chicago",
  check_in_date: "2026-07-10",
  check_out_date: "2026-07-12",
  room_type: "King",
  rate_plan: "member_rate",
  booking_value: 598.00,
  currency: "USD",
  loyalty_tier: "platinum",
  marketing_channel: "organic_search"
});
```

## Medium: Event Design Principles

### Good Events Are

- Consistent: same name and fields across platforms.
- Versioned: breaking changes are controlled.
- Typed: numbers are numbers, dates are dates.
- Context-rich: include hotel, brand, channel, loyalty, device, region.
- Privacy-safe: no raw sensitive data in analytics events.
- Idempotent: conversion events can be deduplicated.
- Documented: teams know what each field means.

### Naming Rules

Use clear action-based names:

- `hotel_search`
- `hotel_detail_view`
- `rate_selected`
- `booking_complete`
- `bonvoy_signup_complete`

Avoid vague names:

- `click1`
- `submit`
- `new_event`
- `conversion_final_real`

## Measurement Architecture

```text
Web/app
  -> data layer
  -> tag manager / SDK
  -> event collector
  -> stream or batch pipeline
  -> warehouse / lake
  -> analytics tools / CDP / ad platforms / dashboards
```

## Google Tag Manager

GTM lets teams deploy and manage tracking tags with less application code churn.

| GTM Concept | Meaning |
|---|---|
| Tag | Code that sends data somewhere |
| Trigger | Rule for when a tag fires |
| Variable | Dynamic value used by tags and triggers |
| Data layer | Source of structured event data |

## Server-Side Tagging

Server-side tagging moves part of measurement from the browser to a controlled server environment.

### Benefits

- Better performance than many browser tags.
- More control over data sent to vendors.
- Better conversion reliability.
- Easier privacy filtering.
- Can support first-party endpoints.

### Risks

- More engineering ownership.
- Bad implementation can duplicate or lose events.
- Consent logic must still be respected.
- Debugging becomes more complex.

## Pro: Data Quality

Marketing decisions are only as good as the data.

### Data Quality Checks

| Check | Why |
|---|---|
| Event volume anomaly | Detect broken tracking after deploys |
| Conversion deduplication | Avoid inflated revenue and ROAS |
| Required field completeness | Prevent unusable analysis |
| Schema validation | Catch bad event shapes |
| Bot filtering | Avoid polluted traffic |
| Consent compliance | Avoid illegal or unethical collection |
| Identity stitching quality | Avoid duplicate or merged users incorrectly |

## Booking Funnel Metrics

| Step | Metric |
|---|---|
| Landing page | Sessions, bounce rate, LCP, source |
| Search | Search starts, search success rate |
| Results | Result views, filter usage, zero-result rate |
| Hotel detail | Detail views, photo engagement, rate clicks |
| Rate selection | Rate selected, member rate usage |
| Checkout | Form errors, payment errors, abandonment |
| Confirmation | Completed bookings, revenue, loyalty enrollment |

## Attribution Basics

Attribution decides which touchpoints get credit for a conversion.

| Model | Use | Risk |
|---|---|---|
| Last-click | Simple reporting | Over-credits final touch |
| First-click | Acquisition discovery | Ignores nurturing |
| Linear | Shared credit | Treats all touches equally |
| Position-based | First and last weighted more | Arbitrary weights |
| Data-driven | Model-based credit | Hard to explain and validate |

## Common Mistakes

| Mistake | Impact | Better Approach |
|---|---|---|
| Tracking clicks but not impressions | Cannot compute CTR or exposure | Track exposure and action |
| No event versioning | Dashboards silently break | Version schemas |
| Missing consent state | Compliance and analysis risk | Include consent context |
| No dedupe ID | Duplicate conversions | Use booking ID or event ID |
| Tracking after redirect only | Lost conversions | Server-side confirmation events |
| Raw PII in analytics | Privacy risk | Hash, tokenize, or exclude |

## Interview Answer Pattern

If asked to design marketing analytics:

1. Define business goals and conversion events.
2. Design an event taxonomy across acquisition, search, booking, and loyalty.
3. Use a data layer contract for web/app events.
4. Send events through tag manager/SDK and server-side collection.
5. Store raw and modeled data in a warehouse.
6. Enforce consent, privacy, schema validation, and deduplication.
7. Expose data to dashboards, CDP, paid media, and experimentation systems.
8. Add monitoring for event drops, spikes, and missing fields.
