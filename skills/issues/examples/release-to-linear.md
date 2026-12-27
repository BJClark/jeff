# Example: R1 into Linear

**User says:** "/jeff:issues map --linear"

**Context:** R1, "Invited friends go into the week with a plan", has 5 stories; S1, S3, S4 and S13 are its walking skeleton (the map in `../../map/examples/finished-map.md`). `config.yaml` has no team. Linear is connected.

**Claude's turn 1:** Shows the five drafts, skeleton first, and nothing is created.

> "R1 rests on A1, that new users mostly arrive through a friend's shared plan. You rated it 2 out of 5 and it hasn't been tested. Worth knowing before these land on anyone's board.
>
> Create these, or adjust first? If you want them, which team: Mobile (MOB) or Web (WEB)?"

**User:** "Web. Create them."

**Claude's turn 2:** Checks the team's projects, labels and open issues, then confirms once.

> "This will go into the **Acme** workspace, team **Web**:
> - **New project:** R1: Invited friends go into the week with a plan. Its description has who it's for, the outcome, the measure and what we'll learn.
> - **New milestone:** Walking skeleton
> - **New label:** `jeff`
> - **4 issues:** Invited friend can see a shared plan without an account, can copy the whole plan into their week, and can get one combined shopping list (all skeleton), and can say what they can't eat
>
> I'd skip 'Invited friend can sign up with email': WEB-88 already covers it and is open. I'd add WEB-88 to the project and milestone instead. Go ahead?"

**User:** "Yes, and save the team."

**Claude's turn 3:** Creates the project, the milestone and the issues in that order, then sets "blocked by" where one story needs another. Writes `tracker: linear` and `team: WEB` to `config.yaml`, and the batch record.

> "Created WEB-101 to WEB-104 in the R1 project, and added WEB-88 to it. WEB-102 is blocked by WEB-88.
>
> Shall I add the links to the stories on the map, with WEB-88 on the one I skipped?"

**What to notice:** The user sees everything that will become visible to the team, the project and label included, before saying yes. The release's outcome travels with the work, because it's the project's description.
