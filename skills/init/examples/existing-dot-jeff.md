# Example: Topping up an existing `.jeff/`

**User says:** "Init jeff here."

**Context:** `.jeff/` was created by an older version of jeff. `STORY_MAP.md` and `OPPORTUNITIES.md` have real content. There is no `QUESTIONS.md`, `LEARNINGS.md`, `research/JOURNEY.md` or glossary, and the project has no `research/glossary/`.

**Claude's turn 1:** Read `config.yaml`, compare against the template list, and ask.

> "`.jeff/` is already here, so I won't change anything in it. Five files from newer versions of jeff are missing:
> - `QUESTIONS.md`: questions you've parked
> - `LEARNINGS.md`: what each release taught you
> - `research/JOURNEY.md`: how people do this today
> - `glossary/index.yml` and `glossary/discovery.yml`: the words your users and team use
>
> Add them?"

**User's answer:** "Yes."

**Claude's turn 2:** Writes only those five, using the `project_name` already in `config.yaml`.

> "Added five files; everything else is as it was. Your story map uses the older table layout. It still works everywhere, and `/jeff:map` can convert it when you next open it."

**What to notice:** Nothing that exists gets rewritten, not even a file that looks like an untouched template, so no judgement call can lose someone's notes. A user who really wants a clean start deletes `.jeff/` themselves first.
