# Example: What is this release resting on?

**User says:** "We're about to start building R1. What could sink it?"

**Context:** `.jeff/STORY_MAP.md` has R1, "Invited friends go into the week with a plan". `.jeff/HYPOTHESES.md` has one assumption, A1 (new users mostly arrive through a friend's shared plan; confidence 2, cost H).

**Claude's turn 1:** Collect what's written down, add what isn't, then ask for the five numbers.

> "R1 rests on A1, which you gave a 2. I can see two more that nobody has written down:
>
> - People will sign up just to copy a plan. *(mine)*
> - A week of someone else's meals suits another household. *(mine)*
>
> For invited friends and R1 as it stands, how sure are you, 1 to 5, of each: we understand the **need**, they'll **try** it, they'll manage to **use** it, we can **build** it, and they'll **stay**?"

**User:** "Need 4, try 2, use 4, build 5, stay 3."

**Claude's turn 2:** Ask about the low ones only.

> "What's behind the 2 for try?"

**User:** "I've never signed up for something from a link a friend sent me."

> "And the 3 for stay?"

**User:** "No idea, really. We'll find out."

**Claude's turn 3:** Rank and recommend.

> "| ID | We're assuming that | Confidence | Cost if wrong |
> |---|---|---|---|
> | A2 | Invited friends will sign up to copy a plan | 2 | H |
> | A1 | New users mostly arrive through a shared plan | 2 | H |
> | A3 | One household's plan suits another | 3 | M |
> | A4 | People who finish one week come back for the next | 3 | M |
>
> I'd test **A2** now. If friends won't sign up, nothing after the first screen matters, and it's quick to check. The same test tells us something about A1. A3 and A4 can wait: R1 itself will answer them, and being wrong costs a change of plan, not the release.
>
> The fastest check I can think of: five beta cooks text their plan to three friends each, as a link to a plain page with a 'Copy this plan' button that asks for an email. About a day to set up. Sound right?"

**User:** "Yes."

**Claude's turn 4:** Settle the decision before the test.

> "Fifteen people will see it. How many need to leave an email for you to go ahead?"

**User:** "Four. If it's one or none, sharing isn't our way in."

> "And two or three?"

**User:** "Then we talk to them before building."

**Claude writes to `.jeff/HYPOTHESES.md`:** rows A2–A4 in the table, with A2 marked `Testing (H1)`, and:

```markdown
### H1: Friends will sign up to copy a plan

- **Tests:** A2
- **Statement:** We believe that a shared plan with a 'Copy this plan' button will result in sign-ups for friends of beta cooks, which we'll measure by emails left with a threshold of 4 out of 15.
- **Metric:** emails left, out of people who opened the link. Read from the page's form log.
- **Threshold:** yes at 4 or more, no at 1 or fewer
- **Risk:** H
- **Method:** Fake door
- **Experiment plan:**
  - **Setup:** one plain page per beta cook showing their plan, with the button and an email box. After the email: "We're building this. We'll write when it's ready."
  - **Run conditions:** 5 cooks, 3 friends each. Stop after 7 days or 15 opens.
  - **Measurement:** count opens and emails from the log at the end.
- **If yes / if no:** Yes: build R1 as sliced. No: stop, and look at other ways in before building. In between: call the ones who opened it and didn't sign up.
- **Status:** Untested
```

**What to notice:** Two of the four assumptions were ones nobody had said out loud. Claude recommended testing one, not four, and gave a reason for leaving the rest. And the number that would stop the release was agreed while nobody yet had a result to defend.
