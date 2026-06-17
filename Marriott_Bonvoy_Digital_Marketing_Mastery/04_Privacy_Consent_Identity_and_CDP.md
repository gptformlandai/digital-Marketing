# Privacy, Consent, Identity, and CDP

## Technical Pre-Note

Read this as distributed systems plus rules about allowed data use.

The hard part is not only collecting consent. The hard part is carrying consent through every downstream system:

- Browser/app collection
- Event pipeline
- Warehouse
- CDP profile
- CRM journey
- Paid media audience
- Personalization decision
- Deletion or opt-out workflow

Your engineer question should be: "Can this data be used for this purpose, in this region, for this user, at this time?"

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| Consent | Permission to use data | CMP state and event fields |
| Purpose | Reason data is used | Analytics, ads, personalization flags |
| First-party data | Data from owned channels | Web/app, Bonvoy, booking systems |
| Identity resolution | Connecting user signals | Anonymous ID, login ID, loyalty ID |
| CDP | Unified customer profile platform | Profile, segments, activations |
| Audience sync | Send eligible users to platforms | Hashed identifiers and vendor APIs |
| Suppression | Exclude users from messages/ads | Segment rules and freshness |
| Clean room | Privacy-safe partner analysis | Controlled matching and measurement |

## Marketing Warm-Up

Modern marketing works better when the business recognizes the customer, but recognition requires permission and trust.

The marketing idea:

```text
Known customer
  -> more relevant message
    -> better experience
      -> higher chance of booking or returning
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| First-party data | Data Marriott gets directly from its own users |
| Consent | Permission to collect or use data |
| Purpose | Reason for using data, like analytics or advertising |
| Profile | Combined view of a user/member |
| Segment | Group built from profile or behavior |
| Activation | Sending a segment to email, web, app, or ads |

Marketing method to remember: personalization and targeting should be permission-based. Good marketing does not just ask "can we track this?" It asks "are we allowed to use this data for this purpose?"

## Core Intuition

Modern marketing depends on recognizing users, but privacy rules control when and how that recognition is allowed.

The winning architecture is not "track everything." It is "use first-party data responsibly, with consent, minimization, and auditability."

## Starter: Privacy Terms

| Term | Meaning |
|---|---|
| Consent | User permission for specific data uses |
| CMP | Consent Management Platform, usually the cookie banner system |
| First-party data | Data collected directly by Marriott-owned channels |
| Third-party data | Data from outside sources or trackers |
| PII | Personally identifiable information |
| Pseudonymous ID | Identifier that does not directly reveal identity |
| Data subject request | User request to access/delete/correct data |
| Purpose limitation | Use data only for declared purposes |

## Why Marriott Has A First-Party Advantage

Bonvoy creates a direct relationship with the guest:

- Login identity
- Loyalty tier
- Stay history
- Preferences
- Points activity
- App usage
- Email/push engagement
- Credit card partnership signals where allowed

This gives Marriott an advantage as browser cookies and third-party tracking weaken.

## Consent-Aware Tracking

```text
User visits site
  -> CMP loads regional rules
    -> user grants or denies purposes
      -> tags and SDKs fire only if allowed
        -> consent state is stored with events
```

## Medium: Identity Resolution

Identity resolution connects signals that belong to the same user or household while respecting privacy rules.

### Common IDs

| ID | Example | Use |
|---|---|---|
| Anonymous device ID | Browser/app ID | Pre-login behavior |
| Session ID | Visit-level ID | Funnel analysis |
| Login ID | Account ID | Cross-device recognition |
| Loyalty ID | Bonvoy member ID | Loyalty personalization |
| Hashed email | SHA-256 email hash | Audience matching where consented |
| Booking ID | Confirmation ID | Conversion deduplication |

### Identity Graph

```text
anonymous_id
  -> login_id after sign-in
    -> loyalty_id
      -> bookings
        -> preferences
          -> segments
```

## CDP: Customer Data Platform

A CDP builds a unified customer profile from many sources and activates that profile across channels.

### CDP Inputs

- Web events
- App events
- Booking events
- Loyalty profile
- Email engagement
- Call center interactions
- Stay history
- Offer redemptions

### CDP Outputs

- Segments
- Personalization decisions
- Email/push audiences
- Paid media audiences
- Analytics exports
- Suppression lists

## Privacy-First CDP Design

| Requirement | Design Response |
|---|---|
| Consent varies by region | Store region and consent purpose with events |
| Users request deletion | Maintain deletion workflows across downstream systems |
| Data should be minimized | Collect only fields needed for a purpose |
| Vendors receive limited data | Filter and transform outbound payloads |
| Auditors need evidence | Log consent state and activation decisions |
| Users opt out | Suppress from personalization and ad audiences |

## Pro: Consent State As A First-Class Field

Every event should carry enough context to enforce downstream use.

Example fields:

```json
{
  "event": "hotel_detail_view",
  "anonymous_id": "anon_123",
  "region": "US-CA",
  "consent": {
    "analytics": true,
    "personalization": false,
    "advertising": false,
    "timestamp": "2026-06-17T10:00:00Z",
    "policy_version": "2026.1"
  }
}
```

## Audience Syncing

Audience syncing sends eligible user segments to ad platforms.

Example:

```text
Bonvoy members inactive for 180 days
  -> filter users with advertising consent
    -> hash emails with SHA-256
      -> upload to Google Customer Match or Meta Custom Audiences
        -> measure campaign lift
```

## Data Clean Rooms

A data clean room lets two parties compare or analyze data without fully exposing raw user-level data to each other.

### Use Cases

- Measuring partner campaigns.
- Matching loyalty users to media exposure.
- Understanding incrementality with privacy controls.
- Collaborating with credit card or media partners.

## Failure Modes

| Failure | Impact |
|---|---|
| Tags fire before consent | Compliance risk |
| Consent not passed downstream | Data used for wrong purpose |
| Raw email sent to analytics | Privacy and security risk |
| Deletion not propagated | Legal and trust risk |
| Identity graph over-merges users | Bad personalization and privacy risk |
| Audience sync ignores opt-out | Serious compliance issue |

## Common Mistakes

| Mistake | Better Approach |
|---|---|
| Treating consent as frontend-only | Store and enforce consent throughout pipelines |
| Sending all data to all vendors | Use purpose-based filtering |
| Assuming login means advertising consent | Separate authentication from marketing consent |
| Building personalization without opt-out | Respect purpose and preference controls |
| Keeping data forever | Define retention policies |

## Interview Answer Pattern

If asked how to design privacy-safe personalization:

1. Start with explicit purposes: analytics, personalization, advertising.
2. Capture consent through CMP and attach consent state to events.
3. Use first-party identifiers after login or loyalty enrollment.
4. Build profiles in a CDP with purpose-based access controls.
5. Activate only eligible users to personalization, email, push, or ads.
6. Add suppression, deletion, retention, and audit workflows.
7. Monitor for data leakage and vendor payload violations.
