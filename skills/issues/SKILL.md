---
name: issues
description: Generate GitHub issues from the story map, Opportunity Solution Tree, or hypotheses via the gh CLI. Use when the user wants to push discovery artifacts into GitHub — a release's stories, opportunity solutions, or pending experiments — as draftable or directly-created issues. Triggers on 'create GitHub issues', 'turn the map into tickets', 'file issues for release 1', 'file issues for the walking skeleton', 'gh issue create', 'push to GitHub'. Supports --dry-run preview and --create.
argument-hint: "[source: map|opportunities|hypotheses|all] [--dry-run|--create]"
allowed-tools:
  - AskUserQuestion
  - Bash
  - Read
  - Write
  - Edit
---

## When to use
- User says "create GitHub issues" / "turn the map into tickets" / "file issues for release 1".
- User has discovery artifacts and is ready to hand work to engineering via GitHub.
- User wants to preview issue drafts before creating anything.

## Inputs
- Required: `.jeff/STORY_MAP.md` (scaffolded by `/jeff:init`, populated by `/jeff:map`).
- Optional: `.jeff/TASKS.md`, `.jeff/OPPORTUNITIES.md`, `.jeff/HYPOTHESES.md` — used if present, skipped silently if not.
- Optional `$ARGUMENTS`:
  - Source filter: `map`, `opportunities`, `hypotheses`, `all` (default: `all`).
  - Mode: `--dry-run` (default) or `--create`.

## Workflow

1. **Check project state.** Read `.jeff/STORY_MAP.md`. If `.jeff/` is missing, send the user to `/jeff:init`. Also read the optional files if they exist — silent skip if absent.

2. **Parse the artifacts.** Natural-language read. Ignore HTML comments and placeholders. Extract:
   - **STORY_MAP.md**: stories in the next release that hasn't shipped (tagged `· R1`), with their activity, step and user. Skip `· Later`, untagged stories, and stories that already have an **Issue** line. In the older table layout, `## Walking Skeleton (MVP)` stories are R1 (skeleton) and `### Release 1` stories are R1.
   - **TASKS.md**: if a story already has a task, use its description and acceptance criteria instead of writing new ones. Include tasks for measuring the release.
   - **OPPORTUNITIES.md**: each candidate solution under an opportunity. Include opportunity name, assumptions, experiment as context. Skip parked ones.
   - **HYPOTHESES.md**: each hypothesis marked `Untested`. Generate an experiment/validation issue. Skip validated/invalidated.

3. **Draft issue bodies.** One issue per extracted item, following the template in `references/issue-template.md`. An issue has to make sense to someone who has never opened `.jeff/`, so it carries **who** it's for, **where** in their journey it sits, the **release outcome** it serves, and any **open assumption** it rests on.

4. **Apply labels.**
   - All issues: `jeff`.
   - Stories: the release, as `release-1`, `release-2`, …
   - Walking-skeleton stories: add `walking-skeleton`.
   - Opportunity solutions: add `opportunity`.
   - Hypothesis experiments: add `experiment`.

5. **Present the dry-run.** Show each issue draft with a header block showing title, source, and labels, in build order: skeleton first. Ask: "Create these, or adjust first?" If the release rests on an untested assumption with low confidence and high cost, say so once here, before anything is created.

6. **Create (if `--create` or user confirms after dry-run).**
   - First verify `gh` is authenticated: `gh auth status`. If not, stop with instructions to run `gh auth login`.
   - Confirm the target repository and the exact list of titles.
   - Before creating each issue, check for duplicates: `gh issue list --search "TITLE" --state open`. Warn if close matches exist.
   - Create with `gh issue create --title "..." --body "..." --label "jeff" --label "..."`.
   - Report each URL. If one fails, continue the batch; report failures at the end.
   - If creating >10 issues, warn the user and suggest splitting (skeleton first, the rest of the release later).

7. **Write a record.**
   - Write a summary file under `.jeff/issues/` listing what was created with URLs. Commit it so the team knows which issues were auto-generated.
   - Offer to add the link to each story on the map as an indented line: `- **Issue:** #25`. That way the map shows what's been handed over, and a second run skips it. In an older table map, leave the tables alone; the batch record is enough.

## Output
- `--dry-run` (default): prints issue drafts to chat, nothing touches GitHub.
- `--create`: creates issues via `gh`, writes `.jeff/issues/batch-YYYY-MM-DD.md` with the created URLs and, if the user agrees, adds **Issue** lines to the map.

## More
- Issue template: `references/issue-template.md`
- gh CLI setup and duplicate detection: `references/gh-cli-setup.md`
- Common failures and fixes: `references/troubleshooting.md`
- Edge cases: `references/edge-cases.md`
- How jeff works with people and evidence: `../help/references/working-rules.md`
- Worked examples: `examples/skeleton-to-issues.md`, `examples/opportunities-dry-run.md`, `examples/batch-create-with-labels.md`
