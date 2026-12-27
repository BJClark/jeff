# Terms and decisions: file format

jeff keeps the words users and the team use in a small **glossary**, and choices worth remembering in **decision records**. Both are plain text, written by hand.

## Where they go

| Situation | Terms | Decisions |
|---|---|---|
| The project has `research/glossary/` | `research/glossary/discovery.yml` | `research/decisions/` |
| It doesn't | `.jeff/glossary/discovery.yml` | `.jeff/decisions/` |

Check this every time you write; the project may have gained a `research/glossary/` since `/jeff:init` ran. jeff only ever adds to the `discovery` scheme. Other files in a glossary belong to someone else: read them, don't edit them.

If `discovery.yml` doesn't exist yet, create it from the shape below and list it in `index.yml` beside it, keeping the entries already there.

## The index: `index.yml`

```yaml
schemes:
  - scheme: discovery
    file: discovery.yml
    title: Discovery
    authority: discovery
```

## Terms: `discovery.yml`

```yaml
scheme: discovery
title: Discovery
authority: discovery
created: 2026-04-16
concepts:
  - id: discovery/home-cook
    prefLabel: Home Cook
    altLabel: [family cook]
    definition: A person who plans and cooks most of a household's meals.
    kind: persona
    status: proposed
    source: .jeff/research/USER_INTERVIEWS.md#p3
```

A new file starts with `concepts: []`. Replace the `[]` when you add the first one.

| Field | Required | What goes in it |
|---|---|---|
| `id` | yes | `discovery/` plus a lowercase-with-hyphens name. Never reused for another meaning. |
| `prefLabel` | yes | The one name to use. |
| `definition` | yes | One sentence saying what it **is**. |
| `status` | yes | Always `proposed` when jeff writes it. Someone else accepts it. |
| `source` | yes | The file it came from, with `#section` if useful, or `conversation`. |
| `altLabel` | no | Other words that are fine to use. |
| `hiddenLabel` | no | Words to avoid for this. |
| `scopeNote` | no | Where it applies and where it doesn't. |
| `example` | no | A sentence using it, such as the user's own words. |
| `kind` | no | `persona`, `activity`, `outcome`, `metric`, or `term` (the default). |

No other fields; a misspelt one is an error to anything that checks the file.

**Before adding a term**, look for it in every scheme the index lists, under all its labels. If it's there, use that name. If the user's word is a different one for the same thing, propose it as an `altLabel` on a `discovery` concept, or raise it if the concept belongs to another file. Never change or delete a concept whose status is `accepted`.

**Which words are worth adding:** the user types and activities on the map, and words users say that the team says differently or that two people use differently. Ordinary words don't need an entry.

### YAML that stays valid

- Indent with spaces.
- One line per value.
- Put double quotes round any value containing a colon followed by a space, or starting with a symbol or a quote mark.

## Decisions: `YYYY-MM-DD-<slug>.md`

One file per decision. The `id` is the file name without `.md`.

```markdown
---
id: 2026-04-16-r1-scope
kind: decision
title: R1 is one shared weekly plan for invited home cooks
status: accepted
date: 2026-04-16
decision-makers: [user]
affects: [discovery/home-cook]
source: .jeff/STORY_MAP.md
---

# R1 is one shared weekly plan for invited home cooks

## Context and Problem Statement

What was being decided, and why it came up.

## Considered Options

- The options that were really on the table.

## Decision Outcome

What was chosen and the reason the user gave.
```

Required: `id`, `kind`, `title`, `status`, `date`, and the sections **Context and Problem Statement** and **Decision Outcome**. Leave out `affects` when no term is involved. Quote the title if it contains a colon followed by a space.

- **`accepted`** means a person chose it. If nobody could answer, write `status: proposed` and `decision-makers: [claude]`.
- **Changing your mind:** write a new record with `supersedes: [<old id>]`, then set the old one's `status` to `superseded`. Leave its reasoning alone.

**What's worth a record:** what a release includes and leaves out, picking one solution over others, stopping or continuing after a test or a release. If someone could reasonably reopen the question in a month, write it down. Wording changes and small moves on the map don't need one.

---

The format is a subset of SKOS (terms) and MADR 4.0 (decisions), so other tools can read it. Nothing in jeff needs those tools.
