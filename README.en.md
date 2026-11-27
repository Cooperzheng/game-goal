# Game Goal

[简体中文](README.md) | English

A Chinese-language skill that helps you state clearly **what quality bar and player experience you are aiming for** as a one-page goal for a long-running AI task. A goal is not a feature checklist: it puts the quality bar and deal-breaking red lines first, followed by scope, what you care about, who judges it, what must not change, and when to stop; implementation and verification are delegated to the executor. Drafting requires user confirmation before implementation; it does not authorize publishing.

## Install and use

```sh
npx skills add Cooperzheng/game-goal --skill game-goal
```

For manual installation, copy only `skills/game-goal/` into your host's skill directory. Keep repository documentation outside the installation. Existing installations can retain their location; multiple hosts may share one copy through directory links.

Use it to draft, review, or condense a long-running game development goal, not for ordinary plans or small fixes. Verify execution mechanisms and host capabilities when starting the task.

## Contents

A single [SKILL.md](skills/game-goal/SKILL.md) plus `agents/openai.yaml` for invocation policy. The test for each line: if the executor cannot know it without asking you, write it; if the executor can judge it well, leave it out. Scope and specs serve overall quality rather than acting as a checkbox list. You make the final call on look and feel, while the executor is still expected to self-critique and polish against the quality bar and red lines; tests judge hard metrics; how to build, test, and capture is up to the executor.

## Lessons and changes

[Lessons and changes](docs/lessons.md) records anonymized problems, decisions, and limitations for maintainers. Update the relevant entry alongside skill changes; merge recurring issues into existing entries rather than appending a new log each time. Keep these records outside the installed skill. They are not a second source of rules. See [repository maintenance rules](AGENTS.md).

The [AI game development framework](https://github.com/Cooperzheng/ai-game-dev-framework) maintains project design, implementation, and verification records; this skill drafts and reviews goals. They can be used independently.

## License

[MIT](LICENSE). Copyright (c) 2026 Cooperzheng.
