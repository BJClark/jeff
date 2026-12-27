# Example: Slicing the first release and choosing its walking skeleton

**User says:** "/jeff:map releases — we need to decide on the MVP."

**Context:** The meal-planner map has five activities and sixteen stories, none placed in a release yet. `.jeff/HYPOTHESES.md` has **A1** ("New users mostly arrive through a friend's shared plan", confidence 2, cost H).

**Claude's turn 1:** Ask what they mean before cutting anything.

> "When you say MVP, is this something to learn from, or something to sell?"

**User:** "Learn from. We don't know if sharing works."

**Claude's turn 2:** Goal first.

> "Then R1 should answer that. A proposal:
>
> - **For:** friends invited by our 20 beta cooks. Not yet: people who find us on their own.
> - **Outcome:** they go into the week with a plan and a shopping list.
> - **Measure:** of the people who open a shared plan, how many have their own shopping list within three days. Up from nothing.
> - **We'll learn:** whether a shared plan is enough to get someone started (A1).
>
> Right goal?"

**User:** "Yes. I'd be happy with one in four."

**Claude's turn 3:** Test every story against the goal, as a batch.

> "For each story I asked: could an invited friend still end up with a shopping list without it?
>
> **Needed (R1):** open a shared plan without an account (S1), sign up with email (S3), copy the plan (S4), scroll a list of dishes (S6), keep a dish (S8), swap a dish on a day (S10), combined ingredient list (S13), share my own plan (S16).
>
> **Not needed (Later):** diet questions (S5), search (S7), filters (S9), copy last week (S11), merge duplicate ingredients (S14), and the rest.
>
> I'm least sure about S5 and S14."

**User:** "Nuts are a safety thing. We can't skip S5."

**Claude's turn 4:** Split it.

> "Then let's split it. **S5** becomes 'Say what I can't eat, and see a warning on dishes that contain it', in R1. **S17**, 'Only see dishes that fit my diet', is better than S5 and goes to Later.
>
> And S14? Three people in your interviews complained about duplicate ingredients (I2)."

**User:** "Leave it out. They'll still have a list."

**Claude's turn 5:** The walking skeleton, inside R1.

> "Nine stories in R1. To build first, so something runs from end to end: **S1 → S3 → S4 → S13**. A friend opens a plan, signs up, copies it and gets a list. You couldn't give that to anyone yet, but you could try it yourselves in the first week.
>
> After that, S5, because it's the one that could hurt someone if it's wrong. Then the rest.
>
> One worry: R1 rests on A1, and you gave that a 2. You could test it this week by hand: have five beta cooks text their plan to a friend as a plain document, and see who asks for more. Want to set that up in `/jeff:hypothesis` before you build?"

**User:** "Yes, do that next. Lock this in."

**Claude writes to `.jeff/STORY_MAP.md`:**

```markdown
### R1: Invited friends go into the week with a plan
- **Status:** Planned
- **For:** friends invited by our 20 beta cooks. Not yet: people who find us on their own.
- **Outcome:** they go into the week with a plan and a shopping list.
- **Measure:** people with their own shopping list within 3 days of opening a shared plan. Up, to 25%. Read from the app database.
- **We'll learn:** whether a shared plan is enough to get someone started (A1).
- **Walking skeleton (build first):** S1, S3, S4, S13
- **Decision:** 2026-04-16-r1-scope
```

It adds `· R1` or `· Later` to each story, and writes `.jeff/decisions/2026-04-16-r1-scope.md` with the goal, the choice to leave S14 out, and why.

**What to notice:** "MVP" turned out to mean "find out if sharing works", which decided nearly everything else. Stories were tested against the goal, not against each other, so nobody had to rank sixteen things. A story that was half needed got split. And the skeleton came last: it's how R1 gets built, not what R1 is.
