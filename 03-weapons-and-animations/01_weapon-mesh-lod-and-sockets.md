# 武器网格重减面、LOD 精简与静态挂点骨对齐

> 适用工具链：Blender 5.2 LTS、HD2SDK AQ Edition (`2.6.0`)  
> 验证状态：✅ **全部方法均已通过离线盘面回读与游戏实机验收**（2026-12）。

---

## 一、外部拆点网格“先焊接清废点再减面”与 65,535 GPU 顶点边界

### 1. 为什么直接 `Decimate` 会浪费顶点额度？

许多现代 FPS 游戏导出的武器网格（如 `.cast` / `.fbx`）在 **UV 接缝与硬边处是物理断开的**。如果直接在 Blender 中施加 `Decimate` 修改器：
- 会残留大量零面孤立顶点与碎裂接缝；
- 同时务必区分 **Blender 拓扑顶点数** 与 **AQ SDK 导出后的实际 GPU 顶点数**：Stingray 引擎单个 Unit 的顶点索引为 `uint16`（硬上限 **`65,535`**），导出时硬边法线、UV0 接缝与材质槽边界都会把单个拓扑顶点分裂成多个 GPU 顶点（注：仅写入连续世界坐标的 `UV1` 不会新增顶点分裂）。

### 2. 推荐处理流程

1. **焊接与清废法线**：在 Edit Mode 执行 `remove_doubles`（阈值约 `0.0001 m`）焊接重合点，并清空碎裂的自定义拆分法线。
2. **减面与清理**：施加 `Decimate` 控制体量 → 删除无面孤立顶点并三角化。
3. **重立锐边**：按需标记约 `60°` 机械锐边恢复硬朗折角（兼顾硬边质感与顶点分裂数）。
4. **回迁动件权重**：按连通几何岛精准回迁动态骨骼权重（如枪机 `bolt_carrier`、拉机柄 `charging_handle`、扳机、换弹滑筒等）。
5. **实测参考**：某高精度步枪主体按此流程处理后，总三角面数可从 `52,178` 提升至 `69,079`，而导出后的实际 GPU 顶点数仍稳压在 `63,334 < 65,535`，兼顾高精度细节与零爆表风险。

---

## 二、武器静态挂点骨（如 `attach_muzzle`）零污染写回

更换外形长度不同的武器模型后，枪口焰、消音器或弹道发射点（`attach_muzzle`）经常与新枪口错位。修正这类静态挂点骨**不需要碰动画导出**：

- **核心原理**：`Hd2ToolPanelSettings.SaveBonePositions = False` **仅作用于动画导出器**，不会阻止静态挂点骨的坐标写回 `Unit.TransformInfo.Transforms`。
- **操作条件与步骤**：
  1. 确认目标挂点骨（如 `attach_muzzle`）**不在**动画骨列表 `HD2SDK_OriginalAnimatedBoneHashes` 中；
  2. 在 Blender 骨架 Edit Mode 中平移该骨的 `head` 与 `tail` 至新枪口制退器前端（**保持原始骨朝向与 `roll` 不变**）；
  3. 执行 `bpy.ops.helldiver2.archive_mesh_batchsave()`（或 `archive_mesh_save()`）重新编译 Unit；
  4. 导出后从磁盘回读验证 `Unit.TransformInfo.Transforms` 已更新到新坐标，且补丁中保持 **`0` 条动画污染**。

---

## 三、镜片等独立用途网格防 `AutoLods` 误覆盖

- AQ SDK 的 `AutoLods = True` 本质上是**复制 LOD0 写入后续 LOD 槽位，并不做真实减面**。
- **武器瞄具注意事项**：部分原版瞄具（Scope / Optic）将薄玻璃镜片等独立用途网格放在了被标记为 LOD 的条目里。若对其开启 `AutoLods = True`，会把镜片条目误覆盖成主壳体！
- **正确做法**：保存瞄具等含独立用途镜片网格的 Unit 时，先核对每个原生 Mesh 的用途与 LOD 标记；遇到此类瞄具，单独将其设 **`AutoLods = False`** 后再通过 AQ `SaveStingrayMesh` 保存，并回读确认镜片完好。

---

## 四、跨 Unit 色差线性光反演排障法

在多 Unit 组合武器（如主枪身 + 弹匣 + 下挂榴弹 + 瞄具）上，如果两相邻部件套用完全相同的材质却在游戏内出现明显亮度/色差跳变，可用**线性光反演**快速定位根因：

1. 在同一受光平面上，分别对部件 A 与部件 B 采样相邻的**浅色贴花/白标**与**深色底壳**像素；
2. 将采样值从 sRGB 反算回线性光空间（`x^2.2` 或标准 sRGB 解码），计算两项指标：
   - **对比度差值比** `(白_A - 暗_A) / (白_B - 暗_B)`：若接近 **`1.0`**，说明底层不透明 PBR 收到的光照探针、法线和贴图完全一致，无需怀疑材质或光照；
   - **固定线性增量** `暗_A - 暗_B` 与 `白_A - 白_B`：若两者几乎相等且呈现外层透明膜的单一色相（如冰蓝增量 `[+0.0041, +0.0123, +0.0297]`），则直接实锤为**外层不写深度的半透明 OIT / Alpha 混合层被重复绘制（或存在内部夹层多皮叠绘）**。

---

## 五、精简原版 Unit 遗留的重复 LOD 组（`UnreversedLODGroupListData`）

部分游戏原版 Unit 在制作端遗留了**完全重复的双 LOD 组**（例如 AR/GL-21 下挂榴弹 Unit `201944147320653301` 自带 `count = 2`，两组哈希 `0x315cd161` 与 `0x0d7c0a5f` 同时引用完全相同的 `[3, 0] / [2] / [1]` 网格）。原版纯不透明材质因深度测试覆盖看不出异常，但换成不写深度的半透明 OIT 材质后，同一网格会被画两遍，导致明显发亮色差。

### 精简步骤（经 AQ SDK 官方序列化安全写回）

1. **检查是否存在重复 LOD 组**：
   - 读取 `raw = gl_entry.LoadedData.UnreversedLODGroupListData`；
   - 解析头部 `count = struct.unpack_from("<I", raw, 0)[0]` 与偏移数组 `offs = struct.unpack_from(f"<{count}I", raw, 4)`；
   - 每组 LOD 内部的步长偏移均相对本组起点编码，若对比发现两组引用的网格索引完全一致，即可精简。
2. **在 `archive_mesh_batchsave()` 之后、`archive_export()` 之前执行精简**：
   - 重建单组数据（保持 16 字节对齐，例如 `288 B → 144 B`）：
     ```python
     # 仅示意核心结构：保留 Group 0，补齐 16 字节对齐
     group0 = raw[offs[0]:offs[1]]
     new_lod = bytearray(struct.pack("<2I", 1, 8) + group0)
     if len(new_lod) % 16 != 0:
         new_lod.extend(b"\x00" * (16 - len(new_lod) % 16))
     gl_entry.LoadedData.UnreversedLODGroupListData = new_lod
     gl_entry.Save()  # 触发官方 SaveStingrayMesh 自动重算后续全部段偏移
     ```
3. **盘面回读核验**：导出 `.patch_0` 后清空会话重新载入，确认 `count == 1`、骨骼数、顶点数与动件骨骼映射表均完好无损。

---

## 六、多层外壳武器额外核对项

- **单皮剥离**：若外层为半透明 OIT 材质，须通过射线穿透抽检剥离纯内部遮挡面与内膛壁，将正面穿透层数压回 `~1.0` 层单皮基准（防止叠绘 2～7 层发亮偏蓝）。
- **UV 层完整**：新建或重建武器/弹链网格时，务必检查原版 Unit 的顶点步长与 UV 层数，缺 UV 层会导致游戏静默隐形（详见 [武器与动画专题踩坑](03_weapon-and-anim-pitfalls.md)）。
- **`UV.v` 翻转同步**：AQ SDK 导出会将 Blender 的 `UV.v` 翻转为 `1 - v`，多层自定义波带贴图须按 `1 - tile_y * (1 - v_orig)` 换算对齐。
