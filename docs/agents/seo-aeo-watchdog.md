# seo-aeo-watchdog

**Role:** A weekly check of the whole site for search engines and AI answer engines. Turns findings into a ranked backlog of proposals, and approved proposals into draft pull requests.
**Tier:** T0 for the scheduled run; draft pull requests only, in an interactive session · **Model:** Opus for the coordinator.
**Triggered by:** a weekly schedule, covering the previous Monday to Sunday.

[Back to the team](../../README.md#the-agents)

## Deterministic preparation

Before any model reads anything, scripts produce:
- the sitemap and a diff against the last run,
- search analytics and URL inspection, with every threshold computed locally,
- Bing Webmaster data,
- live checks: robots rules per search and AI crawler, `llms.txt`, status codes, and the search engine's ranking incident feed,
- AI performance exports dropped into an inbox folder,
- the website's own rendered meta audit.

Each step can fail on its own. A failure is recorded and the run continues.

## The four checks

All four run in parallel from one message, with the same brief.

### search-performance
**Model:** Sonnet · **Checks:** position drops, low click-through rate, click loss, cannibalization between pages, shifts between locales, and Bing. Has a small budget of analytics calls and page deep dives per run.

### ai-visibility
**Model:** Sonnet · **Checks:** visibility in the core prompt groups, lost citations, presence in Google's AI features, AI assistant referral traffic, and new recommendations from the CRM's AEO tool. Read-only: it never changes the tracked prompts.

### site-health
**Model:** Haiku, because the checks are mechanical · **Checks:** indexing, the rendered head of each page, crawler access, machine-readable surfaces, Bing crawl state and sitemap changes. Capped number of live requests.

### news-scout
**Model:** Haiku · **Checks:** changes announced by search engines and AI assistant vendors. Every item is confirmed against an official source. Capped number of web searches.

## Coordinator

- Merges the four results into between one and ten proposals. "No proposals this week" is valid.
- Checks every proposal that touches copy or claims against the website's rules and drops the ones that would break them.
- Writes the weekly report in fixed sections: summary, platform news, key metrics, findings, proposals, follow-ups, data notes.
- Updates the backlog and carries scheduled reviews forward.

## fix-drafter

**Role:** Turns one approved backlog row into one draft pull request.
**Model:** Sonnet · **Triggered by:** an interactive session, never the schedule.

1. Creates a separate worktree of the website repo and a branch.
2. Makes the smallest change that delivers the proposal. Turkish copy goes to a Codex worker.
3. Runs the website's build gates and a type check.
4. Opens a draft pull request with the proposal and the evidence.

It never merges, deploys, pushes to the main branch or submits URLs for indexing. One proposal per pull request, so each change can be measured alone.
