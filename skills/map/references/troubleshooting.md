# jeff:map — Troubleshooting

## `.jeff/` is missing

Tell the user to run `/jeff:init` first. Do not create `.jeff/` from this skill — that's what `jeff:init` is for, and doing it here would bypass its scaffolding.

## `.jeff/STORY_MAP.md` is missing but `.jeff/` exists

Offer to recreate it from the template (`../init/templates/STORY_MAP.md`) rather than proceeding against a missing file.

## `QUESTIONS.md` or the glossary is missing

The project was set up with an older jeff. Suggest `/jeff:init`, which adds only what's missing. If the user would rather carry on, create the one file you need from its template when you need it.

## The map uses the old tables

Offer to convert, once. See `old-format.md`. If they decline, edit the tables as they are.

## User is describing features, not activities

Redirect once: "What is the person *trying to do* when they need this?" Write that as the step and the feature as a story under it. If they push back, name the move: "I'm keeping your idea, under the step it helps, so we can compare it with other ways."

## Backbone has 9+ activities

Some of them are probably steps. Ask: "If you explained this to someone in two sentences, which words would you use?" Those are the activities.

## An activity has no story in a release

Ask how the release's users get past that point. Three honest answers: add a thin story, they do it some other way for now (write down how), or those users don't need it. "We'll sort it out later" means the release isn't end to end.

## User wants everything in R1

Go back to the goal: "Which of these could those people still get there without?" If the answer is none, the goal or the audience is too big. Try a smaller group of users before cutting stories.

## Walking skeleton is too heavy

If it would take weeks, thin it: hard-code data, do a part by hand, handle one case. It only has to run end to end, not be good.

## Existing map uses other labels (P0/P1, Must/Should)

Ask what each means before editing. Don't translate silently.

## The user can't say how they'd measure the outcome

Ask what they'd *see* if it worked, and count that. If it can't be read today, note what has to be added; `/jeff:bdd` turns that into a task. A stand-in measure is fine if it's labelled as one.

## `STORY_MAP.md` changed since you read it

Read it again before writing and work from the new version. Never overwrite the whole file.
