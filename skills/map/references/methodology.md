# User Story Mapping — Methodology

Based on Jeff Patton, *User Story Mapping* (O'Reilly, 2014). Patton's core move is to organise work around **what people do**, not what the team builds. A flat backlog loses the story; a map keeps it. This guide also draws on ideas from Patton's later [Story Mapping plugin](https://mrjeffpatton.github.io/Story-Mapping-Plugin-Resources/).

## Frame first

A map without a frame grows without limit. Before the backbone, settle what problem this is about, who has it, what will be different for them, and why the business cares. Two of those are easy to blur:

- **Outcome** — what people do or get once it works. "Home cooks go into the week with a plan."
- **Impact** — what follows for the business. "More of them are still here after a month."

You can only build for the outcome. The impact is the reason someone pays for it.

The problem half of the frame can be checked against the world today. The solution half can't yet: it's assumptions, and should be written down as such.

## The parts of the map

### Backbone: activities and steps
The top of the map, read left to right. **Activities** are the big things people do; **steps** are what they do along the way. "Plan the week" is an activity; "Pick a dish for Tuesday" is a step in it. Together they tell the whole story from a beginning to an end the team agreed on.

- Verbs, from the person's side. A search bar is not something anyone sets out to do.
- One level at a time. If one activity takes a month and the next takes four seconds, one of them is at the wrong level.
- The usual story, not a flowchart. "And then sometimes…" belongs in the stories.
- The backbone holds still. Releases change what's under it.

### Stories
What hangs under each step: particular ways the product could help. This is where alternatives, better versions, and things that go wrong live. Many will never be built, which is fine; choosing among them is the point.

### Releases
A release is a slice right across the map that gets a particular group of people to a particular outcome. It has a goal before it has contents. Choosing by goal ("what do *these* people need to get *there*?") produces smaller releases than choosing by importance, because nearly everything is important to someone.

Early releases mostly exist to learn; later ones to earn. When building is cheap and fast, as it often is with AI doing much of it, the question shifts from "what can we fit in?" to "what do we need to find out next?"

### Walking skeleton
Alistair Cockburn's term for the smallest build that runs end to end. It is **the first thing built inside a release**, not a release and not the MVP. It proves the parts connect and gives the team something to try while the rest fills in. A skeleton can be too bare to give to anyone, and that's all right: the release is what people get.

(Older versions of jeff used "walking skeleton" for the MVP itself. See `old-format.md`.)

## Slicing

- **Across = a release.** Every activity the target users need gets something, even if thin.
- **Down = one activity finished off.** Good for ownership, bad for shipping: a perfect search with nothing to do afterwards helps nobody.

An activity can be missing from a release only if those users can finish their story without it, or do that part another way for now (by phone, in a spreadsheet, by a person on the team). Say which.

## Build order inside a release

1. **The skeleton**: end to end, thin.
2. **The risky and depended-on parts**: whatever could sink the release or block the rest, while there's time to react.
3. **The filling in**: better versions, recovery from what goes wrong.
4. **Polish**, with nothing new added late.

## Detail just in time

A big map with every story spelled out is out of date before it's finished. Detail the next release; leave the rest as headlines.
