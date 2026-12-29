# Game Goal

简体中文 | [English](README.en.md)

帮你把游戏想法、需求和反馈写成一份可以直接交给 AI 的 Goal。重点是你希望玩家经历什么、对品质有什么要求、哪些取舍决定你是否满意。具体做法留给执行者。

Goal 不设篇幅上限。一个明确的修复目标可以只有几行。创作型任务可以细写玩家一路看见什么、为何动心、怎样选择，以及选择之后发生了什么。

## 一个例子

你说，“希望老城区更有探索感。路牌还得留着，别把人绕晕。”

**一份可能的 Goal**

> 我希望玩家知道主路往哪儿走，经过巷口时仍愿意拐进去看看。走完一条小巷，能认出自己又回到了哪段主街。保留现有路牌。如果玩家只是花更多时间找路，探索感就没做出来。

> 【建议】走在主街上，玩家听到巷子里传来调弦声。循声拐进小院，正好赶上街头乐队奏响第一个和弦。穿过院子，刚才仰头看的钟楼又出现在眼前，这次却近得能看清钟面上的裂纹。

前一段说清好奇和迷路的区别。后一段给出一种具体想象，乐队和钟楼都可以换。

## 使用

- **起草**　“把这些反馈写成一份 Goal，保留我已经确定的取舍。”
- **审阅**　“这份 Goal 哪句话最容易让人做出和我想象不同的东西？”
- **精简**　“帮我删掉重复的叮嘱，保留原来的品质、交付和授权要求。”

只需讨论方案、小改游戏或直接执行已有 Goal 时无需调用。确认文稿本身不会授权开发或发布。需要先审样再继续时，请在委托中写明。

## 安装

写复杂游戏制作委托，推荐安装 [game-prompt](skills/game-prompt/SKILL.md)。它把成品体验和制作范围分开写，点明优先级、授权边界、协作和试玩验收。精简时保留关键取舍。短反馈仍可只写一句话。

```sh
npx skills add Cooperzheng/game-goal --skill game-prompt
```

手动安装时，将整个 `skills/game-prompt/` 目录复制到宿主的技能目录，保留[三个创作案例](skills/game-prompt/references/examples.md)。

如需原有的 [game-goal](skills/game-goal/SKILL.md)，可单独安装。

```sh
npx skills add Cooperzheng/game-goal --skill game-goal
```

手动安装原版时，复制 `skills/game-goal/` 到宿主的 Skill 目录。多个宿主可通过目录链接共用一份。[SKILL.md](skills/game-goal/SKILL.md) 包含全部指引，`agents/openai.yaml` 控制调用方式。

## 维护

[痛点与改变](docs/lessons.md) 供维护者回顾问题和局限，随相关修改合并更新，不随 Skill 安装。详见[仓库维护约定](AGENTS.md)。

[AI 游戏开发框架](https://github.com/Cooperzheng/ai-game-dev-framework) 负责项目设计、实现和验证记录，两者可独立使用。

## 许可

[MIT](LICENSE)。Copyright (c) 2026 Cooperzheng。
