# 交互 HTML 实现原理（单文件可离线播放的互动短剧）

- 分析对象：一份约 20 MB 的单文件「互动短剧」HTML（同名文件有两份副本，字节完全相同）
- 体积：21 438 862 B（约 20.45 MiB），**509 行**，其中 1 行占 96.85 %
- 依赖：**零外部资源、零框架、零构建产物**——单文件自包含，双击即可离线打开
- 外链：仅 3 个需用户主动点开的 `<a href>` 参考页链接，无任何远程资源加载
- 全文件不含 `fetch` / `<video>` / `Worker` / `MediaSource` / `requestVideoFrameCallback` /
  `localStorage` / `sessionStorage` / `indexedDB` / `getUserMedia`

> 本文只讲机制，不复述剧情与题材内容。

---

## 一、文件构成：一个「伪装成网页的播放器包」

| 部分 | 位置 | 体积 | 占比 |
| --- | --- | --- | --- |
| `<script type="application/json" id="frames">` 帧库 | 第 196 行（单行） | 20 761 530 B | 96.85 % |
| `<audio id="one">` 音轨 A（MP4/AAC 32 kHz 立体声，12.512 s） | 第 194 行 | 240 288 B | 1.12 % |
| `<audio id="two">` 音轨 B（同规格，12.512 s） | 第 195 行 | 237 795 B | 1.11 % |
| `<img id="poster">` 首帧海报（JPEG 768×1344） | 第 193 行 | 161 832 B | 0.75 % |
| `<style>` 全部样式 | 第 8–188 行 | 17 587 B | 0.08 % |
| `<script>` 全部逻辑（约 300 行） | 第 206–507 行 | 15 583 B | 0.07 % |

关键结论：**这是「把视频拆成图片序列 + 独立音轨，再整体塞进一个 HTML」的做法。**
DOM 里没有 `<video>` 元素——CSS 中 `video{object-fit:cover...}`、`video,.veil,#tap{...}`、
`video{object-position:...}` 三条规则对应的元素已不存在，属旧版遗留死代码。

帧库结构：

```jsonc
[ // 片段 A, 片段 B
  ["UklGRpaQ...WebP(base64)", ... ×300],
  ["UklGRlws...WebP(base64)", ... ×300]
]
```

- 共 600 帧，每帧是 **RIFF / WEBP / VP8（有损）** 位图，尺寸 **720×1260**（9:16）
- 单帧 23–51 KB；片段 A 解码后约 8.84 MB、片段 B 约 6.73 MB
- 音轨 12.512 s ↔ 300 帧 ⇒ **24 fps**；**音轨即时间轴基准**

---

## 二、核心机制一：音频做时钟，Canvas 做画面

代码注释直接写明动机（第 208 行）：

> 音轨负责计时，画面始终在网页画布内。系统播放器不会接管画面或覆盖按钮。

用 `<audio>` + `<canvas>` 取代 `<video>`，换来三件事：

1. iOS Safari / 微信内核不会把画面顶到原生全屏播放器，自定义 DOM 按钮不会被遮住；
2. 画面是普通 canvas，可随时 `drawImage` 二次采样（"拍照"动作的技术基础）；
3. 能低成本实现"同一份素材、不同入点"的分支叙事。

渲染管线（第 212–260 行）：

```
audio.currentTime ──► paint()
                     │
                     ├─ frame = floor(t * 24)                 // 时间 → 帧号
                     ├─ 换片段 / 大幅跳变(t < req 或 > req+6) → cache.clear()
                     ├─ 淘汰：cache 中 key < next-2 的帧删除
                     ├─ 预取：prepare(next … next+5)           // 6 帧滑动窗口
                     └─ 上屏：从 next 往回找第一个 ready 的帧 drawImage()
```

`prepare()` 是"手写解码器"：

```js
Uint8Array.fromBase64(jpg)                       // 有原生快路径，否则 atob 回退
  → URL.createObjectURL(new Blob([bytes], {type:'image/webp'}))
  → new Image(); img.onload → URL.revokeObjectURL(url)
  → frame.ready = true; 若 index<=requestedFrame && index>drawnFrame 立即 displayFrame
```

四个值得学的细节：

- **不解码全部帧**：注释原话"仅缓存当前帧附近的画面，避免将全部 600 帧展开到手机内存"——
  600 帧位图会吃掉数百 MB，滑动窗口把驻留量压到约 8 帧。
- **Object URL 即时回收**：`onload` 与 `onerror` 都 `revokeObjectURL`，防止 base64→Blob 泄漏。
- **陈旧回调防护**：回调先判 `if(cache.get(index)!==frame) return`，已被淘汰的槽位不会被旧图片复活。
- **掉帧不退化成黑屏**：目标帧未就绪时回退到 `next-2` 范围内最近的已就绪帧；
  解码彻底失败才 `pause()` 并进入 `error` 态。

驱动方式是 `requestAnimationFrame` + `timeupdate` 双入口（第 438–451、500–504 行）：

```js
function frame(){ if(!current.paused) update(current); requestAnimationFrame(frame) }
v.ontimeupdate = () => update(v)
```

`update()` 内统一执行：进度条 `progress()` → 画面 `paint()` → 节点判定 → 字幕匹配；
开头 `if(v!==current) return` 保证同一时刻只有一个活动片段生效。
海报 `#poster` 在首帧绘出前垫底，`displayFrame()` 里 `poster.hidden = true` 完成视觉交接。

---

## 三、核心机制二：状态机 + `data-state` 驱动的 UI

全局只有 8 个模式（第 262、270–273 行）：

```
cover ──start──► film(A) ──t≥2.42──► camera ──┬─ 确认(take) ─► film(A, 5.2)
                                              └─ 拒绝(block)─► film(A, 2.97)
   film(A) t≥11.96 ─► respond ──a/b──► film(B, entry)
   film(B) t≥11.96 ─► record ──summary──► finish ──record──► record
```

`state(mode, html)` 一次做四件事：写 `S.dataset.state`、注入 `#bottom.innerHTML`、
按模式显隐 `#tap / #play / #resume / #finder`、设置无障碍标签。

CSS 侧靠属性选择器换皮，**不写任何 JS 动画逻辑**：

```css
[data-state=cover] .veil{ background:linear-gradient(...) }
#stage[data-state=film] #bottom{ bottom:12%; pointer-events:none }
#stage[data-state=camera]{ touch-action:none; user-select:none }
#stage[data-state=record] .veil{ ... }
```

即：**压暗层（`.veil`）的渐变、字幕位置、是否允许点击，全部随 `data-state` 切换。**
`.veil` 是纯 CSS 渐变叠层（`z-index:-1` + `pointer-events:none`），比给 canvas 加滤镜省性能。

事件绑定用**委托 + `data-act` 声明式分发**（第 477–497 行），一个 `switch` 承接全部按钮：

```js
document.addEventListener('click', async ev => {
  const a = ev.target.closest('[data-act]')?.dataset.act
  switch(a){ case 'take': shoot(true); break; case 'a': answer(0); break; ... }
})
```

HTML 片段由三个模板函数生成（第 267–269 行）：`primary()` 主按钮、`choose()` 选项行、
`small()` 次要文字按钮。所有交互态都是"重绘一段 HTML 字符串"，没有虚拟 DOM、没有状态库。

---

## 四、分支叙事：不复制素材，只改播放入点

第 463–465 行：

```js
function answer(n){ branch = n; entry = n ? 2.77 : 0; run(two, entry) }
```

两个选项共用片段 B 的 300 帧与同一条音轨，只是从不同秒数起播（0 s / 2.77 s），
之后汇合到同一终点（11.96 s 触发下一阶段）。`entry` 同时用于进度条第二段的比例：

```js
bars[1].style.transform = 'scaleX(' + (two.currentTime - entry) / (15 - entry) + ')'
```

**"重听一遍""重新想一句"同理**：`case 'rewind': run(one, 9.77)` —— 分支 = 时间跳转，
**素材体积与分支数量无关**。

字幕是硬编码时间轴（第 263–265 行）：

```js
const s1 = [[0.18,2.10,'台词一'], [3.08,5.06,'内心独白',1], ...]
```

第四元素 `1` 标记"内心独白"类字幕，渲染时加 `.inner` 样式并插入角标（第 446–449 行）；
`white-space:pre-line` 支持字幕内换行；`caption` 缓存做去抖，避免每帧重写 DOM。

---

## 五、"拍照"是假摄像头，不是 `getUserMedia`

技术上最讨巧的一点：画面截取自自己的画布，全程不申请摄像头权限
（页面内的说明弹窗也明确写了"不调用摄像头，图像留在当前页面"）。

第 301–315 行：

```js
function shoot(yes){
  if(!yes){ run(one, 2.97); return }                        // 拒绝路线：回跳时间轴
  canvas.width = movie.width; canvas.height = movie.height
  canvas.getContext('2d').drawImage(movie, 0, 0)             // 复制剧集画面
  shot = canvas.toDataURL('image/jpeg', .9)                   // 只存在于内存字符串
  run(one, 5.2)
  flash.classList.add('fired'); capture.hidden = false        // 白闪 + 拍立得
  frameTimer = setTimeout(()=>{ capture.hidden=true; flash.classList.remove('fired') }, 1550)
}
```

- 取景框 `#finder` = 4 个 CSS `border` 直角 + `rotate`，零图片
- 快门闪光 = `#flare` 全屏白块的 `@keyframes flash`（opacity .87 → 0，400 ms forwards）
- 拍立得小卡 = `#capture canvas` 复用同一张画布，`transform:rotate(-5deg)` + 纸白描边
- `try/catch` 兜底：画布被污染或失败时退回 `poster.src`；`shot==='data:,'` 再兜一层
- 生成的 `shot` 复用两处：缩略图按钮 `#stillInfo`、`pop()` 弹窗大图
- 只截 canvas ⇒ 不触发权限弹窗，能顺利通过 iOS / 微信的授权策略

---

## 六、手势：Pointer Events 一套代码管触摸与鼠标

第 391–434 行，两个独立手势并存于同一组监听器。

**上滑（拒绝路线）**，`mode==='camera'`：

```js
pointerdown → swipe={y, x, el}; el.setPointerCapture(id)
pointermove → d = swipe.y - clientY;
              b.style.transform = 'translateY(-' + min(d*.08, 5) + 'px)'   // 按钮被"顶起"的微反馈
              b.classList.toggle('hot', d >= 44)                            // 阈值前变色预告
pointerup   → block = dy >= 42 && dy > Math.abs(dx) * .65                   // 纵向为主才判定
```

**拖拽投放**（把词条拖进卡片），`mode==='record'`：

- 位移 `Math.hypot(...) < 7` 之前不认为是拖拽（区分 tap 与 drag）
- `#ghost` 是 `position:fixed` 浮层，`transform:translate(-50%,-85%) rotate(-4deg)` 跟手
- 命中判定 `inside(rect, x, y)` + 5 px 容差，目标区加 `.aim` 类高亮

**拖拽后的伪点击抑制**（关键防坑）：`pointerup` 里记 `cancelTap = performance.now() + 150`，
`click` 监听用**捕获阶段**优先拦截并吞掉事件：

```js
S.addEventListener('click', e => {
  if (e.detail && performance.now() < cancelTap) { e.stopImmediatePropagation(); e.preventDefault(); return }
  ...
}, true)
```

`e.detail` 用来排除键盘回车触发的合成 click。

**无障碍等价路径**：不靠拖也能完成——点击 `[data-clue]` 直接调 `change(i)`，
`aria-pressed` 反映选中态（CSS 用 `[data-clue][aria-pressed=true]` 把 `+` 换成 `✓`）。

---

## 七、把用户选择拼成人话：模板拼装 + 规则化反馈

这是把"互动"变成"有产出"的关键一环，机制与题材无关。

选中状态是 `kept = new Set()`（索引 0–4 对应 5 个候选词条）。

`line()`（第 324–332 行）做**带连接词的短句拼装**：

```js
const preceding = [yes(0)?'片段一':'', yes(1)?'片段二':'', yes(2)?'片段三':''].filter(Boolean)
let phrase = preceding.join('，')
if (yes(3)) phrase += phrase ? '，后来……' : '当时……'      // 有前文用"后来"，无前文用"当时"
if (phrase) phrase += '。'
if (yes(4)) phrase += (phrase ? '\n' : '') + '疑问句单独成行'  // 猜测类条目另起一行并转成问句
```

`finish()`（第 374–383 行）按 `kept` 组合**规则化生成结论文案与后续提示**：

```js
const more = !has(3) ? '变体一'
           : !has(0)&&!has(1)&&!has(2) ? '变体二'
           : has(4) ? '变体三'
           : '变体四'
```

即：**输出文本由用户的勾选组合反推生成**，而不是放一段固定旁白；
生成结果再回填到下一步的输入提示语（`followUp`），形成闭环。
`arrange()` / `fillExtra()` / `draw()` 负责卡片重绘，其中 `draw()` 只在卡片尾部
`insertAdjacentHTML('afterend', ...)` 插一次补充容器，避免重复节点。

---

## 八、数据不落盘：隐私边界

- 无 `localStorage` / `sessionStorage` / `indexedDB` / `fetch`；刷新即清空
- 用户输入只存在 JS 变量 `noteText`（第 472–476 行），带一份预填模板
- 导出：`new Blob(['\ufeff' + value], {type:'text/plain;charset=utf-8'})` + 临时
  `<a download="…txt">` —— BOM 是给 Windows 记事本防中文乱码；`setTimeout(...,3000)` 延迟 `revokeObjectURL`
- 复制：`navigator.clipboard.writeText` 失败退 `select()` + `document.execCommand('copy')`，
  再失败提示"用系统菜单复制"（`#notice` 三级降级文案）
- "拍照"仅 `toDataURL` 字符串，不上传、不写文件

---

## 九、健壮性与自动播放策略

第 453–457 行的 `epoch` 世代计数是防异步竞态的主线：

```js
function run(v, t){
  const n = ++epoch
  current.pause(); current = v; one.hidden = v!==one; two.hidden = v!==two
  state('film'); v.currentTime = t; progress(); update(v)
  const task = v.play()
  if (task) task.then(()=>{ if (epoch===n) controls() })
                .catch(e => { if (epoch!==n) return
                              if (e.name==='NotAllowedError') controls()     // 没声音也要有画面
                              else if (e.name!=='AbortError') fail(v) })
}
```

- `epoch` 让上一次 `play()` 的 promise 结果作废，避免快速切分支时 UI 被旧 promise 改错
- `NotAllowedError`（自动播放被拦）→ 只更新按钮，画面照常跑，用户点一下即恢复
- `AbortError`（设置 `currentTime` 打断 `play`）静默忽略
- 音频或图片解码失败 → `fail()` 进入 `error` 态并给出"重新打开完整网页"的指引
  —— 整个文件内嵌 20 MB，半截下载或协议受限是真实故障面
- `document.onkeydown`：空格暂停/继续（弹窗打开时不劫持）
- `visibilitychange`：切后台自动暂停，回来不自动续播
- `cover()` 每次 `epoch++` 并重置到片段 A，等价于"重来一局"
- 全局 `<dialog>` + `showModal()`：`pop()` 前记录 `resumeFromDialog`，`onclose` 才决定是否续播，
  弹窗不破坏播放态

---

## 十、视觉适配：9:16 舞台 + 容器查询单位

```css
#stage{ height:100dvh; width:min(100vw, 57.14286dvh);   /* 9/16 = 0.5625 */
        container-type:inline-size; isolation:isolate; overflow:hidden }
h1{ font-size:clamp(46px, 12cqw, 68px) }   /* cqw = 舞台宽度的 1% */
```

- 用 `dvh` 而非 `vh`，跟随手机浏览器工具栏收起/展开（注释原话："画面和按钮共用一个可视区域"）
- `cqw` + `clamp()` 让字号随舞台宽度线性缩放，一套值适配 320 px～桌面，无需 JS 测宽
- `env(safe-area-inset-*)` 避开刘海与底部横条；`max-height:755/675/620/510px`、
  `max-aspect-ratio:4/7`、`max-width:355px` 五档媒体查询微调间距
- `[data-state=...] .veil` 用渐变压暗，保证字幕在任意画面上可读
- `prefers-reduced-motion: reduce` 下 `animation/transition:none !important`
- `isolation:isolate` + 负 `z-index` 分层：canvas(-3) < veil(-1) < tap(0) < bottom(2)
  < header(4) < flare(7) < ghost(20)
- `:has()` 做条件排版：`[data-state=record]:has(#stillInfo:not([hidden])) .series{visibility:hidden}`
  —— 缩略图出现时让位，纯 CSS 条件布局
- 无障碍：`aria-live="polite"` 的字幕/卡片区、`aria-pressed` 开关、`:focus-visible` 高对比描边、
  按钮 `min-height:44px` 触控热区、`touch-action:manipulation` 去双击缩放延迟

---

## 十一、可复用的模式与代价

**值得抄的**

| 模式 | 价值 |
| --- | --- |
| 音轨计时 + Canvas 抽帧 | 绕开原生播放器接管，画面可被 DOM 完全控制与二次采样 |
| base64 帧库 + 6 帧滑动窗口 | 单文件离线可播，内存驻留与素材总长解耦 |
| 分支 = `currentTime` 入点 | 分支数量不影响素材体积，天然支持"重听/重想" |
| `data-act` 委托 + `data-state` 换皮 | 零依赖下 UI 与样式解耦，新增节点成本极低 |
| `epoch` 世代号 | 处理 `play()` / 解码回调的异步竞态，最省事的正确解 |
| canvas 假摄像头 | 零权限、零上传，规避敏感授权 |
| `cancelTap` 捕获阶段吞 click | Pointer 拖拽与 click 语义冲突的标准补丁 |
| `dvh` + `cqw`/`clamp` | 不写一行 JS 完成跨尺寸自适应 |

**代价（同样要清楚）**

1. **体积**：WebP 帧是帧内独立编码，没有帧间预测，20 MB 只换 2×12.5 s 素材（≈0.8 MB/s）；
   同内容 H.264/HEVC 约 1–2 MB。首次加载是硬门槛。
2. **base64 开销**：+33 % 体积，且每次上屏都要重新解码，无法复用浏览器视频硬解。
3. **首屏**：20 MB JSON 以文本形式内联在 `<body>`，`JSON.parse` 阻塞主线程；
   缓解手段是海报 `<img>` 提前垫在 canvas 上层，视觉先出画。
4. **不可寻址**：帧库无索引结构，seek 只能靠 `floor(t*24)` 顺序推算，
   无法做精确到帧的慢放或逐帧调试。
5. **CSS 死代码**：`video{...}` 等三条规则对应的元素已不存在。
6. **音画同步靠采样**：24 fps 映射到 `timeupdate`（约 4 Hz）与 rAF（约 60 Hz）双触发，
   低端机有可感知丢帧，靠"回退到最近已就绪帧"掩盖而非消除。

---

## 十二、一句话总结

它不是"网页里放了个视频"，而是**用 `<audio>` 当事钟、`<canvas>` 当屏幕、
600 张内联 WebP 当胶片、一个 `data-state` 状态机当导演**的手写帧播放器：
分支只用时间跳转实现，"拍照"只截自己的画布，输出文本由用户选择规则化生成——
素材、逻辑与隐私边界全部封在同一个 HTML 文件里。
