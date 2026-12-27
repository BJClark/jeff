# Working rules

Every jeff skill that talks something through with the user works this way. Each `SKILL.md` carries the short version; this is the reasoning and the detail.

## 1. Start from what's there

A blank page is the slowest place to start. Before asking anything, read the `.jeff/` files the skill lists and anything the user pasted or pointed at. Then:

1. Say what you found and what's missing, in a line or two.
2. Offer a first version built from it.
3. Let the user keep, change or throw away each part.
4. Then ask for whatever is still missing, one thing per question.

Mark what you made up. "From your interviews" and "my guess" are different claims, and the user can only correct a guess they can see. If most of an artifact turns out to be your guesses, say so once, plainly: a map nobody on the team thought about won't help them.

If the user would rather talk it through from scratch, do that instead. If they're in a hurry, draft the whole stage in one go and let them correct it.

## 2. Save only what the user confirmed

Show the change, get a yes, then write. A stage with twelve items doesn't need twelve approvals: show the batch, take corrections, write once.

General approval ("mostly right", "looks good") covers what the user could see and judge. It doesn't turn your guesses into facts. Ask about the ones that matter; save the rest marked `(guess)`, and take the mark off when the user confirms them.

When nobody can answer (an unattended run), write what you were given, mark your own additions as assumptions, and list them at the end.

## 3. Facts have sources, everything else is an assumption

When a claim about people, what they want, what they do, or what the technology can do would change a decision, ask: **"How do we know?"**

- **There's evidence** (an interview, usage data, something someone watched happen): it's a fact. Write the source beside it.
- **There isn't:** it's an assumption. Add a row to the assumptions table in `.jeff/HYPOTHESES.md` with:
  - **Confidence**, 1 to 5. 1 is a guess, 5 is "I'd bet my own money".
  - **Cost if wrong**, H / M / L.

  Both are the user's to give. If you fill one in, show it and mark it, as in `2 (guess)`.

A document that says so is a claim, not evidence. "The PRD says users want this" still needs a "how do we know?"

This is a question, not a gate. Ask it once, record the answer and keep moving. Challenge the claims the plan stands on; let the trivial ones go.

An assumption turns into a **risk** when the idea fails if it's wrong. Those are the ones `/jeff:hypothesis` tests first.

## 4. Park questions, don't drop them

When the user can't or doesn't want to answer now, add a row to `.jeff/QUESTIONS.md`: the question, what it's about, and **when it matters** (for example "before slicing R1"). Then move on.

When a skill starts, it checks for open questions that matter at this point and brings back at most three. When one is answered, fill in the answer and mark it `Answered`; when it stops mattering, mark it `Dropped` with a reason. Never delete the row.

## 5. Good enough for now

Each stage ends with a short check: "Is this good enough to go on with?" The files are meant to be revisited. Going round again after learning something beats perfecting the first pass.

## 6. Show knock-on changes

A new answer often makes something earlier wrong: an interview contradicts an opportunity, a release cut drops a user the frame promised. When that happens:

1. Name the file and entry affected.
2. Show before → after.
3. Ask, then change it.

Never edit another skill's file silently. If the change reverses a recorded decision, write a new decision record that supersedes the old one (see `../../init/references/ontology-format.md`).

## IDs

IDs are never reused, even after something is dropped.

| ID | What | Lives in |
|---|---|---|
| `S#` | Story | `STORY_MAP.md` |
| `R#` | Release | `STORY_MAP.md` |
| `O#` | Opportunity | `OPPORTUNITIES.md` |
| `A#` | Assumption | `HYPOTHESES.md` |
| `H#` | Hypothesis | `HYPOTHESES.md` |
| `T#` | Task | `TASKS.md` |
| `Q#` | Parked question | `QUESTIONS.md` |
| `P#` | Research participant | `research/USER_INTERVIEWS.md` |
| `I#` | Insight | `research/INSIGHTS.md` |
| `L#` | Learning from a release | `LEARNINGS.md` |
