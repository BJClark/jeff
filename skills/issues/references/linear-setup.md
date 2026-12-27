# Linear Setup: Connection, Structure, Duplicates

jeff creates Linear issues through whichever Linear MCP server the user has connected. There's no CLI and no API key to handle.

## Find the tools

Servers name their tools differently (`CreateIssue`, `create_issue`, `save_issue`). Look for the connected Linear tools that can:

- list teams, projects and labels
- search issues
- create an issue, a project and a milestone

If tools are loaded on demand, search for "linear". Read each tool's own inputs before calling it; don't assume the names used here.

**No Linear tools?** Stop before creating anything. Say: "I can't see a Linear connection. Add the Linear connector, or run `claude mcp add --transport http linear https://mcp.linear.app/mcp` and sign in with `/mcp`. The drafts are ready when you are." Offer GitHub only if the user asks.

**More than one Linear connection?** They may be different companies' workspaces. Ask which one, by name.

## Choose the team

Use `linear.team` from `.jeff/config.yaml`. If it's empty, list the teams and ask, even when there's only one. Never pick a team because its name looks close.

## How the map fits Linear

| On the map | In Linear |
|---|---|
| Release (`### R1: name`) | A project, named `R1: name` |
| For, Outcome, Measure, We'll learn | The project's description |
| Walking skeleton | A `Walking skeleton` milestone in that project |
| Story | An issue in the project |
| Opportunity solution, experiment | An issue in the team, outside the release project unless it tests that release's assumption |
| "Depends on" another story | A "blocked by" relation |

- Only the release being filed gets a project. Later releases stay on the map.
- The project may exist already. Search by name in the team first, and reuse it if the user agrees. Leave its description alone unless they ask.
- If the user would rather use a project of their own, or none, file there and use the `release-1` and `walking-skeleton` labels instead.
- If the server can't create projects or milestones, say so and fall back to those labels.

## Labels

Use `jeff`, plus `opportunity` or `experiment` where they apply. The project and milestone already show the release and the skeleton, so don't add labels for those.

List the labels the team can use first. If one is missing, include it in the confirmation: a new label is visible to the whole team. If the user says no, file without it.

## Defaults

Leave status, assignee, priority, estimate and cycle unset, so the team's own defaults apply. Set one only when the user says so.

## Duplicates

Before each issue, search Linear for the main words of the title, and look at open issues in the same team. Linear's search matches on meaning, so it returns near misses: compare what the user can do, not only the words. For a real match, ask: skip, create anyway, or open the existing one. If they keep the existing one, offer to add it to the release's project and milestone, so the release looks complete in Linear. That changes someone's issue, so only do it with a yes; if the connection can't edit issues, tell the user what to add by hand.

Stories with an **Issue** line on the map are already filed. Skip them.

## Creating

1. Confirm everything in one go: workspace, team, project (new or existing), milestone, new labels and the list of titles.
2. Create the project, then the milestone, then the issues in build order, one at a time. Keep each identifier and URL.
3. Add "blocked by" relations when the issues they point to exist.
4. If the project fails, stop and ask. If one issue fails, carry on and report it at the end.
5. If a call times out, search for the title before trying again. It may have worked.
