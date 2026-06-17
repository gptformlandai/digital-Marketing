# Marketing Terms and Methods Cheat Sheet

## Technical Pre-Note

Use this as a translation layer while reading the other docs.

When you see a marketing term, do not stop at the definition. Convert it into:

- A user behavior
- A tracked event
- A system or API
- A dashboard metric
- A business outcome

Example:

```text
Retargeting
  -> user showed intent but did not book
    -> audience segment
      -> paid media sync
        -> conversion and suppression measurement
```

## Marketing Terms And Methods Used In This Doc

This entire doc is a decoder. It covers the terms you will repeatedly see across the pack:

| Group | What It Helps You Understand |
|---|---|
| Funnel terms | How users move from awareness to booking |
| Channel terms | Where demand comes from |
| Measurement terms | How marketing knows what happened |
| Paid media terms | How paid campaigns are bought and measured |
| SEO terms | How organic search discovery works |
| Lifecycle terms | How customers are retained over time |
| Experimentation terms | How teams prove a change worked |
| Privacy terms | How data use is controlled |

Use this doc whenever a marketing word feels vague.

The goal is not memorization. The goal is translation:

```text
Marketing word
  -> plain-English meaning
    -> user behavior
      -> system or data object
        -> business impact
```

## The Simplest Marketing Model

Marketing tries to answer five questions:

| Question | Marriott Example |
|---|---|
| Who should we reach? | Travelers looking for hotels in Chicago |
| What should we show them? | A hotel page, offer, member rate, or destination guide |
| Where should we reach them? | Google, email, app, paid ad, website |
| What action do we want? | Search, book, join Bonvoy, return |
| How do we know it worked? | Events, bookings, revenue, repeat stays |

## Funnel Terms

| Term | Plain Meaning | Engineering Translation |
|---|---|---|
| Awareness | User becomes aware Marriott is an option | Impression, landing page visit, SEO result |
| Acquisition | Bringing users into Marriott-owned channels | SEO, ads, email, app links, referrals |
| Consideration | User compares options | Search results, hotel detail pages, photos, reviews |
| Conversion | User completes desired action | `booking_complete`, `signup_complete` |
| Retention | User comes back later | CRM, loyalty, app, email, personalization |
| Funnel drop-off | Users leave before completing action | Step-level analytics and error debugging |

## Channel Terms

| Term | Plain Meaning |
|---|---|
| Organic search | Free traffic from Google/Bing results |
| Paid search | Ads shown on search engines |
| Paid social | Ads on Meta, TikTok, LinkedIn, etc. |
| Email | Marketing or lifecycle messages in inbox |
| Push | Mobile app notifications |
| Direct | User types URL, opens app, or arrives without clear referral |
| Referral | User comes from another website |
| OTA | Third-party travel seller like Expedia or Booking.com |
| Metasearch | Travel comparison surfaces like Google Hotels or Trivago |

## Measurement Terms

| Term | Plain Meaning | Watch Out |
|---|---|---|
| Event | Tracked user action | Must be named and shaped consistently |
| Conversion | Important event | Should map to business value |
| Session | One visit | Definitions vary by tool |
| User | Person/device/account | Identity can be messy |
| Attribution | Who gets credit | Credit is not always causality |
| Incrementality | Did marketing cause new action? | Requires holdout or lift testing |
| Segment | Group of users | Needs clear eligibility rules |
| Cohort | Group over time | Useful for retention and loyalty |
| Dashboard | View of data | Not always source of truth |

## Paid Media Terms

| Term | Plain Meaning |
|---|---|
| Impression | Ad was shown |
| Click | User clicked ad |
| CPC | Cost per click |
| CPM | Cost per thousand impressions |
| CPA | Cost per acquisition/action |
| ROAS | Revenue returned per ad dollar |
| Campaign | A marketing initiative with budget and goal |
| Ad group | Subgroup inside a campaign |
| Keyword | Search term advertiser bids on |
| Audience | Group of users to target or exclude |
| Retargeting | Ads to users who already showed intent |
| Suppression | Excluding users, often because they already booked |
| Click ID | Tracking ID added by ad platform |
| CAPI | Server-side conversion reporting API |

## SEO Terms

| Term | Plain Meaning |
|---|---|
| Query | What user searches |
| Keyword | Search phrase you care about |
| SERP | Search engine results page |
| Organic result | Non-paid search result |
| CTR | Percent who click after seeing result |
| Crawl | Search bot fetches page |
| Index | Search engine stores page |
| Rank | Position in results |
| Schema | Structured data for search engines |
| Canonical | Preferred page when similar URLs exist |
| `hreflang` | Language/region relationship between pages |

## Lifecycle And CRM Terms

| Term | Plain Meaning |
|---|---|
| Lifecycle | Stages of a customer relationship |
| Activation | New user/member takes first valuable action |
| Engagement | User interacts with messages or product |
| Retention | User keeps coming back |
| Churn | User becomes inactive |
| Winback | Campaign to bring inactive users back |
| Journey | Automated message flow |
| Frequency cap | Limit on how often users receive messages |
| Offer eligibility | Rules deciding who can receive/book an offer |

## Experimentation Terms

| Term | Plain Meaning |
|---|---|
| Hypothesis | What we think will happen and why |
| Control | Current experience |
| Variant | New experience |
| Randomization | Fair split of users |
| Exposure | User actually saw the tested experience |
| Primary metric | Main success metric |
| Guardrail | Metric that must not get worse |
| MDE | Smallest effect the test can reliably detect |
| SRM | Traffic split looks wrong |

## Privacy And Identity Terms

| Term | Plain Meaning |
|---|---|
| Consent | User permission for data use |
| Purpose | Why data is collected or used |
| First-party data | Data Marriott collects directly |
| Third-party cookie | Cross-site tracking cookie |
| PII | Data that can identify a person |
| Hashed email | Email transformed for matching without raw email |
| CDP | Customer profile and segment system |
| Identity resolution | Connecting user signals to the same person/account |

## Marketing Methods In Plain English

| Method | What Marketers Are Trying To Do | Engineering Support |
|---|---|---|
| SEO | Get free high-intent traffic | Crawlable fast pages, schema, links |
| Paid search | Buy high-intent traffic | Landing pages, click IDs, conversions |
| Retargeting | Bring back interested users | Audiences, suppression, CAPI |
| CRM lifecycle | Nudge users over time | Events, journeys, eligibility, freshness |
| Personalization | Show more relevant content | Identity, consent, decisioning |
| A/B testing | Prove what works | Assignment, exposure, metrics |
| Attribution | Report channel credit | Touchpoint data and conversion joins |
| Incrementality | Prove causal lift | Holdouts, geo tests, lift tests |
| Loyalty marketing | Increase repeat value | Member profile, tier, points, offers |

## When You Hear This, Think This

| Marketing Phrase | Engineering Thought |
|---|---|
| "Traffic is down" | Which channel, page type, device, market, and tracking source? |
| "Conversion is down" | Which funnel step, error, performance metric, or offer changed? |
| "ROAS is down" | Did real performance drop or did conversion measurement break? |
| "We need personalization" | What data, consent, placement, fallback, and measurement? |
| "We need a new tag" | What purpose, consent, payload, performance cost, and vendor risk? |
| "Campaign performed well" | Was it incremental or just attributed? |
| "Users are churning" | Which cohort, lifecycle stage, and reactivation trigger? |
| "SEO dropped" | Crawl, index, rank, rendering, canonical, schema, or analytics? |

## First-Principles Question

Whenever you get lost, ask:

```text
What user action are we trying to influence,
what system observes it,
what data proves it,
and how does it affect profitable direct bookings or loyalty?
```
