# Booking Funnel, Revenue, and MarTech Architecture

## Technical Pre-Note

This doc is the bridge between marketing and real revenue systems.

For engineers, the booking funnel is a chain of dependencies:

- Landing page
- Search
- Availability
- Rate and offer eligibility
- Loyalty login/member rates
- Checkout
- Payment
- Confirmation
- Downstream events to analytics, CRM, CDP, and paid media

When conversion drops, debug both journeys: the user journey and the data journey.

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| Booking funnel | Path from landing to confirmation | Screens, APIs, event sequence |
| Drop-off | Users leave at a step | Funnel analytics and errors |
| Offer | Rate/package/benefit | Pricing, CMS, eligibility |
| Availability | Whether room can be booked | CRS/inventory service |
| Rate | Price plus booking rules | Pricing service and display |
| Checkout friction | Anything blocking booking | UX, forms, payment, auth |
| Confirmation | Booking becomes real | Source-of-truth event |
| MarTech | Marketing technology stack | Analytics, CDP, CRM, ads, experiments |

## Marketing Warm-Up

The booking funnel is where marketing promises become revenue.

The marketing idea:

```text
Attract interest
  -> reduce friction
    -> build trust
      -> make the right offer clear
        -> complete booking
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| Funnel | Step-by-step path to booking |
| Drop-off | Users leave before the next step |
| Offer | Rate, package, benefit, or deal |
| Availability | Whether a room can actually be booked |
| Rate | Price and rules for a room |
| Checkout friction | Anything that makes booking harder |
| Confirmation | Moment booking becomes real |

Marketing method to remember: if ads, SEO, or email promise one thing but the booking funnel shows another, trust and conversion suffer.

## Core Intuition

Marketing does not end at the landing page. For Marriott Bonvoy, marketing value is realized only when the user can search, find availability, select a rate, complete booking, and return as a loyal guest.

```text
Demand generation
  -> landing page
    -> search
      -> availability and rates
        -> rate selection
          -> checkout
            -> booking confirmation
              -> loyalty lifecycle
```

## Starter: Booking Funnel

| Step | User Action | Business Question |
|---|---|---|
| Landing | Arrives from search, ad, email, app | Did we attract relevant demand? |
| Search | Enters destination and dates | Can we satisfy intent? |
| Results | Compares properties | Are options relevant and available? |
| Hotel detail | Reviews property | Is the content persuasive and trustworthy? |
| Rate selection | Chooses room/rate | Is pricing clear and competitive? |
| Checkout | Enters guest/payment details | Is friction low? |
| Confirmation | Booking completed | Did we capture direct revenue? |
| Post-booking | Email/app/lifecycle begins | Can we drive retention? |

## Key Systems

| System | Purpose |
|---|---|
| Web/app | Direct booking experience |
| CMS | Content for hotels, destinations, offers |
| CRS | Central reservation system, source of truth for inventory |
| Revenue management | Pricing and demand optimization |
| Loyalty platform | Member identity, points, tiers |
| CDP | Unified customer profiles and segments |
| Analytics | Measurement and reporting |
| Tag manager | Web tracking and vendor tags |
| Ad platforms | Paid acquisition and retargeting |
| CRM | Email, push, lifecycle journeys |
| Experimentation platform | Test and rollout decisions |
| Search/recommendation | Rank hotels, offers, and content |

## Medium: Architecture View

```text
Acquisition channels
  SEO / SEM / email / app / affiliate / social
        |
        v
Marriott web/app experience
        |
        +--> CMS content
        +--> Search service
        +--> CRS availability
        +--> Pricing/rate service
        +--> Loyalty service
        +--> Experiment/personalization service
        |
        v
Booking service
        |
        +--> Confirmation
        +--> Analytics event
        +--> CAPI conversion
        +--> CRM lifecycle trigger
        +--> CDP profile update
```

## Revenue Management Connection

Revenue management decides how rooms are priced based on demand, seasonality, inventory, competitor context, and business goals.

Marketing engineering must display rates accurately and avoid mismatches.

### Common Rate Concepts

| Concept | Meaning |
|---|---|
| BAR | Best available rate |
| Member rate | Discount or special rate for loyalty members |
| Package rate | Bundle with breakfast, parking, resort credit, etc. |
| Points redemption | Pay with points |
| Cash + points | Hybrid redemption |
| Corporate rate | Negotiated business rate |
| Rate eligibility | Rules controlling who can book a rate |

## Funnel Debugging

When conversion drops, investigate by layer.

| Layer | Questions |
|---|---|
| Acquisition | Did traffic source mix change? |
| SEO | Did rankings or landing pages drop? |
| Performance | Did LCP/INP/CLS regress? |
| Search | Are users getting relevant results? |
| Availability | Are rooms unavailable for common searches? |
| Pricing | Are rates mismatched or unattractive? |
| Loyalty | Are member rates visible and eligible? |
| Checkout | Are form/payment errors up? |
| Tracking | Did events break? |
| Experimentation | Did a variant harm conversion? |

## Pro: Enterprise MarTech Architecture Principles

### 1. Separate Experience From Measurement

The page should render correctly even if marketing vendors are slow or blocked.

### 2. Treat Booking Confirmation As Source Of Truth

Client-side purchase events are useful, but backend booking events are more reliable for revenue.

### 3. Design For Idempotency

Booking events may be retried. Use stable IDs to avoid duplicate conversions.

### 4. Track Cancellations And Modifications

Gross bookings are not the same as realized revenue.

### 5. Keep Eligibility Centralized

Offers, rates, and loyalty benefits need consistent eligibility logic.

### 6. Build Observability

Monitor latency, errors, event drops, API failures, conversion anomalies, and funnel metrics.

## Booking Event Lifecycle

```text
booking_started
  -> room_selected
    -> rate_selected
      -> guest_details_submitted
        -> payment_started
          -> payment_authorized
            -> booking_complete
              -> confirmation_sent
                -> booking_modified or booking_cancelled
```

## Booking Event Fields

| Field | Why It Matters |
|---|---|
| booking_id | Deduplication and source of truth |
| hotel_id | Property reporting |
| brand | Brand performance |
| destination | Market analysis |
| check-in/out | Demand and seasonality |
| rate_plan | Offer and pricing analysis |
| room_type | Product analysis |
| booking_value | Revenue |
| currency | Reporting normalization |
| loyalty_id | Member behavior |
| channel | Acquisition source |
| consent | Activation rules |

## Failure Modes

| Failure | Impact |
|---|---|
| Availability service latency | Search abandonment |
| Rate mismatch | Trust loss and support burden |
| Payment failure spike | Direct revenue loss |
| Booking event not emitted | Underreported conversions |
| Duplicate booking event | Inflated revenue |
| Offer eligibility bug | Margin loss or customer frustration |
| CRM trigger failure | Missed lifecycle communication |
| CAPI failure | Paid media optimization weakens |

## Interview Answer Pattern

If asked to design a booking funnel for Marriott:

1. Define the user journey from acquisition to confirmation.
2. Integrate CMS, search, CRS, pricing, loyalty, and payment systems.
3. Make booking confirmation the reliable conversion source.
4. Emit structured events for each funnel stage.
5. Support direct booking incentives like member rates and loyalty enrollment.
6. Add experimentation and personalization carefully.
7. Send downstream signals to analytics, CDP, CRM, and paid media.
8. Monitor performance, errors, availability, rate mismatches, and conversion drops.
