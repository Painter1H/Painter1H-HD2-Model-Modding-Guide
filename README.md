# Painter1H-HD2-Model-Modding-Guide

**《绝地潜兵 2》（Helldivers 2）模型替换与材质 / 动画制作实战手册**  
*A Community Open-Source Handbook for Helldivers 2 Character, Weapon, Material, Shader & Reload Animation Modding*

> **中文为主 · English Navigation Included**  
> 本仓库整理自作者在《绝地潜兵 2》多个角色与武器替换项目中的实战经验、标准化流程（SOP）、底层材质/着色器研究与高频排障记录。所有文档均已去除个人环境配置与私有项目信息，可直接作为开源参考手册查阅。  
>  
> *This repository compiles practical workflows, character rigging SOPs (Standard & Independent Rig), Stingray material/SM5 shader research, and 1P/3P weapon reload animation retargeting guides from real Helldivers 2 modding projects. The main body is written in Simplified Chinese with clean structure for easy browsing or machine translation.*
>
> **维护状态 / Maintenance Status（社区维护 · Community Maintained）**  
> 作者近期重心已转到其他项目，暂时不再主力跟进《绝地潜兵 2》的 Mod 开发与后续版本实测，本仓库现转为社区维护状态。如果后续游戏或工具链更新导致文中哈希、槽位或流程失效，欢迎直接提 PR 修正或开 Issue 补充，看到后会尽量处理合并。  
> *The author has shifted focus to other projects and is no longer actively maintaining this handbook for future game patches. PRs and Issues for version updates, corrections, or new findings are welcome.*

---

## 适用环境与证据约定 / Environment & Verification Legend

- **参考工具链 / Reference Toolchain**：Blender 5.2 LTS、HD2SDK AQ Edition (`2.5.6 ~ 2.6.0`)、HD2-BatchTool (`0.9.4 ~ 0.9.5`)、HD2-PhysBoneTool (`0.9.3 ~ 0.9.4`)、CATS Blender Plugin、FileDiver、`texconv.exe`。
- **时效说明 / Build Notice**：文中出现的游戏归档哈希、Unit ID、材质 ID 与贴图槽位均基于实测时期的游戏版本（2026 年 10 月～12 月）。游戏更新后，请以实际解包结果为准，勿盲目硬编码。
- **证据分级 / Evidence Tags**：手册严格区分每一条结论的验证状态：
  - ✅ **实测通过 (`Verified In-Game`)**：已通过离线回读并在《绝地潜兵 2》游戏实机中验证通过。
  - 🔍 **拆包实证 (`Verified via Disassembly/Unpack`)**：通过社区成品解包或 DXBC/着色器反汇编核实，自制套用需自行实测。
  - 📖 **仅见他人代码 (`Reference Only`)**：基于公开源码、开源工具或社区文档整理，作者本地未实机复测。
  - ❌ **已证伪路线 (`Debunked / Do Not Use`)**：经实测确认会引发崩溃、穿模、黑屏或严重变形的错误方案。

---

## 文档总导航 / Table of Contents

### 1. 角色换模全流程 / Character Modding (`01-character-modding/`)

| 文档 / Document | 内容简介 / Overview |
| :--- | :--- |
| [普通路线角色 Mod 制作手册](01-character-modding/01_normal-route-sop.md) | **Standard Rig SOP**: 沿用原版骨架与挂点（`TP_INITIAL` A-pose 对齐、膝盖对位、偏心低位收肩、按 Unit 合法骨表分件锁权、4K PBR/法线、二次元面部法线柔化、AQ SDK 普通导出与外甲隐藏）。 |
| [普通路线核心原理与已证伪红线](01-character-modding/02_normal-route-principles-and-pitfalls.md) | **Principles & Pitfalls**: 为什么禁用强转 T-pose、偏心低位收肩的几何机理、指尖 `+X` 轴与扭转子骨缩放陷阱、同包双体型穿脱外套、6 条已证伪红线。 |
| [独立骨架角色 Mod 制作手册](01-character-modding/03_independent-rig-sop.md) | **Independent Rig & PhysBone SOP**: CATS 预处理、两轮骨骼精简与保护依赖、工作骨架吸附重绑、初态/持握与可选装备收纳挂点、分件语义标记、PhysBone 弹簧链与三项动作验收、独立封包与回读。 |
| [衣物物理参数、复现排障与表情框架参考](01-character-modding/04_physics-and-animation-guide.md) | **Physics, Backface & Face Frameworks**: PhysBone 各参数含义与调参顺序、Blender 复现穿插/背面剔除补反面、普通路线借骨伪物理对比、`Blink Framework / HD2 Face Framework` 调研。 |
| [普通路线执行检查清单](01-character-modding/checklists/normal-route-checklist.md) | **Standard Route Checklist**: 可直接复制到项目目录逐项打勾的进度表。 |
| [独立骨架执行检查清单](01-character-modding/checklists/independent-rig-checklist.md) | **Independent Rig Checklist**: 覆盖预处理、骨骼优化、物理三动作与独立回读的完整检查表。 |

---

### 2. 材质、贴图与 Shader 研究 / Materials & Shaders (`02-materials-and-shaders/`)

| 文档 / Document | 内容简介 / Overview |
| :--- | :--- |
| [HD2 材质研究手册](02-materials-and-shaders/01_material-research-handbook.md) | **Material Research Handbook**: 按“一材质一大类”组织的完整指南——340B `TocData`/原 Mip 链保活、`-srgbi` 防漂白与 4K→2K 分通道缩放铁律；`Advanced`、`Basic+Fixed`、`original (CRAS)`、`alphaclip+`、`bloom`、`LensCutout`、6 套原生动态流光材质，以及 AQ `ultra_alphaclip` / `ultra_translucent` 的 SM5 定制工法与故障速查表。 |
| [原生动态发光参数与全量玩家武器归档表](02-materials-and-shaders/02_native-emissive-materials-ref.md) | **Native Emissive Params & Weapon Unit Index**: `Dark Fluid`、透明双色流光等原生 GPU 时间驱动材质的完整变量与槽位表，以及 122 把玩家主/副/近战/支援武器的 Unit ID 与归档速查表（含多归档武器汇总规则）。 |
| [三层动态武器着色器与五连环排障实录](02-materials-and-shaders/03_multi-layer-weapon-shader-case.md) | **Multi-Layer Dynamic Weapon Shader Case Study**: 完整复盘“实心内构 + 88% 微透波浪溶解中壳 + 蒙皮 OIT 动态蓝膜”三层架构，及高 32 位根 ID 撞车、无蒙皮刚体 VS、军械库 5 个 `c_ui_3d` PS 漏补、原版 Unit 重复双 LOD 组叠绘等 5 个底层疑难问题的实锤定位与根治。 |

---

### 3. 武器换模与 1P/3P 动画重定向 / Weapons & Animations (`03-weapons-and-animations/`)

| 文档 / Document | 内容简介 / Overview |
| :--- | :--- |
| [武器网格重减面、LOD 精简与挂点对齐](03-weapons-and-animations/01_weapon-mesh-lod-and-sockets.md) | **Weapon Mesh, LOD & Sockets**: 拆点网格“先焊接清废点再减面”、区分 Blender 顶点数与 65,535 GPU 顶点上限、静态挂点骨（如 `attach_muzzle`）零污染写回、线性光反演排障与原版重复 LOD 组精简。 |
| [1P & 3P 换弹动画重定向完整工法](03-weapons-and-animations/02_reload-retargeting-1p-3p.md) | **1P/3P Reload Retargeting**: 第一人称真指节解剖基转译、90° FOV 盲区衔接与刷匣窗口对齐；第三人称 91 骨外下象限极向量求解器、Two-Pass 平滑、趴姿防过零翻号、短角 `l_hand_twist` 防锁死与 9 项自动化硬门禁。 |
| [武器与动画专题红线与踩坑速查](03-weapons-and-animations/03_weapon-and-anim-pitfalls.md) | **Weapon & Animation Pitfalls**: 缺 UV 层静默隐形、漏调 `material_save`、`SaveBonePositions = True` 丢失平移轨、`l/r_hand_twist` 单位矩阵红线、1P/3P 共享武器轨穿胸与脱手悬空等高频雷区汇总。 |

---

### 4. Blender 插件与工具链 / Toolchain & Plugins (`04-toolchain-and-plugins/`)

| 文档 / Document | 内容简介 / Overview |
| :--- | :--- |
| [Blender HD2 三插件分工与协作接口](04-toolchain-and-plugins/blender-hd2-plugins-overview.md) | **Blender Plugins Overview**: `HD2-BatchTool`、`HD2SDK AQ Edition` 与 `HD2SDK Community Edition` 的职责分工、CE 与 AQ 禁止同会话并启的源码根因、以及独立封包与 PhysBone 桥接机制。 |

---

## 快速选型路线 / Quick Start Routing

- **只想给护甲换二次元/外部角色外观，不需要复杂头发/裙摆真物理** → 从 [普通路线角色 Mod 制作手册](01-character-modding/01_normal-route-sop.md) 开始，搭配 [普通路线核心原理](01-character-modding/02_normal-route-principles-and-pitfalls.md) 避开大垫肩和膝盖折痕。
- **需要长发/裙摆/外套独立真物理与碰撞体** → 从 [独立骨架角色 Mod 制作手册](01-character-modding/03_independent-rig-sop.md) + [衣物物理参数参考](01-character-modding/04_physics-and-animation-guide.md) 开始。
- **改武器/角色贴图、做局部自发光、流光描边或定制动态 Shader** → 直接查 [HD2 材质研究手册](02-materials-and-shaders/01_material-research-handbook.md) 顶部的「按材质快速导航表」。
- **替换武器模型、修正枪口挂点或移植 1P/3P 换弹动画** → 依次阅读 [武器网格与挂点](03-weapons-and-animations/01_weapon-mesh-lod-and-sockets.md)、[1P/3P 换弹重定向](03-weapons-and-animations/02_reload-retargeting-1p-3p.md) 与 [武器动画踩坑速查](03-weapons-and-animations/03_weapon-and-anim-pitfalls.md)。

---

## 免责与许可 / Notice & License

- 本仓库**仅分享制作方法、格式观察、参数经验与排障思路**，不包含任何游戏本体文件、提取资产、模型、贴图、编译补丁或第三方 Mod 包。详见 [NOTICE.md](NOTICE.md)。
- 原创文档默认采用 [CC BY-SA 4.0](LICENSE) 协议分享；引用第三方工具与开源社区资料均遵循其原作者许可。欢迎提 Issue / PR 补充新版本实测变动。
