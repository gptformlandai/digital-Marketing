# Experimentation and Personalization

## Technical Pre-Note

This topic is feature flags plus statistics plus user experience safety.

As an engineer, focus on the mechanics:

- Who is eligible?
- How is the user assigned?
- Is assignment stable across the journey?
- Was exposure logged only when the user actually saw the variant?
- Are outcomes joined correctly?
- Are guardrails protecting revenue, performance, and errors?

For personalization, always add two questions: "Do we have permission to use this data?" and "What is the fallback when the decision service is slow or uncertain?"

## Marketing Terms And Methods Used In This Doc

| Term Or Method | Plain Meaning | Technical Connection |
|---|---|---|
| A/B test | Compare current vs new experience | Assignment, exposure, metrics |
| Hypothesis | Expected behavior change | Experiment design |
| Control/variant | Old vs new experience | Feature flag variants |
| Lift | Improvement over baseline | Metric computation |
| Guardrail metric | Must-not-break metric | Revenue, errors, CWV, cancellation |
| Segment | Target user group | Eligibility and profile rules |
| Personalization | Tailored experience | Decisioning service and fallback |
| Offer/creative | Message or deal shown | CMS, rules, experiments |

## Marketing Warm-Up

Experimentation and personalization are marketing methods for improving relevance.

The marketing idea:

```text
Different users may respond differently
  -> test or tailor the experience
    -> measure whether behavior improves
```

Helpful terms:

| Term | Plain Meaning |
|---|---|
| Hypothesis | What we believe will improve behavior |
| Offer | Deal, benefit, or reason to act |
| Creative | Text, image, layout, or message shown to user |
| Segment | User group selected for an experience |
| Control | Current experience |
| Variant | New experience |
| Lift | Improvement compared with baseline |

Marketing method to remember: an A/B test is not "trying random UI changes." It is a controlled way to prove whether a marketing or product idea actually changes user behavior.

## Core Intuition

Experimentation answers: "Did this change cause better outcomes?"

Personalization answers: "What should this specific user see right now?"

At scale, the two must work together. Personalization without experimentation becomes opinion. Experimentation without personalization can miss user-specific opportunity.

## Starter: A/B Testing

An A/B test splits users between a control and a variant.

```text
Eligible users
  -> random assignment
    -> control or variant
      -> exposure event logged
        -> outcome measured
```

### Key Terms

| Term | Meaning |
|---|---|
| Control | Current experience |
| Variant | New experience |
| Exposure | User actually sees the tested experience |
| Primary metric | Main success metric |
| Guardrail metric | Metric that must not get worse |
| Sample size | Number of users needed |
| MDE | Minimum detectable effect |
| Statistical significance | Confidence that result is not random noise |

## Marriott Experiment Examples

| Experiment | Primary Metric | Guardrails |
|---|---|---|
| Member rate placement | Booking conversion | Revenue per booking, errors |
| Loyalty signup prompt | Signup completion | Booking completion |
| Room photo ordering | Rate click-through | Page speed |
| Destination landing page content | Organic conversion | Bounce rate, LCP |
| Checkout step reduction | Completed booking | Payment error, fraud |
| Points vs cash display | Redemption engagement | Revenue, availability confusion |

## Medium: Experiment Design Template

```text
Hypothesis:
  Showing member benefits earlier will increase login/signup and direct booking conversion.

Population:
  Anonymous mobile users landing on hotel detail pages from organic search.

Control:
  Current hotel detail page.

Variant:
  Adds compact Bonvoy member-rate module near rate selection.

Primary metric:
  Booking completion rate.

Secondary metrics:
  Login rate, signup rate, rate selection rate.

Guardrails:
  LCP, checkout error rate, revenue per booking, cancellation rate.

Duration:
  Run until required sample size and full weekly seasonality cycle.
```

## Experimentation Platform Architecture

```text
User request
  -> eligibility rules
    -> assignment service
      -> variant decision
        -> application renders experience
          -> exposure event logged
            -> outcome events joined
              -> metrics computed
                -> decision made
```

## Feature Flags vs Experiments

| Feature Flags | Experiments |
|---|---|
| Control rollout and kill switches | Measure causal impact |
| Often operational | Statistical decision-making |
| Can target users or regions | Must randomize fairly |
| Success can be technical | Success is metric-based |

In mature systems, experiments often use feature flag infrastructure but require additional measurement discipline.

## Common Experiment Mistakes

| Mistake | Why It Is Bad | Better Approach |
|---|---|---|
| Peeking too early | False positives | Predefine duration and stopping rules |
| No exposure event | Cannot know who saw variant | Log exposures separately from assignment |
| Measuring only clicks | Clicks may not mean revenue | Use funnel and revenue metrics |
| No guardrails | Improvements can hide damage | Track performance, errors, revenue |
| Uneven assignment | Biases result | Monitor sample ratio mismatch |
| Running overlapping tests blindly | Contamination | Use namespaces or interaction analysis |

## Pro: Sample Ratio Mismatch

Sample ratio mismatch, or SRM, happens when expected traffic allocation differs from observed allocation.

Example:

```text
Expected: 50% control, 50% variant
Observed: 65% control, 35% variant
```

This often means broken assignment, bot traffic, targeting bugs, logging issues, or caching problems. Do not trust the test until SRM is explained.

## Personalization

Personalization chooses experiences based on user context.

### Signals

| Signal | Example |
|---|---|
| Identity | Anonymous, logged-in, Bonvoy tier |
| Intent | Searched beach hotels, business travel, family rooms |
| Location | Country, city, language |
| Behavior | Viewed properties, abandoned booking |
| Value | High CLV, frequent traveler, new member |
| Context | Device, season, trip dates, channel |

## Personalization Types

| Type | Example |
|---|---|
| Rules-based | Platinum users see upgrade messaging |
| Segment-based | Families see connecting room content |
| Behavioral | Abandoned booking users see reminder |
| ML-based | Recommendation model ranks hotels/offers |
| Real-time | User intent updates during session |
| Batch | Nightly segment refresh from CDP |

## Personalization Architecture

```text
User context
  -> consent and eligibility check
    -> profile lookup
      -> rules/model decision
        -> experience rendered
          -> exposure logged
            -> outcome measured
```

## Personalization Guardrails

- Respect consent and opt-out.
- Do not personalize SEO-critical HTML in a way that hides canonical content.
- Keep fallback experiences stable.
- Avoid discriminatory or sensitive targeting.
- Measure business lift with holdouts.
- Keep page speed impact low.
- Explain high-impact decisions where possible.

## Pro: Decisioning Service

A decisioning service centralizes personalization choices.

### Responsibilities

- Evaluate eligibility.
- Check consent and suppression.
- Fetch profile or segment.
- Rank offers or content.
- Return decision and reason.
- Log exposure.
- Fall back safely.

### Example Response

```json
{
  "decision_id": "dec_123",
  "placement": "homepage_offer",
  "content_id": "offer_beach_member_rate",
  "reason": "recent_beach_search_and_member_rate_eligible",
  "experiment": {
    "id": "exp_456",
    "variant": "B"
  }
}
```

## Interview Answer Pattern

If asked to design personalization for Marriott:

1. Define placements and business goals.
2. Use consent-aware first-party data from loyalty, behavior, and booking history.
3. Start with rules and segments before complex ML.
4. Use a decisioning service to evaluate eligibility and return content.
5. Log exposure and outcome events.
6. Measure with holdouts or experiments.
7. Add fallbacks for missing profiles, slow services, or privacy opt-outs.
