# Blender HD2 三插件定位、互斥原理与协作接口

> 核查日期：2026-10（并随 2026-12 实战核验补充）  
> 参考版本：`HD2-BatchTool 0.9.4 ~ 0.9.5`、`HD2SDK AQ Edition 2.5.6 ~ 2.6.0`、`HD2SDK Community Edition 3.11.0`  
> 验证状态：插件职责、互斥源码与接口衔接为**源码核查 + 实测通过**；上游最新版本请以对应 GitHub 仓库为准。

---

## 一、三者各自负责什么

《绝地潜兵 2》的 Blender 建模生态核心由“**人物模型准备工具**”与“**两套同源游戏 SDK**”构成：

| 插件 | 定位与职责 | 适用场景 |
| :--- | :--- | :--- |
| [**HD2-BatchTool**](https://github.com/Estecsky/HD2-BatchTool) | 自定义骨架的人物准备工具：提供潜兵工作骨架、T-pose 与初态转换、来源骨/顶点组字典、骨骼吸附、权重迁移、分件切割、部位语义标记与差分设置 | 把外部角色整理成标准作者工程；**本身不能替代** Archive/Unit/材质/Patch 编译 SDK |
| [**HD2SDK Community Edition (CE)**](https://github.com/Boxofbiscuits97/HD2SDK-CommunityEdition) | 通用 HD2 Blender SDK，提供游戏 Archive、Unit、纹理、材质、动画编辑与 Patch 读写界面 | 沿传统 CE Wiki 教程完成基础资源替换时使用 |
| [**HD2SDK AQ Edition (AQ)**](https://github.com/Estecsky/HD2SDK-AQ-Edition) | 同源 SDK 的增强分支：保留完整资源编辑接口，扩展了独立人物封包、差分、辅助 Rig、公共 Rest 修正、`ultra` 独立根材质、`armor_cleanup`、PhysBone 编译与身体/头盔配套打包 | **本手册推荐主力 SDK**：同时覆盖普通路线角色、独立骨架物理角色、材质定制与武器/动画导出 |

---

## 二、为什么 CE 与 AQ 不能在同一 Blender 会话中同时启用

AQ SDK 官方明确要求：**同一 Blender 会话只能启用一个 HD2 SDK**。

从两套插件的 `__init__.py` 源码可以确认直接原因：
1. **全局面板与属性名冲突**：两者都注册同名的 `Hd2ToolPanelSettings`、`Scene.Hd2ToolPanelSettings` 与 `SF_PT_Tools`。
2. **大量操作符同名**：两者注册大量相同的 `helldiver2.*` 操作符（如网格导入/保存、归档读写、材质保存等）。
3. **各自维护全局 `TocManager` 状态**：同会话并启会导致界面、属性和操作符互相覆盖或注销，面板里看到的按钮与底层实际调用的资源缓存可能完全对不上。

**安全切换方式**：允许两者同时保留在磁盘插件目录中，但**只勾选启用其中一个**。需要切换路线时，先取消勾选当前 SDK → **重启 Blender** → 再启用另一套，避免把旧会话缓存对象交给另一 SDK 保存。

---

## 三、BatchTool 与 AQ SDK 的协作接口

### 1. 标准制作衔接顺序（独立骨架路线）

`导入人物与潜兵工作骨架` → `T-pose 对齐` → `校验骨骼字典` → `骨骼吸附` → `顶点组重命名并重绑` → `转回初态与原始骨轴` → `计算持握骨` → `分件` → `写入部位与差分语义` → `交由 AQ 独立封包导出`。

- BatchTool 的「人物统一缩放（`auto_scale_character`）」默认关闭；需要保留原角色比例时建议手动整体等比缩放对齐。
- 未映射骨策略中，保留模式（`KEEP`）可保留实际带权额外骨，合并父链模式（`COLLAPSE_TO_PARENT`）会把未映射骨权重折回父链（普通路线常用，独立骨架物理路线若误用会丢掉物理骨）。

### 2. 语义标记字段（独立封包必需）

AQ SDK 的 `hd2_system/independent_packaging.py` 与 `sdk_adapter.py` 会直接读取 BatchTool 写入网格对象的自定义元数据：
- `HD2BT_PartSlot`、`HD2BT_VariantKind`、`HD2BT_BaseGroup`、`HD2BT_DifferenceGroup`
- 导出时由适配层展开为逐 Unit 保存任务，并自动在临时导出副本上写入底层保存器需要的 `Z_ObjectID` / `Z_SwapID_*`。
- **注意**：仅靠修改 Blender 物体名称**不等于**完成部位语义标记；身体包含 `Hips / LeftArm / RightArm / Torso / Torso_Armor / LeftLeg / RightLeg` 七个语义槽，头盔为独立内容域 `Head`。

---

## 四、独立封包、自定义物理与普通路线的区别

1. **普通路线（原版骨架，无独立物理）**：
   - 使用 AQ 普通模式（`IndependentPackagingMode = False`）。
   - 不替换游戏原生骨架与 Unit 骨表，每个分件网格严格受限于目标原版 Unit 的合法蒙皮骨表；导出时需烘焙至原版 `M_mesh_origin` 并移除 `ARMATURE` 修改器，仅产出标准 `.patch_N` / `.gpu_resources` / `.stream` 补丁。
2. **独立骨架路线（自定义骨架 + 可选真物理）**：
   - 使用 AQ 独立封包模式（`IndependentPackagingMode = True`）。
   - 导出器根据实际有效正权重骨、灯光父骨及物理依赖骨自动构建骨闭包与 Rig Profile（空顶点组不会自动导出）。
   - 启用物理时，需额外安装并启用配套的 **`HD2-PhysBoneTool`**（AQ 通过 `utils/addon_bridge.py` 桥接工作骨架上的 `hd2pb_project`）。编译后会产出原生 Patch 之外的运行时配套文件（`.rigbin`、`.hd2phys`、`.hd2physpack.json` / `.hd2irpack.zip`），需搭配对应的独立骨架运行时部署器使用，不能只靠普通 Mod 管理器把单个 Patch 放进 `data` 目录就期待出现自定义物理。

---

## 五、常用配套辅助插件

| 辅助工具 / 插件 | 主要用途 |
| :--- | :--- |
| **CATS Blender Plugin** | MMD (`.pmx`) 模型导入、常规修复、安全合并多余骨骼并迁移权重、`Pose to Rest` 应用静止姿态 |
| **Modder Batch Tool** | 预处理阶段批量清除空顶点组、统一原始 UV 通道、按相同贴图归组网格（⚠️ 禁止在已建立多 UV 导出通道后重跑“统一 UV”） |
| **AQ_Toolkit** | 提供二次元面部法线优化模板（`Face_DataTransfer_Normal`）以及权重数量限制与归一化工具 |
| **DirectXTex (`texconv.exe`)** | AQ SDK `deps/` 自带，用于 BC7 (`BC7_UNORM` / `BC7_UNORM_SRGB`) 与完整 Mipmap 链编码 |
| **FileDiver** | 只读扫描游戏资源路径、Unit ID 与多归档分布情况 |
