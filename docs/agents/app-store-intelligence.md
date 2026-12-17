# Module: app-store-intelligence

**Purpose:** Turns a one-off app store optimization audit into a weekly loop. The app's store presence is pulled every week, analyzed and turned into prioritized proposals. Scripts pull and compute, agents interpret, a human approves every change.

`7 agents` · `2 stores` · `per country and locale` · `two change lanes`

[Back to the team](../../README.md#the-agents)

```mermaid
flowchart LR
  C[aso-data-collector<br/>script] --> A[listing-auditor]
  C --> K[keyword-strategist]
  C --> R[review-analyst]
  C --> W[competitor-watcher]
  A --> REP[aso-weekly-report<br/>P0 · P1 · P2]
  K --> REP
  R --> REP
  W --> REP
  REP --> H{Human approves}
  H --> D[listing-change-drafter]
  D --> I[Instant lane:<br/>console changes]
  D --> B[Release lane:<br/>queued for the next build]
```

## The store funnel

```mermaid
flowchart LR
  IMP[Impressions] --> PAGE[Product page views] --> INS[Installs] --> ACT[First meaningful action in the app]
```

Read per store, per country and per locale, against the previous weeks. The last step comes from the product and CRM, so the loop optimizes for users who get value, not just installs.

## aso-data-collector

**Type:** script, no model.

- **Store consoles:** impressions, product page views, installs, conversion rate and traffic source from App Store Connect; store visitors, acquisitions and search terms from Play Console. Ratings and reviews from both.
- **Public rank checks:** the app's position for tracked terms in each store's search, per country.
- **Index test:** whether the app shows up for "brand + term" searches. On iOS this tells whether a word is actually indexed from the title, subtitle, keyword field or developer name.
- **Demand map:** store autocomplete suggestions for a set of seed terms, as a free signal of what people type.
- **Competitor snapshots:** listings, screenshots and ranks of a fixed peer set.

## listing-auditor

**Model:** Sonnet. Rule checks on the listing in every locale:

- Title, subtitle and keyword field use against their limits. Multi-byte characters count double in the keyword field.
- Whether each storefront has localized metadata, including secondary localizations a storefront also indexes.
- Whether the subtitle matches what the product actually is.
- Category, secondary category and tags, against similar apps.
- Age rating consistency between the two stores, and which countries the app is available in.
- Screenshots: benefit or feature captions, placeholder content, mixed themes, what the first three frames say. Icon, preview video and feature graphic.
- Privacy label and data safety form saying the same thing.
- Claims in the description checked against the product's capability map: no merged metrics, no unsupported superlatives.
- Links from the website into the stores: badges, smart app banner, campaign links, install referrer.

## keyword-strategist

**Model:** Sonnet.

- Per-locale keyword opportunities from the demand map, the index test and rank changes.
- Language-specific indexing behavior, such as suffix matching, diacritics and minimum word length.
- Proposals for title, subtitle and keyword field per locale, each with the terms it adds and the ones it gives up.

## review-analyst

**Model:** Sonnet · **Tier:** draft only.

- Clusters new reviews by theme and sentiment and passes product insights to the product team.
- Checks when the in-app rating prompt fires.
- Drafts replies. They are sent only after approval.

## competitor-watcher

**Model:** Haiku: the job is detecting changes in snapshots.

- Listing text, screenshot and rank changes in the peer set, and which apps the stores show as similar.

## aso-weekly-report

**Model:** Opus, the coordinator.

- Combines the funnel and the four findings into P0, P1 and P2 proposals.
- Each proposal has an owner, an expected effect and a **"needs a new binary?"** flag.
- Also lists platform changes from the stores, confirmed against official sources, with whether each applies to the app's markets.

## listing-change-drafter

**Model:** Sonnet · **Tier:** after approval only.

| Lane | What goes in it | Who ships it |
|---|---|---|
| Instant | Metadata the console can change right away: description, promotional text, screenshots, some localizations | Marketing, in the console |
| Release | Changes that ship with the next app version: title or keyword field on some stores, in-app rating prompt timing, deep links | The app team, with the next build |

- Proposes store listing experiments when traffic is high enough to read a result. Until then, changes are measured with before and after windows.
- Every shipped change is re-checked two and four weeks later with the same rank, index and funnel tests.
