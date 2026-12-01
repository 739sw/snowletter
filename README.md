# Snowletter · 寄一场雪

> 送给朋友一颗圣诞树
> A Christmas tree, for a friend.

**版本 / Version:** 3.29　**制作人 / Producer:** [739zh](https://github.com/739zh)

**在线预览 / Live demo:** <https://snowletter-card.app.workbuddy.host/>

---

## 中文

### 这是什么

一个**单文件**的交互式圣诞贺卡，用 Canvas 2D 实时绘制，零外部依赖、零网络请求，断网也能完整播放。

打开后会依次发生：

1. **树自下而上，一层一层长出来**（24 层，每层 0.165 秒），每层落地时向外扩散一圈光环
2. **环绕的星月**：一条倾斜轨道上 72 颗星 + 一枚月牙，绕树公转，会被树干正确遮挡
3. **双股光带**从树底螺旋盘绕到树尖（冰蓝 4.15 圈 + 浅金 4.8 圈）
4. 树完全成型后，**上方三分之二区域开始落流星雨**（远/中/近三层景深）
5. **树顶金星**爆闪，同时左下角弹出播放器自动播放背景音乐
6. 右下角用**仙女棒燃烧的火花**一笔一笔写出 “To my friends”
7. 点「保存图片」导出 PNG，左下角落款 `Love, 739` **只写进图片，屏幕上不显示**

### 交互

| 控件 | 位置 | 作用 |
|---|---|---|
| 「星」 | 右上角 | 切换流星密度：25% / 75% / 100% / 150%（竖屏默认 65%，横屏 75%） |
| 「雪 +」 | 右上角 | 加大雪量 |
| 「重播」 | 右上角 | 从头播一遍 |
| 「保存图片」 | 右上角 | 导出当前画面为 PNG（含落款） |
| 「录制」 | 右上角 | 录 20 秒视频（60fps / MP4），录制中隐藏界面 |
| 分享图标 | 左上角 | 复制链接 + 弹出二维码 |
| 播放器 | 左上角 | 播放/暂停、切歌、拖进度、切两首曲子 |

### 竖屏适配

以 **20:9** 为竖屏基准：树按宽度收到 81%、冠顶钉在 21% 高度，下方整块留给题辞；流星雨只落在背景上 1/2；播放器、控制条、题辞统一缩一档。横竖屏切换会自动重排。

### 技术要点

- **树不是粒子，是逐根针叶的线条**：24 层 × 每层 11~20 条枝臂 × 每条 11~20 根针叶，每根针叶两段折线。每一笔带“出生时间”，增量画进一张离屏线稿板，每帧只补画到当前时刻为止 —— 这就是“自己画出来”的观感来源。
- **流星用锥形三角 + 沿长度渐变**渲染，而不是等宽描边，避免廉价感；三层景深（速度/长度/粗度/亮度各不同）。
- **内置极简 QR 编码器**（字节模式 / 纠错 L / 版本 1-9 / 8 种掩码按罚分择优），二维码纯前端实时生成，不依赖任何在线接口。已用 Nayuki 的 `qrcodegen` 参考实现逐格比对：4 组文本 × 8 种掩码 **32/32 完全一致**。
- 落款用**离屏合成**：导出时另开一张同尺寸画布，拷贝当前画面后在上面补写签名，屏幕那张画布完全不碰。
- 帧率实测（Chrome 无头 + CDP 探针）：**165fps，p50 6.1ms，0 帧超过 20ms**。

### 调试参数

```
?t=20          跳到第 20 秒
&freeze=1      定格在该帧并停掉动画（截图可复现）
&sign=1        在屏幕上预览落款（仅调试用）
&d=0..3        直接指定流星密度档位
```

### 音频版权说明

仓库内 `index.html` 默认内嵌了两首**商业音乐**（《原点》孙燕姿 & 蔡健雅、《Planetarium》Justin Hurwitz），版权归原作者与唱片公司所有，**不在本项目开源协议覆盖范围内**。

若要公开发布或商用，请替换为你有授权的音乐（或直接删掉 audio 部分）。替换方式见页面顶部的构建说明注释。

### 协议

代码部分以 **MIT License** 开源，详见 [LICENSE](LICENSE)。

---

## English

### What is it

A **single-file** interactive Christmas card, rendered live with Canvas 2D — no dependencies, no network requests, works completely offline.

On load, in order:

1. **The fir grows from the bottom up, tier by tier** (24 tiers, 0.165 s each), each tier releasing a ring of light as it lands
2. **An orbiting star-and-moon ring** — 72 stars plus a crescent on a tilted orbit, correctly occluded by the tree
3. **Two ribbons of light** spiral up from the base (ice blue, 4.15 turns + pale gold, 4.8 turns)
4. Once the tree is complete, **a meteor shower begins in the upper two-thirds**, rendered in three depth layers
5. **The gold star** flares, and the player appears bottom-left with music
6. The bottom-right writes **“To my friends”** with a sparkler — a burning frontier trailing live sparks
7. “Save image” exports a PNG with `Love, 739` signed in the corner — **in the file only, never on screen**

### Controls

| Control | Where | What it does |
|---|---|---|
| 「星」 (star) | top-right | Cycle meteor density 25% / 75% / 100% / 150% (defaults: 65% portrait, 75% landscape) |
| 「雪 +」 | top-right | Heavier snowfall |
| 「重播」 | top-right | Replay from the start |
| 「保存图片」 | top-right | Export the current frame as PNG (signed) |
| 「录制」 (Record) | top-right | Record a 20 s clip (60 fps, MP4) with the UI hidden |
| Share icon | top-left | Copies the link and shows a QR code |
| Player | top-left | Play/pause, next track, seek, two tracks |

### Portrait layout

Tuned for a **20:9** portrait baseline: the tree is scaled to 81% width with its crown pinned at 21% height, leaving the lower block for the greeting; the meteor shower is clipped to the upper half of the background; the player, toolbars and greeting all drop one size step. Landscape ↔ portrait reflows automatically.

### Implementation notes

- **The tree isn’t particles — it’s individual needle strokes.** 24 tiers × 11–20 boughs × 11–20 needles each, every needle two segments. Each stroke carries a birth time and is painted incrementally into an offscreen plate, so each frame only draws what is due. That’s where the “drawing itself” feel comes from.
- **Meteors are tapered triangles with a length-wise gradient**, not uniform strokes — that’s what keeps them from looking cheap. Three depth layers vary speed, length, width and brightness.
- **A tiny built-in QR encoder** (byte mode, ECC L, versions 1–9, all 8 masks scored by the spec’s penalty rules). QR codes are generated client-side, no online service. Verified cell-by-cell against Nayuki’s `qrcodegen` reference: **32/32 exact matches** across 4 strings × 8 masks.
- The signature is composited **offscreen**: export copies the frame to a scratch canvas, signs the copy, and never touches the visible canvas.
- Measured performance (headless Chrome + CDP probe): **165 fps, p50 6.1 ms, zero frames over 20 ms**.

### Debug flags

```
?t=20          jump to second 20
&freeze=1      freeze that frame and stop the loop (reproducible screenshots)
&sign=1        preview the signature on screen (debug only)
&d=0..3        force a meteor density level
```

### Audio licensing

`index.html` embeds two **commercial tracks** (原点 by 孙燕姿 & 蔡健雅; Planetarium by Justin Hurwitz). Copyright remains with the original artists and labels; **the MIT license does not cover them**.

For public distribution or commercial use, replace them with music you have rights to (or drop the audio block entirely). See the build notes at the top of the file.

### License

Code is released under the **MIT License** — see [LICENSE](LICENSE).

---

## 说明 / Note

本项目由 **wb**（WorkBuddy）生成，**经项目主人在上传前审核确认**后发布。
This project was generated by **wb** (WorkBuddy) and **uploaded after review and approval by the project owner**.
