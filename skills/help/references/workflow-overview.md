# jeff — Expanded Workflow Overview

This is the deeper tour of how the skills interact. Read this after `/jeff:help` if you want the "why" and the edge cases, not just the command list.

## The three frameworks, briefly

### User Story Mapping (Jeff Patton)

Organises work around **what people do** — not what the team builds.

- **Frame** — the problem, who has it, what they'll get, what the business gets.
- **Backbone** — activities and the steps within them, in the order people do them.
- **Stories** — ways the product could help with each step: simple, better, and what to do when it goes wrong.
- **Releases** — slices across the map, each getting particular people to a particular outcome.
- **Walking skeleton** — the first thing built inside a release, running thinly from end to end. Not the MVP.

### Opportunity Solution Trees (Teresa Torres)

Keeps the team anchored on **outcomes over outputs**:

- **Outcome** — what people will be able to do, and what that does for the business.
- **Opportunities** — customer needs discovered through research.
- **Solutions** — candidate ways to address an opportunity (≥3, one of them not software), compared side by side.
- **Experiments** — cheapest tests of the riskiest assumptions.

### Hypothesis-Driven Development (Laura Klein)

Treats every product decision as a hypothesis until tested. A good hypothesis is:

- **Specific** — one variable, one target segment.
- **Measurable** — real metric, real threshold.
- **Falsifiable** — there's a number that would make you say "no."
- **Risk-proportionate** — match method to stakes (fake door → A/B test).

Never delete invalidated hypotheses. They're the memory of what's been tried.

## How the artifacts talk to each other

```
research/USER_INTERVIEWS.md ──→ research/JOURNEY.md ──→ OPPORTUNITIES.md ──→ STORY_MAP.md ──→ TASKS.md ──→ Linear or GitHub
              └───────────────→ research/INSIGHTS.md ──────↑    │                │  ↑
                                                                ↓                ↓  │
                                                          HYPOTHESES.md ←── assumptions
                                                                                    │
                                                 LEARNINGS.md (after each release) ─┘

QUESTIONS.md, the glossary and decisions/ collect from all of them.
```

In practice:
- An **interview** (P4 says the list feels overwhelming) lands in `research/USER_INTERVIEWS.md`.
- Three interviews in, you can lay out **today's journey**, and a **pattern** becomes an insight.
- The insight becomes **evidence** on an opportunity.
- The solution you choose becomes **stories** on the map, and a release gives them a goal.
- Whatever the release rests on without evidence is an **assumption**. The riskiest become **hypotheses** and get tested before you build.
- The release becomes **tasks** and **issues**.
- After it ships, what people did becomes **learnings**, which settle assumptions and change the next release.

## When to use each command

### `/jeff:init`
- First command in any new project.
- Again after updating jeff, to add files newer versions use. It never changes existing ones.

### `/jeff:map`
- Starting something new, from a conversation or a document.
- Adding a feature: map just that feature's story.
- Deciding what's in a release and what to build first.
- Reviewing a stale map.

### `/jeff:research`
- After every user interview — log while it's fresh.
- Before designing — `journey` lays out how people manage today.
- After 3–5 interviews — `insight` draws out patterns.

### `/jeff:opportunity`
- You have a problem and no solution.
- Someone says "add feature X" (it goes back to the need).
- You have several ideas and need to choose.

### `/jeff:hypothesis`
- `risks` before building a release: what is it resting on?
- Turning a risky assumption into a test.
- Recording results.
- Reviewing the active list for falsifiability and staleness.

### `/jeff:bdd`
- When a release is sliced — turn its stories into tasks with acceptance criteria.
- After the story map changes — regenerate affected tasks without disturbing in-flight ones.

### `/jeff:issues`
- When work is ready for engineering pickup.
- Defaults to `--dry-run` — preview before committing.
- Supports filtering by source (`map`, `opportunities`, `hypotheses`) for staggered batches.

### `/jeff:learn`
- Once people have had time to use a release.
- Before slicing the next one.

## Common pitfalls

1. **Listing features before telling the story.** Frame and backbone first.
2. **Calling the walking skeleton the MVP.** The release is what people get; the skeleton is how you start building it.
3. **Filling a release by importance.** Give it a goal, then keep only what the goal needs.
4. **Treating a document as evidence.** "The PRD says so" still needs a "how do we know?"
5. **Writing opportunities that are really solutions.** `/jeff:opportunity` will redirect — let it.
6. **Testing everything.** Test what you're unsure of and can't afford to be wrong about.
7. **Single-source insights.** One interview is a story; it goes under `Emerging Patterns`.
8. **Creating 30 issues at once.** One release at a time.
9. **Shipping and moving on.** Five minutes with `/jeff:learn` is worth more than another planning session.

## Projects started before jeff 0.4

Everything still works. Table-style story maps are readable by every skill, and `/jeff:map` offers to convert them. Tasks marked `MVP` mean the walking skeleton of R1. Run `/jeff:init` to add the newer files.

## Where to go next

- **New to discovery?** Read `skills/map/references/methodology.md` and `skills/opportunity/references/methodology.md`.
- **Want to see a finished map?** `skills/map/examples/finished-map.md`.
- **Picking an experiment?** `skills/opportunity/references/experiment-methods.md`.
- **Writing good acceptance criteria?** `skills/bdd/references/acceptance-criteria.md`.
- **Setting up Linear?** `skills/issues/references/linear-setup.md`.
- **Setting up GitHub?** `skills/issues/references/gh-cli-setup.md`.

## Methodology sources

- Jeff Patton, *User Story Mapping* (O'Reilly, 2014), and ideas from the [Story Mapping plugin](https://mrjeffpatton.github.io/Story-Mapping-Plugin-Resources/).
- Teresa Torres, *Continuous Discovery Habits* (Product Talk, 2021).
- Laura Klein, *Build Better Products* (Rosenfeld, 2016).
- Alistair Cockburn, for the walking skeleton.
