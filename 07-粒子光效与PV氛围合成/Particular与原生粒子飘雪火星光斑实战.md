---
tags:
  - AE
  - PV
  - 粒子光效
  - 3D摄像机
category: 粒子光效与PV氛围合成
plugin:
  - Trapcode Particular
  - AE原生
difficulty: 高阶
---

# Particular 与原生粒子飘雪、火星、光斑实战

在曲绘与歌词 PV 中，**飘雪、飞舞火星、梦幻散景光斑（Bokeh）**是打破静态冷清感、瞬间拉升空间纵深与空气感的三大核心氛围粒子。本篇提供插件王者 **`Trapcode Particular`** 的三套可直接照抄参数模板，以及**零插件 AE 原生平替**完整配置。

---

## ⚠️ 一、建粒子层前必背 3 条铁律（90% 新手必踩坑）

1. **必须建在“与合成同尺寸的 2D 纯色层（Solid）”上**：按 `Ctrl + Y` 建纯色层（点 `Make Comp Size`），再加 `Particular` 或 `CC Particle World`。
2. **绝对禁止给粒子图层打开 AE 的 3D 开关！**
   - `Trapcode Particular` 和 `CC Particle World` 都是内部真 3D 引擎，**会自动读取当前合成里的 3D 摄像机视角**。一旦手贱点亮了粒子图层的 3D 立方体开关，粒子会被瞬间压扁成一张 2D 纸片，摄像机一转直接穿帮！
3. **解决“第 0 帧屏幕空空如也”的预演秘诀**：
   - 粒子默认从第 0 秒开始吐出，刚进镜头前 2 秒画面里没粒子很尴尬。
   - **解法 A（通用最稳）**：把粒子图层整体往时间轴左侧提前 **`3 ~ 5 秒`**（拖到负时间区，再拉长右侧出点），第 0 帧立刻满屏飘满粒子！
   - **解法 B（Particular 专属）**：在 `Emitter` 面板将 **`Pre Run`** 设为 **`100%`**（或配合图层前移），开局即满屏。

---

## ❄️ 二、`Trapcode Particular` 三大氛围直接照抄参数模板

以下参数基于 `1920x1080` 合成，粒子层混合模式建议设为 **`Screen`** 或 **`Add`**。

### 模板 1：唯美 3D 飘雪（冬日 / 抒情曲绘）
| 参数分组 | 参数项 | 推荐数值 | 作用说明 |
| :--- | :--- | :--- | :--- |
| **Emitter（发射器）** | `Particles/sec` | **`80 ~ 150`** | 疏密适中，太多会盖住主角脸 |
| | `Emitter Type` | **`Box`** | 覆盖整个 3D 空间盒子 |
| | `Position XY / Z` | `[960, -150]` / `Z: 200` | 放在画面顶部外缘向下飘落 |
| | `Emitter Size X / Y / Z` | **`2800 / 300 / 2400`** | 足够宽深，保证摄像机推拉不露边界 |
| | `Velocity` | **`15 ~ 30`** | 极低初速度，靠重力与风力自然飘 |
| **Particle（粒子）** | `Life [sec]` | **`6 ~ 10`** | 确保飘出画面底部前不中途凭空消失 |
| | `Particle Type` | **`Sphere`** / `Glow Sphere` | 边缘柔和选 `Feather: 40%~60%` |
| | `Size` / `Size Random` | **`5 ~ 10`** / **`65%`** | 大小错落产生近大远小感 |
| | `Opacity over Life` | **两端渐隐拱形预设** | 避免生硬闪现或突然消失 |
| **Physics > Air** | `Gravity` | **`70 ~ 130`** | 控制下落快慢（正数向下） |
| | `Wind X` | **`-40 ~ +60`** | 制造微微斜飘的微风感 |
| | `Turbulence Field > Affect Position` | **`60 ~ 120`** | **灵魂参数！**让雪花产生不规则盘旋飘落 |

### 模板 2：燃系火星 / 战损飞灰（摇滚 / 暗黑 / 剧情高潮）
| 参数分组 | 参数项 | 推荐数值 | 作用说明 |
| :--- | :--- | :--- | :--- |
| **Emitter** | `Particles/sec` | **`60 ~ 120`** | 高潮爆发段可瞬时 K 到 `300` |
| | `Emitter Type` | **`Box`** | `Size X/Y/Z: 2400 / 200 / 1600` |
| | `Position XY` | `[960, 1200]` | **放画面底部外缘**，让火星往上窜 |
| | `Velocity` | **`80 ~ 160`** | 带一点喷射冲力 |
| **Particle** | `Life [sec]` | **`3 ~ 5`** | `Life Random: 40%` |
| | `Size` / `Size Random` | **`3 ~ 7`** / **`70%`** | 细碎火花更有锐度 |
| | `Color over Life` | **浅黄 `#FFF2A6` → 烈橙 `#FF5E00` → 暗红 `#7A1200`** | 还原真实火星冷却变暗过程 |
| **Physics > Air** | **`Gravity`** | **`-140 ~ -240`（负值！）** | 负重力驱动火星热烈上升 |
| | `Turbulence > Affect Position` | **`180 ~ 300`** | 剧烈螺旋升腾，切忌设成 `0` 变直线气泡 |
| | `Motion Blur`（在 Rendering） | **`On`（Shutter Angle `180°~270°`）** | 拉出燃系火星速度拖尾线 |
| **后置发光** | 叠 `Deep Glow` | `Threshold: 60%`, `Radius: 90`, `Exposure: 0.7` | 火星瞬间发烫透亮 |

### 模板 3：梦幻散景光斑（Bokeh）+ 真 3D 摄像机景深联动
1. **Emitter**：`Emitter Type: Box`，`Position: [960, 540, 200]`（包裹整个镜头空间），`Size X/Y/Z: 2800 / 1600 / 2600`，`Particles/sec: 15 ~ 35`，`Velocity: 10`。
2. **Particle**：`Life: 8 ~ 12s`，`Particle Type: Glow Sphere`（或 `Soft Sphere`），`Size: 18 ~ 42`，`Size Random: 70%`，`Opacity: 35% ~ 60%`，`Opacity over Life` 设为平滑缓入缓出。
3. **Physics**：`Gravity: -10 ~ -25`（极缓慢上浮），`Turbulence > Affect Position: 40 ~ 80`。
4. **开启真 3D 景深（核心质感！）**：
   - 确保合成里有一个已开启 `Depth of Field` 的 3D 摄像机。
   - 展开 Particular 的 **`Rendering > Depth of Field`** → 将其设为 **`Camera Settings`**（`DOF Type: Smooth` 或 `Square/Hexagon`）。
   - 瞬间就能看到**贴近镜头的粒子自然虚化成超大梦幻圆光斑，中景主角身边的粒子清晰锐利**！

---

## 🛠️ 三、AE 原生零插件平替方案（完整参数）

没装 Trapcode 插件？AE 自带的两款粒子效果同样能打！

### 1. 极速 2D 飘雪平替：`Effect > Simulation > CC Snowfall`
- **用法**：新建一个黑色纯色层，混合模式设为 `Screen`，加 `CC Snowfall`（如果直接加在原画面上会混在一起难调色，**强烈建议单独建在透明/黑底纯色层上，并取消勾选 `Composite with Original`**！）。
- **抄作业参数**：
  - `Flakes`（数量）：**`4000 ~ 7000`**
  - `Size`（大小）：**`4 ~ 7`**（`Size Variation: 65%`）
  - `Scene Depth`（场景深度）：**`4500 ~ 6500`**（拉大产生前大后小的纵深层次）
  - `Speed`（速度）：**`0.6 ~ 1.2`**
  - `Wind`（风向）：**`120 ~ 280`**，`Wind Variation: 40%`
  - `Wiggle`（飘动抖动）：**`0.8 ~ 1.5`**
  - `Opacity`：`70% ~ 90%`（可再叠一层大尺寸 `Size: 14` + `Fast Box Blur: 12` 伪造近景虚化大雪花！）。

### 2. 原生真 3D 火星/光斑平替：`Effect > Simulation > CC Particle World`
`CC Particle World` **原生支持联动 AE 3D 摄像机**！建在 2D 纯色层上，混合模式设 `Add / Screen`：
- **先关掉参考线**：展开 `Grid & Guides`，取消勾选 `Position`、`Grid`、`Axis Box`、`Horizon`，否则画面会多出难看的坐标网格！
- **火星参数模板**：
  - `Birth Rate`：**`1.8 ~ 3.5`** | `Longevity (sec)`：**`3.5 ~ 5.0`**
  - `Producer > Position Y`：**`+0.6`**（注意：CC Particle World 用归一化坐标，Y 正值向下，放屏幕底部）
  - `Producer > Radius X / Y / Z`：**`1.4 / 0.2 / 1.2`**
  - `Physics > Animation`：**`Twirl`**（螺旋上升，比默认 `Explosive` 自然百倍！）
  - `Physics > Velocity`：**`0.25`** | `Gravity`：**`-0.18`**（负值向上飘） | `Resistance`：**`0.5`**
  - `Particle > Particle Type`：**`Faded Sphere`**（光斑选 **`Lens Convex`** 更通透）
  - `Birth Size`：**`0.06`** | `Death Size`：**`0.01`** | `Size Variation`：**`75%`**
  - `Birth Color`：浅金 `#FFE885` | `Death Color`：烈橙红 `#FF3B00`

> [!warning] 粒子层放在 3D 图层堆中间会打断 3D 空间！
> 因为粒子层本身是 **2D 图层**，如果强行插在 3D 主角和 3D 背景之间，会触发 **3D Binning 隔断**。正确做法：将粒子层放在时间轴**最顶层（或 3D 层最上方）**；如果需要粒子穿过主角前后，在 Particular 的 **`Visibility > Obscuration Layer`** 中指定你的 3D 主角预合成即可实现真实前后遮挡！

---

## 🔗 相关招式
- [[矢量光效DeepGlow体积光与镜头漏光]]
- [[四大PV视觉风格配方与12fps抽帧手绘感]]
- [[3D空间分层双节点摄像机与灯光渲染避坑]]
- [[MG与PV必装效率脚本与特效插件清单]]
