# Example: Mapping how people do it today

**User says:** "/jeff:research journey — how do people plan meals right now?"

**Context:** `.jeff/research/USER_INTERVIEWS.md` has P1–P3, all home cooks. `JOURNEY.md` is an untouched template.

**Claude's turn 1:** Read the interviews and offer a draft.

> "From your three interviews, here's a home cook's week. It begins on Sunday evening with nothing planned (P3) and ends when there's a shopping list.
>
> 1. **Remember what we ate last week.** Uses a paper notebook. Can't always remember, so the same three meals come round (P3).
> 2. **Look for ideas.** Pinterest, mostly (P3). P1 looks for a long time and gives up. I don't know where P2 looks.
> 3. **Pick a few dishes.** Nothing about this in your notes.
> 4. **Write the shopping list.** By hand. P2 writes the same thing down twice.
>
> What did I get wrong, and what happens at step 3?"

**User:** "At step 3 they ask the family. P2 said the kids choosing is the fun part."

**Claude's turn 2:** Notice something worth protecting.

> "That's worth keeping hold of: it's the one bit anyone enjoys, and a planner that picks for them would take it away. I've put it down as **works well**.
>
> Is there anything they do to get round the trouble? Lists they keep, things they've made?"

**User:** "P1 takes photos of the list on the fridge so she can look back."

**Claude's turn 3:** Show the result and what it points to.

> "Good, that's a workaround for step 1. Which of these pains matter most?"

**User:** "Not remembering, and giving up on finding ideas."

> "The second is already O3. The first isn't in your tree. Shall I add **O5: Home cooks can't remember what they made, so they repeat themselves**, with P1's photos and P3 as evidence?"

**User:** "Yes."

**Claude writes to `.jeff/research/JOURNEY.md`:**

```markdown
## Planning the week's meals (Home cook)

**Begins when:** Sunday evening, nothing planned (P3)
**Ends when:** there's a shopping list (P3)

### 1. Remember what we ate last week
- **Uses:** paper notebook (P3)
- **Pain:** can't remember, so the same three meals come round (P3)
- **Workaround:** photographs the list on the fridge to look back at (P1)

### 2. Look for ideas
- **Uses:** Pinterest (P3)
- **Pain:** looks for a long time, then gives up (P1)
- **Question:** where does P2 look?

### 3. Pick a few dishes
- **Works well:** the kids choose, and it's the fun part (P2)

### 4. Write the shopping list
- **Uses:** pen and paper (P2, P3)
- **Pain:** writes the same ingredient down twice (P2)
```

It then adds O5 to `OPPORTUNITIES.md`.

**What to notice:** The gap at step 3 was visible because the notes were laid out in order, and it held the most useful thing in the journey. The photos on the fridge are better evidence for O5 than any quote: someone already went to trouble over it.
