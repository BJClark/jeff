# jeff:map — Anti-Patterns & Edge Cases

Each section names a failure mode, how to detect it, and what to redirect to.

## Mapping before framing

**Detection.** The user wants to list activities but can't say who has the problem or what changes for them.

**Why it's bad.** Nothing on the map can be ruled out, so it grows until it's useless.

**Redirect.** Ten minutes on the frame. Guesses are fine, written as assumptions.

## Solution-shaped steps

**Detection.** A step starts with a verb that belongs to the team ("Build", "Add", "Implement") or names a component ("the dashboard", "the admin panel").

**Why it's bad.** It settles the design before the need is understood, and can't be compared with anything.

**Redirect.** "What is the person trying to do when they meet this?" Write that as the step and the idea as a story under it.

## Team output on the backbone

**Detection.** An activity names a deliverable ("Launch the mobile app", "Migrate to v2").

**Redirect.** "What does that *let someone do* that they can't do today?" Write that.

## Vague verbs

**Detection.** "Manage recipes", "Handle payments", "Use the planner".

**Why it's bad.** They hide several different things people do, so the stories under them don't line up.

**Redirect.** "Talk me through the last time someone did that." Use the verbs they say.

## Users split by job title or age

**Detection.** Five user types who'd all need the same product.

**Redirect.** "What would we build differently for this one?" If nothing, merge them.

## Everyone on the team is the user

**Detection.** Every "how do we know?" is answered with "I'd want that".

**Why it's bad.** The team's needs are real evidence about the team, and nobody else.

**Redirect.** Name one person outside the team with this problem. If they can't, that's the first assumption to test.

## The flowchart

**Detection.** Steps such as "If logged in…", or the same activity twice for different cases.

**Redirect.** Tell the usual story across the top. Put each "if" as a story under the step where it happens.

## One idea per step

**Detection.** Every step has exactly one story.

**Why it's bad.** One option is a commitment nobody noticed themselves making.

**Redirect.** "What's a simpler way to help here? What would be better?"

## Only sunny days

**Detection.** No **Goes wrong** line anywhere.

**Redirect.** Pick the two or three steps where failure would hurt most. "What happens when this fails? How do they get back on track?"

## Release chosen by priority, not by goal

**Detection.** R1 is the ten most important stories, and no one can say who could use it on its own.

**Redirect.** Write **For** and **Outcome** first, then test each story against them.

## Release that's one activity deep

**Detection.** All of R1 sits under one activity.

**Redirect.** "What do they do next, after this?" Thin that column and cover the others. Exception: a feature map in an existing product, where the rest of the story is already built.

## "Walking skeleton" used to mean the MVP

**Detection.** The user says "the skeleton is what we'll launch".

**Redirect.** Don't argue about words. "Let's say who launch is for and what they get; that's R1. Then we pick what to build first inside it." If the two turn out the same, fine.

## Too much detail too soon

**Detection.** Stories in the third release have notes and edge cases while R1 has no measure.

**Redirect.** Leave later releases as headlines.

## A map nobody checked

**Detection.** The user says yes to everything you suggest.

**Why it's bad.** The value of a map is the shared understanding that comes from arguing about it.

**Redirect.** Point at the two guesses you trust least and ask about those by name.
