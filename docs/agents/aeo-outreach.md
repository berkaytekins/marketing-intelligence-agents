# aeo-outreach

**Role:** Gets the product listed on the third-party "best software" pages that AI assistants cite when people ask for recommendations.
**Tier:** draft only. It never sends · **Model:** Sonnet.
**Triggered by:** a weekly schedule, the day after the watchdog.

[Back to the team](../../README.md#the-agents)

## Pipeline

```mermaid
flowchart LR
  D[Discover] --> Q[Qualify] --> C[Find a contact] --> DR[Draft] --> A{Owner approves} --> S[Owner sends] --> T[Track] --> V[Verify the listing]
```

| Step | How |
|---|---|
| Discover | Reuses the watchdog's AI visibility data: which pages assistants cite for which prompts. Once a month, a search pass on a fixed set of queries |
| Qualify | Excludes competitors and their affiliates, spam networks, pay-to-play listings and pages that are not really lists. Priority depends on which assistant cites the page and for which prompt group |
| Find a contact | In a fixed order: the site's own submission path, the author's published contact, the editorial address, the contact form. Never a guessed address, a paid finder tool or a scraped list |
| Draft | A small weekly cap on first contacts. The pitch uses an approved claim block taken from the product's capability map, plus one sentence specific to that page. One follow-up, at least a week later |
| Track | Each target moves through a fixed set of stages, including "paid only" and "excluded" |
| Verify | A script fetches every watched page and records whether the product appears on it |

## Rules

- The furthest it goes is a draft in the owner's mailbox. The owner presses send.
- Contact details live in a local file outside git. The tracker in git holds only target IDs.
- No shadow phase is needed, because nothing leaves without a person.
