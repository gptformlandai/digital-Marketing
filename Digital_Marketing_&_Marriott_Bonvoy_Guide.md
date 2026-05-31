# Digital Marketing & Marriott Bonvoy — Complete Guide

> A beginner-friendly guide for a Senior Software Engineer joining Marriott Bonvoy, covering Digital Marketing fundamentals, Technical SEO, Analytics, and Business ROI mechanics.

---

## Table of Contents

1. [Business Abbreviations & Glossary](#business-abbreviations--glossary)
2. [How Marriott Actually Makes Money](#how-marriott-actually-makes-money)
3. [Marriott Bonvoy as a Profit Engine](#marriott-bonvoy-as-a-profit-engine)
4. [The Direct Booking War](#the-direct-booking-war)
5. [Key Business KPIs](#key-business-kpis)
6. [How Digital Marketing Drives KPIs](#how-digital-marketing-drives-kpis)
7. [The Marriott Technology Ecosystem](#the-marriott-technology-ecosystem)
8. [Competitive Landscape](#competitive-landscape)
9. [Engineering Decisions → Business ROI](#engineering-decisions--business-roi)
10. [Digital Marketing Modules](#digital-marketing-modules)
    - [Module 1: Technical SEO](#module-1-technical-seo)
    - [Module 2: Analytics & Measurement](#module-2-analytics--measurement)
    - [Module 3: Experimentation & Personalization](#module-3-experimentation--personalization)
    - [Module 4: Paid Media Infrastructure](#module-4-paid-media-infrastructure)
    - [Module 5: AI + Marketing](#module-5-ai--marketing)
11. [Suggested Learning Order & Time](#suggested-learning-order--time)
12. [Free Resources](#free-resources)

---

## Business Abbreviations & Glossary

| Abbreviation | Full Form | What It Means (Plain English) | Example |
|-------------|-----------|-------------------------------|---------|
| **OTA** | Online Travel Agency | Third-party websites that sell hotel rooms and take 15-25% commission | Expedia, Booking.com, Hotels.com, Priceline, Agoda |
| **RevPAR** | Revenue Per Available Room | Total room revenue ÷ total available rooms. The #1 hotel industry metric. | If a 100-room hotel makes $20,000 in a night → RevPAR = $200 |
| **ADR** | Average Daily Rate | Average price per room that was actually sold | 80 rooms sold at total $24,000 → ADR = $300 |
| **CPA** | Cost Per Acquisition | How much money it costs to get one booking/customer | Spent $5,000 on ads, got 100 bookings → CPA = $50 |
| **ROAS** | Return On Ad Spend | Revenue generated per $1 spent on ads | Spent $1,000 on ads, made $10,000 in bookings → ROAS = 10x |
| **CLV / LTV** | Customer Lifetime Value | Total revenue from one customer over their entire relationship | A Platinum member might spend $50K+ over 10 years |
| **CRS** | Central Reservation System | The source of truth for room inventory & availability | When you check "available rooms" — this is the system that knows |
| **CMS** | Content Management System | Powers hotel pages, destination content, promotional offers | Think WordPress but enterprise-scale |
| **CDP** | Customer Data Platform | Unified view of each guest across all touchpoints (web, app, email, in-hotel) | "This user browsed Miami hotels, opened 3 emails, has 50K points" |
| **CTR** | Click-Through Rate | % of people who see a link/ad and actually click it | 1,000 people saw your Google result, 50 clicked → CTR = 5% |
| **CRO** | Conversion Rate Optimization | Improving the % of visitors who complete a desired action (booking) | Changing button color/text/position to get more clicks |
| **SEO** | Search Engine Optimization | Making your website rank higher on Google for relevant searches | Ranking #1 for "hotels in New York" |
| **SEM** | Search Engine Marketing | Paying for ads on search engines (Google Ads, Bing Ads) | The "Sponsored" results at the top of Google |
| **PPC** | Pay Per Click | Ad model where you pay each time someone clicks your ad | Google Ads charges $2.50 every time someone clicks your hotel ad |
| **GTM** | Google Tag Manager | Tool to manage tracking code without redeploying the site | Marketing adds a Facebook pixel without bothering engineering |
| **GA4** | Google Analytics 4 | Current version of Google's analytics platform | Tracks page views, events, conversions on your site |
| **CAPI** | Conversion API | Server-to-server conversion tracking (bypasses browser limitations) | Your server tells Meta "this user booked" directly |
| **CMP** | Consent Management Platform | The cookie consent banners (legal compliance for tracking) | "Accept all cookies" popup |
| **SSR** | Server-Side Rendering | Server generates full HTML before sending to browser | Better for SEO — Google sees content immediately |
| **CSR** | Client-Side Rendering | Browser downloads JavaScript, then JS builds the page | Risky for SEO — Google may not wait for JS execution |
| **SSG** | Static Site Generation | Pages pre-built at deploy time | Fast and SEO-friendly for content that doesn't change often |
| **ISR** | Incremental Static Regeneration | Mix of SSG + dynamic updates | Good for large sites with mostly-static content |
| **CWV** | Core Web Vitals | Google's page experience metrics (LCP, INP, CLS) | Directly affects Google rankings |
| **LCP** | Largest Contentful Paint | How fast the main content loads | "How long until I see the hotel photo?" |
| **INP** | Interaction to Next Paint | How fast the page responds to user input | "I clicked Book Now — why is nothing happening?" |
| **CLS** | Cumulative Layout Shift | How much stuff jumps around while loading | "I was about to tap Search but an ad pushed it down!" |
| **MDE** | Minimum Detectable Effect | Smallest improvement an A/B test can reliably detect | "Can we detect a 0.5% conversion lift with our traffic?" |
| **OKR** | Objectives and Key Results | Goal-setting framework used in corporate strategy | Objective: "Increase direct bookings" → KR: "Reduce OTA mix by 5%" |
| **DKIM** | DomainKeys Identified Mail | Email authentication to prevent spoofing | Ensures emails from "marriott.com" are actually from Marriott |
| **SPF** | Sender Policy Framework | Email authentication — lists which servers can send email for your domain | Prevents spammers from sending fake Marriott emails |
| **DMARC** | Domain-based Message Authentication | Policy that tells email providers what to do with unauthenticated emails | "Reject any email claiming to be from marriott.com that fails SPF/DKIM" |
| **RAG** | Retrieval-Augmented Generation | AI technique: retrieve relevant docs, then generate answers based on them | AI concierge pulls hotel info from database before answering guest questions |

---

## How Marriott Actually Makes Money

Most people think: "They own hotels and charge for rooms." That's only partially true.

**Marriott's actual business model:**

| Revenue Stream | How It Works | % of Revenue |
|---------------|-------------|-------------|
| **Franchise fees** | Other people OWN the hotels, pay Marriott to use the brand name | ~50-60% |
| **Management fees** | Marriott manages hotels it doesn't own, takes a cut | ~25-30% |
| **Loyalty program (Bonvoy)** | Sells points to credit card companies (Amex, Chase) | ~15-20% (and growing fast) |
| **Owned hotels** | Actually owns and operates some properties | Small % |

**Key insight:** Marriott is more of a **brand + technology + loyalty company** than a hotel company. They're asset-light — they don't own most buildings. Their value is the brand, the distribution system, and the loyalty program.

---

## Marriott Bonvoy as a Profit Engine

### How the loyalty program makes money:

```
Chase/Amex pays Marriott ~$X billion/year
        ↓
In exchange, they can offer "Marriott Bonvoy" credit cards
        ↓
Cardholders earn Bonvoy points on everyday spending
        ↓
Cardholders redeem points at Marriott hotels
        ↓
This drives hotel occupancy → franchise owners happy → they stay with Marriott
```

### The Numbers (approximate):
- 200+ million Bonvoy members globally
- Credit card partnerships generate **$3-4 billion/year** in revenue
- Bonvoy members book direct (saving Marriott the 15-25% commission OTAs charge)
- Loyalty members have **2-3x higher lifetime value** than non-members

---

## The Direct Booking War

### Why this is the central business battle:

| Channel | Cost to Marriott | Example |
|---------|-----------------|---------|
| Direct booking (marriott.com / app) | ~$5-10 per booking (just tech costs) | User goes to marriott.com directly |
| Google Ads | ~$20-50 per booking (ad spend) | User clicks a Marriott ad |
| OTA (Expedia, Booking.com) | ~15-25% commission ($50-100+) | User books through Expedia |
| Meta-search (Google Hotels, Trivago) | ~$10-30 per click | User compares prices on Google Hotels |

**The math:** Every booking shifted from OTA → direct saves $40-90+ in margin. At Marriott's scale (millions of bookings/year), even a 1% shift = **hundreds of millions in savings.**

### The Defensive Play:
Expedia literally bids on "Marriott hotels" on Google. If Marriott doesn't bid on their own name, users click Expedia's ad → Marriott pays 20% commission. So Marriott spends $2-3 to defend a click that would cost them $50+ via OTA. That's the ROI math.

---

## Key Business KPIs

| KPI | What It Means | Why It Matters |
|-----|--------------|---------------|
| **RevPAR** | Revenue Per Available Room | The #1 hotel industry metric — shows pricing power + occupancy combined |
| **Occupancy Rate** | % of rooms filled on a given night | Higher = better, but not at the cost of slashing prices |
| **ADR** | Average Daily Rate | Pricing power indicator |
| **Direct booking %** | % of bookings through marriott.com / app | Higher = more profit (less OTA commission) |
| **Cost per acquisition (CPA)** | How much it costs to get one booking | Lower = more efficient marketing |
| **ROAS** | Return on Ad Spend | e.g., $10 ROAS = every $1 in ads returns $10 in bookings |
| **Loyalty enrollment rate** | % of guests who sign up for Bonvoy | Feeds long-term revenue |
| **Member repeat rate** | How often Bonvoy members come back | Loyalty program health |
| **CLV** | Customer Lifetime Value | A Platinum member might be worth $50K+ over 10 years |

---

## How Digital Marketing Drives KPIs

### SEO Impact:

```
Better SEO rankings
  → More organic (free) traffic to marriott.com
    → More direct bookings (no OTA commission)
      → Higher profit per booking
        → Better RevPAR for franchise owners
```

**Real example:** If "hotels in Miami" ranks #1 instead of #5 on Google, that single keyword could mean 100,000+ additional visits/month → thousands of direct bookings → millions in avoided OTA fees.

### Paid Ads Impact:

```
Smart ad strategy
  → Bid on brand terms (defend against OTAs bidding "Marriott")
  → Bid on high-intent terms ("book hotel downtown Chicago")
  → Retarget users who searched but didn't book
    → Incremental bookings at known CPA
      → As long as CPA < OTA commission, it's profitable
```

### Personalization Impact:

```
User is Platinum member returning to site
  → Show them loyalty-specific rates
  → Highlight point redemption options
  → Surface their favorite destinations
    → Higher conversion rate
      → Higher CLV
```

---

## The Marriott Technology Ecosystem

| System | Purpose |
|--------|---------|
| **marriott.com + mobile app** | The direct booking engine — the most important digital asset |
| **Loyalty platform** | Points earning, burning, tier management, partner integrations |
| **Revenue management system** | Dynamic pricing (adjusts room rates based on demand, time, segment) |
| **CRS** (Central Reservation System) | The source of truth for room inventory & availability |
| **CMS** (Content Management System) | Powers hotel pages, destination content, offers |
| **CDP** (Customer Data Platform) | Unified view of each guest across all touchpoints |
| **Marketing automation** | Email, push notifications, in-app messages |
| **Ad tech stack** | Pixels, conversion APIs, audience sync, attribution |
| **Analytics platform** | GA4, Adobe Analytics, or custom — tracks everything |

---

## Competitive Landscape

| Competitor | Their Edge | Marriott's Counter |
|-----------|-----------|-------------------|
| **Hilton Honors** | Strong app experience, digital key pioneer | Largest portfolio (8,000+ properties, 30 brands) |
| **IHG One Rewards** | Aggressive pricing, simpler program | More luxury/premium brands |
| **Hyatt (World of Hyatt)** | Best elite perks, customer satisfaction | Scale and global reach |
| **Airbnb** | Unique/local experiences, no loyalty program | Consistency, luxury tier, business travel |
| **OTAs (Expedia, Booking.com)** | Aggregation, comparison shopping | Best Rate Guarantee, member-only pricing |

**Marriott's strategic moat:** Sheer scale (200M+ members) + credit card revenue + brand breadth (from Moxy to Ritz-Carlton under one loyalty umbrella).

---

## Engineering Decisions → Business ROI

| Your Engineering Work | Business Impact |
|----------------------|-----------------|
| Improve page load by 1 second | +5-7% conversion rate → millions in direct bookings |
| Implement Schema markup on all hotel pages | Rich results in Google → higher CTR → more traffic |
| Build server-side conversion tracking | 20-30% more conversions reported → smarter ad spend |
| Optimize booking funnel (reduce steps/friction) | Even 0.5% conversion lift = massive revenue at scale |
| Build personalization engine | Higher engagement, repeat bookings, loyalty retention |
| Fix crawl issues on 100K+ hotel pages | Pages get indexed → rank → drive organic traffic |
| Build real-time A/B testing platform | Enables data-driven decisions across all teams |

### Understanding Business Conversations:

When someone says → What it means → Your role:

- *"Our OTA mix is too high"* → They want more direct bookings → SEO/ad/loyalty engineering matters
- *"RevPAR is down in APAC"* → Could be pricing, visibility (SEO), or low Bonvoy penetration
- *"We need to defend brand terms"* → Paid search defense against OTAs bidding on "Marriott"
- *"CLV for digital-first members is 2x"* → Justify investment in app/web personalization
- *"We're losing share to Airbnb in leisure"* → Content/SEO strategy for experience-oriented searches

---

## Digital Marketing Modules

---

### MODULE 1: Technical SEO

*Start here — this is where engineering and marketing are literally the same thing.*

---

#### 1.1 What is SEO?

**What it is:** SEO = Search Engine Optimization. It's the practice of making your website show up higher on Google when people search for things like "hotels in New York" or "Marriott rewards points."

**Why it matters for Marriott:** ~50-60% of hotel bookings start with a Google search. If Marriott ranks #1 instead of #3, that's millions in revenue difference.

---

#### 1.2 How Search Engines Work

**Key concepts:**
- **Crawling** — Google sends "bots" (programs) that visit every page on the internet and read the HTML. Think of it as a web scraper at massive scale.
- **Indexing** — After crawling, Google stores a copy of your page in its database (the "index"). If your page isn't indexed, it doesn't exist to Google.
- **Ranking** — When someone searches, Google picks the best results from its index using 200+ ranking factors.

**Why YOU care:** As an engineer, your code decisions (how pages render, how fast they load, what HTML structure you use) directly determine whether Google can crawl and index the site properly.

---

#### 1.3 Core Web Vitals (Page Speed Metrics)

Google measures 3 specific things about your page's user experience and uses them as ranking signals:

| Metric | What It Measures | Plain English |
|--------|-----------------|---------------|
| **LCP** (Largest Contentful Paint) | How fast the main content loads | "How long until I see the hotel photo?" |
| **INP** (Interaction to Next Paint) | How fast the page responds to clicks | "I clicked 'Book Now' — why is nothing happening?" |
| **CLS** (Cumulative Layout Shift) | How much stuff jumps around while loading | "I was about to tap 'Search' but an ad pushed it down!" |

**Common causes & fixes:**
- Bad LCP → Unoptimized images, render-blocking CSS/JS, slow server response
- Bad CLS → Images without width/height, dynamically injected content, web fonts loading late
- Bad INP → Heavy JavaScript, long tasks blocking the main thread

**How to measure:** Chrome DevTools → Lighthouse tab, PageSpeed Insights

---

#### 1.4 Rendering Strategies & SEO

| Strategy | How It Works | SEO Impact |
|----------|-------------|------------|
| **SSR** (Server-Side Rendering) | Server generates full HTML, sends to browser | Best for SEO — Google sees everything immediately |
| **CSR** (Client-Side Rendering) | Browser downloads JS, then JS builds the page | Risky — Google might not wait for JS to execute |
| **SSG** (Static Site Generation) | Pages pre-built at deploy time | Great for SEO — fast and fully rendered |
| **ISR** (Incremental Static Regeneration) | Mix of SSG + dynamic updates | Good balance for large sites |

**Why YOU care:** If Marriott's hotel pages are CSR-only, Google might not index them properly → lost traffic → lost bookings.

---

#### 1.5 Structured Data (Schema Markup)

Extra code (JSON-LD) you add to your HTML that tells Google *exactly* what your page is about in a machine-readable format.

**Without structured data:** Google sees "A paragraph about a hotel with some numbers"
**With structured data:** Google sees "This is a Hotel. Name: Marriott Times Square. Rating: 4.5. Price: $299/night. Available: June 1-30."

**Result:** Google shows rich results (star ratings, prices, availability) directly in search → higher click-through rate.

**Example:**
```json
{
  "@context": "https://schema.org",
  "@type": "Hotel",
  "name": "Marriott Times Square",
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.5",
    "reviewCount": "2340"
  },
  "offers": {
    "@type": "Offer",
    "price": "299",
    "priceCurrency": "USD"
  }
}
```

**Key Schema types for Marriott:** Hotel, Offer, Review, FAQPage, BreadcrumbList

---

#### 1.6 Crawl Budget & Large Site SEO

**What it is:** Google won't crawl unlimited pages. "Crawl budget" = how many pages Google will visit on your site in a given time.

**Why critical for Marriott:** Millions of pages (every hotel × every room type × every city × every language). If Google wastes crawl budget on junk pages, important pages don't get indexed.

**Key tools:**
- `robots.txt` — tells Google "don't crawl these URLs"
- XML Sitemaps — tells Google "these are my important pages"
- Canonical tags (`<link rel="canonical">`) — tells Google "this is the main version" when duplicates exist
- Noindex tag — tells Google "crawl this but don't put it in search results"
- Faceted navigation handling — filters like "pool, free WiFi, pet-friendly" can create thousands of junk URLs

---

#### 1.7 International SEO

When you operate in 100+ countries and languages, you need to tell Google which version of a page to show to which users.

**Key concepts:**
- `hreflang` tags — tells Google "this English page is related to that Spanish page"
- URL structures: `marriott.com/en-us/` vs `marriott.co.uk` vs subdomains
- Geo-targeting in Google Search Console

**Risk:** Getting this wrong means the Japanese hotel page shows up for American users or vice versa.

---

### MODULE 2: Analytics & Measurement

*This is how the business knows what's working.*

---

#### 2.1 Web Analytics Basics

**What it is:** Tracking what users do on your website — pages visited, buttons clicked, bookings completed.

**Key tool:** Google Analytics 4 (GA4)

**Basic concepts:**
- **Session** — one visit to the site (user arrives, browses, leaves)
- **Event** — any action (page_view, click, scroll, purchase)
- **Conversion** — the action you care about most (completed booking)
- **User** — a person (tracked via cookies/device)

---

#### 2.2 Google Tag Manager (GTM)

A tool that lets you add tracking code to your website *without deploying new code every time*.

**How it works:**
1. Engineer adds ONE GTM script to the site
2. Marketing team configures "tags" (tracking snippets) inside GTM's web interface
3. "Triggers" decide when tags fire (e.g., "fire when someone clicks Book Now")
4. "Variables" capture dynamic data (e.g., hotel name, price, loyalty tier)

**What a data layer looks like:**
```javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: 'booking_complete',
  hotel_name: 'Marriott Times Square',
  room_type: 'King Suite',
  price: 299,
  loyalty_tier: 'Platinum'
});
```

**Server-side GTM** is the future — better privacy, accuracy, performance. That's an engineering project.

---

#### 2.3 Attribution Models

A customer might see 5 ads, read 2 blog posts, and get 1 email before booking. "Attribution" = deciding which touchpoints get credit.

| Model | How It Works | Analogy |
|-------|-------------|---------|
| Last-click | Last touchpoint gets 100% credit | "The striker scored, so only they matter" |
| First-click | First touchpoint gets 100% credit | "The first pass matters most" |
| Linear | All touchpoints share credit equally | "Everyone contributed equally" |
| Data-driven | ML model decides credit distribution | "AI watches game tape and assigns value" |

**Why YOU care:** You'll build the data pipelines that capture touchpoints. Missing a step = wrong attribution = bad business decisions.

---

#### 2.4 Privacy & Consent

**What it is:** Laws (GDPR in Europe, CCPA in California) require user permission before tracking them.

**Key concepts:**
- Consent Management Platforms (CMPs) — the "Accept cookies" banners
- How consent affects data collection
- Server-side tracking as a privacy-friendly alternative
- First-party data strategy (data users give you directly, like loyalty program info)

**Why at Marriott:** Loyalty program = massive first-party data advantage. Build systems that leverage this ethically and legally.

---

### MODULE 3: Experimentation & Personalization

*How billion-dollar companies make decisions — with data, not opinions.*

---

#### 3.1 A/B Testing Basics

Showing 50% of users version A of a page and 50% version B, then measuring which performs better.

**Example:** "Does a green 'Book Now' button get more clicks than a blue one?"

**Key concepts:**
- **Control** — the current version (A)
- **Variant** — the new version (B)
- **Statistical significance** — "Are we confident the difference is real, not random noise?" (usually 95% confidence needed)
- **Sample size** — how many users needed before results are reliable
- **MDE** — smallest improvement you're trying to detect

**Why YOU care:** You'll build the infrastructure that splits traffic, serves variants, and tracks results. Bad A/B testing gives wrong answers.

---

#### 3.2 Personalization

Showing different content to different users based on who they are.

**Examples at Marriott:**
- Platinum member → show upgrade offers on homepage
- User who searched "beach hotels" → show beach properties
- User in Tokyo → show Japanese content and local properties
- Returning user who abandoned booking → show "Still interested?" message

**What to learn:**
- User segments (rules-based vs ML-based)
- Feature flags for personalization (LaunchDarkly, Optimizely)
- Real-time vs batch personalization
- Recommendation engines (collaborative filtering basics)

---

### MODULE 4: Paid Media Infrastructure

*You won't run ads, but you'll build the plumbing that makes ads work.*

---

#### 4.1 How Digital Ads Work (The Engineering Side)

**The flow:**
1. User searches "hotels in NYC" on Google
2. Google runs a real-time auction (milliseconds) among advertisers
3. Winner's ad shows up
4. User clicks → lands on Marriott's site
5. A "pixel" (tiny JavaScript) fires on each page tracking user behavior
6. If user books → "conversion" is reported back to Google
7. Google uses this signal to optimize future ad delivery

**What YOU build:** Steps 5-7. The tracking, the data pipelines, the conversion reporting.

---

#### 4.2 Conversion APIs (CAPI)

Instead of relying on browser pixels (blocked by ad blockers), send conversion data directly from your server to ad platforms.

```
Old way: Browser pixel → Ad platform (unreliable, blocked)
New way: Your server → Ad platform API (reliable, private)
```

**Platforms with CAPIs:**
- Meta (Facebook) Conversions API
- Google Ads Enhanced Conversions
- TikTok Events API

**Why YOU care:** Pure backend engineering. Build server-side integration that sends booking events to ad platforms. Directly impacts millions in ad spend efficiency.

---

#### 4.3 Audience Syncing

Taking your CRM/loyalty data and sending it to ad platforms so they can target (or exclude) those users.

**Example:** "Show ads only to Bonvoy members who haven't booked in 6 months" — need a pipeline that hashes member emails and sends them to Google/Meta.

**What to learn:**
- Customer Match (Google), Custom Audiences (Meta)
- Data hashing requirements (SHA-256)
- Batch upload vs real-time sync
- Privacy compliance in audience sharing

---

### MODULE 5: AI + Marketing (Your Superpower)

*Given your GenAI background, this is where you become truly unique.*

---

#### 5.1 Where AI Meets Marketing

| Use Case | What It Does | Engineering Challenge |
|----------|-------------|---------------------|
| Content generation | AI writes hotel descriptions, meta tags, ad copy at scale | Prompt engineering + quality pipelines |
| Personalization | AI picks what to show each user in real-time | ML serving infrastructure |
| Predictive analytics | Predict who will churn, who will upgrade | Feature engineering + model deployment |
| Search ranking | Personalize on-site search results | Vector search, embedding models |
| Chatbots | AI concierge for booking assistance | RAG pipelines (LangChain knowledge!) |
| Dynamic pricing | Adjust room prices based on demand signals | Real-time ML inference |

**Why this is your edge:** Most marketing teams want AI but don't have engineers who understand LLMs, RAG, and agents. You do. You're the bridge.

---

## Suggested Learning Order & Time

| Week | Topic | Time | Outcome |
|------|-------|------|---------|
| 1 | How search engines work + Core Web Vitals | 5-6 hrs | Can audit any page for SEO/performance issues |
| 2 | Structured data + rendering strategies | 4-5 hrs | Can implement Schema markup, discuss SSR tradeoffs |
| 3 | Crawl budget + technical SEO audit | 4-5 hrs | Can run Screaming Frog, identify crawl issues |
| 4 | GA4 + GTM fundamentals + data layer | 6-7 hrs | Can implement tracking from scratch |
| 5 | Attribution + privacy + consent | 3-4 hrs | Understand measurement challenges |
| 6 | A/B testing + experimentation | 4-5 hrs | Can discuss experiment design, build flag systems |
| 7 | Paid media infra + Conversion APIs | 4-5 hrs | Can build server-side conversion tracking |
| 8 | AI + Marketing applications | 5-6 hrs | Can propose AI-powered marketing projects |

**Total: ~8 weeks, 4-6 hours/week**

---

## Free Resources

| Resource | What It Covers |
|----------|---------------|
| [Google Search Central](https://developers.google.com/search) | Technical SEO — official source |
| [web.dev](https://web.dev/vitals) | Core Web Vitals, performance |
| [Google Skillshop](https://skillshop.withgoogle.com) | GA4, Google Ads certifications (free) |
| [Google Tag Manager Fundamentals](https://analytics.google.com/analytics/academy/) | GTM basics |
| [Ahrefs YouTube channel](https://youtube.com/ahrefs) | SEO concepts explained simply |
| [CXL Institute blog](https://cxl.com/blog/) | Experimentation, CRO |
| [Schema.org](https://schema.org) | Structured data vocabulary |
| [Google's How Search Works](https://www.google.com/search/howsearchworks/) | Search engine fundamentals |

---

## The One-Liner to Remember

> You're not becoming a marketer — you're becoming the engineer who **makes marketing work at scale**. That's the highest-impact version of this skillset.

---

*Last updated: May 31, 2026*
