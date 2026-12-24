---
title: 用 AI 做小游戏：从创意到发布完整指南
lang: zh-CN
date: 2026-12-24
publish: true
author: azrng
isOriginal: true
category:
  - ai
tag:
  - 小游戏
  - AI创作
---

# 用 AI 做小游戏：从创意到发布完整指南

> 本文由两份未提交资料合并整理：
> 1. 面向 AI 协作的小游戏开发资源笔记（11 步工作流、提示词、工具、案例、渠道）。
> 2. αPop 在 IDC 2026 的演讲《怎样做出有原创性的游戏策划案》中文编译（Game Makers 报道）。
>
> 方法论部分回答「做什么、为什么好玩」，工作流部分回答「怎么和 AI 一起做出来」，最后给出可落地的技能拆分。

---

## 目录

1. [方法论：αPop 的原创性策划](#一、方法论-αpop-的原创性策划)
2. [AI 小游戏 11 步工作流](#二、ai-小游戏-11-步工作流)
3. [提示词模板](#三、提示词模板)
4. [推荐工具](#四、推荐工具)
5. [教程与实战经验](#五、教程与实战经验)
6. [网络案例与灵感清单](#六、网络案例与灵感清单)
7. [群友作品](#七、群友作品)
8. [渠道与发行：抖音小站](#八、渠道与发行-抖音小站)
9. [技能拆分：minigame-make 与 minigame-qa](#九、技能拆分-minigame-make-与-minigame-qa)
10. [参考链接](#十、参考链接)

---

## 一、方法论：αPop 的原创性策划

αPop 做过系统工程师，在 LEVEL-5 当过程序，后来独立开发，一人兼任导演、程序和编剧。其团队作品《Million Depth》以地下 100 万层为目标，Steam 好评率 93%，下载 34,000+。这套方法论来自他在 IDC 2026 的演讲。

### 1.1 原创性是什么

原创性不等于每个零件都没人见过。把现成玩法重新组合，或者换一种呈现方式，一样能做出来。

- **8 号出口** ＝ 找不同 ＋ 在循环的地下通道里边走边确认。
- **MECCHA CHAMELEON** ＝ 变身躲猫猫（Prop Hunt）＋ 在自己身上画画来伪装。藏身地点、姿势、画功一起构成新的捉迷藏。

拆开看都是旧零件，合起来是没见过的体验。

### 1.2 为什么需要原创性

每年上线的游戏多到数不清。没有原创性的游戏可以被别的游戏代替，玩家会在完成度、内容量、价格、知名度上横向比较，只有最好的那个被选中——独立游戏赢不了原作和大厂。

有原创性的游戏无可代替，没人能跟它比，「想玩就只能玩这个」。原创性的意义，是让你从一开始就不被拿来比较，这也是小团队独立游戏独有的打法。

### 1.3 原创性该做在哪一层：五层乐趣模型

αPop 把乐趣从浅到深分成五层：

| 层级 | 名称 | 说明 | 做原创的结论 |
| --- | --- | --- | --- |
| 1 | 看着、听着就好玩 | 预告片/美术/音乐的第一印象 | ✕ 只做这层等于换皮 |
| 2 | 上手就好玩 | 手感、操作反馈 | △ 手感能做出差异，但预告片看不出；该往舒服里调，不必求新 |
| 3 | 玩起来好玩（编排出来的乐趣） | 把基础玩法组合、重新编排：关卡设计、成长、剧情、体量等 | ◎ **原创性应该做在这里** |
| 4 | 基础玩法本身的乐趣 | 离大脑最近的玩法：找不同、躲子弹、挡子弹 | ✕ 在这里出新等于发明一种新的根本乐趣，几乎不可能 |
| 5 | 大脑本能觉得好玩 | 爽、可爱、幸福 | ✕ 很难控制 |

结论：

- 第 1 层做原创，只会做成换皮：外观不同、内核相同。
- 第 2 层该调手感，别拼原创；为了标新立异去改手感没有意义。
- 第 4、5 层不是想做就能做出来的。
- **原创性要做在第 3 层**：靠基础玩法的组合和巧思。

### 1.4 怎么做出原创性

前提仍然是游戏本身好玩。αPop 的做法是：**策划阶段先做到七成好玩，剩下三成靠原型试玩、改掉不满意的地方来补。**

满分 100 分，至少 70 分要在策划案里做出来，原型再拔高才够得着 100；策划案只有 30 分，原型再改也到不了。

改的时候别只当打补丁，要想「怎么改能让游戏反而更好玩」。**一个点子如果同时解决好几个问题，它往往就成了这款游戏独有的机制**，原创性就是这么长出来的。

- 1 个问题 → 1 个对策 ＝ 打补丁。
- 多个问题 → 1 个机制 ＝ 容易成为游戏特色。

原型试玩不好玩时：① 把不好玩的原因一口气全列出来；② 用尽量少的机制一起解决。

### 1.5 策划的四种起点：A / B / C / D

撑起七成乐趣的是两样东西：**主题**，和**够尖的机制**。主题 ＋ 够尖的机制 ＝ 核心乐趣（也叫「概念」「乐趣本质」，关键是定义别含糊）。

| 起点 | 含义 | 做法 |
| --- | --- | --- |
| A 主题先行 | 从想表现的题材入手，比如「猫」「亲情」 | 提问：「只有这个主题才成立的玩法是什么？」——主题「猫」→ 把桌上的东西挨个推下去、当上猫老大扩张地盘 |
| B 机制先行 | 先想到一个好玩的玩法，再往外扩 | 提问：「什么主题最能把这个玩法衬出来？」——机制「把影子剪下来当道具」→ 操纵影子的忍者/影之魔导士 |
| C 整体感觉先行 | 先有「想做这种感觉的游戏」，再慢慢落地 | 多推几轮，摸到主题或够尖的机制后，转到 A 或 B |
| D 模仿型 | 从模仿某个作品入手 | **别选**：越打磨越像原作，最后玩家会问「那直接玩原作不就好了？」 |

- A 和 B 是一对，都是用提问去补齐缺的那一半。光靠主题做原创需要很强的美术支撑，难度高；机制只要够尖，本身就是原创。**不管走哪条路，想机制的时候都是最容易出原创的时候。**
- 走 B 要当心：机制不够尖，就会滑成 D。
- C 要先把脑子里的感觉落地。例：「把俳句的美变成看得见的东西，拿来战斗的游戏」→ 舞台设为架空明治时代的俳句会，俳句写得越美攻击力越高 → 战斗太常见，改成「美＝受欢迎」的世界里立志成为万人迷的俳人 → 给美打分，连「吟诵」也做成玩法 → 够尖的机制。

### 1.6 进阶：主题和机制做乘法，别做加法

机制是「把影子剪下来当道具」，主题选忍者，只是加法，没有乘起来。

换成「傍晚回家的路」：天越晚影子越长，能剪下来的道具越大；太阳一落山影子没了，时间限制也就有了。主题和机制一下子咬上了。

咬得紧还有好处：**别人只抄机制，抄不走游戏的魅力。**

《Million Depth》的三重相乘：

- **武器拼装**：随手画的东西直接变成武器，应该很好玩 → 主角可以自由打造武器。
- **设定**：主角是天才少女，什么都做得出来。
- **剧情**：天才少女和普通女孩本是同一个人，借世界线放大两人的反差。

再叠一层「中弹武器会坏」：怎么实现、怎么表现这两个难题，用小方块拼武器一起解决，还意外多出一份武器一块块崩落的爽感。为了放大这份爽感，又加「武器坏得越多，敌人子弹威力越弱」——原本的惩罚变成收益，玩家甚至愿意主动扛子弹。

试玩后又冒出三个问题：战斗太快来不及体会武器崩坏；高速动作本身就难；拼武器成了自嗨、实战用不上。解决它们的是同一个机制：**玩家动，世界才动；手一停，世界就停。** 于是能细细感受武器一块块被打碎、不用拼手速可以慢慢想、拼装形状有了实战意义。

方法总结：**先让主题和够尖的机制相乘，再用尽量少的机制一次解决多个问题。咬合点再小也没关系，攒得越多，别人越难抄。**

### 1.7 什么才叫抓人

大家常说独立游戏要「尖」，但光是尖，既不等于是原创，也不一定抓人。

反例：「婴儿用电锯拯救世界」。噱头日语原话叫「出落ち」——亮相那一下就把劲儿用完了，后面没东西。婴儿 ＋ 电锯 ＋ 拯救世界，看不出是什么玩法，也看不出为什么非得是婴儿（小、弱、一哭大人就围过来，这些特点一个没用上，换个主角照样成立）。它能吸引一瞬间，主播爱拿来做节目，但很难转化成销量。

抓人 ＝ 勾起一部分人的兴趣，让人想去「了解一下」「上手试试」「买来玩玩」，对游戏来说能对上某类玩家的胃口更好（戳中 XP）。

关键在于让人一看就能脑补出怎么玩。改法：

- 用好电锯：「婴儿抡着沉重电锯」——控制不住电锯本身就是玩法，蹒跚学步 × 沉重电锯咬得上。
- 用好婴儿：「用哭声操纵大人」——「哭」这个动作就是核心机制，能想象出操纵大人的玩法。

「100 万层」这个词本身就够猛。说成爬塔，看不出非爬不可的理由；说成「探寻潜藏在地球地下 100 万层的未知」，人自然会想到地底生物、没被发现的文明，「下面到底有什么？」就成了往下走的理由。**光词猛没用，得让人看出「为什么想玩」。**

αPop 的总结：**原创性，是主题和够尖的机制碰在一起，生出的只有这款游戏才有的体验。**

---

## 二、AI 小游戏 11 步工作流

核心原则：**先验证核心循环，再包装；每个阶段有明确门禁，不通过不进入下一阶段。**

### 阶段 1：找选题和玩法

从 X、短视频、生活里找能转化成玩家操作的体验。先看哪些题材已经吸引了观众，再想能不能把它变成玩家亲手做的事，比如洗地毯、咖啡拉花、直播鉴宝。

- 用樱井政博的游戏设计方法和「紫牛理论」发散点子。
- 原帖题材清单还包括：外卖模拟、网约车模拟、只用一只手挑战、拔腿毛、打铁、修马蹄。
- 筛选时先想清楚**玩家会动手做什么**，再判断题材值不值得做成小游戏。
- 用 αPop 的 A/B/C 起点（避开 D 模仿型），让主题和机制相乘，而不是简单拼接。

**门禁**：能用一句话说清「玩家反复做什么动作、获得什么反馈、为什么想再来一次」。

### 阶段 2：先验证核心循环

只做灰盒原型，打磨「行动 → 反馈 → 奖励 → 新目标」。检查目标是否清楚、同一操作反复做是否依然有趣。边玩边反馈，再调整机制、数值和游戏深度。

- 先验证循环，再做包装。
- 一个机制尽量同时解决多个问题。
- 策划阶段先做到七成好玩，原型补剩下三成。

**门禁**：脱离美术和音效，纯灰盒也能让人连续玩 3–5 分钟不想停。

### 阶段 3：新手引导与弱引导

在灰盒阶段就把引导当玩法的一部分设计，特别是交互类操作（拖动、滑动、长按）。

- 新手期和玩家卡住时给必要引导，但只做**弱引导**，不做锁死输入的强引导。
- 优先用画面与关卡本身、环境暗示、动作示范（半透明手势或虚影）和简短提示。
- 玩家学会即撤。

**门禁**：新玩家不看说明也能完成第一次核心操作。

### 阶段 4：设计难度曲线

采用渐进式披露，一次只引入一个新要素，按「引入 → 练习 → 变化 → 检验」推进。

- 让玩家增长的理解与能力对应更大的难度和更复杂的策略。
- 避免单纯靠堆数值拉难度。

**门禁**：每个新要素都有独立练习段，失败原因可归因到玩家可学习的操作。

### 阶段 5：统一画面和 UI

核心循环、引导和难度验证后再补资产。参考经典成熟游戏的配色、构图、线条和界面层级，先定风格规范，用同一视觉语言做场景和 UI。

- 找与自己游戏风格接近的知名游戏作为方向参考。
- UI 风格必须统一，整体画风才好看，改游戏的动力也更大。

**门禁**：所有界面共用一套颜色、字体、圆角、间距和图标语言。

### 阶段 6：为里程碑设计庆祝演出

给得分、连击、过关、破纪录、失败等关键节点设计分级的正反馈庆祝演出。

- 演出强度与事件大小成正比。
- 让玩家清晰感受到进展，且不打断操作节奏。

**门禁**：每个里程碑都有可感知的视听反馈，且不会让玩家失去控制感。

### 阶段 7：补齐声音

- 音效用 ElevenLabs API 离线制作。
- 配乐在浏览器登录 Suno 制作。
- 把声音放回实际游戏检查操作与结果反馈，配齐静音开关并做好音量配平。

**门禁**：关键操作、成功、失败、里程碑都有对应音效；静音和音量控制可用。

### 阶段 8：按精度选择图像与动画素材

- 默认优先用代码生成适合程序绘制的图像和动画。
- 需要精细表现时再用图像生成工具。
- 全部遵守阶段 5 的风格规范。

**门禁**：新增素材与既有风格一致，无明显分辨率、描边、光照方向冲突。

### 阶段 9：按迪士尼 12 原则检查动画

用迪士尼动画十二原则逐条检查所有动画的预备动作、节奏和结果反馈，确保玩家能看清每一次交互与变化。

**门禁**：关键动画能通过 12 原则抽查，尤其是预备动作、跟随动作和节奏。

### 阶段 10：低端机性能优化

上线前必过。

1. 先定目标机型和帧率。
2. 用低端真机或浏览器 4 倍以上 CPU 降速测出基线数据。
3. 用「PUA AI」的方式逼它全面排查瓶颈，并要求每一项优化都给出改动前后的测量数字，拿不出数字的不算。
4. 重点排查：每帧内存分配与对象池、离屏缓存与合批绘制、分辨率及同屏数量上限。
5. 准备自动降级档：降级只降表现，不改玩法和判定。

**门禁**：目标机型达到目标帧率，每项优化都有前后数据。

### 阶段 11：请 AI 按专业标准复盘

用 Felix Rieseberg 的「雄心原则」四问复盘：

1. 说出此领域顶尖专业人士会做、而我未要求的事情。
2. 指出他们会从哪些最原始素材开始，而不是那些已经为我消化处理过的内容。
3. 列举他们将使用的具体方法和工具。
4. 说明除了你或我，还有什么能证明结果是正确的。

把答案重写成下一轮明确的修改提示词，再进入迭代。

**门禁**：复盘产出可执行的修改清单，而不是泛泛而谈。

> 流程可按项目调整。成品仍需自己反复试玩打磨、录屏征求意见、找人实测迭代。同一题材不同创作者的理解能做出不同体验，不要怕分享创意被抄袭。

---

## 三、提示词模板

### 3.1 一口气拉高质量（Alex Albert）

Anthropic 的 Alex Albert 分享的高质量通用后缀提示词，用来让模型先对照参考跑通初版，再把主要时间花在渲染自检、亲自试玩、推倒重做和让无上下文子代理挑刺上。

```Markdown
I want this to be at the level of quality where someone who does this for a living would be impressed. You have as many hours as you need and I'd like you to take your time. I won't be around to answer questions so make the creative calls yourself.

Start by studying references of the real thing and get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and compare it to your references. Check back-to-back frames for flicker and strange motion. If it's interactive, play with it like I would. Fix whatever looks worst and then look again.

I'll notice small details like if one tree or the water in the background looks fake. If something still looks off after a few tweaks, it's fine to throw it out and rebuild it.

When you think you're done, treat that as your first draft. Have a fresh subagent critique the frames like a picky expert would and then take another full pass.

Use quick previews while you work and leave enough time for a really sharp final render. Look over that final version too and tell me what's still weak or what you couldn't check.
```

中文版：

```Markdown
我希望成品的质量达到能让业内专业人士眼前一亮的水平。你需要多少小时都可以，慢慢打磨。期间我不会在旁边回答问题，创意上的决策你直接自己拿主意。

先研究真实事物的参考资料，把端到端的粗糙版本先跑通；之后把大部分时间花在审视和打磨成品上。渲染出来放大看，和参考资料逐一对比，检查相邻帧有没有闪烁或怪异动作；如果是可交互的作品，就以玩家的视角亲自试玩。先修掉看起来最糟的部分，修完再看。

我会留意很细的瑕疵，比如背景里某棵树或水面看起来很假。如果某个部分微调几次还是不对劲，可以直接推倒重做。

当你觉得已经做完时，只把它当成第一版初稿。让一个全新的子代理像挑剔的专家一样审视每一帧，然后再完整迭代一轮。

制作过程中先用快速预览，把充足时间留给高清晰度的最终渲染。最后再通检一遍成品，如实告诉我哪些地方依然薄弱，以及有哪些部分是你没能验证到的。
```

### 3.2 低端机性能优化（10 倍提升追问）

上线前用于逼 AI 跳出局部微调、系统性彻查性能瓶颈，搭配「必须提供改动前后实测数据」的约束使用，防止 AI 凭空报喜。

```Markdown
嘿，我一个技术超强的工程师朋友看了看我们现在在做的东西，跟我说运行速度、流畅度大概能提升 10 倍，但我就是找不到这个提升。你能帮我看看吗？每一项优化请给出改动前后的实测数据，拿不出测量数字的不算。
```

### 3.3 试玩反馈入口

在游戏内加反馈入口，暂停场景并捕捉当时的上下文，方便 AI 定位关卡、数值和操作手感的问题。

### 3.4 樱井政博 + 紫牛理论（创意发散）

- 樱井政博 Skill：从 257 本《桜井政博のゲーム作るには》字幕整理出的游戏制作 Agent Skill，用于玩法创意与核心循环推演。
- 紫牛理论：在拥挤市场里做出「值得被谈论」的差异点，而不是更好一点的同类产品。
- 可替换为自己喜欢的创意方法论。

### 3.5 让 AI 先做最小可玩 demo

先让 AI 做一个最小可玩的 demo，只打磨核心循环，让核心循环有趣；此时不要急着上美术、音效和剧情。

---

## 四、推荐工具

### 创意与开发

- **游戏开发提示词速查表**：收录 34 条提示词，覆盖 3D 与渲染、游戏手感、系统和性能等方向。https://gamedev-cheatsheet.com
- **SpriteCook**：用文字提示生成像素角色、道具、地块和纹理，可继续做逐帧动画并导出给 Godot、Unity 等引擎。博客含素材处理和玩法实现教程。[教程](https://www.spritecook.ai/blog) · [文档](https://www.spritecook.ai/docs)
- **Sprite Fusion / pixelfx**：让 Claude 先用代码做几版像素特效，渲染成短视频对比，选定方向后逐项打磨。[制作文章](https://www.spritefusion.com/blog/how-to-make-good-pixel-art-effects-with-claude) · [开源特效库](https://www.spritefusion.com/pixel-art-vfx) · [pixelfx Skill](https://github.com/patch-gg/pixelfx)
- **Aniwaffle**：面向角色和实时对话的日语语音合成工具，可调节情绪，加入笑声、叹气等声音，适合给 NPC 和互动角色配音。https://aniwaffle.com/
- **sprite-stacking Skill**：把像素图的顶视、侧视、正视和背视图重建为体素，再切成水平图层，叠出可旋转的伪 3D 精灵，可导出 16 方向 PNG。https://github.com/danielwh2/sprite-stacking
- **Ink Studio**：用代码制作像素风 3D 资产的工具包，基于高斯泼溅，支持造型、关键帧动画和布料等物理模拟。https://github.com/siliconjungle/shapeshift-labs-ink-studio
- **GLSL Studies**：面向 WebGL2 的程序化图形示例库，覆盖织物、毛发、冰川地形和大气光学等效果。https://github.com/gokayfem/glsl-studies

### 美术与素材

- **Lospec**：像素美术资源站，可浏览和下载调色板、查找教程和作品参考，也提供像素图缩放、旋转和抖动图案生成工具。https://lospec.com/
- **Image-to-Pixel**：浏览器里的像素化编辑器，可将图片或视频转成像素风，调整像素尺寸、调色板和抖动效果。https://tezumie.github.io/Image-to-Pixel/editor/
- **Rocketbox Motions GLB**：将 Microsoft Rocketbox 的 326 段人体动作捕捉整理成 GLB，包含待机、蹲姿和舞蹈等动作，MIT 许可。https://huggingface.co/datasets/codepawl/rocketbox-motions-glb
- **方舟像素字体（Ark Pixel Font）**：开源黑体风格像素字体，提供 10px、12px 的等宽与比例版本，覆盖拉丁文字及中日韩字形，SIL OFL 1.1。https://github.com/TakWolf/ark-pixel-font
- **Pixel Grove**：纯 JavaScript Canvas 编写的零图片像素动画素材库，4,000 个主题 × 5 种风格共 20,000 个 12fps 动画精灵，CC0 1.0 可免费商用，附 `llms.txt` 供 Agent 检索。[网页图鉴](https://goemon-labs.github.io/pixel-grove/) · [GitHub](https://github.com/goemon-labs/pixel-grove) · [llms.txt](https://goemon-labs.github.io/pixel-grove/llms.txt)
- **Iron Documents**：欧洲板甲研究资料库，重点覆盖 1350–1500 年，适合历史题材游戏的角色盔甲和装备美术参考。https://irondocuments.de/

### UI 与动效参考

- **Sakuga VFX**：可以直接点按、拖动和试玩的 UI 特效展厅，用弹性形变、烟尘、冲击线和漫画拟声字给控件加动画反馈。https://sakuga-vfx.vercel.app/gallery/
- **Aura Clash UI**：可试玩的格斗游戏风格 UI 展厅，用 WebGL2 实时渲染特效，共 12 个控件，可复制 HTML、JavaScript 和 Agent 提示词。https://aura-clash-ui.vercel.app/gallery/
- **Game UI Database**：游戏界面参考库，收录已发行游戏的 UI 截图和视频，可按界面类型、游戏类型、HUD 元素和配色筛选。https://www.gameuidatabase.com/

### 声音

- **ElevenLabs**：音效，可通过 API 批量生成。
- **Suno**：音乐，在浏览器登录后操作。

---

## 五、教程与实战经验

- **[从 360° 像素角色到可玩的 3D 场景](https://fofr.ai/monstera-pixel-to-3d)**：先用 Python 堆叠体素制作可旋转、可播放动作的像素角色，再生成多角度参考图，用 Blender 建模和制作关节，最后用 Three.js 和 WebAssembly 做成浏览器里可操控的 3D 房间。文末附两套提示词和 Agent 指令。
- **[怎样做出有原创性的游戏策划案](https://gamemakers.jp/article/2026_12_02_152567/)**：Game Makers 对 αPop 在 IDC 2026 的演讲报道。先让主题和核心机制相互支撑，策划阶段定下约七成乐趣，再用原型试玩找问题，尽量用一条规则解决多个问题。
- **[用 Claude Code 开发应用的 10 条实战经验](https://x.com/addyosmani/status/2132737146096353512)**：Addy Osmani 以自制浏览器滑雪游戏《Shred The Halls》为例，总结 10 条开发工作流：直接描述完整目标与游玩手感而非拆碎微操；通过固定随机种子、步进时钟和无渲染自动试玩为 AI 搭建自验证闭环（10 秒跑 36 局测平衡）；用可交互 Artifact 快速拍板手感；用无上下文子代理做对抗式找 Bug，并用 TLA+ 检查状态机存档边界，同时结合云端、本地 worktree 与定时巡检持续迭代。
- **[用 GPT-6.3 Astra 打造照片级浏览器 3D 游戏《Afterlight》](https://developers.openai.com/blog/building-afterlight-with-astra)**：OpenAI 开发博客复盘如何基于 Three.js 从零构建电影级光照的浏览器 3D 场景（含 C++ 路径追踪器预烘焙全局光照、GLSL 实时水洼平面反射与手电筒单次反弹、PBR 材质、WebGPU HDR 及 Web Audio 空间音效）。重点分享多条 AI 协作调优经验：先生成无高光漫反射贴图再由着色器控制粗糙度与菲涅尔反射；报 Bug 时附「截图 + 移动路径/朝向」让模型定位 z-fighting 或编写自动化浏览器回归测试抓跨门闪烁；先让模型逐房间推演方案再派子代理分工实现，文末附可直接套用的起始提示词。

---

## 六、网络案例与灵感清单

### 6.1 值得拆解的小游戏案例

- **[Neal.fun](https://neal.fun/)**：网页小游戏和互动实验合集，有《Infinite Craft》《The Password Game》等，适合参考怎样把一个简单规则做成让人愿意继续探索的体验。
- **[se-n.com](https://se-n.com/)**：日文小游戏合集，包含「今日一题」和多款短篇解谜，适合参考每日更新和轻量关卡的组织方式。
- **[I Can Make This Turn.](https://nkworks-games.com/sono-kado/)**：转动方向盘、踩踏板，驾驶长巴士通过越来越窄的街道，目标是零剐蹭，通关解锁下一条路线。
- **[変装の達人](https://hensou-tatsujin.pages.dev/)**：画出警卫的脸，靠手绘伪装通过守门人的审查，把自由绘画本身做成闯关操作。
- **[Ingrown Hair Picker](https://gamugamugames.jp/play/hojihoji/)**：把拔倒生毛做成浏览器小游戏：找到毛尖、夹住后慢慢拉，拉太快就会断，提供 60 秒挑战、每日题和不限时模式。
- **[Still Life, Glass](https://renee-du.github.io/play/glass/)**：点击或轻触打碎桌上的彩色玻璃瓶、杯子和盘子，支持开关声音和重新摆桌。
- **[世界で一番操作性が悪いゲーム](https://unityroom.com/games/badoperability)**：故意把操作设计得别扭，让摸索怎么操控成为挑战的一部分，页面设有通关用时排行榜。
- **[NO HUMANS ALLOWED](https://game.nekopunch.jp/nha/)**：以「仅限 AI 进入」为设定，把常见的「我不是机器人」反过来，要求访客证明自己是机器人。
- **[猫撫でシミュレーター](https://pet-the-cat.pages.dev/)**：用鼠标或手指沿着猫的头和背滑动就能抚摸，顺着尾巴往外划会把尾巴拉长，也能切换毛色。
- **[Unfold · 手绘立体书日记](https://x.com/duckwhocodes/status/2124169434998939918)**：翻开封面后房间像立体书一样逐页展开，点击软木板、冰箱门等位置写日记。[源代码](https://github.com/Dksie09/unfold)
- **[雨丝（Wet Denier Lab）](https://newtonquan-yusi.pages.dev/)**：观察水和织物互动的 3D 网页实验，点击泼水、按住拖动连续浇水，可切换细雨、慢动作和观察视角。
- **[フライパンバター](https://x282665.com/games/frypan-butter/)**：倾斜平底锅，让融化的黄油滑过锅底，依次涂满圆形、方形和心形三口锅，比拼完成用时。
- **[重ねてっと](https://tsuyatt.com/games/teto-stack/)**：移动、旋转并放下摆成不同形状的 Teto，在会随重量倾斜的底座上保持左右平衡，挑战堆叠高度。
- **[你的生日，我来猜。](https://nkworks-games.com/tanjoubi/?lang=zh)**：每答一题蛋糕就添上一样装饰，通过间接提问推算出生日期，最后把答案写在巧克力牌上。
- **[1 in 100 Billion](https://100bcards.com/)**：网页拆卡包游戏，把历史上曾活过的每个人都设定为一张卡，玩家开包收集人物，图鉴记录进度。
- **[パワーオセロ3D](https://x282665.com/games/power-othello-3d/)**：6×6 棋盘夹击翻子，落子冲击会把周围棋子震翻甚至弹出棋盘，支持人机、同屏和在线对战。
- **[Firewood Splitting Simulator](https://screen.toys/firewood/)**：拖动旋转木柴，点击劈开，用两个操作做出可反复把玩的互动。
- **[PaintSwirl](https://paintswirl.com/)**：用红、黄、蓝、白、黑五种颜料混出目标颜色，按色差评分，每日挑战三个目标色，也可练习模式无限调色。
- **[字弹 TYPEFIRE](https://www.bilibili.com/toy/hanzi-fps)**：用汉字构成 3D 场景的极简第一人称射击游戏，界面用「笔画」显示剩余弹药，支持局外强化和字库图鉴。
- **[まっすぐ釘打ち](https://unboring-studio.com/games/kugi-uchi/)**：锤子在钉子上方左右摆动，看准正上方落锤，敲偏会把钉子打弯，可按反方向敲回，但反复弯折会断。
- **[ラーメン外野亭](https://amix-design.com/tl/tool-g-flymen/)**：把棒球外野接球变成做拉面的 3D 网页游戏，判断食材落点、跑动或滑铲，用拉面碗接住食材并配好订单。
- **[わりわり割り箸](https://caen.games/wariwari-waribashi)**：把一次性筷子向两边拉，尽量掰得两边一样，连续掰完七双才能通关，只有拉动筷子时才计时。
- **[わたあめシミュレーター](https://cottoncandysimulator.kosukuma.com/)**：在 3D 网页里用棉花糖机做造型，36 种颜色可选，按住让签子旋转卷起糖丝，也能用竹签按压边缘做花瓣。
- **[手すりで帰宅](https://ritaritaland.com/games/tesuri-kitaku/)**：骑在楼梯扶手上一路滑行，只靠调整屁股位置保持平衡，目标是滑到 10 公里外的家。
- **[本格コイン磨き](https://caen.games/coin-cleaning)**：用酸洗剂、耐水砂纸和研磨膏把生锈硬币磨成镜面，擦干水渍并倾斜观察倒影检查划痕，两面完工后送去鉴定评级。
- **[Plop](https://plop.toys/)**：轻量解压互动玩具，包含按花瓣、晃果冻、割草坪、切细沙和敲巧克力壳等手感小玩法，每轮在花园里种下一枚音符，慢慢拼出旋律。
- **[斬撃豆腐](https://zangeki-tofu.kumao.app/)**：左右滑动操控一块豆腐，在砧板上躲避落下的菜刀，用一分钟推进 3 米到达厨师面前，被切到会削掉对应体积。
- **[歯石をポロッと。](https://sakura-dental-studio.pages.dev/)**：3D 网页洗牙模拟游戏，可切换洁牙器、牙线、刷头、抛光橡皮杯和水气枪，配合菌斑染色检查和力度调节，完成后按去污、抛光、速度和轻柔度打分。

### 6.2 灵感清单

肠粉制作模拟器、煎饼果子制作模拟器、电锯破坏狂（放到不同场景下破坏）、把自己旅游的场景做成游戏（例如喂海鸥）、理发模拟器（搞笑）、吃播 ASMR、烤串滋滋冒油模拟器、砍柴模拟器、冰钓模拟器、体育馆修椅子、捏碎方便面、挤痘痘、洗车模拟器、开原石、鲸鱼去藤壶、杀鱼模拟器、中国古代服饰/头饰制作、打铁（锻刀）、吹玻璃（制作玻璃艺术品）、铸造青铜器、老物件翻新、制作各种非遗。

现在模型已经能实现高保真的表现，可以不做卡通，而做真实质感一点的游戏；但涉及专业领域必须严谨，谨慎行事。

### 6.3 选题建议

- 现在小游戏已经非常卷，需要根据自身经历、兴趣爱好，做出能打动自己的作品才有机会脱颖而出。
- 不要怕撞题材：不同人对事情理解不一样，生活体验也不一样，做出来的东西也不一样。你用了多少心、有多少自己的东西，虽然 AI 模糊了大家的努力，但还是能看出来。

---

## 七、群友作品

均为早期练手作品，最近没更新。

- **[疯狂电梯工](https://www.taptap.cn/app/1114994)**：在八座像素大楼里调度电梯，为不同乘客安排接送路线，并处理停电、结冰和超载。通关或游玩无尽模式可赚物业费，用来升级设备。
- **[UP主翻牌子](https://www.bilibili.com/toy/PXQmV8k3jrgSFvOH/index.html)**：免费拆卡包收集真实的 B 站 UP 主，粉丝越多卡牌越稀有，图鉴按分区记录收集进度。
- **[洗猪澡堂](https://bilibili.com/toy/FqoYDyDKwSLDfXOT/index.html)**：给脏兮兮的小猪洗澡，把它们洗干净。
- **[砸瓶瓶](https://bilibili.com/toy/IeMHoD7zIOrezFE9/index.html)**：砸碎瓶子，用碎片拼出世界名画。
- **[掏掏乐采耳馆](https://bilibili.com/toy/scn8gj9PTtj0taxW/index.html)**：扮演采耳师，给不同生物采耳。
- **[鉴宝宗师](https://www.bilibili.com/toy/47AETvBReJBYrQVc/index.html)**：扮演直播间鉴宝主播，用放大镜观察藏品、追问持宝人，判断真伪。全程 30 关，只有 3 次听声机会，观众走光就得下播。
- **[老电视换台](https://www.bilibili.com/toy/xiaodianshi/index.html)**：把 B 站分区做成复古电视的频道，按遥控器换台就会从对应分区随机抽到一条视频，偶尔遇到特别节目。

---

## 八、渠道与发行：抖音小站

抖音于 2026 年 12 月 15 日上线的新型互动内容载体，定位区别于文字、图文、视频和短剧，主打可互动体验。目前正面向首批创作者招募，支持通过本地 AI Agent（如 Codex、Claude Code、TRAE、Antigravity 等）配合官方 CLI 将 H5 互动作品打包发布到抖音推荐流。

### 定位与内容方向

不局限于小游戏，只要具备互动性的内容均可尝试。

### 申请与发布规则

- 目前需填表申请体验资格，工作日 20:00 前提交当日审核，审核通过即开通，无需邀请码。
- 用申请时的抖音账号在电脑端打开[抖音小站](https://creator.douyin.com/doubridge)，能进入即说明已开通。
- 发布与审核流程同发视频一致，经审核后进入推荐流；群友实测每日可发 10 条。
- 观众需将抖音升级至最新版本才能刷到并游玩。

申请不通过时检查：

1. 是不是 UID 搞错了。
2. 现在抖音小站每天限 1000 个申请，填的时候带上自己作品，会更容易通过。
3. 申请通过没有通知，能进入后台就是通过了。
4. 如较急可扫[抖音小站创作手册](https://bytedance.larkoffice.com/wiki/P0Xpw9opjiWSTGkRJAwcQGHhneo)最下方的二维码进群咨询。

### 流量与变现

- 当前阶段主要用于涨粉，暂不支持 IAA 变现。
- 算法会推荐互动表现好的作品，且这类形态天然容易触发用户 @ 好友一起玩，找准方向起量较快。

### 首期投稿流量扶持（12 月 15 日–30 日）

发布作品时带话题 #抖音小站，发布后填写[【抖音小站】互动作品扶持问卷](https://wj.toutiao.com/q/v2/7718242494895423514/E4D2M689/1d90/#/)。首次按要求投稿可获价值 100～5,000 元的 DOU+ 扶持（额度按粉丝数或过往作品体验人数确定，按申请顺序发放，发完为止）；互动作品（可发布多个）点赞表现达标，还有机会追加 100～5,000 元 DOU+ 扶持。

### 信息流交互与转化要点

- 信息流（Feed）内仅支持单点交互，不少用户尚不熟悉该形态，首屏引导很关键。
- 轻玩法可直接在 Feed 内开玩，参考爆款「捏捏」在刷到时立即触发震动与动画抓住注意力；复杂玩法则需设计钩子引导点击进入详情页。
- 目前进入详情页后不显示 Feed 流的点赞、关注 UI 组件。
- 新载体早期需要多发多测，结合自身擅长方向快速验证；多打磨出大爆款，而不是拼量倒垃圾。

[体验资格申请](https://wj.toutiao.com/q/v2/7714997696545046591/tq44Q4V1/414b/#/) · [首期投稿扶持问卷](https://wj.toutiao.com/q/v2/7718242494895423514/E4D2M689/1d90/#/) · [抖音小站创作手册](https://bytedance.larkoffice.com/wiki/P0Xpw9opjiWSTGkRJAwcQGHhneo) · [抖音小站入口（电脑端）](https://creator.douyin.com/doubridge)

---

## 九、技能拆分：minigame-make 与 minigame-qa

把上述内容拆成两个互补 Skill，分别负责「做出来」和「验收」：

### minigame-make（制作工作流）

- **触发**：用户要从小游戏选题、玩法创意、核心循环原型、美术/音效包装、性能优化一路做到可发布。
- **职责**：按 11 阶段门禁推进，每个阶段产出明确工件，不通过门禁不进入下一阶段。
- **内置参考**：
  - `references/11-step-pipeline.md`：11 阶段的目标、做法、门禁、产出。
  - `references/originality-alphaPop.md`：五层乐趣模型、A/B/C/D 起点、主题×机制乘法、抓人 vs 噱头。
  - `references/prompts.md`：高质量后缀、性能 10 倍追问、反馈入口、创意发散。
  - `references/tools-catalog.md`：美术、动画、音效、UI 参考工具。
  - `references/cases-and-inspiration.md`：可拆解案例与题材清单。
  - `references/channels.md`：抖音小站等发行渠道。

### minigame-qa（制作质检）

- **触发**：用户要验收、评审、上线前检查一个小游戏，或要求按流程逐项质检。
- **职责**：用同一套 11 阶段门禁逐项检查，输出「通过 / 阻塞 / 证据 / 整改提示词」，不凭感觉放行。
- **内置参考**：
  - `references/qa-gates.md`：逐阶段检查项与证据要求。
  - `references/disney-12-principles.md`：动画 12 原则在游戏中的检查口径。
  - `references/ambition-review.md`：雄心原则四问与复盘提示词。

> 两个技能共享同一套阶段编号，`minigame-make` 产出到哪一阶段，`minigame-qa` 就检查到哪一阶段。游戏最终仍需作者自己反复试玩、录屏征求意见、找人实测迭代。

---

## 十、参考链接

### 原始帖子与方法论

- [11 步工作流 · X](https://x.com/threeaus/status/2126595779238527372) · [微博](https://weibo.com/1706699904/RttYE9cL5)
- [选题与原型方法 · X](https://x.com/threeaus/status/2126515246898843967) · [微博](https://weibo.com/1706699904/RtrMsqQq2)
- [小游戏工作流与质检 Skills](https://github.com/threeaus/minigame-skills)
- [樱井政博游戏制作 Skill](https://github.com/kociden/sakurai-skill)
- [αPop 演讲报道（Game Makers）](https://gamemakers.jp/article/2026_12_02_152567/)
- αPop 演讲原题：《オリジナリティの高いゲーム企画の作り方》，2026 年 11 月 28 日，东京银座 esports 银座 studio。

### 提示词与经验

- [Alex Albert 高质量后缀 · X](https://x.com/alexalbert__/status/2135109365401309225)
- [Addy Osmani 用 Claude Code 开发应用的 10 条经验 · X](https://x.com/addyosmani/status/2132737146096353512)
- [OpenAI《Afterlight》开发复盘](https://developers.openai.com/blog/building-afterlight-with-astra)
- [试玩反馈入口 · X](https://x.com/threeaus/status/2120434154185904573)

### 游戏画面与资料

- [Million Depth（Steam）](https://store.steampowered.com/app/2560250/Million_Depth/)
- [8 号出口（Steam）](https://store.steampowered.com/app/2391860/The_Exit_8/)
- [MECCHA CHAMELEON（Steam）](https://store.steampowered.com/app/3051880/MECCHA_CHAMELEON/)

### 工具

- [游戏开发提示词速查表](https://gamedev-cheatsheet.com)
- [SpriteCook 教程](https://www.spritecook.ai/blog) · [文档](https://www.spritecook.ai/docs)
- [pixelfx Skill](https://github.com/patch-gg/pixelfx)
- [Pixel Grove](https://goemon-labs.github.io/pixel-grove/) · [GitHub](https://github.com/goemon-labs/pixel-grove) · [llms.txt](https://goemon-labs.github.io/pixel-grove/llms.txt)
- [方舟像素字体](https://github.com/TakWolf/ark-pixel-font)
- [Game UI Database](https://www.gameuidatabase.com/)
- [Sakuga VFX](https://sakuga-vfx.vercel.app/gallery/)
- [Aura Clash UI](https://aura-clash-ui.vercel.app/gallery/)

> 说明：αPop 部分依据 Game Makers 报道与 26 张幻灯片重绘整理，内容权利归 αPop 与 Game Makers 所有。
