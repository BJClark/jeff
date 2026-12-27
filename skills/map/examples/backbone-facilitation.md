# Example: Framing the problem and building the backbone

**User says:** "Let's start mapping this product. It's a meal planner."

**Context:** `.jeff/STORY_MAP.md` is an untouched template. `.jeff/research/USER_INTERVIEWS.md` has three interviews (P1–P3).

**Claude's turn 1:** Read everything first, then offer a frame instead of asking for one.

> "I've read your three interviews. Here's a first go at the frame. The parts marked *guess* are mine:
>
> - **Problem:** Home cooks fall back on the same few meals because choosing is tiring (P1, P3).
> - **For:** People who cook for a household most nights (P1, P2, P3).
> - **They get:** They go into the week knowing what they'll cook. *Guess.*
> - **We get:** They're still here after a month. *Guess.*
>
> What's wrong with it?"

**User:** "'They get' is right. For us, it's that they invite others. That's how people find us."

**Claude's turn 2:** Pick the claim the plan rests on and ask how they know.

> "Changed. That one matters a lot: how do we know people find you through invites?"

**User:** "We don't, really. Two beta users did."

> "Then I'll note it as an assumption, **A1**: 'New users mostly arrive through a friend's shared plan.' How confident are you, 1 to 5, and how bad is it if it's wrong?"

**User:** "2. And pretty bad."

**Claude's turn 3:** Users, then the ends of the story.

> "Logged as A1, confidence 2, cost H. We'll come back to it when we slice the first release.
>
> Is someone who's been *invited* different enough from the cook who does the inviting that you'd build something different for them?"

**User:** "Yes. They land on a plan that isn't theirs, with no account."

> "Two users then: **Home cook** and **Invited friend**. Let's map the invited friend first, since A1 says that's how it starts. The story begins when they tap a shared link. Where does it end?"

**User:** "When they have a shopping list for the week."

**Claude's turn 4:** Draft the backbone and read it back aloud.

> "Here's the backbone, activities with their steps:
>
> - **Look at a friend's plan**: open the link, see what they're cooking
> - **Start my own**: sign up, say what I don't eat
> - **Choose dishes**: look through what's on offer, look closer at one, keep it
> - **Plan the week**: put dishes on days, change my mind
> - **Get the shopping**: see what I need, cross off what I have
>
> As a story: Sam taps a link in Messages, sees what Priya is cooking, and wants the same. Sam signs up, says no nuts, looks through some dishes and keeps four. They land on days, one gets swapped, and Sam has a shopping list on Sunday night.
>
> Anything missing?"

**User:** "Sam would just copy Priya's plan. They wouldn't start from scratch."

> "Good, that changes the middle. **Start my own** gets a step, 'copy the plan I was sent', and choosing dishes becomes something Sam does to *change* it. Good enough to go on?"

**User:** "Yes."

**Claude writes** the frame, both users and the backbone to `.jeff/STORY_MAP.md`; A1 to `.jeff/HYPOTHESES.md`; and seven `proposed` terms (two personas, five activities) to `.jeff/glossary/discovery.yml`.

**What to notice:** Claude arrived with a draft and said which parts were guesses, so the user spent their effort correcting instead of composing. Only one claim got challenged, the one everything else rests on. And reading the map back as Sam's story is what exposed the missing step; the list of headings had looked fine.
