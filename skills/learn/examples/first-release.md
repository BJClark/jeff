# Example: Looking back at a first release

**User says:** "R1 has been out for three weeks. What now?"

**Context:** `.jeff/STORY_MAP.md` has R1, "Invited friends go into the week with a plan". It hoped for 25% of people who open a shared plan having their own shopping list within three days. It rested on A1 (new users mostly arrive through a shared plan) and A3 (one household's plan suits another).

**Claude's turn 1:** Say what was promised, then ask the first question.

> "R1 was for friends of your beta cooks. The hope: one in four people who open a shared plan have their own shopping list within three days. It was meant to teach you whether a shared plan is enough to get someone started.
>
> When did it ship, and did anyone use it?"

**User:** "December 5. 61 people opened a plan. 22 signed up."

**Claude's turn 2:** The measure, as it was written.

> "And how many of the 61 had a shopping list within three days?"

**User:** "11."

> "So 11 of 61, about 18%, against a hoped-for 25%. Where did you read that?"

**User:** "The database. But 40 of the 61 came from one cook, Priya. She posted it in a parents' group."

**Claude's turn 3:** Follow the surprise.

> "That's interesting on its own: a group, not a friend. How did Priya's 40 do, compared with the other 21?"

**User:** "Of the 11 lists, 9 were from the other 21."

> "Then it's two results. Sent by a friend: 9 of 21. Posted to a group: 2 of 40. The goal was about friends. Has anyone talked to any of them?"

**User:** "Two. Both copied the plan and then changed nearly all of it. One said, 'I just wanted somewhere to start.'"

**Claude's turn 4:** Draft what it means, including what isn't settled.

> "Here's what I think you know now:
>
> - **L1**: A plan sent by a friend gets people started (9 of 21); one posted to a group mostly doesn't (2 of 40). One group, one cook, so hold this loosely.
> - **L2**: People use a copied plan as a starting point and change most of it. Two conversations; the database can tell you how many swapped more than half.
>
> **A1** is still open: people came through sharing, but nobody could come any other way. **A3** looks false. One household's plan doesn't suit another, and it doesn't seem to matter.
>
> Agree?"

**User:** "Yes. And swapping is really clunky right now."

**Claude's turn 5:** Recommend, then show every change at once.

> "For the people it was for, it beat the target: 9 of 21 against one in four. I'd **go on**, and aim R2 at changing a copied plan, since that's what they came to do.
>
> Changes I'd make:
>
> | File | Before | After |
> |---|---|---|
> | Map, R1 | Status: Building | Status: Shipped 2026-12-05 |
> | Map, S10 Swap a dish on a day | · R1 | stays; new story S18 'Swap a dish for one like it' · R2, Why: L2 |
> | Map, R2 | 'Search and filters' | 'Friends make a copied plan their own' (goal only; slice it next) |
> | Hypotheses, A3 | Open | False (L2) |
> | Questions | | Q4: Why did people from the group stop? Matters before anyone promotes group sharing |
>
> All of them?"

**User:** "Yes."

**Claude writes to `.jeff/LEARNINGS.md`:**

```markdown
## R1: Invited friends go into the week with a plan (shipped 2026-12-05, looked at 2026-12-26)

**Did anyone use it?** 61 people opened a shared plan and 22 signed up. 40 of the 61 came from one post in a parents' group.

| Measure | Hoped for | Got | Source |
|---------|-----------|-----|--------|
| Own shopping list within 3 days of opening a plan | 25% | 11 of 61 (sent by a friend: 9 of 21; posted to a group: 2 of 40) | app database |

**How it went for them:** Invited friends copy the plan, then change nearly all of it. "I just wanted somewhere to start." (two conversations)
**Surprises:** a cook posted their plan to a group.

- **L1** A plan sent by a friend gets people started; one posted to a group mostly doesn't. Source: app database, one group. Changes: Q4
- **L2** People use a copied plan as a starting point. Source: two conversations. Changes: S18, R2, A3

**Assumptions settled:** A3 was wrong. A1 is still open.
**Decision:** 2026-12-26-after-r1
```

> "Done. Next is `/jeff:map releases` to slice R2 around its new goal."

**What to notice:** The headline number said the release missed. Asking who the 61 people were turned it into a hit for the people it was built for and a separate question about groups. Claude kept to the measure as written, reported both parts, and said how thin the evidence was. R2 changed because of what people did, not because it was next in the queue.
