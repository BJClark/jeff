---
name: help
description: Say where a jeff project stands and what to do next, or show the jeff command reference and workflow. Use when someone is new to jeff, comes back to a project after a break, asks what to do next, or wants to know what commands are available. Triggers on 'what can jeff do', 'how do I use jeff', 'jeff help', 'jeff overview', 'list jeff commands', 'where are we', 'what's next', 'where did we leave off'.
allowed-tools:
  - Read
  - Glob
---

## When to use
- User is new to jeff and asks what it can do.
- User asks "where are we?" / "what's next?" / "where did we leave off?"
- User wants a list of available `/jeff:*` commands.

## Inputs
- `.jeff/`, if it exists. Read-only: this skill changes nothing.

## Workflow

1. **Look for `.jeff/`.** Not there → show **What jeff is** and **Commands** below, and suggest `/jeff:init`. There → go on.

2. **If they asked only for the command list,** show **Commands** and stop.

3. **Read the project's state.** Ignore placeholders and HTML comments. Check:

   | File | What to find out |
   |---|---|
   | `STORY_MAP.md` | Is it framed? Mapped? Which releases exist, and their status? Older table layout? |
   | `HYPOTHESES.md` | Open assumptions with confidence ≤ 3 and cost H. Untested or finished-but-unrecorded hypotheses |
   | `OPPORTUNITIES.md` | Opportunities without evidence; solutions chosen |
   | `research/` | How many interviews; insights; today's journey |
   | `TASKS.md`, `issues/` | What's been handed over |
   | `LEARNINGS.md` | Which releases have been looked back at |
   | `QUESTIONS.md` | Open questions that matter now |

4. **Say where they are** in a few lines, in plain words and with what's been decided, not a list of files: "R1 is sliced and has tasks. It rests on A1, which you gave a 2, and nobody has tested it. Two questions are waiting."

5. **Suggest one next step,** and why. Take the first of these that fits:

   | If | Suggest |
   |---|---|
   | A release has shipped and has no entry in `LEARNINGS.md` | `/jeff:learn` |
   | A test has finished and isn't recorded | `/jeff:hypothesis` with its ID |
   | The next release rests on an untested assumption with low confidence and high cost | `/jeff:hypothesis risks` |
   | The next release is sliced but has no tasks or issues | `/jeff:bdd`, or `/jeff:issues` to go straight to Linear or GitHub |
   | There are stories but no release | `/jeff:map releases` |
   | There's a frame but no backbone, or a backbone but no stories | `/jeff:map` |
   | There are three or more interviews and no insights | `/jeff:research insight` |
   | There's a problem with evidence and no solution yet | `/jeff:opportunity` |
   | Nothing is known about how people do this today | `/jeff:research journey`, or an interview |
   | Everything is still a template | `/jeff:map`, with any brief or notes they have |

   Then name at most two other things they could do. The order is a suggestion: any command works at any time.

---

### What jeff is

A set of skills for product discovery, from a rough problem to a shipped release and back again. It combines three approaches:

- **User Story Mapping** (Jeff Patton) — tell the story of people using the product before listing features.
- **Opportunity Solution Trees** (Teresa Torres) — connect outcomes to customer needs to solutions to experiments.
- **Hypothesis-Driven Development** (Laura Klein) — turn risky assumptions into tests with a number attached.

### Commands

| Command               | What it does                                                     |
|-----------------------|------------------------------------------------------------------|
| `/jeff:init`          | Set up `.jeff/`, or add newer files to an older one.             |
| `/jeff:map`           | Frame the problem, map the journey, slice releases.              |
| `/jeff:research`      | Log interviews, map how people do it today, draw out insights.   |
| `/jeff:opportunity`   | Explore needs and compare solutions.                             |
| `/jeff:hypothesis`    | Find the riskiest assumptions and test them.                     |
| `/jeff:bdd`           | Turn a release into tasks with acceptance criteria.              |
| `/jeff:issues`        | Create Linear or GitHub issues.                                  |
| `/jeff:learn`         | Look back at a release and feed it into the next.                |
| `/jeff:help`          | Where you are, what's next, and this list.                       |

### How they fit together

```
/jeff:init → /jeff:map → /jeff:hypothesis → /jeff:bdd or /jeff:issues → ship → /jeff:learn
                 ↑              ↑                                                    |
                 └──────────────┴──────────── what you learned ─────────────────────┘

/jeff:research and /jeff:opportunity feed the map whenever you know more, or need more ideas.
```

## More
- Expanded workflow overview and methodology pointers: `references/workflow-overview.md`
- How every skill works with people and evidence, and what the IDs mean: `references/working-rules.md`
