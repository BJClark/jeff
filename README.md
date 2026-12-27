# jeff — Product Discovery Skills

A set of AI-assistant skills for product discovery, from a rough problem to a shipped release and back again. It combines **User Story Mapping** (Patton), **Opportunity Solution Trees** (Torres), and **Hypothesis-Driven Development** (Klein).

Distributed as a **Claude Code plugin**. No Python, no build step — jeff is a set of markdown skills that plug directly into Claude Code (via the plugin system) or Cursor (via a rules file).

## Installation

### Claude Code (Recommended): install as a plugin

```bash
claude plugin marketplace add BJClark/jeff
claude plugin install jeff@jeff
```

All `/jeff:*` commands appear immediately. To uninstall: `claude plugin uninstall jeff@jeff`.

### Dotfiles / scripted install

To set jeff up with the rest of your environment, add a script such as `.dotfiles/jeff/install.sh`:

```bash
#!/usr/bin/env bash
set -e
claude plugin marketplace add BJClark/jeff
claude plugin install jeff@jeff
```

It's safe to run again. To get a newer version later, run `claude plugin marketplace update jeff`, then `claude plugin update jeff@jeff`.

### Claude Code: try without installing

```bash
git clone https://github.com/BJClark/jeff ~/tools/jeff
claude --plugin-dir ~/tools/jeff
```

Loads jeff for the current session only — useful for evaluating before committing.

### Cursor: global or per-project

```bash
git clone https://github.com/BJClark/jeff ~/tools/jeff

# System-wide (~/.cursor/rules/)
~/tools/jeff/install.sh --cursor --global

# Project-local (./.cursor/rules/)
~/tools/jeff/install.sh --cursor --local
```

Cursor isn't plugin-aware, so `install.sh` writes a set of `.mdc` rule files:

- `jeff.mdc` — always-on umbrella rule (command reference + workflow overview).
- `jeff-init.mdc`, `jeff-map.mdc`, `jeff-opportunity.mdc`, `jeff-hypothesis.mdc`, `jeff-research.mdc`, `jeff-bdd.mdc`, `jeff-issues.mdc`, `jeff-learn.mdc`, `jeff-help.mdc` — one on-demand rule per skill, each carrying its own description so Cursor loads it only when relevant. The `jeff-` prefix lives in the filename (not in the repo) so Cursor rules stay namespaced without polluting the plugin's skill names.

Uninstall: `~/tools/jeff/install.sh --uninstall --cursor --global` removes `jeff.mdc` and every `jeff-*.mdc`.

## Slash Commands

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

## Workflow

```
/jeff:init → /jeff:map → /jeff:hypothesis → /jeff:bdd or /jeff:issues → ship → /jeff:learn
                 ↑              ↑                                                    |
                 └──────────────┴──────────── what you learned ─────────────────────┘

/jeff:research and /jeff:opportunity feed the map whenever you know more, or need more ideas.
```

1. **Start**: `/jeff:init` sets up `.jeff/`.
2. **Map**: `/jeff:map` settles what problem this is and for whom, lays out what people do, then slices a first release around one outcome. Give it a brief or notes and it starts from those.
3. **Understand**: `/jeff:research` keeps interviews, how people manage today, and the patterns in them. `/jeff:opportunity` turns needs into solutions you can compare.
4. **Check**: `/jeff:hypothesis risks` shows what the release rests on. Test the part you're unsure of and can't afford to be wrong about.
5. **Build**: `/jeff:bdd` for tasks with acceptance criteria, `/jeff:issues` to file them in Linear or GitHub.
6. **Learn**: once people have used it, `/jeff:learn` compares what happened with what you hoped for, and updates the map for the next release.

The order is a suggestion. Any command works at any time, and `/jeff:help` tells you where you are.

### How it works with you

- It starts from what's already written down and offers a first version for you to correct.
- It asks "how do we know?" about the claims that matter, and keeps facts apart from assumptions.
- Questions you can't answer yet are parked and come back when they matter.
- Nothing is saved until you've agreed to it, and one file never changes another behind your back.

## Project Structure

After `/jeff:init`, your project will have:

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

If the project already keeps a glossary in `research/glossary/`, jeff adds terms there and decisions in `research/decisions/` instead.

### Upgrading from 0.3

Existing projects keep working. Run `/jeff:init` to add the newer files; it never changes the ones you have. Table-style story maps are still readable by every skill, and `/jeff:map` offers to convert them. What 0.3 called the walking skeleton (MVP) is now the first part of release R1 to be built.

## Skill Anatomy

jeff ships as Claude Agent Skills with progressive disclosure. Every skill lives in its own folder under `skills/`:

```
skills/<name>/
├── SKILL.md                    # The active workflow (kept under 5,000 words)
├── references/                 # Loaded on demand from SKILL.md
│   ├── methodology.md          # Framework theory (Patton / Torres / Klein)
│   ├── troubleshooting.md      # Symptom → fix pairs
│   └── edge-cases.md           # Anti-patterns and redirects
└── examples/                   # Worked conversations, one scenario per file
    ├── golden-path.md
    └── tricky-case.md
```

- **Frontmatter** (always loaded) — name, description, allowed-tools; tells Claude when to activate the skill.
- **SKILL.md body** (loaded on match) — the trigger list, inputs, numbered workflow, output contract, and pointers to companion files.
- **`references/` and `examples/`** (loaded on demand) — heavy context that only materialises when the workflow explicitly reads it.

Claude Code exposes each skill as `/jeff:<name>`; the `jeff:` prefix comes from the plugin name in `.claude-plugin/plugin.json`. Don't add a `commands/` file with the same name as a skill: it hides the skill, and the skill's instructions never load.

See [AGENTS.md](AGENTS.md) for the full architecture diagram.

## Methodology Sources

- [User Story Mapping by Jeff Patton](https://www.jpattonassociates.com/the-new-backlog/). Version 0.4 also takes ideas from Patton's own [Story Mapping plugin](https://mrjeffpatton.github.io/Story-Mapping-Plugin-Resources/), among them framing before mapping, steps within activities, releases sliced by outcome, the confidence check, and looking back at each release. The wording here is ours. That plugin goes further, with visual maps and coaching, and has its own licence; jeff isn't affiliated with it.
- [Build Better Products by Laura Klein](https://rosenfeldmedia.com/books/build-better-products/)
- [Opportunity Solution Trees by Teresa Torres](https://www.producttalk.org/opportunity-solution-trees/)
- The walking skeleton is Alistair Cockburn's term
