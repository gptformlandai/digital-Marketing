# Loyalty, Lifecycle, and CRM

## Technical Pre-Note

Read loyalty as identity plus lifecycle state.

Bonvoy is not only points. For engineering, it is a graph of:

- Member profile
- Login/account identity
- Tier and benefits
- Points balance
- Booking and stay history
- Preferences
- CRM engagement
- Segments and suppression rules

Before reading lifecycle sections, ask: "What event moves the user to the next state, and what systems need to know?"

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| Loyalty | Ongoing customer relationship | Member profile, tier, points |
| Lifecycle | Customer stages over time | State transitions and CRM journeys |
| Activation | First valuable action after signup | Signup-to-booking events |
| Retention | Keeping users active | Repeat booking cohorts |
| Churn | User becomes inactive | Inactivity segments |
| Winback | Bring inactive users back | CRM and paid audiences |
| CRM journey | Automated message flow | Triggers, suppression, frequency caps |
| Offer eligibility | Who can receive/book offer | Rules service and profile data |

## Marketing Warm-Up

Loyalty marketing is about turning one transaction into an ongoing relationship.

The marketing idea:

```text
Guest books once
  -> joins or uses Bonvoy
    -> receives value
      -> comes back
        -> becomes more valuable over time
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| Lifecycle | Customer journey over time |
| Activation | First valuable action after signup |
| Engagement | User interacts with Marriott/Bonvoy |
| Retention | User keeps coming back |
| Churn | User becomes inactive |
| Winback | Bring inactive user back |
| CRM journey | Automated email/push/message flow |

Marketing method to remember: loyalty success is not just signups. It is activation, repeat booking, direct channel usage, and long-term value.

## Core Intuition

Bonvoy is not just a rewards program. It is a first-party demand engine.

Loyalty helps Marriott:

- Reduce dependence on OTAs.
- Increase repeat bookings.
- Grow customer lifetime value.
- Collect consented first-party data.
- Improve personalization.
- Strengthen credit card and partner economics.

## Starter: Loyalty Basics

| Concept | Meaning |
|---|---|
| Enrollment | User joins Bonvoy |
| Activation | New member takes first valuable action |
| Earn | Member earns points |
| Burn | Member redeems points |
| Tier | Status level based on activity |
| Elite benefit | Perks such as upgrades or late checkout |
| Member rate | Special direct-booking rate for members |
| Lifecycle | Journey from prospect to loyal repeat guest |

## Loyalty Funnel

```text
Anonymous visitor
  -> account created
    -> Bonvoy enrolled
      -> first direct booking
        -> first stay
          -> points earned
            -> repeat booking
              -> tier progression
                -> credit card or partner engagement
```

## Lifecycle Stages

| Stage | Goal | Example Message |
|---|---|---|
| Prospect | Convert to booking or enrollment | Join for member rates |
| New member | Activate | Complete your profile and book direct |
| First-time guest | Encourage second stay | Use your points on your next trip |
| Active member | Increase frequency | Personalized destination/offers |
| Elite member | Retain and recognize | Benefits, upgrades, exclusive offers |
| Lapsed member | Win back | We found new offers in your favorite city |
| High-value member | Protect relationship | Premium service and relevant benefits |

## Medium: CRM Journeys

CRM systems coordinate messages across email, push, SMS, app, web, and paid audiences.

### Common Journeys

- Welcome series after enrollment.
- Abandoned search reminder.
- Abandoned booking reminder.
- Pre-arrival upsell.
- In-stay service prompts.
- Post-stay review request.
- Points balance reminder.
- Tier progress reminder.
- Lapsed member winback.
- Credit card offer eligibility journey.

## Segmentation

| Segment | Possible Use |
|---|---|
| Anonymous high-intent searcher | Encourage booking or sign-in |
| New Bonvoy member, no booking | Activation campaign |
| Member searched beach hotels | Beach destination recommendations |
| Business traveler | Weekday city offers and app convenience |
| Family traveler | Suites, breakfast, connecting room content |
| Elite member | Recognition and premium benefits |
| Lapsed member | Winback offers |
| Recent booker | Suppress from acquisition ads |

## Pro: Loyalty Data Architecture

```text
Web/app behavior
  -> event pipeline
Booking/stay history
  -> reservation and property systems
Loyalty profile
  -> member tier, points, preferences
CRM engagement
  -> email, push, offer interactions
CDP
  -> unified profile and segments
Activation channels
  -> web, app, email, push, paid media
```

## Loyalty Metrics

| Metric | Meaning |
|---|---|
| Enrollment rate | Percent of eligible users joining |
| Activation rate | New members taking first key action |
| Repeat booking rate | Members booking again |
| Direct booking rate | Member bookings through owned channels |
| Points redemption rate | Engagement with loyalty value |
| Tier progression | Movement into higher loyalty tiers |
| Churn risk | Likelihood of member inactivity |
| CLV | Long-term member value |
| Credit card conversion | Eligible members adopting partner cards |

## Engineering Considerations

### Eligibility

Not every user should see every offer.

Eligibility can depend on:

- Region
- Member tier
- Consent
- Stay history
- Points balance
- Rate availability
- Credit card rules
- Brand/property participation

### Suppression

Suppression is as important as targeting.

Suppress users who:

- Already booked.
- Opted out.
- Are in service recovery flows.
- Are ineligible for an offer.
- Should not receive acquisition spend.

### Frequency Capping

Too many messages damage trust.

Track:

- Emails per week
- Pushes per day
- Same-offer repetition
- Channel fatigue
- Unsubscribe or opt-out rates

## Common Mistakes

| Mistake | Better Approach |
|---|---|
| Treating enrollment as the end goal | Optimize activation and repeat booking |
| Sending the same offer to everyone | Segment by intent, value, and eligibility |
| Ignoring suppression | Avoid waste and user frustration |
| Not joining stay data to digital data | Build full lifecycle understanding |
| Optimizing opens instead of bookings | Measure downstream business outcomes |

## Interview Answer Pattern

If asked how Bonvoy changes digital marketing architecture:

1. Explain that loyalty creates first-party identity and repeat demand.
2. Connect login/member ID to web, app, booking, stay, and CRM behavior.
3. Build segments based on intent, value, lifecycle stage, and eligibility.
4. Activate segments across web, app, email, push, and paid media.
5. Suppress ineligible or already-converted users.
6. Measure enrollment, activation, repeat booking, direct booking, and CLV.
7. Use experiments and holdouts to prove lifecycle campaigns are incremental.
