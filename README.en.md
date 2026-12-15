# Game Goal

[简体中文](README.md) | English

A Chinese-language skill that turns game ideas, requirements, and feedback into a brief you can hand to an AI. Describe what players should experience, what quality means to you, and which tradeoffs matter. Leave implementation open.

## Example

You say, “I want players to explore the old town. Keep the signs so people don’t get lost.”

**A possible goal**

> I want players to know where the main road leads and still feel curious enough to duck into an alley. When they emerge, they should recognize which part of the main street they’ve reached. Keep the existing signs. If players just spend longer finding their way, we’ve missed the point.

The brief distinguishes curiosity from confusion while leaving the layout and contents of the alleys open.

## Use

- **Draft** — “Turn this feedback into a goal. Keep the tradeoffs I’ve already made.”
- **Review** — “Which sentence is most likely to lead to a different game than the one I have in mind?”
- **Shorten** — “Cut repeated reminders and preserve the quality bar, deliverables, and permission limits.”

Skip the skill for ordinary discussion, small fixes, or directly executing an existing goal. Approving the text alone does not authorize development or publication.

## Install

```sh
npx skills add Cooperzheng/game-goal --skill game-goal
```

For manual installation, copy only `skills/game-goal/` into your host’s skills directory. Multiple hosts can share one copy through directory links. [SKILL.md](skills/game-goal/SKILL.md) contains the instructions. `agents/openai.yaml` controls invocation.

## Maintenance

[Lessons and changes](docs/lessons.md) records recurring problems and limitations for maintainers. Update the relevant entry alongside skill changes and keep these notes outside the installation. See [repository maintenance rules](AGENTS.md).

The [AI game development framework](https://github.com/Cooperzheng/ai-game-dev-framework) maintains project design, implementation, and verification records. The two tools work independently.

## License

[MIT](LICENSE). Copyright (c) 2026 Cooperzheng.
