## 用 AI 做小游戏开发的 11 步工作流

1. **找选题和玩法。**从 X、短视频和生活里找能转化成玩家操作的体验。先看哪些题材已经吸引了观众，再想能不能把它变成玩家亲手做的事，比如洗地毯、咖啡拉花、直播鉴宝。用樱井政博的游戏设计方法和「紫牛理论」发散点子。原帖的题材清单还包括外卖模拟、网约车模拟、只用一只手挑战、拔腿毛、打铁和修马蹄。筛选时先想清楚玩家会动手做什么，再判断这个题材值不值得做成小游戏。
2. **先验证核心循环。**只做灰盒原型，打磨「行动 → 反馈 → 奖励 → 新目标」，检查目标是否清楚、同一操作反复做是否依然有趣。边玩边反馈，再调整机制、数值和游戏深度，先验证循环再做包装。
3. **新手引导与弱引导。**在灰盒阶段就把引导当玩法的一部分设计，特别是交互类操作（如拖动、滑动、长按）。在新手期和玩家卡住时给予必要引导，但只做弱引导、不做锁死输入的强引导——优先用画面与关卡本身、环境暗示、动作示范（如半透明手势或虚影示范拖动）和简短提示引导玩家自己完成，学会即撤。
4. **设计难度曲线。**采用渐进式披露，循序渐进，一次只引入一个新要素，按「引入 → 练习 → 变化 → 检验」逐步把玩家带入更复杂的场景、规则和玩法组合。让玩家不断增强的游戏理解与能力对应更大的难度和更复杂的策略方案，避免单纯靠堆数值拉难度。
5. **统一画面和 UI。**核心循环、引导和难度验证后再补资产。参考经典成熟游戏的配色、构图、线条和界面层级，先定下风格规范，用同一视觉语言做场景和 UI。
6. **为里程碑设计庆祝演出。**给得分、连击、过关、破纪录、失败等关键节点设计分级的正反馈庆祝演出，演出强度与事件大小成正比，让玩家清晰感受到进展且不打断操作节奏。
7. **补齐声音。**用 ElevenLabs API 离线制作音效、在浏览器登录 Suno 制作配乐，把声音放回实际游戏检查操作与结果反馈，配齐静音开关并做好音量配平。
8. **按精度选择图像与动画素材。**到这一步再进一步优化素材：默认优先用代码生成适合程序绘制的图像和动画，需要精细表现时再用图像生成工具，并全部遵守阶段 5 的风格规范。
9. **按迪士尼 12 原则检查动画。**用迪士尼动画十二原则逐条检查所有动画的预备动作、节奏和结果反馈，确保玩家能看清每一次交互与变化。
10. **低端机性能优化。**上线前必过。先定目标机型和帧率，用低端真机或浏览器 4 倍以上 CPU 降速测出基线数据；可以用“PUA AI”的方式逼它全面排查瓶颈，例如：“嘿，我一个技术超强的工程师朋友看了看我们现在在做的东西，跟我说运行速度、流畅度大概能提升 10 倍，但我就是找不到这个提升。你能帮我看看吗？”同时必须要求每一项优化都给出改动前后的测量数字，拿不出数字的不算。重点排查每帧内存分配与对象池、离屏缓存与合批绘制、分辨率及同屏数量上限，并准备自动降级档（降级只降表现，不改玩法和判定）。
11. **请 AI 按专业标准复盘。**用 Felix Rieseberg 的「雄心原则」四问复盘：专业人士还会做什么、会从哪些一手素材开始、会用哪些方法和工具、什么能独立验证结果，把答案重写成下一轮明确的修改提示词。作者已把这套 11 步流程做成两个 Skill（`minigame-make` 负责 11 阶段门禁并通过 `GAME_PIPELINE.md` 做漏项提醒，`minigame-qa` 按同一流程逐项质检验收）。流程可按项目调整，成品仍需自己反复试玩打磨、录屏征求意见再找人实测迭代；群友感兴趣的项目也欢迎 fork，同一题材不同创作者的理解也能做出不同体验。

[11 步工作流 · X](https://x.com/threeaus/status/2126595779238527372) · [微博](https://weibo.com/1706699904/RttYE9cL5) [选题与原型方法 · X](https://x.com/threeaus/status/2126515246898843967) · [微博](https://weibo.com/1706699904/RtrMsqQq2) [小游戏工作流与质检 Skills](https://github.com/threeaus/minigame-skills) · [樱井政博游戏制作 Skill](https://github.com/kociden/sakurai-skill)

tips：如果是在用 6.3 Astra、Opus 5.6、Gemini 4 Neon 等御三家的模型，记得让它去找参考或者给参考（图片、视频），可以显著降低沟通成本，并提升效果。

## 许愿提示词

### 一口气拉高 3D 游戏 / 视觉成品质量（Alex Albert）

Anthropic 的 Alex Albert 分享的高质量通用后缀提示词，用来让模型先对照参考跑通初版，再把主要时间花在渲染自检、亲自试玩、推倒重做和让无上下文子代理挑刺上。[原帖 · X](https://x.com/alexalbert__/status/2135109365401309225)

```Markdown
I want this to be at the level of quality where someone who does this for a living would be impressed. You have as many hours as you need and I'd like you to take your time. I won't be around to answer questions so make the creative calls yourself.

Start by studying references of the real thing and get a rough version working end to end. Then spend most of your time looking at what you made and improving it. Render it, zoom in, and compare it to your references. Check back-to-back frames for flicker and strange motion. If it's interactive, play with it like I would. Fix whatever looks worst and then look again.

I'll notice small details like if one tree or the water in the background looks fake. If something still looks off after a few tweaks, it's fine to throw it out and rebuild it.

When you think you're done, treat that as your first draft. Have a fresh subagent critique the frames like a picky expert would and then take another full pass.

Use quick previews while you work and leave enough time for a really sharp final render. Look over that final version too and tell me what's still weak or what you couldn't check.
我希望成品的质量达到能让业内专业人士眼前一亮的水平。你需要多少小时都可以，慢慢打磨。期间我不会在旁边回答问题，创意上的决策你直接自己拿主意。

先研究真实事物的参考资料，把端到端的粗糙版本先跑通；之后把大部分时间花在审视和打磨成品上。渲染出来放大看，和参考资料逐一对比，检查相邻帧有没有闪烁或怪异动作；如果是可交互的作品，就以玩家的视角亲自试玩。先修掉看起来最糟的部分，修完再看。

我会留意很细的瑕疵，比如背景里某棵树或水面看起来很假。如果某个部分微调几次还是不对劲，可以直接推倒重做。

当你觉得已经做完时，只把它当成第一版初稿。让一个全新的子代理像挑剔的专家一样审视每一帧，然后再完整迭代一轮。

制作过程中先用快速预览，把充足时间留给高清晰度的最终渲染。最后再通检一遍成品，如实告诉我哪些地方依然薄弱，以及有哪些部分是你没能验证到的。
```

### 低端机性能优化（10 倍提升追问）

上线前用于逼 AI 跳出局部微调、系统性彻查性能瓶颈，搭配「必须提供改动前后实测数据」的约束使用，防止 AI 凭空报喜。

```Markdown
嘿，我一个技术超强的工程师朋友看了看我们现在在做的东西，跟我说运行速度、流畅度大概能提升 10 倍，但我就是找不到这个提升。你能帮我看看吗？每一项优化请给出改动前后的实测数据，拿不出测量数字的不算。
```

## 工具推荐

- **游戏开发提示词速查表。** 收录 34 条提示词，覆盖 3D 与渲染、游戏手感、系统和性能等方向。地址：[速查表](https://gamedev-cheatsheet.com)
- **在试玩时直接记录反馈。** 在游戏内加反馈入口，暂停场景并捕捉当时的上下文，方便 AI 定位关卡、数值和操作手感的问题。 [原帖 · X](https://x.com/threeaus/status/2120434154185904573)
- **SpriteCook。** 用文字提示生成像素角色、道具、地块和纹理，可继续做逐帧动画并导出给 Godot、Unity 等引擎使用。博客还有素材处理和玩法实现教程，例如从一张场景图拆分道具、用 Godot 调整平台跳跃手感。 [教程博客](https://www.spritecook.ai/blog) · [工具文档](https://www.spritecook.ai/docs)
- **Sprite Fusion / pixelfx · 像素特效。** [制作文章](https://www.spritefusion.com/blog/how-to-make-good-pixel-art-effects-with-claude)：让 Claude 先用代码做几版特效，渲染成短视频对比，选定方向后逐项打磨。[开源特效库](https://www.spritefusion.com/pixel-art-vfx)：按战斗、魔法、反馈、环境等分类浏览，可用火焰、闪电、拾取闪光等效果作参考。[pixelfx Skill 仓库](https://github.com/patch-gg/pixelfx)：含代码驱动的像素特效示例和 Claude Code Skill，可生成新效果，也可将特效导出为精灵图表。
- **[Aniwaffle](https://aniwaffle.com/)****。** 面向角色和实时对话的日语语音合成工具，可调节情绪，加入笑声、叹气等声音，适合给 NPC 和互动角色配音。官网有试听，Studio 和 API 目前仅限受邀使用。
- [sprite-stacking Skill](https://github.com/danielwh2/sprite-stacking)。把像素图的顶视、侧视、正视和背视图重建为体素，再切成水平图层，叠出可旋转的伪 3D 精灵。附网页预览器，可导出 16 方向 PNG 精灵图，支持 Codex、Claude Code、Cursor 等。
- [Ink Studio](https://github.com/siliconjungle/shapeshift-labs-ink-studio)。用代码制作像素风 3D 资产的工具包，基于高斯泼溅，支持造型、关键帧动画和布料等物理模拟。可导入 OBJ、GLB 模型，用命令行渲染 PNG 或生成动画帧图集。
- [GLSL Studies](https://github.com/gokayfem/glsl-studies)。面向 WebGL2 的程序化图形示例库，使用 GLSL ES 3.00，覆盖织物、毛发、冰川地形和大气光学等效果。每个示例都附着色器源码和渲染预览，方便对照学习。
- [Lospec](https://lospec.com/)。像素美术资源站，可浏览和下载调色板、查找教程和作品参考。也提供在线像素图缩放、旋转和抖动图案生成工具，适合给游戏统一配色和处理像素素材。
- [Image-to-Pixel](https://tezumie.github.io/Image-to-Pixel/editor/)。浏览器里的像素化编辑器，可将图片或视频转成像素风，调整像素尺寸、调色板和抖动效果，适合快速试做游戏素材。
- [Rocketbox Motions GLB](https://huggingface.co/datasets/codepawl/rocketbox-motions-glb)。将 Microsoft Rocketbox 的 326 段人体动作捕捉整理成 GLB，包含待机、蹲姿和舞蹈等动作。提供网页、移动端和游戏引擎版本，可选带角色模型的动画或仅骨骼的版本，适合快速搭建角色动画原型。数据集标注为 MIT 许可。
- [方舟像素字体（Ark Pixel Font）](https://github.com/TakWolf/ark-pixel-font)。开源黑体风格像素字体，提供 10px、12px 的等宽与比例版本，覆盖拉丁文字及中日韩字形，适合像素风游戏的菜单和对话框。字体采用 SIL OFL 1.1，部分字符仍缺失。
- [Sakuga VFX](https://sakuga-vfx.vercel.app/gallery/)。可以直接点按、拖动和试玩的 UI 特效展厅，用弹性形变、烟尘、冲击线和漫画拟声字给按钮、开关、滑块等控件加上动画反馈。
- [Aura Clash UI](https://aura-clash-ui.vercel.app/gallery/)。可试玩的格斗游戏风格 UI 展厅，用 WebGL2 实时渲染特效：按钮长按蓄力、松手爆发，滑块拖动时两道光束对撞。共 12 个控件，可复制 HTML、JavaScript 和 Agent 提示词。
- [Iron Documents](https://irondocuments.de/)。欧洲板甲研究资料库，重点覆盖 1350–1500 年。可按身体部位、盔甲类型和馆藏浏览实物，对照结构图与部件细节，适合做历史题材游戏的角色盔甲和装备美术参考。
- [Game UI Database](https://www.gameuidatabase.com/)。游戏界面参考库，收录已发行游戏的 UI 截图和视频，可按界面类型、游戏类型、HUD 元素和配色等条件筛选。适合查找菜单、背包和战斗 HUD 的布局参考，也能用视频查看界面切换和动效。
- [Pixel Grove](https://goemon-labs.github.io/pixel-grove/)。纯 JavaScript Canvas 编写的零图片像素动画素材库，收录 4,000 个主题 × 5 种风格（8-bit、16-bit、1-bit 单色、Hi-Bit、等距视角）共 20,000 个 12fps 动画精灵，采用 CC0 1.0 协议可免费商用。网页图鉴支持搜索、5 种画风对比，以及一键复制 JS/SVG 或导出 PNG、精灵图和 GIF；同时提供 `llms.txt`，将链接发给 Cursor、Claude Code 等 Agent 即可直接检索拉取。 [网页图鉴](https://goemon-labs.github.io/pixel-grove/) · [GitHub](https://github.com/goemon-labs/pixel-grove) · [llms.txt](https://goemon-labs.github.io/pixel-grove/llms.txt)

## 教程

- [从 360° 像素角色到可玩的 3D 场景](https://fofr.ai/monstera-pixel-to-3d)。以龟背竹角色为例，先用 Python 堆叠体素，制作可旋转、可播放动作的像素角色，再生成多角度参考图，用 Blender 建模和制作关节，最后用 Three.js 和 WebAssembly 做成可在浏览器里操控的 3D 房间。文末附两套提示词和 Agent 指令。
- [怎样做出有原创性的游戏策划案](https://gamemakers.jp/article/2026_12_02_152567/)。Game Makers 对 αPop 在 IDC 2026 的演讲报道。先让主题和核心机制相互支撑，在策划阶段定下约七成的乐趣，再用原型试玩找出问题，尽量用一条规则解决多个问题。以《Million Depth》为例，松开操作时世界就会暂停，玩家既能看清武器如何损坏，也有时间思考怎么改造武器。

暂时无法在飞书文档外展示此内容

- [用 Claude Code 开发应用的 10 条实战经验](https://x.com/addyosmani/status/2132737146096353512)。Addy Osmani 以自制浏览器滑雪游戏《Shred The Halls》为例，总结了 10 条开发工作流：直接描述完整目标与游玩手感而非拆碎微操；通过固定随机种子、步进时钟和无渲染自动试玩为 AI 搭建自验证闭环（10 秒跑 36 局测平衡）；用可交互 Artifact 快速拍板手感；用无上下文子代理做对抗式找 Bug，并用 TLA+ 检查状态机存档边界，同时结合云端、本地 worktree 与定时巡检持续迭代。
- [用 GPT-6.3 Astra 打造照片级浏览器 3D 游戏《Afterlight》](https://developers.openai.com/blog/building-afterlight-with-astra)。OpenAI 开发博客复盘如何基于 Three.js 从零构建电影级光照的浏览器 3D 场景（含 C++ 路径追踪器预烘焙全局光照、GLSL 实时水洼平面反射与手电筒单次反弹、PBR 材质、WebGPU HDR 及 Web Audio 空间音效）。重点分享了多条 AI 协作调优经验：先生成无高光漫反射贴图再由着色器控制粗糙度与菲涅尔反射；报 Bug 时附「截图 + 移动路径/朝向」让模型定位 z-fighting 或编写自动化浏览器回归测试抓跨门闪烁；先让模型逐房间推演方案再派子代理分工实现，文末附可直接套用的起始提示词。

## 网络上的有趣案例

- [Neal.fun](https://neal.fun/)。Neal 的网页小游戏和互动实验合集，有《Infinite Craft》《The Password Game》等。适合参考怎样把一个简单规则做成让人愿意继续探索的体验。
- [se-n.com](https://se-n.com/)。打开浏览器就能玩的日文小游戏合集，包含「今日一题」和多款短篇解谜。适合参考每日更新和轻量关卡的组织方式。
- [I Can Make This Turn.](https://nkworks-games.com/sono-kado/)。玩家转动方向盘、踩踏板，驾驶长巴士通过越来越窄的街道，目标是零剐蹭。通关后解锁下一条路线。
- [変装の達人（变装达人）](https://hensou-tatsujin.pages.dev/)。玩家画出警卫的脸，靠手绘伪装通过守门人的审查。游戏把自由绘画本身做成了闯关操作。
- [Ingrown Hair Picker（埋没毛ほじほじ）](https://gamugamugames.jp/play/hojihoji/)。把拔倒生毛做成了浏览器小游戏：找到毛尖、夹住后慢慢拉，拉太快就会断。提供 60 秒挑战、每日题和不限时模式。
- [Still Life, Glass](https://renee-du.github.io/play/glass/)。点击或轻触就能打碎桌上的彩色玻璃瓶、杯子和盘子，支持开关声音和重新摆桌。适合参考如何用单一操作和声音反馈做出轻量互动。
- [世界で一番操作性が悪いゲーム（世界上最难操作的游戏）](https://unityroom.com/games/badoperability)。这款 Unity 网页闯关游戏故意把操作设计得别扭，让摸索怎么操控成为挑战的一部分。页面还设有通关用时排行榜。
- [NO HUMANS ALLOWED](https://game.nekopunch.jp/nha/)。以「仅限 AI 进入」为设定的网页互动作品，把常见的「我不是机器人」反过来，开场要求访客证明自己是机器人。
- [猫撫でシミュレーター（撸猫模拟器）](https://pet-the-cat.pages.dev/)。用鼠标或手指沿着猫的头和背滑动就能抚摸，顺着尾巴往外划会把尾巴拉长，也能切换不同毛色的猫。
- [Unfold · 手绘立体书日记](https://x.com/duckwhocodes/status/2124169434998939918)。翻开封面后，卧室、厨房、阳台等房间像立体书一样逐页展开。点击房间里的软木板、冰箱门等位置，就能写下日记。 [源代码](https://github.com/Dksie09/unfold)
- [雨丝（Wet Denier Lab）](https://newtonquan-yusi.pages.dev/)。一个观察水和织物互动的 3D 网页实验。点击丝袜表面可以泼水，按住拖动可以连续浇水，也能切换细雨、慢动作和观察视角。
- [フライパンバター（平底锅涂黄油）](https://x282665.com/games/frypan-butter/)。倾斜平底锅，让融化的黄油滑过整个锅底，依次涂满圆形、方形和心形三口锅，比拼完成用时。支持鼠标拖动、方向键和手机陀螺仪操作。
- [重ねてっと（Stack-a-Teto）](https://tsuyatt.com/games/teto-stack/)。重音 Teto 的非官方同人堆叠游戏。玩家移动、旋转并放下摆成不同形状的 Teto，在会随重量倾斜的底座上保持左右平衡，挑战堆叠高度。掉下任何一块就结束。
- [你的生日，我来猜。](https://nkworks-games.com/tanjoubi/?lang=zh) 一款猜生日的网页问答小游戏。玩家每答一题，蛋糕就添上一样装饰。游戏通过间接提问推算出生日期，最后把答案写在蛋糕的巧克力牌上。
- [1 in 100 Billion](https://100bcards.com/)。一款网页拆卡包游戏，把历史上曾活过的每个人都设定为一张卡。玩家通过开包收集人物，图鉴记录收藏进度，游戏还设有奖杯和市场。
- [パワーオセロ3D（力量黑白棋）](https://x282665.com/games/power-othello-3d/)。在 6×6 棋盘上夹击翻子。落子时的冲击还会把周围棋子震翻，甚至弹出棋盘。支持人机、同屏和在线对战。
- [Firewood Splitting Simulator（劈柴模拟器）](https://screen.toys/firewood/)。拖动旋转木柴，点击劈开。用两个操作就做出了一个可反复把玩的网页互动。
- [PaintSwirl](https://paintswirl.com/)。一款网页调色游戏。用红、黄、蓝、白、黑五种颜料混出目标颜色，每轮按色差给出满分 100 分的评分。每日挑战有三个目标色，也可在练习模式里不限次数地调色。
- [字弹 TYPEFIRE](https://www.bilibili.com/toy/hanzi-fps)。一款用汉字构成 3D 场景的极简第一人称射击游戏。界面用「笔画」显示剩余弹药，支持选择武器和难度，也有局外强化和字库图鉴。
- [まっすぐ釘打ち（把钉子敲直）](https://unboring-studio.com/games/kugi-uchi/)。锤子在钉子上方左右摆动，看准正上方时点击或按空格落锤。敲偏会把钉子打弯，可以从反方向敲回来，但反复弯折会断。按钉入深度、准度和用时计分。
- [ラーメン外野亭（外野拉面摊）](https://amix-design.com/tl/tool-g-flymen/)。把棒球外野接球变成做拉面的 3D 网页游戏。玩家判断食材落点，跑动或滑铲，用拉面碗接住从本垒打来的食材，按订单配好后送回摊位。可挑战三分钟营业额，也可在送餐后延长计时的模式中继续玩。
- [わりわり割り箸（掰筷子）](https://caen.games/wariwari-waribashi)。一款 3D 网页小游戏。把一次性筷子向两边拉，尽量掰得两边一样，连续掰完七双才能通关。裂缝跑偏导致筷子缺角，就得从第一双重来。只有拉动筷子时才计时。
- [わたあめシミュレーター（棉花糖模拟器）](https://cottoncandysimulator.kosukuma.com/)。在 3D 网页里用棉花糖机做造型。可从 36 种颜色中选糖倒进锅里，按住棉花糖让签子旋转、卷起糖丝，也能用竹签按压边缘做出花瓣。
- [手すりで帰宅（滑扶手回家）](https://ritaritaland.com/games/tesuri-kitaku/)。玩家骑在楼梯扶手上一路滑行，只靠调整屁股的位置来保持平衡，目标是滑到 10 公里外的家。游戏把一路不摔下扶手变成了单一操作的挑战。
- [本格コイン磨き（专业硬币抛光）](https://caen.games/coin-cleaning)。一款 3D 网页抛光模拟游戏。用酸洗剂、耐水砂纸和研磨膏按任意顺序把生锈硬币磨成镜面，擦干水渍并倾斜观察倒影检查划痕，两面完工后送去鉴定评级，并生成前后对比图。
- [Plop](https://plop.toys/)。一款轻量解压网页互动玩具。包含按花瓣、晃果冻、割草坪、切细沙和敲巧克力壳等手感小玩法，每玩完一轮会在花园里种下一枚音符，随着游玩慢慢拼出一段旋律。
- [斬撃豆腐（斩击豆腐）](https://zangeki-tofu.kumao.app/)。玩家左右滑动操控一块豆腐，在砧板上躲避不断落下的菜刀斩击，用一分钟推进 3 米到达厨师面前。被切到会削掉对应体积，最终按抵达终点时残存的身体百分比排名，也支持分段练习。
- [歯石をポロッと。（3D 牙结石清理）](https://sakura-dental-studio.pages.dev/)。一款 3D 网页洗牙模拟游戏，为 3 位患者清理口腔。玩家可切换洁牙器、牙线、刷头、抛光橡皮杯和水气枪，并配合菌斑染色检查和力度调节，逐区震碎牙结石、去除茶渍并抛光牙齿（注意避开牙龈）。完成后由院长按去污、抛光、速度和轻柔度综合打分，还会统计刮下的牙结石重量并展示前后对比。

### 一些灵感

目前我想做的类型就有：肠粉制作模拟器、煎饼果子制作模拟器、电锯破坏狂（放到不同场景下去破坏）、把自己旅游的场景做成游戏（例如喂海鸥）、理发模拟器（搞笑）、吃播 ASMR、烤串滋滋冒油模拟器、砍柴模拟器、冰钓模拟器、体育馆修椅子、捏碎方便面、挤痘痘、洗车模拟器、开原石、鲸鱼去藤壶、杀鱼模拟器、中国古代服饰、头饰制作、打铁（锻刀）、吹玻璃（制作玻璃艺术品）、铸造青铜器、老物件翻新、制作各种非遗（抖音有很多大博主的视频可以参考）

模型现在已经能实现高保真的表现了，可以不做卡通的，而是做真实质感点的游戏，但涉及到专业领域，还是需要做的非常严谨，大家有兴趣可以做上面的题材，谨慎行事。

现在小游戏已经卷的非常厉害，大家需要根据自身的经历、兴趣爱好，做出能打动自己的作品才有机会脱颖而出。

不要怕撞题材，不同人对事情理解不一样，生活体验也不一样，做出来的东西也是不一样的，你用了多少心，有多少自己的东西，现在虽然不太容易看得出来（因为 AI 模糊了大家的努力），但还是能看出来的。

## 群友作品（都是早期练手作品，最近没更新）

- [疯狂电梯工](https://www.taptap.cn/app/1114994)。在八座像素大楼里调度电梯，为不同乘客安排接送路线，并处理停电、结冰和超载。通关或游玩无尽模式可赚物业费，用来升级设备。
- [UP主翻牌子](https://www.bilibili.com/toy/PXQmV8k3jrgSFvOH/index.html)。免费拆卡包收集真实的 B 站 UP 主。粉丝越多，卡牌越稀有。图鉴按分区记录收集进度。
- [洗猪澡堂](https://bilibili.com/toy/FqoYDyDKwSLDfXOT/index.html)。给脏兮兮的小猪洗澡，把它们洗干净。
- [砸瓶瓶](https://bilibili.com/toy/IeMHoD7zIOrezFE9/index.html)。砸碎瓶子，用碎片拼出世界名画。
- [掏掏乐采耳馆](https://bilibili.com/toy/scn8gj9PTtj0taxW/index.html)。扮演采耳师，给不同生物采耳。
- [鉴宝宗师](https://www.bilibili.com/toy/47AETvBReJBYrQVc/index.html)。扮演直播间的鉴宝主播，用放大镜观察藏品、追问持宝人，判断真伪。全程 30 关，只有 3 次听声机会，观众走光就得下播。
- [老电视换台](https://www.bilibili.com/toy/xiaodianshi/index.html)。把 B 站分区做成复古电视的频道。按遥控器换台，就会从对应分区随机抽到一条视频，偶尔还会遇到特别节目。

## 渠道与发行相关（有熟悉这块的朋友，可以联系我来提供内容，联系方式见文档最后）

### 抖音小站

抖音于 2026 年 12 月 15 日上线的新型互动内容载体，定位区别于文字、图文、视频和短剧，主打可互动体验。目前正面向首批创作者招募，支持通过本地 AI Agent（如 Codex、Claude Code、TRAE、Antigravity 等）配合官方 CLI 将 H5 互动作品打包发布到抖音推荐流。

- **定位与内容方向。**不局限于小游戏，只要具备互动性的内容均可尝试。
- **申请与发布规则。**目前需填表申请体验资格，工作日 20:00 前提交当日审核，审核通过即开通，无需邀请码；用申请时的抖音账号在电脑端打开[抖音小站](https://creator.douyin.com/doubridge)，能进入即说明已开通。发布与审核流程同发视频一致，经审核后进入推荐流；群友实测每日可发 10 条。观众需将抖音升级至最新版本才能刷到并游玩。

关于申请不通过：

1、看一下是不是UID搞错了。

2、现在抖音小站每天限 1000 个申请，大家填的时候带上自己作品，会更容易通过一些。

3、申请通过没有通知，可以进入后台就是通过了。

4、如较急可扫 [抖音小站创作手册](https://bytedance.larkoffice.com/wiki/P0Xpw9opjiWSTGkRJAwcQGHhneo) 最下方的二维码群内咨询。

- **流量与变现。**当前阶段主要用于涨粉，暂不支持 IAA 变现。算法会推荐互动表现好的作品，且这类形态天然容易触发用户 @ 好友一起玩，找准方向起量较快。
- **首期投稿流量扶持（12 月 15 日 – 30 日）。**发布作品时带话题 #抖音小站，发布后填写[【抖音小站】互动作品扶持问卷](https://wj.toutiao.com/q/v2/7718242494895423514/E4D2M689/1d90/#/)。首次按要求投稿可获价值 100～5,000 元的 DOU+ 扶持（额度按粉丝数或过往作品体验人数确定，按申请顺序发放，发完为止）；互动作品（可发布多个）点赞表现达标，还有机会追加 100～5,000 元 DOU+ 扶持。
- **信息流交互与转化要点。**信息流（Feed）内仅支持单点交互，且不少用户尚不熟悉该形态，首屏引导很关键：轻玩法可直接在 Feed 内开玩，参考爆款「捏捏」在刷到时立即触发震动与动画抓住注意力；复杂玩法则需设计钩子引导点击进入详情页。
- **详情页组件现状。**目前进入详情页后不显示 Feed 流的点赞、关注 UI 组件。
- **实操建议。**新载体早期需要多发多测，结合自身擅长方向快速验证。另外，推荐大家多打磨，出大爆款，而不是拼量倒垃圾。

[体验资格申请](https://wj.toutiao.com/q/v2/7714997696545046591/tq44Q4V1/414b/#/) · [首期投稿扶持问卷](https://wj.toutiao.com/q/v2/7718242494895423514/E4D2M689/1d90/#/) · [抖音小站创作手册](https://bytedance.larkoffice.com/wiki/P0Xpw9opjiWSTGkRJAwcQGHhneo) · [抖音小站入口（电脑端）](https://creator.douyin.com/doubridge)