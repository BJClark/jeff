# jeff:issues — Anti-Patterns & Edge Cases

## Creating issues from templates (empty artifacts)

**Detection.** Story map or OST is mostly HTML comments and template-scaffold placeholders.

**Why it's bad.** The tracker fills up with `<!-- Activity 1 -->` as issue titles. Nobody benefits.

**Redirect.** Skip anything inside `<!-- -->`, `_not yet_`, and empty table cells. If there's nothing else, tell the user to populate the artifact first.

## Silently creating without dry-run

**Detection.** User runs `/jeff:issues --create` without ever seeing the drafts.

**Why it's bad.** Once created, issues are visible to the team, notify watchers, and are hard to retract. Mistakes cost real trust.

**Redirect.** Always preview first unless the user explicitly opts out. On a fresh run, default to `--dry-run`. If the user passes `--create`, still show the titles-and-labels summary and confirm before firing.

## Duplicate title check skipped

**Detection.** Skill creates an issue without first searching the tracker for it.

**Why it's bad.** Users re-running `/jeff:issues` after story-map edits create duplicates of issues they already filed.

**Redirect.** Always dupe-check per issue before creation. Only skip if the user explicitly opts out.

## Creating labels that already exist

**Detection.** Skill runs `gh label create jeff` unconditionally, producing "already exists" errors.

**Why it's bad.** Noisy output; obscures real errors.

**Redirect.** Check `gh label list` first, create only missing labels. Or swallow "already exists" errors silently with rc-check.

## Batch too large

**Detection.** >15 issues in a single batch.

**Why it's bad.** Floods the team, dilutes prioritisation, makes triage painful. Also makes any mistake painful to reverse.

**Redirect.** Warn the user. Offer: "Want to file just the walking skeleton (4) and come back for the rest of R1 later?" Let them override if they insist.

## Release labels not matching the map

**Detection.** A story tagged `· R2` gets the `release-1` label, or a skeleton story is missing `walking-skeleton`.

**Why it's bad.** The team filters by label and gets the wrong scope.

**Redirect.** The release always follows the map. If the user wants something different, change the map first.

## Issue body bloated with research

**Detection.** Body is >10k chars, most of it quoted interview transcripts.

**Why it's bad.** It renders, but nobody reads it. The signal-to-noise ratio drops; contributors skim and miss the acceptance criteria.

**Redirect.** Link to `INSIGHTS.md` or `USER_INTERVIEWS.md` in Notes instead of inlining full quotes. Keep the body focused: Summary, Context, Acceptance Criteria, short Notes.

## Stale draft batch record

**Detection.** `.jeff/issues/batch-YYYY-MM-DD.md` exists with stale URLs (issues have since been closed, merged, or renamed).

**Why it's bad.** Team members read the file assuming it's current.

**Redirect.** On each new batch, write a new dated file — don't overwrite. Over time the directory shows the creation history. If the user wants a consolidated view, they can generate one manually; don't auto-maintain.

## Wrong Linear workspace or team

**Detection.** More than one Linear connection, or a team that doesn't obviously match the project.

**Why it's bad.** Issues, a project and labels land in front of the wrong people, possibly another company.

**Redirect.** Name the workspace and team in the confirmation, and wait for a yes. If `config.yaml` names a team that isn't in the workspace, stop and ask.

## Changing tracker halfway

**Detection.** Stories have **Issue** lines for one tracker and the user now asks for the other.

**Why it's bad.** The same story ends up in two places, and only one gets updated.

**Redirect.** Say how many are already filed and where. Ask whether to file only the rest, or move everything over. Moving means new issues and new **Issue** lines; the user closes the old ones.

## Running `--create` in the wrong repo

**Detection.** `gh repo view` shows a repo unrelated to the user's project, or `gh` is configured for a personal repo when the work is a work repo.

**Why it's bad.** Issues end up in the wrong place. Hard to move.

**Redirect.** Before creating, print the target: "Creating issues in `owner/name`. Confirm?" If they say wrong, ask for `--repo owner/name`.

## Filing the whole map

**Detection.** The user asks for issues for every release, or for `· Later` stories.

**Why it's bad.** R1 will change what R2 should be. Issues for later releases go stale, and closing them feels like dropping work.

**Redirect.** "I'd file R1 now. The rest is safe on the map until R1 has taught you something."
