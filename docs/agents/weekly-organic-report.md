# weekly-organic-report

**Role:** Every Monday, turns the week's search, AI answer and organic lead data into a management dashboard with one headline and five notes.
**Tier:** T0, permanently. It never writes to a platform · **Model:** Opus, medium effort, for the coordinator.
**Triggered by:** a weekly schedule.

[Back to the team](../../README.md#the-agents)

## Inputs → Outputs

- In: analytics and search console data pulled by scripts (this week, and last week restated), a CRM snapshot through a read-only key, AI visibility data from the CRM's AEO tool and the SEO tool, and the AI performance exports the watchdog saves.
- Out: a dashboard with a weekly and monthly switch, an archive of the report and its data, and a chat notice with a button to open the dashboard.

## How a run works

1. **Prepare (script).** Works out the week, pulls every source, restates last week because search data settles late.
2. **Collect (subagent).** `ai-keywords-collector` makes a fixed set of calls and writes two state files: AI visibility per prompt group, share of voice against competitors, a per-assistant breakdown, and a ranked keywords and backlinks snapshot.
3. **Build (script).** Computes every number in the report. Nothing downstream computes anything.
4. **Digest (script).** A compact summary of the comparisons that matter. It is the only data the model reads.
5. **Write (model).** One headline and exactly five notes, in a fixed order: Search, Conversion, Leads, AI, Next.
6. **Verify (script).** Every number in the notes must exist in the data. Copy rules are enforced. Two failures stop the run.
7. **Publish (script).** Updates the dashboard's datasets, writes the archive, sends the notice.

## Writing rules for the notes

- A number only from the digest, and always with a comparison.
- A small sample is never called a trend.
- During a search ranking update, ranking moves are called rollout noise.
- Facts only. The "Next" note says what to watch, not what to do.
- Data checks belong in the archive, not in the management notes.

## ai-keywords-collector

**Role:** A fixed collection job for the report. No judgment, just the same calls every week.
**Tier:** T0 · **Model:** Sonnet, low effort: the calls and the output shape are fixed.

- Reads AI visibility from the CRM's AEO tool without changing its prompts, and keyword and backlink snapshots from the SEO tool.
- Writes two state files the build script reads.
