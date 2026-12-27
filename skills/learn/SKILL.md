---
name: learn
description: Look back at a shipped release — whether anyone used it, how the measures came out, what surprised the team — and carry what was learned into the story map, assumptions and next release. Use after something ships, or when the user has usage numbers or feedback about a release. Triggers on 'we shipped', 'we launched R1', 'how did the release go', 'release retro', 'what did we learn', 'did it work', 'plan the next release from what we learned'. Writes to .jeff/LEARNINGS.md.
argument-hint: "[release-id]"
allowed-tools:
  - AskUserQuestion
  - Read
  - Write
  - Edit
---

## When to use
- A release has shipped and people have had time to use it.
- User has numbers, feedback or support messages about a release.
- User wants to plan the next release and there's a shipped one nobody has looked back at.

This is about **the product and the people using it**. How the team worked together is a different conversation. The result of a single experiment belongs in `/jeff:hypothesis`.

## Inputs
- Required: `.jeff/STORY_MAP.md` with at least one release.
- Read if present: `.jeff/HYPOTHESES.md`, `.jeff/OPPORTUNITIES.md`, `.jeff/QUESTIONS.md`, `.jeff/LEARNINGS.md`, `.jeff/TASKS.md`, `.jeff/research/`, and the release's decision record.
- Optional `$ARGUMENTS`: a release ID (`R1`).

## Working rules
- **Start from what's there.** Begin with what the release promised, in its own words, and ask what happened.
- **Save only what the user confirmed.**
- **Facts have sources.** "People love it" gets "How do we know?" A number says where it was read. If all there is is a feeling, write it down as one.
- **Park questions** nobody can answer yet in `.jeff/QUESTIONS.md`.
- **Show knock-on changes** to other files before → after, and ask first.

More in `../help/references/working-rules.md`.

## Workflow

1. **Check project state.** Read `.jeff/STORY_MAP.md`. If `.jeff/` is missing, send the user to `/jeff:init`. If the map has no releases, there's nothing to compare with: suggest `/jeff:map releases`, or offer to record what they've learned anyway. If `LEARNINGS.md` is missing, create it from `../init/templates/LEARNINGS.md`.

2. **Pick the release.** `$ARGUMENTS`, or the latest one not yet looked back at. Set its status to `Shipped YYYY-MM-DD` if it isn't already; ask for the date. In an older table map, "Release 1" is R1 and there's no goal written down: ask what they were hoping for before asking what they got.

3. **Say what was promised.** In a few lines: who it was for, the outcome, the measure and the number hoped for, what it was meant to teach, and the assumptions it rested on.

4. **Ask what happened**, one question at a time:
   - **Did anyone use it?** Who, how many, and were they the people it was for? If nobody did, that's the finding. Go to why, and skip the rest.
   - **The measure.** What was hoped for, what came out, where it was read. If it can't be read, say so plainly and don't stand something else in for it unless it's labelled.
   - **How it went for them**, for each kind of user. Their own words if there are any. If nobody has talked to a user since launch, say so and suggest two or three conversations.
   - **What surprised you?** Things people did that weren't on the map, stories nobody touched, somebody unexpected turning up.

5. **Say what it means.** Draft the learnings and let the user correct them. Each `L#` is one thing you know now that you didn't before, with its source and what it changes. "R1 went well" isn't one. "Friends copy the plan but swap most of it within a day" is.
   - One release is thin evidence. Say when there's more than one explanation.
   - Mark which assumptions came out true, which false, and which are still open.
   - A release that showed the idea was wrong did its job, if it was cheap. Say so.

6. **Decide.** Did it reach the outcome? Then one of: **go on** to the next release, **improve** this one until it gets there, **change** direction, or **stop**. Recommend one and say why. Write a decision record (paths and format: `../init/references/ontology-format.md`).

7. **Carry it into the other files.** List every change you'd make, before → after, and ask once:
   - **Story map:** new stories (with `Why: L#`), stories to drop to `· Later` or change, the next release's goal in the light of this one. The release's status.
   - **Hypotheses:** assumptions marked `True` or `False` with `L#` as source; new ones added.
   - **Opportunities:** evidence for or against, and new needs that showed up.
   - **Questions:** ones this answered.

   Make only the changes the user agrees to.

8. **Write** the entry at the top of `.jeff/LEARNINGS.md`, in the layout its comment describes. Then suggest one next step: usually `/jeff:map releases` for the next slice, or `/jeff:research` if you found you don't know why.

## Output
- Adds an entry to `.jeff/LEARNINGS.md` and a decision record. With the user's agreement, updates the story map, hypotheses, opportunities and questions. Never rewrites an earlier entry.

## More
- Reading results honestly: `references/reading-results.md`
- Common failures and awkward cases: `references/edge-cases.md`
- Worked example: `examples/first-release.md`
