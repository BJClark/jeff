---
name: init
description: Scaffold a new project with the .jeff/ directory and artifact templates. Use when the user is starting a new project with jeff, when another skill reports .jeff/ is missing, or when an older .jeff/ needs the newer files added. Triggers on 'start a new project', 'initialise jeff', 'set up product discovery', '.jeff/ is missing', 'update my .jeff folder', '/jeff:init'. Creates .jeff/ with the story map, opportunity, hypothesis, research, question, learning and glossary files.
argument-hint: "[project-name]"
allowed-tools:
  - AskUserQuestion
  - Bash
  - Read
  - Write
---

## When to use
- User says "start a new project" / "initialise jeff" / "set up product discovery".
- Another jeff skill errors with "`.jeff/` missing" and refers the user back here.
- `.jeff/` was made by an older jeff and lacks newer files (`QUESTIONS.md`, `LEARNINGS.md`, the glossary).
- User explicitly invokes `/jeff:init`.

## Inputs
- None required in the filesystem — this skill is the scaffolder.
- Optional `$ARGUMENTS`: project name. If absent, derive from the current directory name.

## Workflow

1. **Check if already initialized.** Try `Read .jeff/config.yaml`. If it exists, this is a top-up: list which files from steps 4 and 5 are missing, ask whether to add them, and **add only those**. Never rewrite a file that's already there, even one that still looks like a template. If nothing is missing, say so and stop.

2. **Determine the project name.** Use `$ARGUMENTS` when provided, or the `project_name` in an existing `config.yaml`. Otherwise use the current directory name (ask the user to confirm if it looks machine-generated like `tmp.abc123`).

3. **Create the directory structure.**
   ```bash
   mkdir -p .jeff/research .jeff/issues
   ```

4. **Write the template files.** Copy from this skill's `templates/` folder, substituting `{project_name}` and `{created}` (today's date, YYYY-MM-DD) in each:
   - `.jeff/config.yaml`
   - `.jeff/STORY_MAP.md`
   - `.jeff/OPPORTUNITIES.md`
   - `.jeff/HYPOTHESES.md`
   - `.jeff/TASKS.md`
   - `.jeff/QUESTIONS.md`
   - `.jeff/LEARNINGS.md`
   - `.jeff/research/USER_INTERVIEWS.md`
   - `.jeff/research/JOURNEY.md`
   - `.jeff/research/INSIGHTS.md`
   - `.jeff/research/VALIDATION_RESULTS.md`

5. **Set up the glossary.** Check whether `research/glossary/index.yml` exists in the project.
   - **It does:** the project already keeps its terms there. Write `.jeff/GLOSSARY.md` with one line, "Terms for this project live in `research/glossary/`, and decisions in `research/decisions/`.", and create no glossary under `.jeff/`.
   - **It doesn't:** copy `templates/glossary/` to `.jeff/glossary/` (`index.yml` and `discovery.yml`). Decision records will go in `.jeff/decisions/`, created with the first one.

6. **Confirm success.** List the created files and suggest one next step:
   - Something written down already (a brief, notes, a PRD) or an idea in mind → `/jeff:map`, and mention they can hand it the document.
   - Interviews or notes from users → `/jeff:research`.
   - Not sure → `/jeff:help`, which reads `.jeff/` and says what's next.

## Output
- Writes `.jeff/` in the current directory. Never touches files outside `.jeff/`, and never overwrites a file inside it.

## More
- Common failures and fixes: `references/troubleshooting.md`
- Edge cases (topping up, weird directories): `references/edge-cases.md`
- Format for terms and decisions, used by the other skills: `references/ontology-format.md`
- Templates (source of truth): `templates/`
- Worked examples: `examples/fresh-project.md`, `examples/existing-dot-jeff.md`, `examples/named-project.md`
