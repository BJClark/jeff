# Task Template

The structure for each task in `.jeff/TASKS.md`. Consistent formatting lets engineers scan the file and find what they need without training.

## Overview table (top of file)

Maintained at the top of `TASKS.md`. One row per task, in build order.

```markdown
| ID  | Task                                          | Release       | Source                                              | Status   |
|-----|-----------------------------------------------|---------------|-----------------------------------------------------|----------|
| T1  | Invited friend can see a shared plan          | R1 (skeleton) | STORY_MAP.md > Look at a friend's plan > Open the link > S1 | Pending  |
| T5  | Invited friend is warned about dishes they can't eat | R1     | STORY_MAP.md > Start my own > Say what I can't eat > S5 | Pending |
```

Status values: `Pending`, `In Progress`, `Blocked`, `Done`.

## Per-task section

```markdown
### T[N]: [Behaviour-focused title]
**Source:** STORY_MAP.md > [Activity] > [Step] > S[N]
**Release:** R1 (skeleton) | R1 | R2 | Later

**Description:**
[Who it's for, what they accomplish, and why. One or two sentences.]

**Acceptance Criteria:**
- [ ] The system should [behaviour 1]
- [ ] When [condition], then [behaviour 2]
- [ ] Given [context], when [action], then [result]

**Notes:**
[Opportunity, open assumptions, dependencies on other tasks, open questions, links to research.]
```

## Field rules

- **Title** — behaviour-focused, present tense. "User can save a draft recipe" ✓. "Save-recipe endpoint" ✗.
- **Source** — full path through the story map so engineers can find context. With an older table map: `STORY_MAP.md > [Activity] > [Story name]`.
- **Release** — copied from the map; don't re-prioritise silently. `(skeleton)` means it's on the release's walking skeleton line: build it first.
- **Description** — plain words. Not implementation notes.
- **Acceptance Criteria** — 3–6 items typically. Behaviour-level, independently pass/fail, no implementation detail. See `acceptance-criteria.md` for full rules. Each **Goes wrong** line on the story gives one criterion.
- **Notes** — where business context lives. Cite opportunity, hypothesis, assumption and question IDs. List dependencies on other tasks. Open questions go here rather than in the criteria.

## Example: a skeleton task

```markdown
### T1: Invited friend can see a shared plan without an account
**Source:** STORY_MAP.md > Look at a friend's plan > Open the link > S1
**Release:** R1 (skeleton)

**Description:**
Someone who was sent a plan taps the link and sees what their friend is cooking this week, before being asked for anything. It's their first look at the product.

**Acceptance Criteria:**
- [ ] When someone without an account opens a shared link, they see the week's dishes by day.
- [ ] The page names the friend who shared it.
- [ ] A "Make my own" button leads to sign-up.

Before R1 ships:
- [ ] If the plan has been deleted, the page says so and shows a sample plan instead.

**Notes:**
- R1 rests on A1 (new users mostly arrive through a friend's shared plan). Confidence is 2 of 5; H1 is testing it.
- T3 (copy the plan) depends on this.
```

## Example: a measuring task

```markdown
### T10: Team can see how many invited friends get to a shopping list
**Source:** STORY_MAP.md > Releases > R1
**Release:** R1

**Description:**
R1 succeeds if one in four people who open a shared plan have their own shopping list within three days. Today nothing records that a link was opened.

**Acceptance Criteria:**
- [ ] Opening a shared link is recorded once per person, with the time.
- [ ] The team can look up, for any week, how many people opened a link and how many of those had a shopping list within three days.

**Notes:**
- Needed before launch, not after: `/jeff:learn` reads this number.
```
