---
tags:
  - AE
  - PV
  - 3D摄像机
  - 表达式
category: 摄像机与空间运镜
plugin:
  - AE原生
difficulty: 进阶
---

# PV 经典运镜模板与景深抽焦实操

架好 3D 空间与空对象控制器（`CAM_CTRL`）后，镜头动得“像不像大片”，核心就看**空对象 K 帧套路 + 曲线呼吸感 + 精准景深抽焦（Rack Focus）**。

---

## 🎬 一、四大经典 PV 运镜空对象 K 帧模板

以下全部基于**双节点摄像机（35mm / 50mm）父级绑定至 3D 空对象 `CAM_CTRL`** 操作，给出 24fps / 30fps 参考时长：

### 1. 情绪推拉（Dolly In / Dolly Out）
- **适用场景**：副歌渐入慢推聚焦人物眼睛；鼓点炸开瞬间极速拉远揭示全场景。
- **操作参数**：
  - 选中 `CAM_CTRL` 按 `P` 打开 `Position`（右键 `Separate Dimensions` 拆分 XYZ 三轴最方便调曲线！注意 AE 3D 空间里默认摄像机位于负 Z 轴看向 `+Z` 画面深处，因此**向前推近是增大 `+Z`，向后拉远是减小 `-Z`**）。
  - **慢推抒情**：`Z Position` 从 `0` → **`+280 ~ +450`**（持续 `2.5 ~ 4 秒`，保持匀速或轻微缓入，**千万别中途突然刹停**！）。
  - **卡点急拉**：在鼓点前后 **`12 ~ 16 帧`**（24fps）或 **`15 ~ 20 帧`**（30fps），`Z Position` 从 **`+500` → `-150`**（或从 `0` → `-650`）；速度图表拉成**先快后慢爆冲滑停曲线**（出点拉杆 **`15% ~ 20%`**、入点拉杆 **`85% ~ 90%`**），后半段留出长尾巴漂移。

### 2. 电影环绕（Orbit）
- **适用场景**：展示 2.5D 立绘层次、3D 歌词立体环绕。
- **操作参数**：
  - 确保 `CAM_CTRL` 的 XYZ 坐标正好落在**主角胸口/中心点**（如 `[960, 540, 0]`）。
  - **绝不要手动 K 摄像机的 X/Z 弧线！**直接 K `CAM_CTRL` 的 **`Y Rotation`**：
    - 抒情慢环绕：从 **`-12°` → `+12°`**（2.5D 纸片立绘环绕**切忌超过 `±25°`**，否则从侧面会看出纸片穿帮！）。
    - 燃系切镜甩环绕：切点后 10 帧从 `-22°` 急甩到 `0°`，速度图表拉成出快入慢。

### 3. 斜切荷兰角（Dutch Angle / Roll）
- **适用场景**：摇滚/暗黑/悬疑/反派登场，制造不安感与视觉冲击力。
- **操作参数**：
  - K `CAM_CTRL` 的 **`Z Rotation`**：从 `0°` 缓慢倾斜至 **`-6° ~ -12°`**（或卡点瞬间切到 `+8°` 再缓慢回正到 `+3°`）。
  - 配合轻微推近（`Z: 0 -> +180`），视觉压迫感拉满。

### 4. 跟拍追踪 + 极微手持呼吸（Pan / Track + Idle Motion）
- **适用场景**：横向长画卷扫镜、多个图文卡片空间穿梭。
- **操作参数**：
  - K `X Position` 从左到右切换场景，在目标落点前留出**持续漂移感**：不要让目标完全死停，而是在终点后继续极其缓慢地推进 `20 ~ 35 px`，配合下一刀转场切走。
  - **加一点点活人手持微颤**：在 `CAM_CTRL` 的 `Position` 上叠加极低频表达式（若已拆分维度，可加在 `Orientation` 或另建子级空对象 `CAM_SHAKE`）：
    ```javascript
    wiggle(0.5, 12) // 每 2 秒温和浮动 12 像素，彻底消除机位死板感
    ```

---

## 🔍 二、摄像机景深（Depth of Field）黄金参数

运镜全部调顺后，选中摄像机快按 **`AA`** 展开 `Camera Options` 开启景深：

| 参数名 | 推荐实战数值 | 调参逻辑与避坑 |
| :--- | :--- | :--- |
| **`Depth of Field`** | **`On`** | 预览运镜阶段保持 `Off`，最终调光阶段再开 |
| **`Aperture`（光圈）** | **`45 ~ 120 px`** | 控制虚化强度。日常柔和景深 `50~80`，梦幻大散景 `100~160` |
| **`Blur Level`（模糊级别）** | **`100% ~ 140%`** | 建议保持 `100%`，优先调 `Aperture`；拉超 `200%` 渲染耗时暴增 |
| **`Iris Shape`（光圈形状）** | **`Fast Rectangle`** / **`Hexagon`** | 赶片预览用 `Fast Rectangle` 提速；出片有亮斑选 `Hexagon` / `Octagon` 出六角散景 |
| **`Highlight Gain`（高光增益）** | **`30% ~ 60%`** | 配合 `Highlight Threshold: 75%~85%`，让背景亮部颗粒绽放通透光斑 |

---

## 🎯 三、神级表达式：对焦距离自动锁死目标 & A→B 丝滑抽焦

新手开景深最大的噩梦是：**摄像机一往前推，主角瞬间糊成马赛克**！因为默认的 `Focus Distance` 是死数字，不会跟着摄像机和主角的距离自动更新。

### 1. 自动锁焦表达式（无论怎么推拉环绕，主角永远 100% 锐利！）
按住 `Alt` 点击摄像机 **`Focus Distance`** 码表，粘贴下方**精准光轴投影版表达式**（比简单 `length()` 更精准，即使主角不在画面正中央也不会偏焦！）：
```javascript
// 把引号里的名字改成你要锁焦的主角图层名
var targetLayer = thisComp.layer("Char_Hero");

var camPos = toWorld([0, 0, 0]);
var targetPos = targetLayer.toWorld(targetLayer.anchorPoint);
var camVec = normalize(toWorldVec([0, 0, 1])); // 摄像机光轴正前方单位向量
var toTarget = targetPos - camPos;

Math.abs(dot(toTarget, camVec)); // 投影到摄像机光轴的真实垂直对焦距离
```

### 2. A 图层 → B 图层电影级“抽焦（Rack Focus）”表达式
想实现“先前景花瓣/副标题清晰 → 1 秒内丝滑抽焦到后方主角立绘清晰”：
1. 给摄像机图层添加一个 **`Effect > Expression Controls > Slider Control`**，重命名为 **`Focus_Mix`**（数值 `0` 代表锁焦 A，`100` 代表锁焦 B）。
2. 给 `Focus_Mix` 在需要抽焦的 **`12 ~ 24 帧`** 内从 `0` K 到 `100`（按 `F9` 缓动）。
3. 在摄像机的 **`Focus Distance`** 上粘贴下方表达式：
```javascript
var layerA = thisComp.layer("FG_Title");  // 起始对焦图层 A
var layerB = thisComp.layer("Char_Hero"); // 目标对焦图层 B
var mix = effect("Focus_Mix")(1);  // 0~100 抽焦滑块（用索引 (1) 兼容中英文版 AE）

var camPos = toWorld([0, 0, 0]);
var camVec = normalize(toWorldVec([0, 0, 1]));

var distA = Math.abs(dot(layerA.toWorld(layerA.anchorPoint) - camPos, camVec));
var distB = Math.abs(dot(layerB.toWorld(layerB.anchorPoint) - camPos, camVec));

linear(mix, 0, 100, distA, distB);
```
> [!important] 别忘了勾上 `Lock to Zoom` 的防坑提醒
> 如果你想用表达式控对焦，确保摄像机设置里的 **`Lock to Zoom` 处于关闭状态**（`Off`），否则 `Focus Distance` 会被强行锁死为焦距值。

---

## ⚡ 四、极速平替：真 3D 景深太卡怎么办？

当合成里图层超 50 个且叠了粒子与发光，开真 3D 景深可能 1 帧要渲染 10 秒。赶片可以用以下 **2 种极速假景深平替**：
1. **单层 `Fast Box Blur` 手动 K 抽焦**：给前景层 K `Blur Radius: 0 -> 18`，同一时间给中景层 K `Blur Radius: 18 -> 0`，勾选 `Repeat Edge Pixels`，速度提升 **15 倍**！
2. **原生 `Camera Lens Blur` + 灰度深度图**：在顶部建调整图层加 `Effect > Blur & Sharpen > Camera Lens Blur`，将 `Blur Map` 指向一张黑白渐变图层（白模糊、黑清晰），直接 K `Blur Focal Distance`（`0 ~ 255`）就能实现几乎以假乱真的散景抽焦。

---

## 🔗 相关招式
- [[3D空间分层双节点摄像机与灯光渲染避坑]]
- [[摄像机推拉甩镜与空间衔接转场]]
- [[速度图表与值图表深度实战]]
- [[高频实用表达式-抖动循环延迟与等宽描边]]
