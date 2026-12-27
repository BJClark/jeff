---
name: opportunity
description: Create or update an Opportunity Solution Tree using Teresa Torres' continuous discovery methodology. Use when the user has a problem but no solution yet, wants to connect an outcome to customer opportunities, compare alternative solutions side by side, and pick cheap experiments — or needs to resist solution fixation. Triggers on 'build an OST', 'opportunity solution tree', 'explore opportunities', 'explore solutions', 'compare these ideas', 'which solution should we pick', 'map outcomes to solutions', 'desired outcome', 'experiment to run'. Writes to .jeff/OPPORTUNITIES.md.
argument-hint: "[opportunity-id]"
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
---

## When to use
- User says "build an OST" / "let's map opportunities" / "figure out what to build next".
- User has a problem and no idea yet how to solve it.
- User proposes a specific solution before grounding it in a user need — redirect them here.
- User has several ideas and wants to compare them.

## Inputs
- Required: `.jeff/OPPORTUNITIES.md` (scaffolded by `/jeff:init`).
- Optional context: `.jeff/research/INSIGHTS.md`, `USER_INTERVIEWS.md` and `JOURNEY.md` — evidence for opportunities. `.jeff/STORY_MAP.md` — frame, users and steps. `.jeff/LEARNINGS.md` — what releases showed.
- Optional `$ARGUMENTS`: an opportunity ID (`O2`) to focus on.

## Working rules
- **Start from what's there.** Draft opportunities from the research and today's journey before asking the user to think of any. Say which parts are your guess.
- **Save only what the user confirmed.**
- **Facts have sources.** Ask "How do we know?" about each opportunity. No evidence: record it anyway, as an assumption (`A#`, confidence 1–5, cost if wrong H/M/L) in `.jeff/HYPOTHESES.md`. The ratings are the user's: ask for them, or save yours marked `(guess)`.
- **Park questions** the user can't answer in `.jeff/QUESTIONS.md` with when they matter.
- **Show knock-on changes** to other files before → after, and ask first.

More in `../help/references/working-rules.md`.

## Workflow

1. **Check project state.** Read `.jeff/OPPORTUNITIES.md`. If `.jeff/` is missing, tell the user to run `/jeff:init` first and stop. If the file is missing but `.jeff/` exists, offer to recreate from template.

2. **Anchor on the desired outcome.** If the story map has a frame, start from its outcome and impact. Otherwise work out:
   - **User outcome** — "What will people be able to do that they can't now?"
   - **Business impact** — "And what does that do for us?" Keep the two apart; the first causes the second.
   - **Measure** — "How will we know it moved — what metric and direction?" and "Is it within our team's control to influence?"

   Push back on output-shaped answers ("Ship the mobile app"). A good outcome is about what people do, and measurable: "Reduce time-to-first-value from 8 min to under 2 min."

   **Only a problem so far?** That's a fine place to start. Write the problem as the first opportunity, leave the outcome's number open as a parked question, and carry on.

3. **Discover opportunities** (customer needs, NOT solutions). For each one:
   - **Statement** — "What is the user *struggling* to do, or *wanting* to do?" Phrase as a need, not a feature.
   - **Who** — which user type.
   - **Evidence** — research quote, usage data, observation, a pain in `JOURNEY.md`. Unsupported opportunities get marked `Evidence: none yet — assumption A#`.
   - **Impact** — if solved perfectly, how much would it move the outcome? (H/M/L)
   - **On the map** — the step where it bites, if there's a map.

   If the user jumps to solutions, redirect: "Hold on — what's the underlying need?" Keep their idea for step 4.

4. **Generate ≥3 solutions per opportunity.** Work on one opportunity at a time.
   - Ask for the user's ideas first; yours come second, so theirs aren't crowded out. Label which are yours.
   - Include at least one that **isn't software**: a phone call, a printed sheet, a person doing it by hand, dropping the rule that causes the problem.
   - Anti-solution-fixation rule: no evaluating any solution until at least three candidates exist, even obviously-worse ones.

5. **Compare them side by side.** One table, one row per question: does it take away the pain, who does it leave out, rough size (S/M/L), riskiest assumption. Then ask what's best in each, and whether two could be combined. Say which you'd pick and why.

6. **For each solution still in play, name the riskiest assumption** ("what must be true for this to work, that's most likely wrong?") and **design the cheapest experiment** that could disprove it. Method selection lives in `references/experiment-methods.md`. Add the assumption to the table in `.jeff/HYPOTHESES.md`; `/jeff:hypothesis` takes it from there.

7. **Record the choice.** When the user picks, mark one `Chosen` and the others `Parked` with the reason. Parked ideas stay in the file. Write a decision record naming the options (paths and format: `../init/references/ontology-format.md`). The chosen one becomes stories on the map: offer `/jeff:map`.

8. **Review mode.** For an existing tree:
   - Is the outcome still measurable and ours to influence? If not, rewrite.
   - Does every opportunity trace to evidence? Flag the ones that don't.
   - Does every opportunity being worked on have ≥3 solutions, one of them not software? If not, brainstorm more.
   - Does every chosen solution have an experiment targeting its riskiest assumption?
   - Has a release or an experiment settled something the tree still shows as open?

9. **Write the updates.** Edit `.jeff/OPPORTUNITIES.md` in place. Preserve the hierarchy (Outcome → Opportunity `O#` → Solutions `O#-A` → Assumption/Experiment). Number new opportunities from the highest existing `O#`; if an older file has "Opportunity 1", call it `O1`.

## Output
- Writes/edits `.jeff/OPPORTUNITIES.md`. Preserves prior content. If an insight from `research/` reinforces an opportunity, append to the Evidence field with a citation. Adds assumptions to `HYPOTHESES.md` and a decision record when a solution is chosen.

## More
- Methodology and theory: `references/methodology.md`
- Experiment method comparison: `references/experiment-methods.md`
- Common failures and fixes: `references/troubleshooting.md`
- Anti-patterns and redirects: `references/edge-cases.md`
- Worked examples: `examples/retention-ost.md`, `examples/redirect-from-solution.md`, `examples/comparing-solutions.md`, `examples/refreshing-existing-ost.md`
