# AGENTS.md

## What is Jeff?

Jeff is a set of AI-assistant skills for product discovery. It combines three frameworks to help teams move from research to validated implementation:

1. **User Story Mapping (Patton)** — Frame → Backbone (activities and steps) → Stories → Releases sliced by outcome, each with a walking skeleton to build first
2. **Opportunity Solution Trees (Torres)** — Desired Outcome → Opportunities → Solutions → Experiments
3. **Hypothesis-Driven Development (Klein)** — Riskiest assumption → Metric → Validation Method → Result

## Available Commands

| Command | What it does |
|---------|-------------|
| `/jeff:init` | Set up `.jeff/`, or add newer files to an older one |
| `/jeff:map` | Frame the problem, map the journey, slice releases by outcome |
| `/jeff:research interview` | Capture a user interview |
| `/jeff:research journey` | Map how people get it done today |
| `/jeff:research insight` | Synthesize insights across research |
| `/jeff:opportunity` | Explore needs and compare solutions in an Opportunity Solution Tree |
| `/jeff:hypothesis` | Find the riskiest assumptions, test them, record results |
| `/jeff:bdd` | Turn a release into tasks with acceptance criteria |
| `/jeff:issues` | Generate Linear or GitHub issues from artifacts |
| `/jeff:learn` | Look back at a shipped release and feed it into the next |
| `/jeff:help` | Say where the project stands, what's next, and list the commands |

## Key Artifacts

All artifacts live in the `.jeff/` directory:

```
.jeff/
├── config.yaml                 # Project settings
├── STORY_MAP.md                # Frame, users, activities → steps → stories, releases
├── OPPORTUNITIES.md            # Outcome → opportunities → solutions compared
├── HYPOTHESES.md               # Assumptions, and the ones being tested
├── TASKS.md                    # Tasks with acceptance criteria
├── LEARNINGS.md                # What each release taught you
├── QUESTIONS.md                # Questions parked until they matter
├── research/
│   ├── USER_INTERVIEWS.md      # Individual interview notes
│   ├── JOURNEY.md              # How people do it today
│   ├── INSIGHTS.md             # Synthesized patterns
│   └── VALIDATION_RESULTS.md   # Experiment outcomes
├── glossary/                   # The words users and the team use
├── decisions/                  # One short file per decision worth remembering
└── issues/                     # Records of generated issues
```

If the project has `research/glossary/`, terms go there and decisions in `research/decisions/`.

A story on the map looks like `- **S4** Copy the whole plan into my week · R1`. The tag is its release; `· Later` means not now. A release's **Walking skeleton** line lists what to build first inside it. The walking skeleton is not the MVP.

## Working Rules

These hold for every skill:

- **Start from what's there.** Offer a first version from what's written down, say which parts are guesses, and let the user correct it. Ask only about gaps, one question at a time.
- **Save only what the user confirmed.**
- **Facts have sources.** Ask "How do we know?" about claims that matter. No evidence means it's an assumption, with a confidence (1–5) and a cost if wrong (H/M/L).
- **Park questions** in `QUESTIONS.md` with when they matter.
- **Show knock-on changes** to other files before → after, and ask first.

## Architecture

Jeff follows the Claude Agent Skills layout with progressive disclosure. Each skill is a folder containing a slim `SKILL.md` (the active workflow) plus `references/` and `examples/` that are loaded on demand.

```
.claude-plugin/
├── plugin.json                 # Plugin manifest (name: "jeff", points at skills/)
└── marketplace.json            # Marketplace entry so `claude plugin install jeff@jeff` works

skills/                         # One folder per skill; Claude Code exposes each as /jeff:<name>
├── init/
│   ├── SKILL.md
│   ├── references/             # ontology-format (terms and decisions), troubleshooting, …
│   ├── examples/               # worked scenarios
│   └── templates/              # artifact scaffolds copied into .jeff/
├── map/
│   ├── SKILL.md
│   ├── references/             # methodology (Patton), old-format, troubleshooting, edge cases
│   └── examples/
├── opportunity/
│   ├── SKILL.md
│   ├── references/             # methodology (Torres), experiment-methods, …
│   └── examples/
├── hypothesis/
│   ├── SKILL.md
│   ├── references/             # methodology (Klein), validation-methods, …
│   └── examples/
├── research/
│   ├── SKILL.md
│   ├── references/             # interview-protocol, journey-mapping, insight-formula, …
│   └── examples/
├── bdd/
│   ├── SKILL.md
│   ├── references/             # acceptance-criteria, task-template, …
│   └── examples/
├── issues/
│   ├── SKILL.md
│   ├── references/             # issue-template, gh-cli-setup, …
│   └── examples/
├── learn/
│   ├── SKILL.md
│   ├── references/             # reading-results, edge cases
│   └── examples/
└── help/
    ├── SKILL.md
    └── references/             # workflow-overview, working-rules (shared by every skill)

install.sh                      # Shell installer for Cursor (Claude Code uses the plugin flow)
```

### Progressive disclosure

- **Frontmatter** — always loaded into the skill index; used by Claude to decide when to activate a skill.
- **SKILL.md body** — loaded when the skill activates; contains only the active workflow.
- **`references/` and `examples/`** — loaded on demand when SKILL.md explicitly points to them. Methodology, troubleshooting, edge cases, and worked scenarios live here so the base skill stays under the 5,000-word budget.

No Python dependency. Skills are self-contained markdown with embedded instructions.
