# SOTA 长程自主探索与验证闭环参考

本手册沉淀自 OpenAI 与 Anthropic 的 2026 官方工程博客，只在起草**数小时长任务、复杂 3D/交互工程或需要独立复核的委托**时按需查阅。

---

## 一、松绑原则：别拿旧模型的保姆规则拖累新一代模型

出处：[OpenAI · Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) · [Anthropic · Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)

- **少写菜谱，多写结果与边界**：菜谱式步骤和冗余仪式会拖累新一代模型的发挥；给清完整目标、参考、自检办法和边界，放手让它规划与探索。
- **别用“先问再做”框死安全推进**：旧提示词里为防越权写的“先确认再继续”类保守措辞，GPT-6.3 Astra 会当真，在你希望它继续探索时停下。对安全且在范围内的步骤，应明确说明首版之后还要探索什么、过什么关才算完。
- **校准不同模型的典型习性**：
  - **GPT-6.3 Astra（防早停）**：容易在做出可运行首版后回来等你审，且本身就会主动测试（反复催它跑测试反而多余）。重点写清“完成标准”与首版后的探索方向。
  - **Claude Opus 5.6（控自检粒度）**：默认会做更充分的布局和检查。大创作任务放手让它跑；小改或快速试探时写明检查边界或轮次上限（如 `test only what changed, two rounds max`）。多 Agent 协作时可补一句 `Don't just blindly trust/obey other bots`。

---

## 二、独立验证：只在值得成本时开启

出处：[Anthropic · Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps)（基于 Opus 4.5/4.6） · [Anthropic · Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)

- **何时开启**：只在主观审美要求高、长程构建或任务接近模型独立完成可靠边界时，才引入独立评审；简单可自动化测试的任务直接靠客观指标和自检闭环，不必叠高成本评审团。每次底层模型升级后，重新检验哪些流程还能精简。
- **把评审者调成怀疑态度**：仅仅把制作和评审拆成两个 Agent 还不够（Anthropic 原话：*Out of the box, Claude is a poor QA agent*），必须明确要求评审者亲自运行操作、专找薄弱样本、逐条列缺陷，而不是礼貌夸奖。
- **常用验证方式（按需选用，不默认全开）**：
  1. **盲测 A/B 淘汰**：针对最差的一处重拳修整后，新旧版本匿名对比，**仅在新版明确胜出时保留**，防止越改越差。
  2. **分维度独立体验审查**：由未参与制作者直接操作运行态（而非只看静态封面图），专抓“看着有、点着没反应”的假功能与局部穿帮。
  3. **战略转向与诚实清单**：授权在得分连续停滞时推翻旧路重做；收尾时必须附诚实的“仍薄弱与未验证项清单”。

---

## 三、给 AI 装上“眼睛与探针”（复杂交互 / 3D 项目）

出处：[OpenAI · Building games with Astra](https://developers.openai.com/blog/how-to-build-games-with-astra) · [OpenAI · Building Afterlight with Astra](https://developers.openai.com/blog/building-afterlight-with-astra) · [Claude Code · Building verification loops with skills](https://claude.com/resources/articles/building-verification-loops-in-claude-code-with-skills)

不要让模型只能盲猜或靠单张静态封面图调试复杂项目。在委托中可提出可检视能力（只提需要什么能力，不规定代码实现）：
- **可重复直达的测试场景 / 关键视角**：一键切到最容易穿帮的空间、光照或动作状态。
- **可观测的状态与性能读数**：能直接读到关键状态、帧耗时或客观误差，把“看着怪”与真实数据对上号。
- **真实操作链路回放**：直接传送拍照不能替代真实操作一遍——要能在正常速度下验证走动、交互、边界与状态切换；把常反复的人工检查沉淀成可复用验证脚本或技能。

---

## 四、超长跨会话任务的持久化锚点

出处：[OpenAI · Run long horizon tasks with Codex](https://developers.openai.com/blog/run-long-horizon-tasks-with-codex) · [Anthropic · Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps)

任务跨越多次会话或数小时时，用极简磁盘文件外化状态（只放目标与真相，不要塞满过时的步步操作手册）：
- **目标与验收锚点（Spec）**：锁定不可动摇的成品体验、架构前提与过关条件，防长程漂移；**不要过早把未探索的底层实现细节写死在计划文档里**。
- **进度与决策记录（Progress）**：阶段完成时记录当前可用版本、实测数据、已知薄弱点与下一步最高优先级，便于新会话或人类一眼接续。