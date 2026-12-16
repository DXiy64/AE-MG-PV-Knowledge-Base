---
tags:
  - AE
  - MG
  - PV
  - 脚本插件
category: 插件与效率脚本清单
plugin:
  - Motion 4
  - Flow
  - Overlord
  - Deep Glow
  - Trapcode Particular
difficulty: 入门
---

# MG 与 PV 必装效率脚本与特效插件清单（含原生免费平替）

做 MG 与 PV **最烧时间的从来不是炫酷特效，而是调锚点、拉曲线、导矢量、排歌词与做错帧**。先装对“效率脚本”把制作速度翻倍，再按需装“视觉特效插件”锦上添花。

> [!note]
> **先分清“脚本”与“插件”的安装目录（新手 90% 装错路径）**：
> - **UI 面板脚本（`.jsxbin` / `.jsx`）**：放进 `After Effects <版本>\Support Files\Scripts\ScriptUI Panels\`，重启后在顶部菜单 **`Window（窗口）`** 最下方打开；首次使用需在 `Edit > Preferences > Scripting & Expressions` 勾选 **`Allow Scripts to Write Files and Access Network`**。
> - **CEP 扩展面板（`.zxp`）**：如 `Motion 4`、`Flow`、`Overlord`，需用 `ZXPInstaller` 或 `Anastasiy's Extension Manager` 安装，在 **`Window > Extensions（扩展）`** 里打开。
> - **特效插件（`.aex`）**：放进 `Support Files\Plug-ins\`（或全局公共目录 `C:\Program Files\Adobe\Common\Plug-ins\7.0\MediaCore\`），在 `Effects & Presets` 面板搜名字使用。

---

## 一、MG & PV 七大必装效率脚本（省下 70% 机械操作）

| 脚本名称 | 收费/开源 | 核心神技（为什么必装） | 最高频实战场景 |
| :--- | :---: | :--- | :--- |
| **`Motion 4`** | 付费 | MG 界瑞士军刀：九宫格一键归中锚点、一键滑块拉曲线、`Excite` 自动弹性过冲、批量错帧、图层克隆与内置色板 | 几乎每一步都会点，把 10 步原生操作压缩成 1 次点击 |
| **`Flow`** | 付费 | 可视化贝塞尔曲线库：直接看曲线预览图一键赋予，支持保存自己的专属曲线预设并读取现有关键帧曲线 | 全片统一动效缓动气质，告别反复切速度图表手拽手柄 |
| **`Overlord`** | 付费 | **Illustrator ↔ AE 双向一键推送**：选中 AI 里的图形点一下按钮直接变成 AE 可编辑形状图层，彻底跳过保存/导工程/转矢量 | 所有含 AI 扁平插画、图标、Logo 的 MG 与商单必备 |
| **`TextEvo 2`** | 付费（支持随心付） | 极简文字逐字/逐词/逐行延迟进场：自带位置/缩放/旋转/透明度/字距与错帧滑块，不用去原生文字动画器里层层翻参数 | 高速排整首歌词 PV、标题弹字、批量字幕进出场 |
| **`EaseCopy`** | 付费（支持随心付） | **只复制/粘贴关键帧的缓动曲线，不覆盖数值本身** | 图层 A 是缩放、图层 B 是位移，想让两者运动节奏完全同步时一键秒传曲线 |
| **`Duik Angela`** | **免费开源** | 行业标准绑骨与物理工具箱；MG/PV 轻量化最常用它的 **`Spring`（自动弹性）**、`Wave`（自动飘动）与简易 FK/IK 骨链 | 立绘头发/衣摆自然飘动、免手 K 物理摆动、偶发性角色骨骼动画 |
| **`pt_ImportSubtitles`** | 付费 | 直接把 `.srt` 字幕文件一键导入 AE 生成标准可编辑文字图层（或带时间码的单一文字层） | 整首 3~5 分钟歌词 PV 开工第一步，省去 2 小时手敲时间轴 |

> [!tip]
> **预算有限的新手平替组合**：买不起 `Motion 4` / `Flow`？前期完全可以用 **AE 原生速度图表 + 本库 `08` 模块的可复制表达式** + **免费开源的 `Duik Angela`** + **免费歌词导入脚本 `SRT to AE` / `Subtitle Pro`**，核心效率能覆盖到 80% 以上！

---

## 二、五大高频视觉特效插件 + AE 原生免费平替对照表

并非每个项目都需要装全套重型插件。下面列出 MG / PV 中出场率最高的 5 款特效插件，以及**0 插件交片时的原生免费平替方案**：

| 商业插件 | MG / PV 核心用途 | 关键防踩坑提醒 | AE 原生免费平替方案 |
| :--- | :--- | :--- | :--- |
| **`Deep Glow`** | 物理真实光学衰减发光，色彩饱和度高、暗部过渡极柔，矢量与文字瞬间高级 | **`Threshold` 单位为 `0% ~ 100%`**（别输成 `0.8` 导致全屏爆白）；开启 `16bpc` 防色带；矢量层发光被裁切时加原生 `Grow Bounds` 放其上方 | **多层叠加原生 `Glow`**：第 1 层 `Glow Radius = 15~25` 做紧贴核心亮边，第 2 层 `Glow Radius = 120~200` 做大范围氛围漫反射，改 `A & B Colors` 控色相 |
| **`Trapcode Particular`** | 3D 空间粒子系统：飘雪、花瓣、火星、光斑悬浮、粒子拖尾与摄像机真景深交互 | 粒子数太高极易爆显存；预览时切 `Quarter` 或降低 `Particles/sec` 测试，定稿后开代理/局部预渲染 | **原生 `CC Particle World`**（支持跟随 AE 3D 摄像机做真空间视差）或 **`CC Particle Systems II`**（轻量化 2D 飘尘/火花） |
| **`Optical Flares`** | 镜头光晕、炫光转场、PV 副歌氛围暖光/冷光扫过 | 务必加在黑色纯色层上并将混合模式改 **`Screen`（滤色）** 或 **`Add`（相加）**，并开启 `16bpc` 消色带 | 原生 **`Lens Flare`**（套 `CC Toner` 改色）或直接叠实拍 **Light Leak 漏光视频素材** 改 `Screen` 模式（往往比合成光晕更自然） |
| **`Element 3D`** | AE 内部高速 GPU 实时渲染 `.obj` 3D 模型、强金属/玻璃材质立体字、3D 场景搭建 | 吃独立显卡显存；注意它作为 2D 效果渲染层无法直接和普通 AE 3D 层穿插遮挡（需靠 Z-Depth 深度通道或辅助遮罩解决） | **AE 2024+ 原生 `Advanced 3D` 渲染器**（直接导入 `.glb / .obj` 模型 + 环境贴图 IBL 照明）或 **`Cinema 4D` 渲染器** 做立体挤压文字 |
| **`Sapphire`（蓝宝石）** | 高质量镜头震动（`S_Shake`）、放射色散（`S_WarpChroma`）、体积扫光（`S_Rays`）、故障风（`S_DigitalDamage`） | 使用 `S_Shake` / `S_WarpChroma` 务必把边缘模式 `Wrap X/Y` 改 **`Reflect`** 防黑边；`S_Rays` 很吃性能 | `wiggle()` + `Motion Tile` 替代震动；原生 **`VR Chromatic Aberrations`** 替代色散；**`CC Light Burst 2.5` / `CC Radial Fast Blur`** 替代体积光束 |

---

## 三、分阶段装机路线（拒绝一上来装几十 G 插件把 AE 拖死）

1. **阶段 1（新手入门 / 0 预算）**：纯 AE 原生 + **`Duik Angela`**（免费）+ 免费 `.srt` 歌词导入脚本 + 本库 `08` 表达式库。先把曲线、父子级、形状图层与 3D 摄像机练熟。
2. **阶段 2（效率起飞 / 商单接单）**：优先补齐 **`Motion 4`**（或 **`Flow` + `EaseCopy`**）+ **`Overlord`**（若常接 AI 扁平 MG 单）+ **`TextEvo 2`**。效率提升立竿见影。
3. **阶段 3（视觉质感拉满 / 商业 PV）**：按题材补 **`Deep Glow`**（全题材万能，第一优先级）→ **`Trapcode Particular`**（曲绘 PV 氛围必用）→ **`Optical Flares` / `Sapphire`**。

---

## 🔗 相关招式

- [[AI矢量无损导入与Overlord联动流程]]
- [[歌词SRT批量导入与中英日混排竖排避坑]]
- [[AE操控点PuppetPin与Duik简易飘动绑定]]
- [[Particular与原生粒子飘雪火星光斑实战]]
- [[矢量光效DeepGlow体积光与镜头漏光]]
