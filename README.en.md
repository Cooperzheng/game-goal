# Game Goal

[简体中文](README.md) | English

A Chinese-language skill that turns game ideas, requirements, and feedback into a brief you can hand to an AI. Describe what players should experience, what quality means to you, and which tradeoffs matter. Leave implementation open.

Goals have no length limit. A clear bug fix may take a few lines. A creative brief can follow players through a scene, exploring what catches their attention, what they choose, and what happens next.

## Example

You say, “I want players to explore the old town. Keep the signs so people don’t get lost.”

**A possible goal**

> I want players to know where the main road leads and still feel curious enough to duck into an alley. When they emerge, they should recognize which part of the main street they’ve reached. Keep the existing signs. If players just spend longer finding their way, we’ve missed the point.

> **Suggestion** — On the main street, players hear someone tuning an instrument down an alley. They follow the sound into a courtyard just as a street band strikes its first chord. Across the courtyard, the clock tower they looked up at earlier comes back into view, close enough now to see a crack in its face.

The first paragraph distinguishes curiosity from confusion. The second imagines one way that could feel. Both the band and the tower can change.

## Use

- **Draft** — “Turn this feedback into a goal. Keep the tradeoffs I’ve already made.”
- **Review** — “Which sentence is most likely to lead to a different game than the one I have in mind?”
- **Shorten** — “Cut repeated reminders and preserve the quality bar, deliverables, and permission limits.”

Skip the skill for ordinary discussion, small fixes, or directly executing an existing goal. Approving the text alone does not authorize development or publication. If work should pause for approval after a preview, say so in the brief.

## Install

For complex game briefs, choose [game-prompt](skills/game-prompt/SKILL.md). It separates the player experience from the scope of work and spells out priorities, permissions, team responsibilities, and playtesting. Shorter drafts keep the key tradeoffs. Feedback can still be a single sentence.

```sh
npx skills add Cooperzheng/game-goal --skill game-prompt
```

For manual installation, copy the entire `skills/game-prompt/` directory into your host’s skills directory, including the [three examples](skills/game-prompt/references/examples.md).

You can also install the original [game-goal](skills/game-goal/SKILL.md) separately.

```sh
npx skills add Cooperzheng/game-goal --skill game-goal
```

For manual installation of the original skill, copy only `skills/game-goal/` into your host’s skills directory. Multiple hosts can share one copy through directory links. [SKILL.md](skills/game-goal/SKILL.md) contains the instructions. `agents/openai.yaml` controls invocation.

## Maintenance

[Lessons and changes](docs/lessons.md) records recurring problems and limitations for maintainers. Update the relevant entry alongside skill changes and keep these notes outside the installation. See [repository maintenance rules](AGENTS.md).

The [AI game development framework](https://github.com/Cooperzheng/ai-game-dev-framework) maintains project design, implementation, and verification records. The two tools work independently.

## License

[MIT](LICENSE). Copyright (c) 2026 Cooperzheng.
