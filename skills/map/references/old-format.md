# Converting an older story map

Maps made before jeff 0.4 are tables: `## Backbone (User Activities)`, `## Walking Skeleton (MVP)`, and `## Ribs (Prioritized Stories)` with `### Release 1` and `### Future`. Every skill can still read them, so converting is the user's choice. The new layout adds room for steps, release goals and notes on a story.

## What maps to what

| Old | New |
|---|---|
| Backbone column header | `### Activity` |
| Text in the backbone cell, if it describes the activity | A line under the activity |
| (nothing) | `#### Step`: propose steps from the stories in that column |
| Walking skeleton cell | Story `· R1`, and its ID in R1's **Walking skeleton** line |
| `### Release 1` cell | Story `· R1` |
| `### Release N` cell | Story `· RN` |
| `### Future` cell | Story `· Later` |
| Several stories in one cell, split by `;` or a line break | One story each |
| Notes in a cell such as `[hypothesis]` | An indented line under the story |
| `—`, `_`, `_describe_`, empty, HTML comments | Skip |

Why the skeleton lands in R1: the old layout treated it as a release of its own, called the MVP. It is really the first part of the first release to be built. If the team **shipped** the skeleton separately, call it R1 and number the later releases from R2; ask if you can't tell.

## How to do it

1. Show the converted map in full, saying which steps are your suggestion.
2. Give the counts: "14 stories in the old map, 14 in the new one." If they differ, stop and find out why.
3. On a yes, write it. If the file isn't tracked in git, first save the old one as `.jeff/STORY_MAP.old.md`.
4. The frame and release goals will be empty. Offer to fill them in now, or leave them.
5. Tasks in `TASKS.md` marked `MVP` mean "R1 (skeleton)". Their `Source` lines point to story names that still exist, so leave them as they are.
