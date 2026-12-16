---
tags:
  - AE
  - PV
  - 动态排版
  - 文字PV
category: 动态排版与文字PV
plugin:
  - AE原生
difficulty: 入门
---

# AE原生文字动画器逐字进场详解

很多剪辑师做逐字动画还在一个个拆图层、或者疯狂依赖外部预设，其实 **AE 原生文字动画器（Text Animator）** 配合 **`Advanced > Shape（形状）` 与 `Ease High / Ease Low`**，不用任何插件、只需 **2 个关键帧**，就能做出电影级丝滑逐字进场。

## 1. 为什么新手用文字动画器显得生硬死板？

新手默认做法：加 `Position + Opacity` → 把 `Range Selector` 的 `Start` 从 `0%` 拉到 `100%`。
- **问题所在**：默认的 `Shape` 是 **`Square`（方形）**，每个字就像机械开关一样「瞬间开始、匀速移动、硬刹停」，毫无顺滑感！

## 2. 电影级丝滑逐字弹出：黄金核心配方（必背）

只要把 `Range Selector > Advanced` 里的 **`Shape` 从 `Square` 改成 `Ramp Up`（斜坡向上）**，所有字立刻变成自带缓动波浪的丝滑流！

### 万能照抄步骤（底部升起淡入）
1. 选中文字层，展开 `Text` → 点右侧 **`Animate > Position`**，再点 `Animator 1` 右侧 **`Add > Property > Opacity`**（在同一个动画器里组合多个属性！）。
2. 设置初始偏移状态（文字出现前的样子）：
   - `Animator 1 > Position`：`[0, 65]`（向下偏移 65px）。
   - `Animator 1 > Opacity`：`0%`。
3. 展开 **`Range Selector 1 > Advanced`**，按下面参数修改：

| 参数 | 设置数值 | 底层作用 |
| :--- | :--- | :--- |
| **`Shape`（形状）** | **`Ramp Up`（斜坡向上）** | 让每个字按平滑斜坡梯度依次启动，彻底告别方块式机械感 |
| **`Ease High`（缓高）** | `0%` | 控制起始端缓冲（`0%` 代表起步利落干脆） |
| **`Ease Low`（缓低）** | **`65% ~ 85%`** | **核心灵魂参数！** 控制每个字到达终点的刹停丝滑度，数值越高停得越柔顺 |
| **`Randomize Order`** | 按需选 `On` / `Off` | 开启后打乱出现顺序，适合科技感或散落抒情歌词 |

4. 给 **`Range Selector 1 > Offset`（偏移）** 打关键帧（注意改了 `Ramp Up` 后必须 K `Offset`，不再 K `Start`！）：
   - 第 `0 帧`：**`-100%`**（所有字完全隐藏）
   - 第 `25 ~ 35 帧`：**`+100%`**（所有字丝滑落位）
   - 提示：`Offset` 两个关键帧保持**线性（Linear）**即可，因为单个字的缓动已经由 `Ease Low` 接管了！

> [!tip] 让每个字像从一条隐形缝隙里切出来（无淡入纯遮罩感）
> 把上面的 `Opacity` 删掉（保持 100%），给文字层建一个紧贴文字底边的矩形做新版 `Track Matte`（Alpha Matte），配合 `Ramp Up` + `Ease Low = 80%` + `Position Y = 110`，立刻得到顶级商业片和日系 PV 最常用的 **「遮罩切出逐字升起」**！

## 3. 五大高频文字动画器组合配方（直接照抄）

在同一个 `Animator 1` 中叠加不同属性，瞬间衍生出 5 种商业级 PV 文字动效：

| 动效风格 | Animator 内添加的属性与初始值 | Advanced 设置 | 适用场景 |
| :--- | :--- | :--- | :--- |
| **1. 电影呼吸拉开** | `Tracking Amount = 35`（或 `-20`）+ `Opacity = 0%` + `Blur = 15` | `Ramp Up`，`Ease Low = 75%` | 抒情慢歌 PV、片头大标题、情感独白 |
| **2. Q 弹逐字蹦出** | `Scale = [0%, 0%]`（需先把 `More Options > Grouping Alignment` 调为 `[0%, -25%]` 让缩放支点在字中心） | `Ramp Up`，`Ease High = -40%`，`Ease Low = 85%` | 欢快 MG、活泼日系曲绘 PV |
| **3. 3D 翻牌落位** | 展开文字层 `Text > Animate` 菜单勾选 **`Enable Per-character 3D`** → 加 `X Rotation = -90°` + `Position Z = 80` + `Opacity = 0%` | `Ramp Up`，`Ease Low = 80%` | 科技风商业 MG、现代极简歌词 |
| **4. 挥棒斜切甩入** | `Position = [-40, 50]` + `Rotation = -18°` + `Skew = 15°` + `Opacity = 0%` | `Ramp Up`，`Ease Low = 80%` | 疾走系摇滚 PV、高燃卡点文字 |
| **5. 逐字过冲弹跳（无需表达式）** | **叠两个动画器**：`Animator 1` 把 `Scale` 设为 `0%`（`Offset -100%→100%`）；再建 `Animator 2` 把 `Scale` 设为 `120%`，`Shape` 选 **`Triangle`（三角形）**，`Offset` 错后 3 帧从 `-100%→100%` | `Animator 2` 设 `Ease High = 50%`，`Ease Low = 50%` | 想要极致的卡通波浪逐字弹跳，且运行速度比表达式快 5 倍 |

## 4. `Ramp Up` vs `Ramp Down`：进场与退场不搞混

- **进场（文字从无到有）**：用 **`Ramp Up`**，`Offset` 从 **`-100% → +100%`**，`Ease Low = 80%`（每个字快出慢停）。
- **退场（文字从有到无）**：用 **`Ramp Down`**，`Offset` 从 **`-100% → +100%`**，**`Ease Low = 80%`、`Ease High = 0%`**（退场是从 `0%` 静止走向 `100%` 消失，拉高 `0%` 端对应的 `Ease Low` 才能实现每个字慢慢蓄力起步、加速飞走消失）。

> [!warning] 逐字缩放/旋转歪掉的元凶：`Grouping Alignment`
> 文字动画器里默认每个字符的锚点在**左下角基线（Baseline）**，所以直接加 `Scale` 或 `Rotation` 会觉得字是歪着放大的！
> 解决办法：展开 `Text > More Options > Grouping Alignment`，把 Y 值从 `0%` 调到 **`-25% ~ -35%`**（肉眼看字符十字红点落到字正中心即可）。

> [!note] 存成自己的 `.ffx` 预设库
> 调好一套丝滑的 `Animator 1` 后，直接选中 `Animator 1` → 菜单栏 `Animation > Save Animation Preset...`，保存为 `Text_SlideUp_Smooth.ffx`。以后新建文字层只需在 `Effects & Presets` 里双击一键套用，全流程只需 1 秒！

## 🔗 相关招式
- [[歌词与曲绘PV排版构图与视觉层级]]
- [[歌词SRT批量导入与中英日混排竖排避坑]]
- [[描边镂空故障与手写笔触文字特效]]
- [[新版TrackMatte轨道遮罩与全局一键换色]]
