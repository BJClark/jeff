---
name: bdd
description: Generate behaviour-focused tasks with Gherkin-style acceptance criteria from the story map and opportunities. Use when the user wants to bridge discovery and engineering — turning user stories into testable tasks with Given/When/Then or 'the system should' criteria. Triggers on 'create tasks', 'generate tests', 'write acceptance criteria', 'turn the story map into tasks', 'Gherkin', 'Given-When-Then', 'BDD tasks'. Reads .jeff/STORY_MAP.md and .jeff/OPPORTUNITIES.md; writes .jeff/TASKS.md.
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
---

## When to use
- User says "turn the story map into tasks" / "write acceptance criteria" / "create BDD tasks".
- User needs engineering-ready tasks derived from discovery artifacts.
- User is regenerating tasks after a story-map change.

## Inputs
- Required: `.jeff/STORY_MAP.md` (scaffolded by `/jeff:init`, populated by `/jeff:map`).
- Optional context: `.jeff/OPPORTUNITIES.md` and `.jeff/HYPOTHESES.md` — business context and open assumptions for Notes. The glossary, for names.
- Optional existing: `.jeff/TASKS.md` — preserved and extended, not overwritten.

## Working rules
- **Start from what's there.** Draft from the map; ask only about what it doesn't say.
- **Save only what the user confirmed.**
- **Facts have sources.** If a task depends on something nobody has checked, name the assumption (`A#`) in Notes.
- **Park questions** you can't settle in `.jeff/QUESTIONS.md`, and mention the `Q#` in Notes.
- **Show knock-on changes.** If writing criteria shows the map is wrong, propose the change to the map; don't work round it.

More in `../help/references/working-rules.md`.

## Workflow

1. **Check project state.** Read `.jeff/STORY_MAP.md`. If `.jeff/` is missing, send the user to `/jeff:init`. If the story map is still template placeholders, tell the user to run `/jeff:map` first.

2. **Read the story map.** Natural-language read, no regex. Ignore anything inside HTML comments and any placeholder.
   - **Current layout** (`### Activity` → `#### Step` → `- **S#** Story · R1`): the tag after the story is its release. `· Later` and untagged stories aren't scheduled. The release's **Walking skeleton** line says which stories to build first.
   - **Older layout** (tables): activities are the column headers. `## Walking Skeleton (MVP)` stories are R1 (skeleton), `### Release 1` stories are R1, `### Release N` are RN, `### Future` is Later. There are no steps or story IDs, so use the story's name. Don't convert the map from here; mention that `/jeff:map` can.

3. **Agree the scope.** Default to the next release that hasn't shipped, not the whole map: "R1 has nine stories, four of them the skeleton. Draft those nine?" Later releases will change once this one has taught you something.

4. **Load optional context.** Opportunities and hypotheses that trace to these stories, and any assumption the release rests on. Skip silently if absent.

5. **Generate one task per story.** Each task has:
   - **Title** — behaviour-focused, not tech-focused. "User can save a draft recipe" ✓. "Add save endpoint to recipes controller" ✗. Name the user type when it matters ("Invited friend can…").
   - **Source** — `STORY_MAP.md > Activity > Step > S#`.
   - **Release** — `R1 (skeleton)`, `R1`, `R2`, or `Later`.
   - **Description** — who it's for, what they accomplish, why. One or two plain sentences; no need for "As a … I want …".
   - **Acceptance criteria** — behaviour-level, independently pass/fail, no implementation details. Use "the system should" or Gherkin `Given / When / Then`. **Turn every "Goes wrong" line under the story into a criterion** for how the user recovers. If the story has none, ask what happens when it fails.
   - **Notes** — business context from opportunities, open assumptions, dependencies, open questions.

   A skeleton task covers only the thinnest version that works. Keep its criteria to what's needed to run end to end, and put the recovery criteria in the same task under a line "Before R1 ships:".

   Full template in `references/task-template.md`. Criteria quality rules in `references/acceptance-criteria.md`.

6. **Make the release measurable.** Look at the release's **Measure** line. If reading that number needs something that isn't there yet, add one task for it: "Team can see how many invited friends get to a shopping list within 3 days". Same release, source `STORY_MAP.md > Releases > R1`. If the release has no measure, say so and suggest `/jeff:map releases`; don't invent one.

7. **Handle incremental updates.** If `.jeff/TASKS.md` already has tasks:
   - Preserve existing tasks and statuses. Older tasks say `Priority: MVP`; read that as `R1 (skeleton)` and leave it.
   - Increment IDs from the highest existing (`T7` exists → new tasks start `T8`).
   - If a new story overlaps an existing task, note the overlap instead of duplicating.

8. **Present before writing.** Summarise: "Nine tasks for R1, four of them the skeleton, plus one for measuring." Order them skeleton first, then risky or depended-on tasks, then the rest. Ask what to adjust. Only write after confirmation.

9. **Write** the tasks and the overview table at the top of `.jeff/TASKS.md`. New tasks default to `Pending`.

## Output
- Writes/extends `.jeff/TASKS.md`. Preserves prior entries. Task IDs are monotonic. Never edits the story map without asking.

## More
- Acceptance criteria quality rules and anti-patterns: `references/acceptance-criteria.md`
- Task template structure: `references/task-template.md`
- Common failures and fixes: `references/troubleshooting.md`
- Edge cases: `references/edge-cases.md`
- Worked examples: `examples/full-map-to-tasks.md`, `examples/regenerating-one-activity.md`, `examples/enriching-from-opportunity.md`
