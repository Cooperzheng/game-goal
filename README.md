# Game Goal

简体中文 | [English](README.en.md)

用一份简短的 Goal 说清楚游戏开发任务的**玩家体验、品质标尺和授权边界**。可以从需求起草，也可以审阅或精简已有文稿。确认文稿本身不会启动开发或授权发布。

## 安装与使用

```sh
npx skills add Cooperzheng/game-goal --skill game-goal
```

手动安装时，只复制 `skills/game-goal/` 到宿主的 Skill 目录；不要把仓库外层文档放进去。已有安装按原位置更新，多个宿主可通过目录链接共用一份。

需要起草、审阅或精简 Goal 时，可以直接说“用 game-goal 审阅这份目标，指出可能导致提前停工的地方”。普通讨论、小修改和直接执行现有 Goal 时无需调用。

## 内容

[SKILL.md](skills/game-goal/SKILL.md) 包含全部规则，调用配置在 `agents/openai.yaml`。起草时写清品质、范围、证据和停止条件。审阅时指出具体原句、后果和最小改法。精简时说明哪些改动会影响原有约定。

例如，大任务可以先用代表场景验证方向。已授权自主推进时，展示样件后继续。约定先审样时，等你确认再铺开。执行者负责自查和打磨，观感与手感最终由你判断。

## 痛点与演变

[痛点与改变](docs/lessons.md)记录实际遇到的问题、规则调整及局限，面向维护者，不属于 Skill，也不是第二份规则来源。每次调整 Skill 同步维护相关条目，同类问题合并更新，不逐次追加记录，也不把记录放回 Skill。具体见 [仓库维护约定](AGENTS.md)。

[AI 游戏开发框架](https://github.com/Cooperzheng/ai-game-dev-framework)负责项目设计、实现和验证记录；本 Skill 负责起草与审阅 Goal，两者可独立使用。已有项目结构直接沿用。

## 许可

[MIT](LICENSE)。Copyright (c) 2026 Cooperzheng。
