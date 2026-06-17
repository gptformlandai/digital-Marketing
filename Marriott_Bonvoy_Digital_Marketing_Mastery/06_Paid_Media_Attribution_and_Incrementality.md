# Paid Media, Attribution, and Incrementality

## Technical Pre-Note

Do not read paid media as "ad buying." Read it as signal engineering.

The technical responsibilities are:

- Preserve campaign and click IDs.
- Capture conversion events from reliable sources.
- Send eligible conversions to vendor APIs.
- Deduplicate browser and server events.
- Respect consent and suppression.
- Monitor delivery, match rate, lag, and API errors.

The big mental split: attribution reports who gets credit; incrementality asks whether the booking would have happened anyway.

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| Paid media | Paid traffic source | Campaign params, landing pages |
| Impression/click | Ad shown/ad clicked | Ad platform reporting and click IDs |
| Campaign | Paid initiative | Budget, audience, conversion goal |
| Audience | Users targeted or excluded | CDP segment and vendor upload |
| Retargeting | Ads to previous visitors | Behavioral audience and suppression |
| Attribution | Channel credit | Touchpoint-to-booking joins |
| Incrementality | Causal marketing lift | Holdouts and lift tests |
| CAPI | Server conversion API | Backend event delivery to platforms |

## Marketing Warm-Up

Paid media is marketing where the business pays to reach users.

The marketing idea:

```text
Pay to show message
  -> user clicks or views
    -> user may book
      -> measure whether spend was worth it
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| Impression | Ad was shown |
| Click | User clicked the ad |
| Campaign | Paid initiative with budget and goal |
| Audience | Group targeted or excluded |
| Retargeting | Ads to users who already showed intent |
| CPA | Cost to get one booking/action |
| ROAS | Revenue returned per ad dollar |

Marketing method to remember: paid media is only good if it creates incremental profitable action. A campaign can look good in attribution while still wasting money.

## Core Intuition

Paid media is controlled demand generation. The engineering job is to make ad signals accurate, privacy-safe, and useful enough for platforms and humans to optimize spend.

```text
Ad click or impression
  -> landing page
    -> user journey
      -> booking conversion
        -> conversion signal sent back
          -> bidding and budget decisions improve
```

## Starter: Paid Media Terms

| Term | Meaning |
|---|---|
| PPC | Pay per click |
| SEM | Paid search advertising |
| Pixel | Browser JavaScript that reports behavior |
| CAPI | Server-to-server conversion API |
| Click ID | ID appended to landing URL by ad platform |
| Retargeting | Ads to users who previously showed intent |
| Audience | Group of users eligible for targeting |
| Suppression | Excluding users from ads |
| ROAS | Revenue per ad dollar |
| CPA | Cost per acquisition |

## Why Brand Defense Exists

OTAs can bid on hotel brand searches. If Marriott does not defend high-intent brand terms, users may click an OTA ad and book through a higher-cost channel.

The business logic:

```text
Small paid search cost to defend brand click
  < much larger OTA commission
```

## Conversion APIs

Browser pixels are less reliable because of ad blockers, browser privacy changes, network loss, and consent restrictions. Conversion APIs send eligible conversion events from server to platform.

### Flow

```text
Booking completed
  -> backend emits conversion event
    -> consent and eligibility checked
      -> payload enriched with click ID or hashed identity
        -> sent to ad platform API
          -> platform deduplicates with browser pixel if needed
```

## Medium: CAPI Payload Design

Typical fields:

```json
{
  "event_name": "booking_complete",
  "event_time": 1781697600,
  "event_id": "booking_BKG123",
  "booking_id": "BKG123",
  "value": 598.00,
  "currency": "USD",
  "hotel_id": "H987",
  "brand": "Marriott",
  "click_id": "example_click_id",
  "user_data": {
    "email_sha256": "hashed_email_when_allowed"
  },
  "consent": {
    "advertising": true
  }
}
```

## Deduplication

If both browser pixel and server CAPI report the same booking, the ad platform needs a shared ID.

```text
Browser event_id = booking_BKG123
Server event_id = booking_BKG123
Platform deduplicates
```

Without dedupe, conversions and ROAS may be inflated.

## Audience Syncing

Audience syncing sends eligible segments to platforms.

### Examples

- Target users who searched but did not book.
- Exclude users who already booked.
- Retarget Bonvoy members inactive for 180 days.
- Build lookalikes from high-value direct bookers where allowed.
- Suppress users who opted out of advertising.

## Attribution

Attribution assigns credit to touchpoints.

| Model | Strength | Weakness |
|---|---|---|
| Last-click | Easy to understand | Overvalues final touch |
| First-click | Values discovery | Ignores nurture |
| Linear | Simple multi-touch | Treats all touches equally |
| Data-driven | Uses observed behavior | Can be opaque |

## Pro: Incrementality

Attribution asks:

> Which touchpoint gets credit?

Incrementality asks:

> Would the booking have happened anyway?

That second question is more important for budget decisions.

## Incrementality Methods

| Method | How It Works | Use |
|---|---|---|
| User holdout | Exclude random users from campaign | Retargeting and lifecycle |
| Geo experiment | Run campaign in some regions, hold out others | Regional media tests |
| Conversion lift test | Platform-managed exposed vs control | Paid social/search |
| Media mix modeling | Statistical model across channels/time | Budget planning |
| Ghost ads | Simulate ad opportunity without showing ad | Advanced ad measurement |

## When Attribution Lies

Attribution can over-credit:

- Brand search from users who already planned to book.
- Retargeting ads shown to users already close to booking.
- Email clicks from users who would have returned anyway.
- Last-touch affiliates or coupon sites.

Use incrementality to validate whether spend creates new bookings.

## Paid Media Engineering Checklist

- Preserve click IDs through landing, redirects, and booking flow.
- Capture campaign parameters consistently.
- Tie conversion events to booking IDs.
- Send server-side conversion events with retries.
- Deduplicate browser and server events.
- Respect consent and suppression.
- Monitor platform API failures.
- Monitor match rate, event volume, and conversion lag.
- Separate gross revenue, net revenue, and canceled bookings.

## Failure Modes

| Failure | Impact |
|---|---|
| Click IDs dropped | Campaigns cannot optimize |
| Duplicate conversion events | Inflated ROAS |
| Missing consent checks | Compliance risk |
| Delayed events | Bidding systems get weaker signals |
| No cancellation adjustment | Revenue overstated |
| Bad audience suppression | Wasted spend on users who already booked |
| Attribution-only budget decisions | Overspending on non-incremental channels |

## Interview Answer Pattern

If asked to design paid media measurement:

1. Capture landing parameters and click IDs.
2. Track funnel events with a stable booking ID.
3. Send booking conversions server-side with consent checks.
4. Deduplicate browser and server events.
5. Sync audiences only when eligible and privacy-safe.
6. Build dashboards for CPA, ROAS, match rate, and data quality.
7. Validate budget decisions with incrementality tests, not attribution alone.
