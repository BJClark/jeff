# Example: What a map looks like

The meal-planner map after framing, mapping and slicing, shortened to three activities. Use it to check layout; the template's comments give the rules.

```markdown
# Story Map: Meal Planner

## Frame

- **Problem:** Home cooks fall back on the same few meals because choosing is tiring (P1, P3).
- **For:** People who cook for a household most nights, and the friends they share plans with.
- **They get (outcome):** They go into the week knowing what they'll cook.
- **We get (impact):** They invite others, who stay (A1).
- **The story begins when:** a friend taps a shared plan.
- **The story ends when:** they have a shopping list for the week.

## Users

### Invited friend
- **What sets them apart:** arrives on someone else's plan, with no account and no reason to trust us yet.
- **Based on:** two beta users; otherwise A1

### Home cook
- **What sets them apart:** already plans here; wants less repetition and less effort each week.
- **Based on:** P1, P2, P3

## Map

### Look at a friend's plan
**Who:** Invited friend

#### Open the link
- **S1** See the shared plan without an account · R1
  - **Goes wrong:** the plan was deleted → say so, and show a sample plan instead

#### See what they're cooking
- **S2** Look inside each dish before signing up · Later

### Start my own
**Who:** Invited friend

#### Sign up
- **S3** Sign up with email · R1
  - **Goes wrong:** already has an account → offer to sign in, and keep the plan they were looking at

#### Copy the plan I was sent
- **S4** Copy the whole plan into my week · R1
  - **Assumes:** A1

#### Say what I can't eat
- **S5** Say what I can't eat, and see a warning on dishes that contain it · R1
  - **Why:** nut allergies; a safety matter, not a preference
- **S17** Only see dishes that fit my diet · Later
  - **Better than:** S5

### Get the shopping
**Who:** Invited friend, Home cook

#### See what I need
- **S13** One combined list of ingredients · R1
- **S14** Merge duplicate ingredients · Later
  - **Better than:** S13
  - **Why:** three people brought it up (I2)

## Releases

### R1: Invited friends go into the week with a plan
- **Status:** Planned
- **For:** friends invited by our 20 beta cooks. Not yet: people who find us on their own.
- **Outcome:** they go into the week with a plan and a shopping list.
- **Measure:** people with their own shopping list within 3 days of opening a shared plan. Up, to 25%. Read from the app database.
- **We'll learn:** whether a shared plan is enough to get someone started (A1).
- **Walking skeleton (build first):** S1, S3, S4, S13
- **Decision:** 2026-04-16-r1-scope
```

**What to notice:** To see a release, look for its tag (`· R1`) down the map; each activity its users need should have one. A story says where it belongs in one place only, so moving it is a one-word edit.
