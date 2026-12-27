# Example: Comparing solutions and choosing one

**User says:** "Shopping lists have duplicates and people hate it. What should we do?"

**Context:** `.jeff/OPPORTUNITIES.md` has no opportunity for this. `.jeff/research/INSIGHTS.md` has I2 (people expect ingredients to be combined; P2, P3, P4).

**Claude's turn 1:** Write the need, with its evidence, then ask for the user's ideas first.

> "That's well supported: three people raised it unprompted (I2), and P4 came home with 3 lbs of tomatoes. As a need:
>
> **O4: Home cooks buy too much because the list repeats ingredients.** Evidence: I2. Impact: M. On the map: Get the shopping › See what I need.
>
> What ideas do you have already?"

**User:** "Merge them automatically. That's it, really."

**Claude's turn 2:** Add more, labelled, one of them not software.

> "That's **A**. Two more from me, before we judge any:
>
> - **B: Group the list by ingredient, without adding up.** All the tomato lines sit together, and the cook does the sum.
> - **C: Not software.** Our recipes are written by two people. They could use the same names and units, 'tomatoes, 400 g', so repeats are obvious.
>
> Any others?"

**User:** "No, that's good. Didn't think of C."

**Claude's turn 3:** Side by side.

> "| | A: Merge | B: Group | C: Same units |
> |---|---|---|---|
> | Takes away the pain? | Yes | Mostly | Partly |
> | Who's left out? | Anyone adding their own recipes | No one | Anyone adding their own recipes |
> | Size | L | S | S |
> | Riskiest assumption | We can match '2 tomatoes' with '400 g chopped' | Seeing them together is enough | Two writers will keep to it |
>
> A only works well if C is done first, and B may be all people need. I'd do **B now, and C alongside it**, then see whether anyone still complains before paying for A."

**User:** "Do that."

**Claude writes to `.jeff/OPPORTUNITIES.md`:** O4 with all three solutions and the table. O4-B and O4-C are marked `Chosen`; O4-A is `Parked: large, and B may be enough. Look again after R2.` It adds an assumption, "Seeing repeats together is enough", confidence 3, cost M, to `.jeff/HYPOTHESES.md`, and a decision record for the choice.

> "Recorded. B is a new story under **See what I need**. Shall I hand over to `/jeff:map` to place it?"

**What to notice:** The user had one idea and it was the most expensive. The non-software option showed that the cause was in how recipes are written, which the obvious solution depended on anyway. And the parked idea kept its reason, so nobody has to work it out again after R2.
