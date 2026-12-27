---
name: hypothesis
description: Find the riskiest assumptions behind a product idea and turn them into falsifiable hypotheses with metrics, thresholds, and proportionate validation methods. Use when the user wants to know what could sink an idea or release, turn a risky assumption into a real experiment, record experiment results, or review the active hypothesis list. Triggers on 'track a hypothesis', 'assumption to test', 'what could go wrong with this idea', 'what are our riskiest assumptions', 'validate this idea', 'record what we learned', 'we got the results back'. Writes to .jeff/HYPOTHESES.md.
argument-hint: "[hypothesis-id | risks]"
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
---

## When to use
- User says "track a hypothesis" / "I have an assumption to test" / "validate this idea".
- User is about to build a release and wants to know what it rests on.
- An experiment just completed and results need recording.
- User wants to sanity-check the active hypothesis list (too many, too old, non-falsifiable).

## Inputs
- Required: `.jeff/HYPOTHESES.md` (scaffolded by `/jeff:init`).
- Optional context: `.jeff/STORY_MAP.md` (frame, users, releases), `.jeff/OPPORTUNITIES.md`, `.jeff/research/`, `.jeff/QUESTIONS.md`.
- Optional `$ARGUMENTS`: a hypothesis ID (`H3`) to focus on, or `risks` to go straight to finding and ranking assumptions.

## Working rules
- **Start from what's there.** Gather the assumptions already written down before asking for new ones.
- **Save only what the user confirmed.**
- **Facts have sources.** If someone has evidence, the assumption is settled: mark it `True` or `False` with the source instead of testing it.
- **Park questions** you can't settle in `.jeff/QUESTIONS.md` with when they matter.
- **Show knock-on changes.** A result often changes the map or the opportunity tree: show before → after, and ask first.

More in `../help/references/working-rules.md`.

## Workflow

1. **Check project state.** Read `.jeff/HYPOTHESES.md`. If `.jeff/` is missing, send the user to `/jeff:init` and stop. If the file is missing but `.jeff/` exists, offer to recreate from template. If it has no `## Assumptions` table (an older file), add one above `## Active Hypotheses` when you first need it.

2. **Decide the mode.**
   - **Risks** — find and rank what an idea or release rests on.
   - **New** — turn an assumption into a hypothesis.
   - **Update** — record results after an experiment completes.
   - **Review** — sanity-check the active list.

3. **Find and rank the risks.**
   - Pick one idea or release. Collect its assumptions from the table, the story map's frame and `Assumes` lines, and the opportunity tree. Add ones you can see but nobody wrote down, marked as yours.
   - **Confidence check.** Ask for a 1–5 on each of these, for the users this is meant for:
     1. **Need** — we understand the problem, and it's worth solving to them.
     2. **Try** — they'll give it a go.
     3. **Use** — they'll manage it without help.
     4. **Build** — we can make it, and it'll do what we say.
     5. **Stay** — they'll keep coming back.

     For anything at 3 or under, ask "What's behind that number?" The answer is usually an assumption worth a row.
   - **Rank** by low confidence and high cost if wrong. Put each in a row: confidence 1–5, cost H/M/L. The ratings are the user's: ask for them, or save yours marked `(guess)`.
   - Recommend **one or two** to test now, and say why the rest can wait. High confidence or low cost: go ahead without a test.
   - Repeating the check later shows whether you're learning. When you do, note what moved and why.

4. **Create a new hypothesis.** Draft every field you can from the assumption, then walk the user through the gaps one at a time:
   - **Tests** — the assumption (`A#`), and the **Opportunity** (`O#`) if it traces to one.
   - **Statement.** _"We believe that **[specific change]** will result in **[expected outcome]** for **[target users]**, which we'll measure by **[metric]** with a threshold of **[number]**."_
   - **Metric.** Must be measurable with current instrumentation (or instrumentation must be added as a prerequisite task).
   - **Threshold.** "What result means 'yes this worked'? What means 'no'?" If the user can't name a result that would *disprove* the hypothesis, it isn't falsifiable yet — push back.
   - **Risk.** H / M / L, from the cost if wrong. Drives the validation method.
   - **Validation method.** Ask "What would we need to see to know?", then "What's the fastest way to see it?" Pick the *lightest* method that actually tests the assumption. See `references/validation-methods.md`.
   - **Experiment plan.** Explicit instructions for *how to actually run this*. Capture:
     - **Setup** — what to build/configure (variant spec, instrumentation to add, cohort filter, feature flag).
     - **Run conditions** — sample size or duration, traffic allocation, stop criteria (e.g. "run until 5k signups per arm or 14 days, whichever first").
     - **Measurement** — where the metric is read (dashboard, query, tool) and how results get pulled for the update step.
     If any of these can't be answered, the hypothesis isn't ready to run — flag the gap (e.g. "instrumentation missing") as a prerequisite task rather than recording a vague plan.
   - **If yes / if no.** Agree what you'll do in each case *before* running it. If both answers lead to the same action, don't run the test.

   Set the assumption's status to `Testing (H#)`.

5. **Update an existing hypothesis.** When an experiment completes, capture:
   - **Status.** `Validated` / `Invalidated` / `Inconclusive`.
   - **Results.** The actual numbers vs. the threshold.
   - **Learning.** What does this tell us — about the hypothesis and about the broader opportunity?
   - **Decision.** Start from the agreed **If yes / if no**. Persevere / pivot / kill. If the user wants to do something else, ask what changed. Write a decision record (paths and format: `../init/references/ontology-format.md`) and put its id here.

   Mark the assumption `True` or `False` with the hypothesis as source. Move the hypothesis to the `## Validated` or `## Invalidated` section. **Never delete invalidated hypotheses** — negative learning is the point, and finding out cheaply that an idea is wrong is a good result. Then check what rested on that assumption (stories with `Assumes: A#`, releases, solutions) and propose changes.

6. **Review all active hypotheses.** For each:
   - Falsifiable? (Is there a result that would disprove it?)
   - Metric actually measurable today?
   - Validation method proportionate to the risk level?
   - Sitting untested for weeks? Add a "next step" nudge or propose deprecation.

   And in the assumptions table: is anything low-confidence and high-cost sitting `Open` under a release that's being built?

7. **Write the updates.** Edit `.jeff/HYPOTHESES.md` in place. Preserve existing entries and their statuses. Increment IDs (`A1`, `H1`, …) for new ones.

## Output
- Writes/edits `.jeff/HYPOTHESES.md`. Preserves prior entries. Cites assumption and opportunity IDs. Adds a decision record when a result settles what to do.

## More
- Methodology and theory: `references/methodology.md`
- Validation method comparison: `references/validation-methods.md`
- Common failures and fixes: `references/troubleshooting.md`
- Anti-patterns and redirects: `references/edge-cases.md`
- Worked examples: `examples/ranking-release-risks.md`, `examples/social-proof-ab-test.md`, `examples/recording-inconclusive-result.md`, `examples/reviewing-stale-active-list.md`
