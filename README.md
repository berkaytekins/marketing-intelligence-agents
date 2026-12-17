<!-- Layer: Measure -->
# Marketing Intelligence Agents

> **TL;DR:** Agents that turn marketing data into weekly decisions. Scripts pull and compute every number, models explain what the numbers mean, and a human approves every change before it ships.

`17 agents` · `5 weekly loops` · `every number computed by a script` · `draft pull requests, never merges` · part of the [AI Growth Stack](https://github.com/berkaytekins/ai-growth-stack)

```mermaid
flowchart LR
  subgraph SCRIPTS[Scripts compute]
    P[Pull: analytics, search,<br/>CRM, SEO tools, stores] --> B[Build every number] --> D[Compact digest]
  end
  subgraph MODELS[Models explain]
    D --> N[Notes, findings, proposals]
  end
  N --> V{Verify script:<br/>every number in the text<br/>exists in the data}
  V -->|pass| OUT[Dashboard, report, backlog]
  V -->|fail twice| STOP[stopped: verify]
  OUT --> H{Human approves}
  H --> PR[Draft pull request or draft message]
```

## Why I built it

Weekly marketing reporting has two failure modes. Done by hand, it eats a day and gets skipped when things are busy. Done by a model, it sounds confident and gets numbers wrong. I wanted the speed of the second with the reliability of a script, and I wanted the report to end in proposals someone can approve, not just charts.

## The approach

**Scripts compute, LLMs explain.** Every number is pulled and computed by deterministic code. The model only reads a compact digest and writes the narrative: what changed, why it might matter, what to do next. A verify script then checks every number in the model's text against the dataset. Anything that changes the website or reaches an outside person is a proposal that waits for a human: a draft pull request, or a draft email the owner sends.

## Architecture

Five weekly loops, staggered so each can reuse the previous one's output:

| When | Loop | Ends in |
|---|---|---|
| Monday morning | [Weekly organic report](docs/agents/weekly-organic-report.md) | A management dashboard and a chat notice with no numbers in it |
| Monday, after the report | [Weekly changelog](docs/agents/weekly-changelog.md) | A draft of the week's shipped work, published after approval |
| Tuesday | [App store intelligence](docs/agents/app-store-intelligence.md) | Prioritized listing proposals, each flagged if it needs a new app build |
| Wednesday | [SEO and AEO watchdog](docs/agents/seo-aeo-watchdog.md) | A ranked backlog of proposals, and draft pull requests for approved ones |
| Thursday | [AI answer engine outreach](docs/agents/aeo-outreach.md) | Draft outreach emails the owner sends |

The outreach loop runs the day after the watchdog because it reuses the watchdog's AI visibility data. Details in [docs/architecture.md](docs/architecture.md).

## The agents

| Agent | Role | Tier | Model |
|---|---|---|---|
| [weekly-organic-report](docs/agents/weekly-organic-report.md) | Coordinator: writes the week's headline and five notes from a computed digest | T0 | Opus |
| [ai-keywords-collector](docs/agents/weekly-organic-report.md#ai-keywords-collector) | Pulls AI visibility, share of voice and keyword snapshots with fixed calls | T0 | Sonnet (low effort) |
| [seo-aeo-watchdog](docs/agents/seo-aeo-watchdog.md) | Coordinator: fans out four checks, merges findings into proposals | T0 | Opus |
| [search-performance](docs/agents/seo-aeo-watchdog.md#search-performance) | Position drops, low click-through, click loss, cannibalization, locale shifts | T0 | Sonnet |
| [ai-visibility](docs/agents/seo-aeo-watchdog.md#ai-visibility) | Citations in AI answers, AI Overview presence, AI referral traffic | T0 | Sonnet |
| [site-health](docs/agents/seo-aeo-watchdog.md#site-health) | Indexing, rendered head, crawler access, machine-readable files, sitemap changes | T0 | Haiku |
| [news-scout](docs/agents/seo-aeo-watchdog.md#news-scout) | Search and AI platform changes, confirmed against primary sources | T0 | Haiku |
| [fix-drafter](docs/agents/seo-aeo-watchdog.md#fix-drafter) | Turns one approved proposal into one draft pull request | Draft PR only | Sonnet |
| [aeo-outreach](docs/agents/aeo-outreach.md) | Gets the product onto the list pages AI assistants cite | Draft only | Sonnet |
| [weekly-changelog](docs/agents/weekly-changelog.md) | Drafts the week's shipped work from merges and logs | Publishes after approval | Opus |
| [aso-data-collector](docs/agents/app-store-intelligence.md#aso-data-collector) | Script: store funnel, ratings, ranks, competitor snapshots | T0 | none (script) |
| [listing-auditor](docs/agents/app-store-intelligence.md#listing-auditor) | Metadata and listing rule checks | T0 | Sonnet |
| [keyword-strategist](docs/agents/app-store-intelligence.md#keyword-strategist) | Per-locale keyword opportunities and field proposals | T0 | Sonnet |
| [review-analyst](docs/agents/app-store-intelligence.md#review-analyst) | Review themes and sentiment, reply drafts | Draft only | Sonnet |
| [competitor-watcher](docs/agents/app-store-intelligence.md#competitor-watcher) | Competitor listing and rank changes | T0 | Haiku |
| [aso-weekly-report](docs/agents/app-store-intelligence.md#aso-weekly-report) | Coordinator: funnel plus findings into P0, P1 and P2 proposals | T0 | Opus |
| [listing-change-drafter](docs/agents/app-store-intelligence.md#listing-change-drafter) | Prepares approved changes per locale, in two lanes | After approval | Sonnet |

## Guardrails

- **No model computes a number.** The build script computes every figure. The verify script checks every number in the model's text against the week's data, allowing for rounding. If it fails twice, the run stops and nothing is published.
- **Read-only by default.** All loops read through read-only connectors and capped research budgets. The only write paths are a draft pull request, a draft email, a draft listing change and a changelog entry, and each waits for a human.
- **One proposal per pull request.** The fix drafter makes the smallest change that delivers one approved proposal, runs the website's build gates and opens a draft. It never merges, deploys or pushes to the main branch.
- **No repeat proposals.** A rejected proposal comes back only if the evidence changed. Shipped fixes are measured four weeks later, and the result is written back to the backlog.
- **"Nothing to propose" is a valid result.** The watchdog is allowed to come back empty.
- **Outreach never sends.** The agent drafts, the owner reviews and sends. Contact details are found only through public, legitimate paths and never stored in git.
- **Shadow first.** New loops run with proposals only and are promoted after their proposals match what the team would have done.

## Walkthrough

A fake week of the watchdog.

1. **Prepare.** Scripts pull the sitemap and diff it against last week, pull search analytics and URL inspection, check robots rules for search and AI crawlers, fetch `llms.txt`, read manual AI performance exports, and run the site's meta audit. Every threshold is computed here. One step fails (an export is missing); it is recorded and the run continues.
2. **Fan out.** The coordinator sends four briefs in one message. `search-performance` finds a page that lost clicks after a title change. `ai-visibility` finds a prompt group where a competitor's list page is now cited instead of the product. `site-health` finds two new pages missing from the sitemap. `news-scout` confirms one platform change from an official source.
3. **Fan in.** The coordinator turns the findings into three proposals, checks each against the website's copy rules, drops none, and writes the weekly report with a data notes section for the missing export.
4. **Approve.** The owner approves the sitemap fix and the title proposal, and rejects the third.
5. **Draft.** In an interactive session, `fix-drafter` opens one draft pull request per approved proposal on its own branch, after the build gates pass.
6. **Measure.** Four weeks after the title change ships, the watchdog writes the measured result next to the proposal.

## Stack

Claude Code (subagents, scheduled headless runs) · Claude Opus, Sonnet and Haiku · Python and Node scripts · GA4 (custom MCP server) · Search Console and Bing Webmaster · Semrush (MCP) · HubSpot AEO and CRM (read-only) · App Store Connect and Play Console · Notion · Slack webhook · Outlook drafts · GitHub draft pull requests · claude.ai Artifacts for the dashboard

---
*Tool showcase. The code is private; this repo explains what the tool does and how it works.*
