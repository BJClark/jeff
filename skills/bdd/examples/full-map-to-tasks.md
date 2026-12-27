# Example: Full story-map-to-tasks generation

**User says:** "Let's turn the story map into tasks."

**Context:** `.jeff/STORY_MAP.md` has six activities and nine stories tagged `· R1`; R1's walking skeleton line lists six of them, one per activity. R1's measure is "new users with a shopping list in their first week", read from Amplitude, and the event for it already exists. `.jeff/OPPORTUNITIES.md` exists with opportunities O1–O3. `.jeff/TASKS.md` is template-only.

**Claude's turn 1:** Read everything, summarise what will be generated.

> "Read your story map, opportunities, and empty tasks file. Planning to generate:
>
> - **6 tasks for R1's walking skeleton** — one per activity, to build first.
> - **3 more for R1** — title search, dietary filter, recipe sharing under 'Discover recipes'.
> - **Nothing for later releases** — R1 may change what they should be.
> - **No measuring task** — the event R1's measure needs is already there.
>
> Opportunity enrichment: **O1** links to one skeleton task (preference onboarding), **O3** links to the other three.
>
> Want me to draft them?"

**User:** "Yes."

**Claude's turn 2:** Draft tasks (first two shown here; full list would continue through T9).

```markdown
### T1: New user can sign up with email and password
**Source:** STORY_MAP.md > Sign in > Set up an account > S1
**Release:** R1 (skeleton)

**Description:**
A new user arriving via share link can create an account with their email address and a password, and is taken into the onboarding flow.

**Acceptance Criteria:**
- [ ] The signup form shows fields for email and password and a 'Create account' button.
- [ ] When the user submits with a valid email and a password of 8+ characters, an account is created and they're signed in.
- [ ] On successful signup, the user is routed to the first onboarding screen.

Before R1 ships:
- [ ] If either field is empty on submit, the system shows an inline error next to the empty field and does not create an account.
- [ ] If the email is already registered, the system shows "Account exists — sign in instead" with a link to the sign-in flow.

**Notes:**
- Part of the walking skeleton — build the first three criteria first. The last two come from the story's "Goes wrong" lines.
- Social login is Later. So is email verification.

### T2: New user can answer one dietary-preference question
**Source:** STORY_MAP.md > Set preferences > Say what I don't eat > S2
**Release:** R1 (skeleton)

**Description:**
During onboarding, the user is asked a single dietary-restriction question. They can answer or skip. The answer (if any) is persisted to their profile and feeds recipe filtering.

**Acceptance Criteria:**
- [ ] After signup, the user sees a screen with one question ("Do you follow a specific diet?") and four options (None, Vegetarian, Vegan, Gluten-free).
- [ ] When the user selects an option and taps 'Continue', the selection is saved to their profile.
- [ ] When the user taps 'Skip', no preference is saved and they proceed to the next screen.
- [ ] The saved preference is readable from the profile API in subsequent sessions.

**Notes:**
- Linked to Opportunity O1 ("Users drop off the preference wizard"), Solution A (shorten to minimal).
- R1 deliberately leaves out the full 5-step wizard.
- Depends on T1 (signup must complete first).
```

**(Tasks T3–T9 continue similarly.)**

**Claude's turn 3:** Present summary.

> "Drafted 9 tasks for R1 — 6 of them the skeleton. Four link to opportunities. Want to adjust any criteria before I write to `TASKS.md`?"

**User:** "T5 acceptance criteria — the heart button task. 'Persists across app restarts' should be split from the save criteria."

**Claude's turn 4:** Split the criterion and ask about anything else.

> "Updated T5 — persistence is now its own criterion ('The saved recipe is retained after quitting and reopening the app'). Anything else?"

**User:** "No, write them."

**Claude writes to `.jeff/TASKS.md`** — full overview table at top, nine task sections, all `Pending`.

**What to notice:** Three moves. First, Claude previewed the generation (which release, how many, opportunity links) before drafting — gave the user a chance to reshape scope cheaply. Second, draft tasks were presented *before* writing, so adjustments happened against drafts, not committed content. Third, the user's adjustment request ("split the persistence criterion") was taken at face value and applied precisely — no re-opening the broader task structure.
