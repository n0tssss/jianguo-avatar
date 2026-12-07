# 坚果 · 我的头像

一个纯前端的**像素画直播头像**生成器。整张 96×54 场景 + 一个可自由框选的人物形象，纯 HTML/CSS/Canvas 代码绘制（**没有任何图片素材**），可切场景、表情、动作、眼神，并导出 PNG。

适合做直播/短视频的虚拟形象：画面可映射到 OBS 浏览器源，状态可以被程序（含 AI）逐帧驱动。

![screenshot](docs/screenshot.png)

---

## 快速开始

直接用浏览器打开 `jianguo-avatar.html` 就行，不需要构建、不需要依赖、不需要联网。

```
双击打开 jianguo-avatar.html
```

> 内置浏览器面板里的下载不落盘，要保存 PNG 请用普通浏览器（Chrome / Edge / Firefox）打开。

---

## 页面怎么用

| 区域 | 说明 |
| --- | --- |
| **取景台**（上方大画布） | 整张 96×54 的场景。拖动青色方框移动取景范围，拖 8 个角/边手柄拉伸，点空白处重新框选。**框内 = 导出内容**，框外会被忽略并压暗。 |
| **控制面板**（右侧） | 场景 / 底色 / 取景预设 / 旋转 / 眼神 / 表情 / 动作 / 小动作 / 播放导出。 |
| **成品预览**（左侧） | 当前取景结果。右上角显示取景框尺寸、旋转角度和导出尺寸。 |
| **使用说明**（页面底部） | 速查版说明。 |

### 快捷键

`1`–`5` 眼神 · `空格` 说话 · `T` 敲代码 · `K` 思考 · `I` 待机 · `P` 暂停 · `Esc` 关闭导出弹窗

### 导出

「导出 PNG」按当前**导出倍数**输出取景框内容（倍数 × 取景框像素）。导出后会同时自动下载并弹出全屏预览，右键预览图也可以另存为。

---

## 形象设定

- **轮廓**：花生形（上方圆润的头瓣 + 收腰 + 下方的身体瓣），36 行高、最宽 16 列，金黄色、左侧带一道接缝。
- **五官**：眉毛 / 眼睛 / 嘴巴互相独立，嘴不会被眼睛压住；眉毛内侧压低但离眼睛留有两行间隔，避免怒容。
- **表情气泡**：每种表情自带一个像素气泡（圆角对话框 + 尾巴）。

| 表情 | 气泡 | | 动作 | 表现 |
| --- | --- | --- | --- | --- |
| 平静 | — | | 待机 | 轻微起伏 + 随机张望 |
| 微笑 | ♪ | | 说话 | 口型循环 + 从嘴角喷出代码字符 |
| 大笑 | ♪ ♪ | | 敲代码 | 身体小幅前倾、键盘发光 |
| 惊讶 | ！ ！ | | 思考 | 抬眼 + 点点点 / 灯泡气泡 |
| 疑惑 | ？ ？ | | 吃饭 | 低头咀嚼 + 端着一碗冒热气的饭 |
| 专注 | · · · | | 睡觉 | 闭眼、缓缓下沉、Z 往上飘 |
| 困 | z Z | | 跳舞 | 左右摆动 + 笑弯的眼睛 |
| 眨眼 | ♥ | | | |

### 场景（7 个）

`深夜工位` · `清晨书房` · `黄昏工位` · `雨天咖啡馆` · `直播间`（极简黑色卧室）· `冬夜暖气片` · `便利店夜班`

每个场景分**背景层 → 人物 → 前景层**三层渲染，桌子、键盘、杯子、猫、绿植等都画在人物**之后**，所以桌沿会实实在在挡住人物下半身。

---

## 编程接口

页面在 `window.jianguo` 上暴露了一整套控制接口。**唯一写入口是 `set`**，传你只想改的字段即可。

```js
jianguo.set({ action: 'talk' })        // 开始说话
jianguo.set({ paused: true })           // 暂停
jianguo.set({ scene: 'cafe' })          // 换场景
jianguo.set({ bg: 'transparent' })      // 换底色
jianguo.set({ expression: 'confused' }) // 换表情
jianguo.set({ gaze: 'left' })          // 换眼神
```

运行时读 `jianguo.api` 就能拿到**全部字段、类型、取值范围和说明**（自描述），程序不用翻源码就能用：

```js
console.log(jianguo.api.set);   // { scene: {type:'enum', values:[...], desc:'场景'}, ... }
```

### `set()` 可写字段

| 字段 | 类型 / 取值 | 说明 |
| --- | --- | --- |
| `scene` | `night` `dawn` `dusk` `cafe` `live` `winter` `store` | 场景 |
| `bg` | `scene` `transparent` `dark` `light` `green` | 底色，`transparent` = 只画人物（带 alpha） |
| `expression` | `neutral` `smile` `laugh` `surprised` `confused` `focus` `sleepy` `wink` | 表情（各自带对应气泡） |
| `action` | `idle` `talk` `type` `think` `eat` `sleep` `dance` | 动作 |
| `gaze` | `front` `left` `right` `up` `down` | 眼神方向 |
| `mouth` | `0`–`1` 或 `null` | **连续口型开合度**。外部按音频包络逐帧推即可对口型；`null` = 回到表情自带口型 |
| `viseme` | `A` `E` `I` `O` `U` `M` `B` `P` `F` `V` `W` `L` `S` `Z` `T` `D` `N` `NG` `R` `CH` `SH` `H` `REST` 或 `null` | 音素口型，会换算成 `mouth` |
| `pupil` | `{x:-1–1, y:-1–1}` 或 `null` | **连续瞳孔偏移**；`null` = 回到 `gaze` 表 |
| `bubble` | `['?','?']` 等符号数组或 `null` | 手动指定气泡符号；`null` = 回到表情默认 |
| `rot` | `0` `90` `180` `270` | 旋转（只支持直角，保持像素锐利） |
| `crop` | `{x, y, w, h}` | 取景框，场景坐标系 96×54 |
| `scale` | `1`–`64` | 导出倍数 |
| `paused` | `boolean` | 暂停 / 继续动画 |
| `mirror` | `boolean` | 水平镜像成品 |
| `speed` | `0.1`–`4` | 动画速度倍率 |
| `autoBlink` | `boolean` | 自动眨眼 |
| `autoIdle` | `boolean` | 待机时张望 |

### 方法

| 方法 | 说明 |
| --- | --- |
| `jianguo.set(patch)` | 唯一写入口 |
| `jianguo.get()` | 读回当前状态（深拷贝） |
| `jianguo.on(evt, fn)` | 订阅事件，返回取消订阅函数 |
| `jianguo.off(evt, fn)` | 取消订阅 |
| `jianguo.play([{at, ...状态}])` | 时间轴编排，`at` 为毫秒偏移 |
| `jianguo.stop()` | 清掉时间轴 |
| `jianguo.renderAt(t)` | 把内部时钟设到 `t` 毫秒渲染一帧（确定性） |
| `jianguo.frames({fps, count})` | 按固定 fps 连续推进动画，返回 PNG `Blob` 数组 |
| `jianguo.buildExportCanvas()` | 拿到当前成品的离屏 canvas |

### 事件

| 事件 | 参数 |
| --- | --- |
| `change` | 完整状态对象（每次 `set` 后触发） |
| `frame` | `{ clock, state, canvas, out }`，每帧渲染完触发 |

### 枚举

`jianguo.scenes` · `jianguo.expressions` · `jianguo.actions` · `jianguo.gazes` · `jianguo.visemes`

### 例子

```js
// 按音频包络驱动口型
jianguo.set({ action: 'talk' });
const stop = jianguo.on('frame', () => {
  const v = Math.abs(Math.sin(performance.now() / 90));
  jianguo.set({ mouth: v });
});

// 编排一段时间轴
jianguo.play([
  { at: 0,    scene: 'night',  action: 'idle' },
  { at: 1200, action: 'talk',   expression: 'smile' },
  { at: 4000, action: 'think',  expression: 'confused' },
  { at: 7000, scene: 'cafe' }
]);

// 逐帧导出（给 AI 合成视频用）
const blobs = await jianguo.frames({ fps: 25, count: 150 });
```

---

## 网址参数

任何参数都能写进 URL，打开即生效：

```
jianguo-avatar.html?scene=cafe&bg=transparent&expression=smile&action=talk&gaze=left&rot=90&crop=30,4,34,44&scale=32&ui=0&auto=0&mirror=1
```

| 参数 | 说明 |
| --- | --- |
| `scene` `bg` `expression` `action` `gaze` | 同 `set()` 的同名字段 |
| `rot` | `0` `90` `180` `270` |
| `crop` | `x,y,w,h`（场景坐标系） |
| `scale` | 导出倍数 `1`–`64` |
| `ui=0` | **纯净模式**：隐藏全部界面、页面背景透明、成品画面铺满窗口 |
| `auto=0` | 关掉自动眨眼和待机张望 |
| `mirror=1` | 水平镜像 |

### 纯净模式（OBS / iframe）

```
jianguo-avatar.html?ui=0&bg=transparent&crop=30,4,34,44
```

- 页面背景透明，画布带 alpha，可以直接叠在视频上
- 成品画面按窗口尺寸铺满，适合当 **OBS 浏览器源**（在 OBS 里加「浏览器」源，填这个 URL，宽高按你的画布设）
- 在 iframe 里嵌入同理

---

## AI 做视频

`frames()` 会按固定 fps 推进内部动画并返回 PNG 序列，和外部音频对齐后用 ffmpeg 合成即可：

```js
jianguo.set({ scene: 'night', action: 'talk', expression: 'smile' });
const blobs = await jianguo.frames({ fps: 25, count: 150 });   // 6 秒
// blobs[i] 就是第 i 帧的 PNG，存盘后：
// ffmpeg -i frame_%05d.png -i voice.wav -c:v png -r 25 -i voice.wav -c:a aac -shortest out.mp4
```

想要严格对齐音频，就让音频分析给出每帧的口型开合度，逐帧 `jianguo.set({ mouth: v })`。

---

## 文件

```
jianguo-avatar.html     主页面（单文件，无依赖，直接打开）
docs/variants.html      早期造型候选页（存档，造型已迭代过）
docs/screenshot.png     页面截图
```

## 说明与限制

- 说话口型是**固定节奏循环**，不与声音同步；想要对齐请用 `mouth` / `viseme` 由外部驱动。
- 旋转只支持 90° 整数倍 —— 任意角度会破坏像素网格的锐利度。
- 全部画面是代码程序化绘制的（字符画 + 矩形 + 过程化图形），没有使用任何图片素材或生成式图像。
