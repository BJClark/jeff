---
name: issues
description: Generate Linear or GitHub issues from the story map, Opportunity Solution Tree, or hypotheses. Use when the user wants to push discovery artifacts into their issue tracker — a release's stories, opportunity solutions, or pending experiments — as draftable or directly-created issues. Triggers on 'create Linear issues', 'push the map to Linear', 'create GitHub issues', 'turn the map into tickets', 'file issues for release 1', 'file issues for the walking skeleton', 'push to GitHub'. Supports --dry-run preview and --create.
argument-hint: "[source: map|opportunities|hypotheses|all] [--linear|--github] [--dry-run|--create]"
allowed-tools:
  - AskUserQuestion
  - Bash
  - Read
  - Write
  - Edit
---

## When to use
- User says "create Linear issues" / "create GitHub issues" / "turn the map into tickets" / "file issues for release 1".
- User has discovery artifacts and is ready to hand work to engineering in Linear or GitHub.
- User wants to preview issue drafts before creating anything.

## Inputs
- Required: `.jeff/STORY_MAP.md` (scaffolded by `/jeff:init`, populated by `/jeff:map`).
- Optional: `.jeff/TASKS.md`, `.jeff/OPPORTUNITIES.md`, `.jeff/HYPOTHESES.md` — used if present, skipped silently if not.
- Optional `$ARGUMENTS`:
  - Source filter: `map`, `opportunities`, `hypotheses`, `all` (default: `all`).
  - Tracker: `--linear` or `--github`.
  - Mode: `--dry-run` (default) or `--create`.

## Workflow

1. **Check project state.** Read `.jeff/STORY_MAP.md`. If `.jeff/` is missing, send the user to `/jeff:init`. Also read the optional files if they exist — silent skip if absent.

   **Choose the tracker**, in this order: the flag or what the user said; `tracker` in `.jeff/config.yaml`; otherwise ask, Linear or GitHub. Don't infer it from a git remote: plenty of teams keep code in GitHub and issues in Linear. If you had to ask, offer to save the answer (and the Linear team) in `config.yaml`. A dry run can go ahead without a tracker or a connection.

2. **Parse the artifacts.** Natural-language read. Ignore HTML comments and placeholders. Extract:
   - **STORY_MAP.md**: stories in the next release that hasn't shipped (tagged `· R1`), with their activity, step and user. Skip `· Later`, untagged stories, and stories that already have an **Issue** line. In the older table layout, `## Walking Skeleton (MVP)` stories are R1 (skeleton) and `### Release 1` stories are R1.
   - **TASKS.md**: if a story already has a task, use its description and acceptance criteria instead of writing new ones. Include tasks for measuring the release.
   - **OPPORTUNITIES.md**: each candidate solution under an opportunity. Include opportunity name, assumptions, experiment as context. Skip parked ones.
   - **HYPOTHESES.md**: each hypothesis marked `Untested`. Generate an experiment/validation issue. Skip validated/invalidated.

3. **Draft issue bodies.** One issue per extracted item, following the template in `references/issue-template.md`. An issue has to make sense to someone who has never opened `.jeff/`, so it carries **who** it's for, **where** in their journey it sits, the **release outcome** it serves, and any **open assumption** it rests on.

4. **Sort them.** All issues get the label `jeff`, opportunity solutions add `opportunity`, and hypothesis experiments add `experiment`. The release and skeleton depend on the tracker:
   - **Linear:** the release is a project that carries its outcome, and the walking skeleton is a milestone in it. No release labels.
   - **GitHub:** label stories with the release, as `release-1`, `release-2`, …
   - **GitHub:** also label walking-skeleton stories `walking-skeleton`.

5. **Present the dry-run.** Show each issue draft with a header block showing title, source, and labels (for Linear, also project and milestone), in build order: skeleton first. Ask: "Create these, or adjust first?" If the release rests on an untested assumption with low confidence and high cost, say so once here, before anything is created.

6. **Create (if `--create` or user confirms after dry-run).**
   - **Linear:** read `references/linear-setup.md` and follow it. Use the connected Linear tools; if there are none, stop and say how to connect.
   - **GitHub:** read `references/gh-cli-setup.md` and follow it. Verify `gh auth status` first; if not logged in, stop with instructions to run `gh auth login`.
   - Confirm where they're going (Linear workspace, team and project, or GitHub repository), anything new that will be created besides issues, and the exact list of titles.
   - Before creating each issue, search the tracker for open duplicates. Warn if close matches exist.
   - Report each URL. If one fails, continue the batch; report failures at the end.
   - If creating >10 issues, warn the user and suggest splitting (skeleton first, the rest of the release later).

7. **Write a record.**
   - Write a summary file under `.jeff/issues/` listing what was created with URLs. Commit it so the team knows which issues were auto-generated.
   - Offer to add the link to each story on the map as an indented line: `- **Issue:** [ENG-25](url)`, or `#25` for GitHub. That way the map shows what's been handed over, and a second run skips it. In an older table map, leave the tables alone; the batch record is enough.

## Output
- `--dry-run` (default): prints issue drafts to chat, nothing is created in Linear or GitHub.
- `--create`: creates the issues, writes `.jeff/issues/batch-YYYY-MM-DD.md` with the created URLs and, if the user agrees, adds **Issue** lines to the map.

## More
- Issue template: `references/issue-template.md`
- Linear connection, structure and duplicates: `references/linear-setup.md`
- gh CLI setup and duplicate detection: `references/gh-cli-setup.md`
- Common failures and fixes: `references/troubleshooting.md`
- Edge cases: `references/edge-cases.md`
- How jeff works with people and evidence: `../help/references/working-rules.md`
- Worked examples: `examples/release-to-linear.md`, `examples/skeleton-to-issues.md`, `examples/opportunities-dry-run.md`, `examples/batch-create-with-labels.md`
