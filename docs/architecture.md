# Architecture

## The script and model split

| Step | Done by | Why |
|---|---|---|
| Work out the week and the comparison window | Script | Dates are not a judgment call |
| Pull analytics, search, CRM and SEO data | Script | Repeatable, cached, cheap |
| Restate the previous week | Script | Search data settles late, so last week is pulled again |
| Compute every metric, threshold and comparison | Script | A model must never estimate a count |
| Produce a compact digest | Script | The model reads a small, curated input instead of raw rows |
| Decide what matters, write the narrative, propose actions | Model | This is the part that needs judgment |
| Check every number in the text against the data | Script | Catches a number the model invented or misread |
| Render, publish, notify | Script | Formatting is not a model job |

```mermaid
sequenceDiagram
  participant C as Schedule
  participant P as prepare
  participant B as build
  participant M as Model
  participant V as verify
  participant O as publish

  C->>P: run for week N
  P->>P: pull week N and restate N-1
  P->>B: raw pulls
  B->>B: compute every number
  B->>M: digest only
  M->>V: headline and notes
  V-->>M: fail: unknown number, retry once
  M->>V: corrected notes
  V->>O: pass
  O->>O: dashboard, archive, notice
```

## Watchdog fan-out and fan-in

```mermaid
flowchart TB
  PREP[Deterministic prep<br/>each step can fail alone] --> CO[Coordinator]
  CO --> S1[search-performance]
  CO --> S2[ai-visibility]
  CO --> S3[site-health]
  CO --> S4[news-scout]
  S1 --> F[Coordinator merges findings]
  S2 --> F
  S3 --> F
  S4 --> F
  F --> R[Rule check against website copy rules]
  R --> BL[(Backlog)]
  BL --> H{Human approves}
  H --> FD[fix-drafter: one draft PR per proposal]
  FD --> MS[Measured four weeks after shipping]
  MS --> BL
```

- All four checks get the same brief: run label, state folder, date windows, the previous run, and whether a search ranking update is in progress (during one, ranking moves are labeled as rollout noise).
- Each returns a short, structured result and never raw rows, so the coordinator's context stays small.
- The coordinator writes between one and ten proposals. Zero is allowed.

### Backlog lifecycle

```mermaid
stateDiagram-v2
  [*] --> proposed
  proposed --> approved
  proposed --> rejected
  approved --> draft_PR
  draft_PR --> shipped
  shipped --> measured
  rejected --> proposed: only if the evidence changed
```

Scheduled reviews ("check this page again in two weeks") are carried forward from run to run, so a follow-up is never lost.

## Schedule

| Day | Loop | Reuses |
|---|---|---|
| Monday | Weekly organic report | The watchdog's AI performance exports |
| Monday | Weekly changelog | Merges, logs and tag container versions from the week |
| Tuesday | App store intelligence | Store consoles and public rank checks |
| Wednesday | SEO and AEO watchdog | Its own state from last week |
| Thursday | AEO outreach | The watchdog's AI visibility data from the day before |

A run on any other day is labeled as a test and does not overwrite the weekly state.

## Failure handling

- Every run ends with one status line: `ok`, `proposals only`, `stopped: <reason>` or `failed: <error>`.
- Preparation steps fail one at a time. A failure is recorded and shown in the report's data notes, and the rest of the run continues.
- The verify step fails closed: two failures and nothing is published.
- Research tools have a budget per run, and the run reports what it spent.
- Two failed runs in a row disable the schedule until the spec is fixed and tested again.
