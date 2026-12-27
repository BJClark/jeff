---
name: research
description: Capture user research — interview notes, how people get something done today (current-state journey), and synthesised insights (pattern + evidence + implication). Use when the user just finished a user interview, wants to record observations, wants to map today's journey with its pains and workarounds, or needs to extract patterns across prior research. Triggers on 'log an interview', 'capture research notes', 'I just finished a user interview', 'how do people do this today', 'map the current journey', 'extract insights', 'synthesise patterns'. Writes to .jeff/research/USER_INTERVIEWS.md, JOURNEY.md or INSIGHTS.md.
argument-hint: "[interview|journey|insight]"
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
---

## When to use
- User says "I just finished an interview, help me log it" / "capture research notes".
- User wants to understand how people manage today, before designing anything.
- User says "I've done N interviews, help me pull out the insights" / "extract patterns".
- User wants to link research back to the OST or hypotheses.

## Inputs
- Required: `.jeff/research/` directory (scaffolded by `/jeff:init`).
- Optional context: `.jeff/OPPORTUNITIES.md`, `.jeff/HYPOTHESES.md`, `.jeff/STORY_MAP.md`, `.jeff/QUESTIONS.md`, the glossary.
- Optional `$ARGUMENTS`: `interview`, `journey` or `insight`. If absent, ask.

## Working rules
- **Start from what's there.** If the user has notes or a transcript, sort them into the fields yourself and ask only about what's missing.
- **Save only what the user confirmed.**
- **Facts have sources.** Everything here says who or what it came from. A team member's belief about users is an assumption, not research.
- **Park questions** in `.jeff/QUESTIONS.md`, and check there for open ones this research might answer.
- **Show knock-on changes** to other files before → after, and ask first.

More in `../help/references/working-rules.md`.

## Workflow

1. **Check project state.** Read `.jeff/research/USER_INTERVIEWS.md`. If `.jeff/` is missing, send the user to `/jeff:init` and stop.

2. **Determine research type.** Use `$ARGUMENTS` if set. Otherwise ask: "Are you capturing a single interview, mapping how people do this today, or extracting insights from research you've already done?"

3. **For interviews**: cover 6 fields. With notes or a transcript in hand, fill in what they support and ask about the gaps. Without, walk through them one at a time. Don't dump the template.
   - **Participant** — anonymised ID (P1, P2), role/background, recruitment channel, what they use today.
   - **Key quotes** — verbatim, not paraphrased. "Give me their actual words."
   - **Observations** — what you *saw them do*, separate from what they said. Behaviour often contradicts reported preference.
   - **Pain points** — explicit frustrations they named.
   - **Goals / desires** — what they were trying to achieve, in their own words.
   - **Follow-up questions** — what you wish you'd asked; what the next interview should probe.

   Append the new interview under `## Interviews` in `.jeff/research/USER_INTERVIEWS.md`. Keep each interview self-contained.

4. **For today's journey**: read the interviews first, then draft it. This is what happens **now, without the product**; ideas for the product don't belong here.
   - Agree whose journey, where it begins and where it ends.
   - Lay out the steps in order, as short verb phrases.
   - Under each step: what they **use**, what's a **pain**, any **workaround**, what **works well** (don't break it), and open **questions**.
   - End each line with its source: `(P3)`, `(support tickets)`, or `(assumption)`. If most lines are assumptions, say so and suggest who to talk to.
   - Ask which pains matter most, and offer each as an opportunity in `OPPORTUNITIES.md`.

   Write to `.jeff/research/JOURNEY.md`, in the layout its comment describes. If the file is missing, create it from `../init/templates/JOURNEY.md`. Details in `references/journey-mapping.md`.

5. **For insights**: read `USER_INTERVIEWS.md`, `INSIGHTS.md` and, if present, `JOURNEY.md`. An insight = **pattern + evidence + implication**. Walk through:
   - **Pattern** — seen across ≥2 interviews or data points. Single-source patterns go under `## Emerging Patterns`, not `## Key Insights`.
   - **Evidence** — list specific interviews / quotes / data points. Push for ≥2.
   - **Implication** — what should the team *do differently* because of this? If nothing, it's trivia, not an insight.
   - **Related opportunities** — does this map to a row in `OPPORTUNITIES.md`? Link explicitly.

   Append under `## Key Insights`.

6. **Pick up their words.** Look for words users say that the team says differently, or that two people use to mean different things ("list" for the week's meals, "list" for the shopping). Read the glossary first; skip ordinary words. Propose the few that matter, in one go: "P3 says 'the week' where our map says 'meal plan'. Add it?" On a yes, add each to the glossary's `discovery` scheme with `status: proposed` and the interview as source. If it's another name for a term that's already there, propose it as an alternative label. Paths and format: `../init/references/ontology-format.md`.

7. **Link back when appropriate.** If the research reinforces or contradicts an opportunity, assumption, hypothesis or story, surface it:
   - "This insight is evidence for Opportunity O2 — should I add it to the Evidence field?"
   - "This settles A3: P2 and P5 both do it. Mark it true?"
   - "This contradicts the assumption under H3 — should we revisit?"

   Don't edit those files silently — propose, then act on confirmation.

## Output
- Appends to `.jeff/research/USER_INTERVIEWS.md` (interviews) or `INSIGHTS.md` (insights), or writes `JOURNEY.md` (today's journey). Preserves prior entries. Anonymises PII by default. May add `proposed` terms to the glossary.

## More
- Interview field guidance: `references/interview-protocol.md`
- Mapping today's journey: `references/journey-mapping.md`
- Insight formula (pattern + evidence + implication): `references/insight-formula.md`
- Common failures and fixes: `references/troubleshooting.md`
- Anti-patterns and redirects: `references/edge-cases.md`
- Worked examples: `examples/interview-log.md`, `examples/todays-journey.md`, `examples/synthesising-insights.md`, `examples/linking-insight-to-ost.md`
