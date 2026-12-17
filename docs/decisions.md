# Design decisions

## ADR-1: A verify script checks the model's numbers
- **Context:** Even with a clean digest, a model sometimes rounds wrong, swaps two weeks or writes a plausible number that is not in the data.
- **Decision:** After the model writes, a script extracts every number from its text and checks it against the dataset, allowing for rounding. It also enforces the copy rules. Two failures stop the run and nothing is published.
- **Trade-off:** Notes are written in a slightly constrained style so numbers can be matched. A report that publishes nothing is better than one with a wrong number in front of management.

## ADR-2: The model reads a digest, not the data
- **Context:** Raw pulls are large and noisy, and a model given everything tends to describe everything.
- **Decision:** The build script writes a compact digest with only the comparisons that matter. It is the only data the model sees.
- **Trade-off:** If something is not in the digest, the model cannot notice it. The digest is reviewed in git like any other code.

## ADR-3: The chat notice carries no numbers
- **Context:** Numbers posted in chat get screenshotted and quoted without their context.
- **Decision:** The notice says which week is ready and links to the dashboard. The numbers live only in the dashboard, next to their comparisons.
- **Trade-off:** One more click for the reader.

## ADR-4: Subagents return conclusions, not rows
- **Context:** Four parallel checks returning raw data would flood the coordinator.
- **Decision:** Each check returns a short structured result with its evidence. The coordinator never sees raw rows.
- **Trade-off:** The coordinator cannot second-guess a check's data. Each check owns its own thresholds, which are computed by scripts anyway.

## ADR-5: Fixes are draft pull requests, one proposal each
- **Context:** A watchdog that edits the site directly would bypass the website's own gates and review.
- **Decision:** An approved proposal becomes one draft pull request on its own branch, after the build gates pass. Merging stays with a human.
- **Trade-off:** Small fixes take a review cycle. Every change is traceable to one proposal and can be measured on its own.

## ADR-6: Outreach drafts, a person sends
- **Context:** An agent emailing editors on its own would be spam, even if each email were good.
- **Decision:** The agent finds, qualifies and drafts. The owner reviews and sends from their own mailbox. A weekly cap limits first contacts.
- **Trade-off:** Throughput depends on a person. That is the point.

## ADR-7: App store changes are split by whether they need a new build
- **Context:** Some listing changes apply instantly in the store console. Others only ship with the next app release. Mixing them made the weekly proposals hard to act on.
- **Decision:** Every ASO proposal carries a "needs a new binary?" flag, and the drafter keeps two lanes: instant changes and release-bound changes queued for the next build.
- **Trade-off:** One more field per proposal. It makes ownership obvious: marketing ships one lane, the app team the other.
