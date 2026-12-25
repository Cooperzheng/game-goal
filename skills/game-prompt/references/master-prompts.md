# 真实 SOTA 提示词原文精读与解剖

本文件收录业界最具代表性的真实 SOTA 创作提示词原文（均核自原始出处），用于在起草或改写提示词时校准**语感、画面密度、野心尺度、反馈精准度与自主迭代闭环**。只学习表达思维与结构张力，绝不照搬原案例的题材与固定规格。

---

## 读案例时先区分阶段

| 来源 | 起草时可以继承什么 |
| --- | --- |
| [OpenAI · Afterlight](https://developers.openai.com/blog/building-afterlight-with-astra) | 最初是废弃建筑、低角度日光、身体摄影机视角和浏览器实时渲染。泳池是体验首版后加入的。文章末尾的泳池提示词是复盘示例。材料重复、反射和运动问题属于迭代反馈。 |
| [OpenAI · Void Explorer](https://developers.openai.com/blog/how-to-build-games-with-astra) | 从玩家能否真正抵达所见之处出发，把宏观愿景变成可检验的体验承诺。给出必要前提，用图校准风格，允许执行者提出架构。 |
| [Anthropic · Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/) | 把完整问题、原始材料和检查结果的办法交给模型，按任务价值决定复核深度。 |
| [Anthropic · Harness Design](https://www.anthropic.com/research/harness-design-long-running-apps) | 案例中规划者追求有野心的产品结果、交付范围和高层设计，避免过早锁死技术细节。独立评审需要明确的判断依据。 |

以下长篇原文、示例和点评用于按需查证。初稿只选会改变成品判断的细节。个案中的夸张倍数、具体技术和复核轮数都不构成通用要求。

## 一、OpenAI · Afterlight（GPT-6.3 Astra 浏览器写实 3D 游戏）

出处：[Building a photorealistic browser game with GPT-6.3 Astra](https://developers.openai.com/blog/building-afterlight-with-astra)

### 1. 作者复盘后最推荐的起手提示词（原文）
```text
Build me the most photorealistic first-person experience you can get running in a browser. I want to see how far we can push a custom game engine with HDR and a global illumination system built from first principles.

I’m imagining an abandoned municipal swimming pool. It’s been empty for years. Broken tiles, graffiti, a little water left in the deep end, traces of people who’ve been living there. It’s filthy. But outside it’s a beautiful sunny day, late in the afternoon. Low sunlight comes through the broken windows and holes in the roof. I want to see it hit the wet tiles and light up a wall the sun never touches.

I want to feel like I’m walking through this place with a body camera. Let me walk right up to things, look down at my feet, and turn around. The view back into the room should be just as convincing as the opening shot.

Study real photos for scale, materials, and light. Build the scene in code. Work out what you can bake ahead of time and what needs to react as I move.
```
**为什么神**：
- **野心直接顶格**：“the most photorealistic... how far we can push... built from first principles”——把 SOTA 模型的探索欲彻底点燃。
- **一句话写透物理奇观**：不空谈 GI 术语，而是写“低角度夕阳打在湿瓷砖上，把一面太阳永远直射不到的墙照亮”——既有极强画面感，又直接成了肉眼可验的物理测试题。
- **360° 身体在场测试**：walk right up / look down at my feet / turn around，直接封死“只骗开场一个封面镜头”的偷懒路径。
- **给探索空间而非菜谱**：最后一句“Work out what you can bake ahead of time and what needs to react as I move”把架构决策留给模型——结果 Astra 自主发明了“C++ 路径追踪预烘焙光图 + 实时水洼平面反射 + GPU 单次反弹手电”混合引擎。

### 2. 实际制作中的初始提示词（删节整理原文）
```text
Build a photorealistic first-person scene in the browser with global illumination and high dynamic range (HDR). I'd like an abandoned building with graffiti and signs that people have been living there. It's golden hour outside. Sunlight comes through broken walls and windows and lights up parts of the interior.

It should feel like walking around with a body camera. Start in an empty project and leave the neighboring projects alone. Use reference images, inspect what you render, and split up the work among agents where it helps.
```
**关键细节**：项目边界写得干脆（“Start in an empty project and leave the neighboring projects alone”），并直接授权用参考图、亲眼看渲染结果、按需拆给子 Agent。

### 3. 试玩后的高杠杆迭代反馈（原文精选）
- **拉平洞外远景与主空间工艺**：
  > Put as much detail into modeling the yard I can see through the hole in the wall as you put into the pool. It should be just as cluttered out there.
- **消灭贴图重复 + 追物理反光变化**：
  > The wall textures are too repetitive. We need a lot more variation. And can we give the tiles a proper glossy finish? I want to see how they reflect the light as I walk past.
- **敢于 100 倍拉升细节密度**：
  > Can we have 100 times as much clutter and rubble?
  *(结果：Astra 写了 240 万碎片的 LOD 碎片生成器，脚下能看清每一块碎瓷片同时不拖垮帧率。)*
- **清晰度与 4K 真实渲染**：
  > Can you make the picture crisper? It looks scaled down on my 4K display. I also want the tiles to look more photorealistic, especially the way they reflect light.
- **截图 + 移动轨迹定位动态 Bug**：
  > The light blinks in this corridor as I walk in and out.
  *(作者复盘建议：发这类截图时写清你在往哪走、朝哪看，并让它保存机位、修完沿同一动作复验。结果 Astra 写了跨门 10 微米双帧对比回归测试。)*
- **重大拓展先推演体验再动手 + 克制声景 Brief**：
  > Walk me through the transition and what I'd see and hear room by room. I want it pristine, full of pool toys, and increasingly eerie. Don't implement it yet.
  > Rework the sound in both areas. No music, and nothing physically hunting the player. I want to hear the pool, the machinery, and once in a while a strange cracking sound.
- **跨空间浪漫加码**：
  > I'd love a pool with a mosaic skylight that casts colored light throughout the room, with sculptures, stone columns, and marble.
  *(提示：若日后想要动态昼夜或可破坏墙体，这类会颠覆烘焙架构的前提必须写在第一轮提示词里。)*

---

## 二、OpenAI · Void Explorer（GPT-6.3 Astra 开放宇宙游戏）

出处：[Building games with Astra](https://developers.openai.com/blog/how-to-build-games-with-astra)

### 1. 从玩家体验出发的初始 Brief（原文）
```text
Everything I can see should be reachable. Keep the distances real, then make travel work through scale and speed. I want to fly from space into a planet's atmosphere and down to the ground. Planets can be as large as Earth, so we'll need procedural terrain and a chunked renderer.
```
**为什么神**：用一句不可妥协的体验原则（“Everything I can see should be reachable”）直接立住游戏灵魂——星星不能是背景贴图，星球不能靠切关加载。

### 2. 用概念图先行对齐审美与资产（原文）
- **风格纠偏**：
  > This is a little too simplistic now. We need a middle ground: better colors, neon light, and more contrast that evokes deep space. Show me what it looks like at high speed, with stars and dust around the ship.
- **重做核心 3D 模型前先出多角度图**：
  > Generate clean views of this ship from several angles. Pay attention to the front and rear wings. We'll use those images to remake the 3D model. I don't like the joined, rounded wings on the current model.

### 3. 把游玩体感、视觉与性能合在一起追问（原文）
- **体验 + 物理 + 流式加载联动**：
  > When I approach almost parallel to a planet, I can still come in too fast, and the planet nearly disappears while terrain loads. We need to fix the speed curve and terrain streaming together. Could atmosphere soften the transition between distant LOD and detailed terrain? The planet should never disappear during the approach.
- **视觉断层 + 性能瓶颈联合诊断**：
  > Can you look at how we load and render a planet as I fly from space toward the ground? The distant globe and detailed terrain don’t look consistent, and the transition is jarring, especially when the colors change. I want to understand what causes those visual jumps and where we can reduce the work needed to load more detail, so the descent looks better and runs smoothly.

---

## 三、数字生命卡兹克 · 圆明园与 24 小时 3D 创作（GPT-6.3 Astra + Blender）

出处：[24 小时复原圆明园/清明上河图/太空电梯](https://www.woshipm.com/ai/6510236.html) · [圆明园完整制作工作流](https://www.woshipm.com/ai/6512324.html)

### 1. 首轮圆明园完整提示词（原文）
```text
使用Blender，以照片级真实的质量，完整重建1860年被毁前的圆明园。尽可能搜集相关历史文献、建筑图纸、地图、绘画和学术复原资料，尊重史实，不能有任何的史实错误，精确还原当时的建筑、园林、水系、室内陈设及自然环境。最终目标制作一段1分半的4K电影级漫游视频，我希望最终效果仿佛真的有人带着现代电影摄影机穿越回了1860年的圆明园。开头有一个现状和往回穿越的那种电影和时间回溯感。

极致追求建模、材质、光影和环境的真实感，彻底消除电子游戏感和廉价CG感。研究如何让场景更加真实，并付诸实践，重新渲染。启动多个独立的子Agent，将视频的不同片段交给它们，让它们判断画面是真实摄影还是计算机渲染，并解释原因。根据反馈不断修改、渲染、审查和迭代，直到子Agent已经很难区分这些画面与真实摄影。在通过子Agent的测试之前，不要主动结束任务，充分利用持续模式所提供的时间和计算资源。最终交付完整的Blender工程和渲染视频。
```
**为什么神**：
- **拍摄假设一锤定音**：“仿佛真的有人带着现代电影摄影机穿越回了 1860 年的圆明园”——一句同时锚定年代、真实感、镜头语言与情绪震撼。
- **倒逼一手考据**：要求尽可能搜集文献图纸后，Astra 真的去翻了十二兽首形制、故宫铺地论文、《凯宴图》铜炉，甚至考证出 1860 年喷泉因失修已停喷。
- **图灵测试式独立对抗审查**：把不同片段丢给未参与制作的独立子 Agent 盲判“真实摄影 vs CG”并解释破绽，在通过测试前禁止主动结束。
- **交付世界而非仅仅视频**：同时交付完整可编辑的 Blender 工程——以后可以任意换机位、让汴京落雪、把圆明园改成夜景，甚至导进虚幻做游戏。

### 2. 成熟工作流中的模块化拆法（原文摘录）
在完整工作流中，作者把**前哨基建**、**世界愿景**、**自主迭代闭环**、**导演审美反馈**和**逐级渲染**拆成清晰的不同对话：
- **世界愿景（含史料与推定边界）**：
  > 使用Blender，以照片级真实的质量，完整重建1860年被毁前的圆明园，包括圆明园、长春园和绮春园。尽可能搜集相关历史文献、建筑图纸、地图、绘画和学术复原资料，在尊重史实的基础上，精细还原当时的建筑、园林、水系、室内陈设及自然环境。缺乏史料依据的部分，需要明确区分历史复原与合理的艺术推定。最终，我希望基于这个完整的三维世界，制作一部4分钟、4K画质、一镜到底的漫游影片。我希望它看起来，仿佛真的有人带着一台现代电影摄影机，穿越回了1860年的圆明园。
- **通用自主迭代与独立审查闭环**：
  > 开启持续迭代的制作流程，充分利用你的多模态理解能力和子Agent能力，自主完成创作、渲染、自审、修改和复验。根据项目需要，安排不同专业方向的子Agent进行独立审查，包括模型结构、材质、光影、空间关系、动画、真实感、美术风格等。每完成一个阶段，都必须实际渲染画面，从多个角度检查自己的作品。涉及动画和运镜时，需要通过连续画面进行审查。发现问题后，自主修改并重新验证，持续提高作品质量。整个项目必须建立在完整、真实、可自由探索的三维空间中，所有资产应经得住多角度观察。如果遇到现有技术或工具无法解决的问题，可以自主研究解决方案，甚至编写新的工具来解决问题。不要满足于一个勉强可用的结果，充分利用持续模式的时间，不断迭代和打磨作品。定期向我展示阶段性的实际成果，并记录制作进度、发现的问题和后续优化方向。常规技术问题自主解决，涉及重大创意和审美方向的决策时，由我进行判断。最终保留完整、可编辑、可持续迭代的Blender工程和相关资产。
- **导演级直觉审美反馈（不瞎指点技术参数）**：
  - 「现在整个画面最大的一个问题，就是太像游戏了，我希望你去分析，到底是哪些地方导致了这种感觉，然后逐一去解决。」
  - 「我希望能看到更多宏大的场景，能让我真正感受到整个世界的规模，而不是一直盯着眼前的某一栋建筑。」
  - 「这个画面我觉得不够美，再想想办法。」

---

## 四、Anthropic · Getting the most out of Opus 5.6

出处：[Getting the most out of Opus 5.6](https://claude.dev/blog/getting-the-most-out-of-opus-5-6/)

### 1. 把普通表格升维成“精装绘本”的初稿与 5 条神级跟进（原文）
```text
Build our community garden's planner as a Claude Sheet, from notes.txt and beds.csv.
The first thing a volunteer sees is one big cell for the week and, beside it, a gorgeous illustrated picture of our garden: every bed to scale and in its real place, north at the top. They type a week and the whole picture redraws: bare soil, seedlings, full growth, harvest. Each crop should be recognisable from its picture alone, and you should feel the season change around the beds too. Going from one week to another should be obvious and delightful within a second.
Make it look like a double page from a beautiful picture book, not a diagram: sharp, rich and full of light, with real depth, and lots of small things to discover. Never bland, fuzzy or muddy. Beside it, three short lists: sow, growing, pick.
On other sheets: a season calendar and plant counts. Every derived figure is a live formula. A week that is blank, text or out of season shows a friendly message and never breaks the picture.
Set it to week 18. sheet_facts.txt says which files to save, what a Claude Sheet can do, and how to check yours.
Few words, large type, nothing crowded, clipped or overlapping. Everyone and everything is fictional, so use no real brands, logos or landmarks, and don't invent any figures.

--- Follow-up ---

This is lovely. Let's take it further.
1. Make every crop look good enough to eat. Bigger, closer, glossy and ripe at harvest, so each one is obvious at a glance, even on a phone.
2. Give each part of the season its own light and mood: frost and long shadows in late winter, blossom and a passing shower in spring, high bright sun in summer, gold and low light at the end. You should know the time of year before you read the number.
3. Add a dozen little stories that move on as the weeks go by, the kind a child would go looking for.
4. Cleared beds should look cared for, not dead.
5. The panel on the left should look as finished as the picture.
Then go through weeks 8 to 30 in order at full size. Fix anything crowded, clipped, floating or overlapping, and any two neighbouring weeks that look the same. Keep the facts, the formulas and the friendly messages working as they do now.
```
**为什么神**：
- **跨界审美降维打击**：哪怕是电子表格，也用“像精美绘本双页而非图表”“不用读数字光看光线和气氛就知道是哪一季”“加十几个孩子会去寻找的跨周小故事”把平庸需求点化成艺术品。
- **反平庸 + 无死角巡检**：“清空的菜畦要显得被照料，而不是死寂”“左侧面板完成度配得上主画”“逐周全尺寸巡检，杜绝相邻两周雷同与穿插”。

### 2. Alex Albert 的 3D 场景自主迭代与挑剔审查提示词（原文）
```text
Get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and fix whatever looks worst. If it's interactive, play with it like I would.

When you think you're done, treat that as your first draft. Have a fresh subagent critique it like a picky expert would, and then take another full pass. At the end, tell me what's still weak or what you couldn't check.
```
**为什么神**：短短 5 句话，直接解决长任务最致命的三大顽疾——不做首版就停、自评宽容、以及报喜不报忧。恐龙 3D 演示还叠加了**盲测 A/B**：独立子 Agent 挑出最假的一处，修完后把新旧画面匿名盲测，只有新版赢了才保留。

### 3. 开放目标 + 实测闭环（工程/算法类原文）
- **国际象棋（不写实现方法 → 模型自己发明自博弈训练小神经网络）**：
  > Implement a strong chess engine. The rules are in RULES.md in your workspace, and you have one hour, after which the workspace is scored as it stands.
- **性能优化（先测量、抓最大头、不破测试）**：
  > Converting long documents with this library is slow. Find out why. Measure it first, then fix the biggest cause. Keep a change only if it's clearly faster and every test still passes, and show me the times before and after.
- **多源资料核对**：
  > Also tell me what in the drawings doesn't match up.
- **红/蓝笔圈图局部修改**：
  > Their markup is /work/inputs/turn3/mech_markup.png: blue marker on a print of sheet 1 of the housing drawing you already have. Whatever is not marked stays as it was... "Keep the torque" on the markup means what it says: every number in the pass list stands. The pass list is the same as in the last request...

---

## 五、Anthropic · Harness Design 的 4 维主观审美标尺与跃迁原则

出处：[Harness design for long-running application development](https://www.anthropic.com/research/harness-design-long-running-apps)

当任务由主观审美主导（UI、网页、视觉、创意软件），用具体原则把“好不好看”变成分明可判的维度，且**重押前两项**（模型后两项默认就能及格，但没有外力推动极易产出无聊模板）：
1. **整体气质（Design Quality）**：颜色、字体、版式、图像和微细节是否融合成一种不可替代的情绪与身份，而非零件拼盘？
2. **原创度（Originality）**：是否看得见人类设计师级别的刻意选择？套用默认组件库、白卡片配紫渐变等典型 AI 套路一律判败。
3. **工艺基本功（Craft）**：层级、间距、对比度、对齐与色彩和谐度没有硬伤。
4. **真实可用性（Functionality）**：所有核心交互都是真实现的深度功能，绝非只能看的静态假壳（display-only stub）。

**战略转向授权**：在多轮评估中告诉模型——如果得分稳步上升就继续精修；如果当前方向遇到审美天花板，允许彻底推翻重做一种全新的表达方式（该研究中，荷兰美术馆网页在第 10 轮直接抛弃传统暗色滚动页，跃迁为 3D CSS 透视展厅与穿门漫游）。
