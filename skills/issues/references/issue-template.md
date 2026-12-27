# Issue Template

The same body works in Linear and GitHub.

Every issue generated from jeff artifacts follows this structure. Consistent shape keeps triage scannable, and the context lets someone pick up an issue without having been in the mapping session.

## Template

```markdown
## Summary
[Who needs this, what they'll be able to do, and why. One or two sentences.]

## Context
- **Who:** [User type]
- **Where in their journey:** [Activity › Step]
- **Release:** [R1: outcome it serves] (walking skeleton: build first)
- **Resting on:** [Open assumption or hypothesis, or leave the line out]
- **Source:** [STORY_MAP.md > Activity > Step > S# | OPPORTUNITIES.md > O#-A | HYPOTHESES.md > H#]

## Acceptance Criteria
- [ ] [Specific, testable criterion]
- [ ] [Another criterion]

## Notes
[Technical considerations, dependencies, open questions, research links.]
```

For an opportunity or experiment issue, replace **Where in their journey** and **Release** with **Opportunity:** and the outcome it serves.

## Field rules

- **Summary** — behaviour-focused. Not "Build the save endpoint" — "Home cooks can keep a dish they like, so it's there when they plan the week."
- **Release** — copied from the map: its number and outcome. Say "walking skeleton: build first" only if the story is on that release's skeleton line.
- **Resting on** — the thing that would make this issue pointless if it turned out false. An engineer who knows "we're only 2 out of 5 sure people arrive this way" builds differently.
- **Source** — always include the artifact filename and heading path. An older table map has no steps or IDs: `STORY_MAP.md > Activity > Story name`.
- **Acceptance Criteria** — behavioural, 3–6 items, pass/fail. Same rules as `jeff:bdd`. If `TASKS.md` has them, copy those.
- **Notes** — links to interviews, research insights, dependencies on other issues. GitHub will render `#123`-style issue references; use them for dependencies. In Linear, use a "blocked by" relation instead.

## Title conventions

- **Story issues**: start the title with the user behaviour. "Invited friend can see a shared plan without an account."
- **Opportunity issues**: start with "Explore: " to mark it as discovery work, not build work. "Explore: Curated weekly list solves 'users struggle to find recipes they'll cook'."
- **Experiment issues**: start with "Experiment: " followed by the hypothesis ID. "Experiment: H4 — Push notifications A/B test."

Consistent prefixes keep grep-filtering the issue list trivial.

## Labels

Always:
- `jeff` — signals the issue came from a jeff artifact. Filterable in the tracker.

By source:
- `release-1`, `release-2`, … — the story's release (GitHub only; Linear uses a project).
- `walking-skeleton` — also on that release's skeleton line (GitHub only; Linear uses a milestone).
- `opportunity` — opportunity solutions.
- `experiment` — hypothesis validation issues.

Issues made by jeff before 0.4 carry `mvp` where newer ones carry `release-1` and `walking-skeleton`. If the repo already uses `mvp`, ask whether to keep to it.

By scope (optional, user-provided):
- `frontend`, `backend`, `infra`, etc. — if the user wants engineering-scope labels, ask.

## Example filled-in issue

```markdown
## Summary
Someone who was sent a plan can see what their friend is cooking before signing up, so they can tell whether this is worth their time.

## Context
- **Who:** Invited friend (arrives on someone else's plan, with no account)
- **Where in their journey:** Look at a friend's plan › Open the link
- **Release:** R1: invited friends go into the week with a plan and a shopping list (walking skeleton: build first)
- **Resting on:** A1, new users mostly arrive through a friend's shared plan. Confidence 2 of 5, being tested in H1.
- **Source:** STORY_MAP.md > Look at a friend's plan > Open the link > S1

## Acceptance Criteria
- [ ] When someone without an account opens a shared link, they see the week's dishes by day.
- [ ] The page names the friend who shared it.
- [ ] A "Make my own" button leads to sign-up.
- [ ] If the plan has been deleted, the page says so and shows a sample plan instead (needed before R1 ships, not for the skeleton).

## Notes
- Copying the plan (#14) depends on this.
```

On GitHub, its labels are `jeff`, `release-1`, `walking-skeleton`. In Linear it's labelled `jeff`, in the R1 project, under the `Walking skeleton` milestone.
