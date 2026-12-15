# Game Goal

[简体中文](README.md) | English

A Chinese-language skill for drafting, reviewing, and shortening goals for long-running game development tasks. Describe the **player experience, quality bar, and decisions the executor may make**. Approving a draft alone does not authorize development or publication.

## Install and use

```sh
npx skills add Cooperzheng/game-goal --skill game-goal
```

For manual installation, copy only `skills/game-goal/` into your host's skill directory. Keep repository documentation outside the installation. Existing installations can retain their location; multiple hosts may share one copy through directory links.

Try “Use game-goal to review this goal for instructions that could cause an early stop.” Skip the skill for ordinary discussions, small fixes, or simply executing an existing goal.

## Contents

[SKILL.md](skills/game-goal/SKILL.md) contains the instructions. `agents/openai.yaml` controls invocation. A draft defines quality, scope, evidence, and stopping conditions. A review identifies the wording at issue, its consequences, and a minimal fix. A shorter draft flags any changes in meaning.

For example, an executor authorized to proceed independently can show a sample and keep working. If the sample requires approval, the executor waits before expanding the work. The executor checks and refines the result. You make the final call on look and feel.

## Lessons and changes

[Lessons and changes](docs/lessons.md) records anonymized problems, decisions, and limitations for maintainers. Update the relevant entry alongside skill changes; merge recurring issues into existing entries rather than appending a new log each time. Keep these records outside the installed skill. They are not a second source of rules. See [repository maintenance rules](AGENTS.md).

The [AI game development framework](https://github.com/Cooperzheng/ai-game-dev-framework) maintains project design, implementation, and verification records; this skill drafts and reviews goals. They can be used independently.

## License

[MIT](LICENSE). Copyright (c) 2026 Cooperzheng.
