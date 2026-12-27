---
name: map
description: Create or update a user story map using Jeff Patton's method — frame the problem, lay out the backbone of activities and steps, add stories, and slice releases by outcome. Use when the user wants to map a product or feature journey, plan an MVP or first release, prioritise releases, choose a walking skeleton, or discuss user activities before features. Triggers on 'map the product', 'plan an MVP', 'slice a release', 'walking skeleton', 'user story mapping', 'backbone', 'what goes in release 1', 'turn this PRD into a story map'. Writes to .jeff/STORY_MAP.md.
argument-hint: "[frame|backbone|stories|releases]"
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
---

## When to use
- User says "let's map the product" / "map the onboarding flow" / "plan the MVP".
- User has a brief, PRD or notes and wants to see the journey in it.
- User wants to decide what goes in the first or next release, or what to build first.
- User is stuck describing features and needs to be pulled up to what people do.

## Inputs
- Required: `.jeff/STORY_MAP.md` (scaffolded by `/jeff:init`).
- Read if present: `.jeff/research/JOURNEY.md`, `INSIGHTS.md` and `USER_INTERVIEWS.md`; `.jeff/OPPORTUNITIES.md`, `HYPOTHESES.md`, `QUESTIONS.md` and `LEARNINGS.md`; the glossary.
- Optional `$ARGUMENTS`: `frame`, `backbone`, `stories` or `releases` to go straight to that stage. `ribs` means `stories`; `skeleton` means `releases`.

## Working rules
- **Start from what's there.** Offer a first version from `.jeff/` and anything the user hands over, say which parts are your guess, and let them correct it. Then ask only about gaps, one question at a time.
- **Save only what the user confirmed.** Show a stage as one batch, take corrections, write once. "Mostly right" doesn't confirm your guesses: ask about them, or save them marked `(guess)`.
- **Facts have sources.** When a claim about users or technology carries weight, ask "How do we know?" Evidence: write the source. None: add an assumption (`A#`, confidence 1–5, cost if wrong H/M/L) to `.jeff/HYPOTHESES.md`. The ratings are the user's: ask for them, or show yours and save them marked `(guess)`, as in `2 (guess)`. Don't stall on it.
- **Park questions** the user can't answer in `.jeff/QUESTIONS.md` with when they matter, and bring them back then.
- **Show knock-on changes** to other files before → after, and ask first.

More in `../help/references/working-rules.md`.

## Workflow

1. **Check project state.** Read `.jeff/STORY_MAP.md`. If `.jeff/` is missing, tell the user to run `/jeff:init` first and stop. If only the file is missing, offer to recreate it from the template. If it has the older layout (tables under `## Walking Skeleton (MVP)` and `## Ribs`), offer to convert it, following `references/old-format.md`. If they'd rather not, keep working in the old layout.

2. **Pick the stage.** The first one that isn't done, unless `$ARGUMENTS` or the user says otherwise. Say which and why in one line. When a stage is done, ask whether it's good enough to go on.
   - **A feature in an existing product:** map only that feature's story, starting just before the user needs it and ending just after it has helped.

3. **Frame.** Fill in `## Frame` and `## Users`.
   - The problem, who has it, and what they do about it today. If the user arrives with a solution, keep it as a story for later and ask what it's for.
   - **They get** (what people can do afterwards that they can't now), apart from **We get** (what that does for the business).
   - Users: split them only where the difference changes what the product must do. Include other systems or AI agents that take part. Note what each entry is based on. Choose one to map first.
   - If the team is building for itself, ask who else has this problem and isn't like them.
   - Where the story begins and ends.

4. **Backbone.** Under `## Map`, lay out **activities** (`###`, 3–8) and the **steps** within each (`####`, usually 2–6), in the order people do them.
   - Short verb phrases from the user's side: "Choose a recipe", not "Recipe search API". Avoid "manage", "handle", "process" and "use": ask what the person is really doing.
   - Tell the usual story. Branches and exceptions become stories, not extra steps.
   - Put **Who** under each activity.
   - Then read it back as a story: "Sam opens the link, looks round, picks a dish…" Holes show up when you say it aloud.

5. **Stories.** Under each step, add ways the product could help. Go activity by activity, most important first, and ask:
   - What's the simplest version that would do? What would be better? (Write the better one as its own story with `Better than: S#`.)
   - What goes wrong here, and how do they recover?
   - Would a different user need something different?

   Give each an `S#`. Around eight stories on a step is plenty; add detail only where the next release needs it. If someone names a feature, put it under the step it helps and look for a second way to help with the same step.

6. **Releases.** Slice left to right across the whole map, so each release gets someone from beginning to end.
   - Start with the goal: **who** it's for (and who has to wait), the **outcome** for them, the **measure** that would show it, and what **we'll learn**. If the user says "MVP", ask what they mean: something to learn from, or something to sell?
   - Then for each story: "Could those people still reach that outcome without this?" Yes: `· Later`. No: `· R1`. Split a story when only part of it is needed.
   - Name each release after its outcome.
   - Then pick the **walking skeleton**: the few stories *inside* that release to build first, so something runs end to end early. Check that it reaches the end of the story: every activity in the release has a story in it, however thin, or you say how that part happens by hand. It's a build order, not a release and not the MVP. Risky or depended-on stories come next.
   - Check the assumptions the release rests on. If a low-confidence, high-cost one is among them, suggest testing it with `/jeff:hypothesis` before building.

7. **Review an existing map.** Walk it left to right and ask what's missing; check each release still goes end to end; ask what they'd cut if they had a week less; bring in anything new from `LEARNINGS.md`, `INSIGHTS.md` and open questions.

8. **Write.**
   - Edit `.jeff/STORY_MAP.md` in place, in the layout the template describes. Keep everything the user didn't change. Once a section has real content, take out its example comment; keep the one at the top of the file. Story and release IDs are never reused.
   - **Terms:** add new user types (`kind: persona`) and activities (`kind: activity`) to the glossary's `discovery` scheme as `proposed`. If a term is already there, use its name on the map.
   - **Decision:** when the user settles what's in a release, write a decision record and put its id on the release. A later re-cut gets a new record that supersedes it.
   - Paths and format for both: `../init/references/ontology-format.md`. Read it before writing either.

9. **Finish** with what's now on the map, what's parked, and one next step.

## Output
- Writes/edits `.jeff/STORY_MAP.md`. Adds rows to `HYPOTHESES.md` (assumptions) and `QUESTIONS.md`, terms to the glossary, and decision records for release cuts. Never silently deletes a story.

## More
- Methodology and theory: `references/methodology.md`
- Converting an older map: `references/old-format.md`
- Common failures and fixes: `references/troubleshooting.md`
- Anti-patterns and redirects: `references/edge-cases.md`
- Worked examples: `examples/backbone-facilitation.md`, `examples/slicing-releases.md`, `examples/finished-map.md`
