# HD2 材质研究手册（贴图、原生材质与 SM5 着色器定制）

> 适用工具链：HD2SDK AQ Edition (`2.6.0`)、`deps/texconv.exe`（基于 2026 年 11–12 月游戏版本实测整理）  
> 证据分级：`实测通过`（游戏实机验证）｜`拆包实证`（反汇编或参考成品拆包核实）｜`仅见他人代码`（开源工具/公开资料）｜`失败`（已证伪路线）。

---

## 按材质快速导航表

| 材质名 / 常见用途 | 材质 ID（十进制 / 十六进制） | 归属类型 | 直达章节 |
| :--- | :--- | :--- | :--- |
| **`Advanced`（`m_illuminate_master_base`）** | `17265463703140804126` | 不透明 PBR 子材质（武器主体/清漆/局部自发光） | [§2.1](#21-advanced17265463703140804126) |
| **`Basic+Fixed`** | `8580182439406660688` | 不透明 PBR 子材质（角色脸/发/肤/黑描边） | [§2.2](#22-basicfixed8580182439406660688) |
| **`original`** | `10333121450921449806` | 不透明 PBR 子材质（角色衣服 SSS/清漆/关血污） | [§2.3](#23-original10333121450921449806) |
| **`alphaclip` / `alphaclip+`** | `15586118709890920288` / `14268580320343776576` | 硬裁剪镂空 / 眼神光微自发光子材质 | [§3.1](#31-alphaclip15586118709890920288与-alphaclip14268580320343776576) |
| **`bloom`** | `15235712479575174153` | 霓虹辉光饰品子材质 | [§3.2](#32-bloom15235712479575174153) |
| **原生 `LensCutout` 全彩自发光** | `0x4ce07f2f0f432035`（排雷 `0xb2e46870a0dd5fb2`） | 任意倍率开镜自动挖空全彩渐变发光子材质 | [§3.3](#33-原生-lenscutout-全彩自发光0x4ce07f2f0f432035) |
| **原生透明镜片** | `9576304397847579354` | 瞄具薄玻璃镜片父材质 | [§3.4](#34-原生透明镜片父材质9576304397847579354) |
| **`Dark Fluid`（暗流体）** | `16283769964332186867` / `0xe1fb9281e831fcf3` | 原生动态：轮廓描边 + 屏幕空间多彩星云 | [§4.2](#42-dark-fluid0xe1fb9281e831fcf3--16283769964332186867) |
| **透明双色流光** | `4185807444414679779` / `0x3a16f9b17e85cae3` | 原生动态：外层透明叠加双色滚动流光 | [§4.3](#43-透明双色流光0x3a16f9b17e85cae3--4185807444414679779) |
| **`translucent_flowing`（能量护盾）** | `1225429528025764418` / `0x110199a9c3401242` | 原生动态：半透明护盾 / 精确周期正弦呼吸灯 | [§4.4](#44-translucent_flowing0x110199a9c3401242--1225429528025764418) |
| **无边框陷阱 OIT 叠加壳** | `7752652788298335019` / `0x6b96f4a2b976c32b` | 原生动态：静态刚体零残边半透明叠光膜 | [§4.5](#45-无边框陷阱半透明-oit-叠加壳0x6b96f4a2b976c32b--7752652788298335019) |
| **`flowing` / 3 槽实心扫光** | `0xe2cc05a4988b951d` / `0x65e8744b38b14ccd` | 原生动态：单层实心表面波浪扫光 / 呼吸灯 | [§4.6](#46-flowing0xe2cc05a4988b951d与-3-槽实心扫光0x65e8744b38b14ccd) |
| **AQ `ultra` 独立根材质家族（8 模板）** | `ParentMaterialID = 0`（自带 v179 `.gpu_resources`） | 通用 PBR / `ultra_alphaclip` / `ultra_translucent` | [§5.1](#51-ultra-独立根材质家族总览与统一-6-槽通道定义) |
| **`ultra_alphaclip_cull_back` 定制** | 模板 `0xa12ffe6be664dd5a` → 重绑定专属 64 位 ID | 时间滚动真不透明溶解 + IGN 微透 + 纯 GPU 故障抖动 | [§5.2](#52-ultra_alphaclip_cull_back0xa12ffe6be664dd5a全套-sm5-定制工法) |
| **`ultra_translucent` 定制** | 模板 `0x8472f86a93e9825f` → 重绑定专属 64 位 ID | 92 蒙皮半透明 OIT + 军械库同步 + 波心纯透同步裁剪 | [§5.3](#53-ultra_translucent0x8472f86a93e9825f全套-sm5-定制工法) |

---

## 一、通用底层规则：材质结构、贴图打包与导出铁律

### 1.1 材质资源结构：子材质 vs 独立根材质

- **结论**：Stingray 材质资源（`TocEntry`, `MaterialID`）由 `TocData`（`ParentMaterialID`、贴图槽引用、shader 变量）与 GPU sidecar（`.material.gpu_resources`，仅根材质携带编译后的 DXBC 着色器）组成，二者必须严格区分：
  1. **子材质（派生自游戏原生根材质）**：
     - `ParentMaterialID = 目标根材质的 64 位 ID`；
     - **`undat2 = 0`**，且 `GpuData` 与 `StreamData` 均为空（非零会触发引擎越界读取直接闪退）；
     - 仅改贴图引用或材质参数时，只需重写 `TocData`。
  2. **自定义独立根材质（如 AQ SDK 2.6.0 `ultra` 家族）**：
     - `ParentMaterialID = 0`，`undat2 = len(GpuData)`，随包携带完整 v179 `.gpu_resources`；
     - 导出前必须经 AQ SDK `utils/custom_material_identity.py` 的 `build_identity_manifest` + `rebind_gpu_identity` 原子重绑定到本 MOD 专属 64 位 `MaterialID`，避免与其他 MOD 发生着色器身份碰撞；
     - **多根材质高 32 位互斥铁律**：同一补丁内若包含多个自定义根材质（`ParentMaterialID = 0`），它们的**高 32 位（`MaterialID >> 32`）必须彼此互斥**（例如 `7821...1002` 高 32 位 `0x6c89c610` 与 `7822...1003` 高 32 位 `0x6c8d538e`），否则 Stingray 根着色器表会按高 32 位索引发生覆盖撞车。
- **验证状态**：✅ 实测通过（2026-11 ~ 12）。

### 1.2 贴图资源结构（340B TocData）与原 Mip 链最小改动流程

- **结论**：贴图资源 `TocData` 固定为 **`340 字节 = UnkID(4) + Unk1(4) + Unk2(4) + 15×MipMapInfo(每项 12B，共 180B) + DDS header(148B)`**，像素数据存放在 GPU sidecar（`ToDDS()` 返回 `header + rawTex`），`StreamData` 通常为空。替换已有贴图的目标通道时，**必须原样保留原始 340B `TocData` 与原始各层 Mip RGB**：
  - **必须原样保留的 3 个字段**（丢一个即整体发黑或正常距离亮度畸变）：
    1. `UnkID`（`TocData` 偏移 `0`）：游戏定位 GPU 贴图数据的键；重新序列化 `StingrayTexture` 会把它清零导致整体发黑。
    2. `miscFlags2`（DDS 头偏移 `144`，DX10 扩展头）：原值为 `4`（`DDS_ALPHA_MODE_CUSTOM`）；`texconv` 默认输出 `0` 会改变采样路径。
    3. `15×MipMapInfo`（`TocData` 偏移 `12–192`）：整段原样保留。
  - **最小改动 6 步流程**（以 2048² BC7 `5,592,432` 字节 12 层 mip 为例）：
    1. 提取原资源 340B `TocData` 与 GPU 像素数据，拼出完整 `.dds`；
    2. 用 `texconv` 解码为**保留完整 mip 链的 RGBA8 DDS**（严禁解成单张 PNG，会丢 mip 链）：
       ```powershell
       texconv -y -ft dds -f R8G8B8A8_UNORM -m 0 -o <outdir> <原贴图.dds>
       ```
    3. 在 RGBA8 字节流中按每层 mip 偏移（`2048→1024→…→1`）仅改写目标通道（如第 4 字节 Alpha），其余通道逐像素不动；
    4. 编码回 BC7（加 `-m 0` 保留输入 mip 链，不重新下采样）：
       ```powershell
       texconv -y -ft dds -f BC7_UNORM -m 0 --ignore-srgb -o <outdir> <修改后的rgba8.dds>
       ```
    5. 组装新资源：`TocData = 原样 340 字节`，`GpuData = 新 BC7 DDS 跳过前 148 字节头之后的数据`；
    6. 归档重建后做逐字节回读对比（`TocData` 0 差异）。
- **验证状态**：✅ 实测通过（2026-11）。

### 1.3 贴图编码、法线朝向与 4K→2K 降采样铁律

- **结论**：新建自定义贴图（`UnkID = 0`，使用 AQ `deps/texconv.exe` 加 `-m 0` 生成完整 mip 链并做图集边缘外扩）与多分辨率出包必须遵守以下 4 条硬规范：
  1. **SRGB 与线性空间严格分离**：仅颜色贴图（Base Color / Albedo）使用 `BC7_UNORM_SRGB`（DXGI `99`）；法线、PBR（RMO/NAR）与各类遮罩**必须使用线性 `BC7_UNORM`（DXGI `98`）**（误编 SRGB 会把平法线中值 `128` 压偏至 `~56`，导致光照朝向整体歪斜）。
  2. **Pillow 导出的彩色 PNG 压 `BC7_UNORM_SRGB` 必加 `-srgbi`**：Pillow 保存的 PNG 默认不含 sRGB chunk，`texconv -f BC7_UNORM_SRGB` 不加 `-srgbi` 会把输入当线性数据再做一次 `x^(1/2.2)` 提亮，导致整张图二次伽马漂白（黑衣 `RGB 59 → 126` 能量暴涨 5 倍）；加 `-srgbi` 后须反向解码校验均值误差 `< 1.0`。
  3. **法线统一 DirectX（`-Y`）朝向**：HD2 实机切线空间法线为 DirectX（`-Y`）朝向（仅在 Blender OpenGL 视口预览节点中需做 `1 - G`）。
  4. **4K→2K 降采样禁止直接调用 Pillow `RGBA.resize()`**：Pillow 对 RGBA 图像默认执行**预乘 Alpha 缩放（先 `RGB × A` 再缩放）**，会把 HD2 中 `A = 0`（无自发光或 `Varnish = 0`）像素的 RGB 直接清零全黑。**铁律**：降采样任何通道打包贴图必须拆成 4 个独立单通道 `[c.resize(size, Image.Resampling.LANCZOS) for c in im.split()]` 再 `Image.merge("RGBA", ...)`，编码后反向解码核对 2K↔4K 四通道均值误差 `< 2.0 / 255`。
- **验证状态**：✅ 实测通过（2026-12）。

### 1.4 网格编译与高优先级归档规则

- **结论**：
  1. 修改模型网格或材质槽分配后，仅调用 `Global_TocManager.Save()` 不会把改动写进 Unit；必须调用 AQ SDK 官方网格保存算子 **`bpy.ops.helldiver2.archive_mesh_save()`**（或 `archive_mesh_batchsave()`）重新编译顶点流与材质槽。
  2. 多归档常驻武器（如 AR-23 解放者同时存在于多个核心归档）只补单个归档在战舰/局内不会生效，必须导出至高优先级通用归档 **`9ba626afa44a3aa3.patch_0`**（详见 [全量玩家武器归档表](02_native-emissive-materials-ref.md)）。
  3. 每个独立 Unit 各自享有独立的 `65,535` GPU 顶点上限（`uint16` 索引），其中 `UV0` 接缝、硬边拆分顶点会在导出时分裂成多个 GPU 顶点（单纯计算 `UV1` 连续世界坐标不会新增顶点分裂）。
- **验证状态**：✅ 实测通过（2026-11 ~ 12）。

---

## 二、不透明标准 PBR 材质大类（武器主体与角色服饰）

### 2.1 `Advanced`（`17265463703140804126`）

- **定位与可见性**：`m_illuminate_master_base`（`0xef9b3fc2fc1ba61e`）派生根材质，含 **11 个贴图槽 + 42 个 shader 变量**。内置 `__tex_ui_diffuse_cubemap` 与 `__tex_ui_specular_cubemap` 渲染 Pass，武器本体在**军械库 UI、战舰舰桥与任务局内 100% 可见**，是武器金属/枪身主体的首选标准 PBR 材质。
- **核心贴图槽与 DXBC 反汇编实锤通道定义**：
  - **`Slot 2`（`Nar`）**：`R = NormalX`、`G = NormalY (DirectX -Y)`、`B = AO`、`A = Roughness`（线性 `BC7_UNORM`）。
  - **`Slot 3`（`IlluminateData`，`0x90b84a53`，DXBC 实锤四通道公式）**：
    - **`R` 通道**：材质分区开关（`0 = Leather / 非金属区` 走 `Slot 4 DetailNormalLeather`；`1 = Porcelain / 金属区` 走 `Slot 7 DetailNormalPorcelain`）。
    - **`G` 通道**：金属度乘数——真实金属度公式为 **`Metallic = saturate(R × G)`**！若沿用单灰度图（`R = G = B = Metallic`）会产生 `Metallic²` 衰减；需满血金属度且已关次表面（`SubsurfaceIntensity = 0`）时，应令 **`G = 1.0`**。
    - **`B` 通道**：**局部清漆遮罩**（最终清漆强度 = `B × ClearcoatIntensity`）。可设金属件 `B = 1`、非金属件 `B = 0`，实现仅金属件带轻度枪油/烤蓝双层清漆、塑料/橡胶完全无清漆。
    - **`A` 通道**：`TintMaskColor` 染色遮罩（纯白 `255` 时无染色）。
  - **`Slot 4`（`DetailNormalLeather`）与 `Slot 7`（`DetailNormalPorcelain`）**：按 `UV0 × DetailNormTiler*` 平铺，`RG = 切线空间微法线（0.5 中性）`（RNM 旋转混入主法线），**`B = 微曲率明暗图（0.5 中性）`**（受 `DetailCurvIntensity*` 控制微明暗对比）。
  - **`Slot 5`（`AlbedoEmissive`）**：`RGB = 底色`（`BC7_UNORM_SRGB`，**必加 `-srgbi`**），**`A = 局部自发光遮罩`**（`255` 发光、`0` 不发光）。
- **局部自发光遮罩（`Slot 5 Alpha`）与发光变量表**：
  - **全 Mip 写入铁律**：正常视角距离采样 `mip1+`，只改 `mip0` 只有极近距离才发光；**每层 mip 的 RGB 必须来自原始 mip 解码**，遮罩层用最近邻缩放到各 mip 分辨率（低层 `≤ 64²` 细字消失属正常）。
  - **关键发光变量哈希**（随游戏更新可能变动，建议导出前核对）：

| 变量 | ID | 说明 |
| :--- | :--- | :--- |
| `EmissiveColor` | `0xc985395a` | Vector3，发光颜色（如 `[1,1,1]` 白、`[1,0.42,0.03]` 橙） |
| `EmissiveIntensity` | `0x02f6dc5b` | Scalar，发光强度（`0` = 关闭；`20～75` 区间可用，`50` 实测稳定） |
| `EmissiveAnimation` | `0x7415ab88` | 发光动画开关（`0` = 常亮；开启可驱动内置单层波形流光） |
| `EmissiveWaveSpeed` | `0x14f7ceac` | 波形速度 |
| `EmissiveUvdirection` | `0x3412359b` | 波形方向 |
| `EmissiveWaveGradient` | `0x3de979ac` | 波形渐变 |
| `EmissiveWaveSize` | `0xd0a0e0fc` | 波形尺寸 |

- **清漆公式与白钻 / 枪钢清漆参数配方**：
  - **清漆法线混合公式（DXBC 实锤）**：`lerp(base_normal_xy, 0.5, ClearcoatNormalMix)`——`0.0` 为紧贴底层金属/细节法线，`1.0` 为完全拉平釉面。
  - **白钻 / 烤漆清漆配方**（🔍 拆包实证）：`ClearcoatIntensity = 0.22`（更强烤漆可调 `0.4～0.8`）、`ClearcoatRoughness = 0.10`、`ClearcoatNormalMix = 0.0`、`MicroAoIntensity = 0.31`、`EmissiveColor = [1,1,1]`、`EmissiveIntensity = 9.0`；干扰项清零：`WeatheringTiling = 0`、`WoundPaintingEnabled = 0`、`DetailNormIntensityPorcelain = 0`、`DetailNormIntensityLeather = 0`；底色用微冷白避免 `255` 死白预留高光余量。
  - **武器枪钢轻度枪油清漆配方**（✅ 实测通过）：`ClearcoatIntensity = 0.20`、`ClearcoatRoughness = 0.18`、`ClearcoatNormalMix = 0.22`、`MicroAoIntensity = 0.34`。
- **验证状态**：✅ 实测通过（多把武器实机验收通过；白钻参数为 🔍 拆包实证，2026-11 ~ 12）。

### 2.2 `Basic+Fixed`（`8580182439406660688`）

- **定位与通道定义**：含 **3 个贴图槽 + 10 个默认着色器变量**（`UseAo` 默认 `0.0`），军械库 UI 可见，是普通路线角色脸/发/皮肤及二次元纯黑描边壳最常用的不透明材质：
  - **`Slot 0`（`1970237350`，PBR）**：**`R = Metallic, G = Roughness, B = AO, A = 255`**，线性 `BC7_UNORM`（DXGI `98`）。
  - **`Slot 1`（`2892312131`，Base Color）**：底色图集，`BC7_UNORM_SRGB`（DXGI `99`，**必加 `-srgbi`**）。
  - **`Slot 2`（`3404557526`，Normal）**：切线空间法线，**DirectX（`-Y`）朝向**，线性 `BC7_UNORM`（DXGI `98`）。
- **外部角色模型接入要点**：
  1. **R/G 通道对调**：部分外部模型（如 `*_rmo*.png`）采用 `R = Roughness, G = Metallic, B = AO`，打包进 `Basic+Fixed` PBR 槽必须**对调 R 与 G**。
  2. **法线朝向与脸部保护**：若源法线与 HD2 同为 DirectX（`-Y`），打包游戏**无需翻转 G**；做过二次元面部法线柔化时，脸部图集区块须强制保持纯平法线 `(128, 128, 255)`，防止采样法线贴图与柔化顶点法线冲突。
  3. **纯黑二次元描边壳**：可配合反面外扩壳赋予纯黑 `Basic+Fixed`，建模流程见 [§6.1](#61-反面外扩发光描边壳inverted-hull通用建模与开镜双路线)。
- **验证状态**：✅ 实测通过（多套角色 4K 贴图实机验收通过，2026-12）。

### 2.3 `original`（`10333121450921449806`）

- **定位与适用范围**：潜兵原版护甲主根材质，支持衣服清漆 + 次表面散射（SSS）+ 屏蔽战斗血污（`WoundPaintingEnabled = 0.0`）。角色换模中适合分配给衣服/外套/帽饰，**脸/发/皮肤应留在 `Basic+Fixed`** 以防脸部泛油光。
- **DXBC 反汇编实锤四通道定义与两道红线**：
  1. **`Slot 0`（`clearcoat_roughness_ao_spec`，`CRAS`）严禁与 `Basic+Fixed` 共用 `A = 255` 的 PBR 贴图！**
     - 反汇编实锤 `Slot 0` 四通道为：**`R = Clearcoat 遮罩`**（乘以 `ClearcoatIntensity`，**不是金属度**）、**`G = 粗糙度`**（同时乘以 `ClearcoatRoughness` 决定实际清漆粗糙度）、**`B = AO`**、**`A = Spec`（底层镜面反射率，公式 `F0 = A × 0.08`）**。
     - 若直接塞入 `A = 255` 的贴图，会把所有暗色布料基础反光强行拉高到 `0.08`（哑光黑布的 3～4 倍），导致怎么降 `ClearcoatIntensity` 衣服都会泛灰发白。
     - **正确参数与通道值**：单独打包 `CRAS` 贴图，哑光黑布 `A ≈ 45～60`、`R ≈ 24～42`、`G ≥ 190`；皮革/护甲硬质件 `A ≈ 140～170`、`R ≈ 160～210`；配合 `ClearcoatIntensity ≈ 0.75`、`ClearcoatRoughness ≈ 0.38～0.55`（保留原图真实粗糙度，不强抬下限）。
  2. **全部 13 个贴图槽必须显式填满本包贴图**（绝不可留 AQ 模板默认 ID，否则泄漏原版虫血或透明遮罩导致红斑与白洞）：
     - `0 = clearcoat_roughness_ao_spec`、`1 = emissive_color`、`2 = blood_tiler`、`3 = sclar_field_opacity`（填纯白 16×16）、`4 / 6 = detail_normal`、`5 = normal`（DirectX `-Y`）、`7 = subsurface_opacity`（**深色衣服填纯黑透明 `(0,0,0,0)` 防 SSS 提亮泛灰**）、`8 = texture_map_02`、`9 = albedo_iridescence`（Base Color SRGB）、`10 / 11 / 12 = wound_*`（与其余未使用槽全填线性纯黑 16×16）。
- **验证状态**：✅ 实测通过（DXBC 反汇编 + 角色服装实机验收通过，2026-12）。

---

## 三、透明裁剪、辉光与开镜挖空子材质大类

### 3.1 `alphaclip`（`15586118709890920288`）与 `alphaclip+`（`14268580320343776576`）

- **结论**：原生硬裁剪镂空子材质（`undat2 = 0`）。
  - `alphaclip+` 4 槽定义：`0 = Normal/AO/Roughness`、`1 = Emission`、`2 = Base Color/Metallic`、`3 = Alpha Mask`；
  - 角色眼神光微自发光参考（🔍 拆包实证）：切出眼睛高光叠层，设 `OpacityThreshold = 0.144`、`TemporaryEmissiveRemapRange = 1.0`，让眼睛高光在暗处保持微亮不死黑；
  - 也可利用 `alphaclip+` 的 `OpacityClipMap` 镂空出文字/灯带窗口，配合 [§4.4](#44-translucent_flowing0x110199a9c3401242--1225429528025764418) 呼吸灯材质使用。
- **边界提醒**：`alphaclip` 与 `alphaclip+` **缺少军械库 UI 渲染 Pass**，在军械库预览不可见，仅在舰桥与任务局内显示。
- **验证状态**：🔍 拆包实证（自制角色套用实机效果按需自行验证，2026-11 ~ 12）。

### 3.2 `bloom`（`15235712479575174153`）

- **结论**：原生辉光饰品子材质（`undat2 = 0`），3 槽定义：`0 = Normal/AO/Cavity`、`1 = Emission`、`2 = Color/Metallic`。
  - 饰品霓虹辉光参考：用于光棒、胸章灯环等独立发光饰品网格，设 `EmissiveEnabledMask = 10.0`、`TemporaryEmissiveRemapRange = 10.0`；同套主图集可由 `Basic+Fixed` + `original` + `bloom` 共享以节省显存。
- **验证状态**：✅ 实测通过（多组饰品实机验收通过，2026-12）。

### 3.3 原生 `LensCutout` 全彩自发光（`0x4ce07f2f0f432035`）

- **定位与核心机制**：全游戏 497 个核心根材质扫描证实，原版武器靠 `LensCutout`（镜片自动挖空）在开镜（ADS）时隐藏枪身；**全游戏原生根材质中，带 `LensCutout` 的均无 UV 滚动动画，带 UV 滚动动画的均无 `LensCutout`**。`0x4ce07f2f0f432035`（4 槽 8 变量）的自发光输出会**直接乘以 `Albedo`（槽 2）贴图 RGB**，可在任意倍率瞄准镜开镜时 100% 自动挖空、零遮挡、零脚本，同时输出静态全彩渐变高光。
- **黄金参数配方**（反面外扩描边壳路线 A，搭配 `2.0 mm` 均匀厚度焊接描边壳 + 沿枪身线性 UV）：
  - `ParentMaterialID = 0x4ce07f2f0f432035`、`undat2 = 0`；
  - `LensCutoutEnabled = 1.0`、`LensOffset = [0, 0.0005, 0]`、`LensScale = [0.036, 0.036]`；
  - `EmissiveEnabled = 1.0`、`EmissiveAmount = 1.0`、`EmissiveIntensity = 30.0`、`EmissiveColor = [1.0, 1.0, 1.0]`；
  - **`Albedo`（槽 2）**：放白 → 冰蓝 → 樱粉等全彩渐变贴图（取舍：静态渐变，无时间滚动）。
- **排雷警告**：另一个带 `LensCutoutEnabled` + `EmissiveTexture` 的 55 变量根材质 **`0xb2e46870a0dd5fb2`** 在开镜时**不会挖空发光壳**且自发光标尺偏高，严禁用于描边壳。
- **验证状态**：✅ 实测通过（2026-11）。

### 3.4 原生透明镜片父材质（`9576304397847579354`）

- **结论**：游戏原生瞄具薄玻璃镜片父材质（`ParentMaterialID = 9576304397847579354`，`undat2 = 0`），仅用于红点/全息/倍镜的薄玻璃镜片，不用于整把枪身或厚外壳。
- **来源**：外部开源工具 `l4d2-weapon-porter` 静态研读（2026-12）。
- **验证状态**：📖 仅见他人代码（自制移植镜片实机效果待测）。

---

## 四、原生动态流光与能量护盾根材质大类（零编写 Shader，改参数即用）

> 本章全部材质均由游戏 GPU 原生 `time` 驱动、无需 Lua 逐帧修改参数；套用时统一遵守 [§1.1](#11-材质资源结构子材质-vs-独立根材质) 子材质派生铁律（`ParentMaterialID = 该根材质 64 位 ID`、`undat2 = 0`、空 `GpuData/StreamData`）。完整默认参数与贴图槽哈希另见 [原生动态发光参数参考](02_native-emissive-materials-ref.md)。

### 4.1 6 套原生动态根材质总览对比表

| 材质 / 效果 | 根材质 ID（十进制 / 十六进制） | 所在归档 | 本体实心/透明 | 核心贴图槽与关键边界 | 验证状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Dark Fluid`（暗流体）** | `16283769964332186867`<br>`0xe1fb9281e831fcf3` | `18235e0c9ec0e636` | **实心不透视** | 4 槽：`Detail`、`NormalMap`、`Mask`、`NAR`。可组合输出局部常亮、视角轮廓描边与屏幕空间多彩星云滚动；支持单面 `Cull Back` 外扩描边壳。 | ✅ 实测通过 |
| **透明双色流光** | `4185807444414679779`<br>`0x3a16f9b17e85cae3` | `be01f1529f774970` | **透明加法叠加** | 2 槽：`Noise01`、`Noise02`（只读灰度亮度，黑底全透明）；受自带 `UV.y` 渐变影响（仅顶边 `0.9375～1.0` 不渐隐，需顶边压缩补偿）。 | ✅ 实测通过 |
| **`translucent_flowing`** | `1225429528025764418`<br>`0x110199a9c3401242` | `be01f1529f774970` | **半透明** | AQ 内置模板。适合半透明能量护盾罩，或关噪声开 `SinTimeSpeed` 做精确周期正弦呼吸灯；**禁做贴近实心内骨架的波带壳**（硬编码深度交界白边）。 | ✅ 实测通过（呼吸灯为 🔍 拆包实证） |
| **无边框陷阱 OIT 叠加壳** | `7752652788298335019`<br>`0x6b96f4a2b976c32b` | `be01f1529f774970` | **透明 OIT 叠加** | 4 槽：`Noise01/02`、`Distortion`、`Flicker`。贴近骨架零残边，但**不遮挡底层、无军械库 Pass、仅 1 个刚体 VS 无骨骼蒙皮**。 | ✅ 实测通过 |
| **`flowing`（实心扫光）** | `16342443352312747293`<br>`0xe2cc05a4988b951d` | `18235e0c9ec0e636` | **实心不透视** | AQ 内置模板 `flowing.material`。支持 `SwitchUvspaceLocalspace` 切换 UV/本地空间方向扫光；支持 `Cull Back` 外扩壳。 | ✅ 实测通过 |
| **极简 3 槽实心扫光** | `7343247058850106573`<br>`0x65e8744b38b14ccd` | `18235e0c9ec0e636` | **实心不透视** | 3 槽：`UV0` 采底色/法线、`UV1` 采 `EmissiveWave`（可按弧长重排 `UV1`）；**缺军械库 UI Pass**，仅限局部特效件。 | ✅ 实测通过 |

### 4.2 `Dark Fluid`（`0xe1fb9281e831fcf3` / `16283769964332186867`）

- **`Mask` 贴图四通道实锤定义**：
  - **`R` 通道**：控制 **`Eye`** 局部常亮自发光（`EyeColor`、`EyeInt`）。
  - **`G` 通道**：控制 **`Fresnel`** 模型轮廓描边（`FresnelColor`、`FresnelPow`、`FresnelInt`；设 `NebulaInt = 0` 时可出纯轮廓描边）。
  - **`B + A` 通道同时非零**（如 `RGBA = (0, 0, 255, 255)`）：**仅触发 `Detail` 多彩屏幕空间滚动**（不触发描边、不触发 Eye）。单独开 B `(0,0,255,0)` 或单独开 A `(0,0,0,255)` 均为全黑。
  - **纯黑 `(0, 0, 0, 0)`**：完全不发光。
  - **默认占位贴图坑**：根材质自带默认 `Detail`（`0xf4ef9bef746c4944`）为纯白、`Mask`（`0xf37a4e756300ab32`）未开 G 通道，直接使用只能看到纯色块；实战必须替换真实 `Detail` 与自定义 `Mask`。
- **`2mm` 细描边“任务远视角防断边”抬暗部铁律（Shadow Lift）**：
  - **问题根因**：`2.0 mm` 反面外扩描边壳在舰桥特写占屏幕像素宽，但进任务拉远视角后描边仅剩 2～4 像素且滑向 `mip2/mip3`；若贴图存在大片接近纯黑区（`RGB < 15`），远视角会融进环境阴影表现为**轮廓断边/残缺**。
  - **解决铁律**：做暗色/星云系 `2mm` 细描边贴图时，**不要只调低 `NebulaInt`**（会整体发灰），应保持 `NebulaInt = 110.0` 锁住亮部通透度，同时把贴图暗部底线抬高到饱满深色（如深靛紫 `RGB(42, 18, 118)` / 深梅紫 `RGB(76, 14, 122)`）；避免在 `2mm` 细边画大光晕星点（会被爆成白斑）或 `1px` 细点（远距看不清且滚动显杂点），优先用**有机流云/手绘星云**。
- **官方暗流体背包原版资产与混沌紫定稿配方**：
  - **官方 2048×2048 手绘星云灰度图**：`0x05b380ffbe45e0c3`（源自 `bug_darkfluid_backpack.package`，原生参数：`NebulaColor = [0.3686, 0.3098, 1.0]`、`NebulaInt = 4.0`、`NebulaScale = 0.7`、`PanSpeed = 0.005`、`ScreenspaceOffset = [0.4816, 0.2303]`）。
  - **暗流体混沌紫实测配方（外扩描边壳路线 B）**：以 `0x05b380ffbe45e0c3` 为明暗骨架映射至抬暗部 6 色系混沌紫，配合 `Mask = (0, 0, 255, 255)`、`NebulaColor = [1, 1, 1]`、`NebulaInt = 110.0`、`NebulaScale = 1.8`、`PanSpeed = 0.10`、**`ScreenspaceOffset = [0.4816, 0.2303]`**（保留官方屏幕空间视差景深）、`FresnelInt = 0.0`、`EyeInt = 0.0`。
- **验证状态**：✅ 实测通过（2026-11）。

### 4.3 透明双色流光（`0x3a16f9b17e85cae3` / `4185807444414679779`）

- **结构与速度标定**：2 槽透明加法叠加材质（`Noise01`、`Noise02` **只读单通道灰度亮度**，黑底完全透明；颜色由 `Color01` / `Color02` 决定，双层独立速度 `NoiseSpeed01` / `NoiseSpeed02`、`EmissiveMult`）：
  - `NoiseSpeed01 = 0.06`：偏慢、柔和呼吸感流光；
  - `NoiseSpeed01 = 0.10 ~ 0.14`：日常动感流光推荐区间；
  - `NoiseSpeed01 = 0.20`：明显偏快（高能/过载特效）。
- **DXBC 底层公式与 `UV.y` 顶边压缩补偿法**：
  - **VS**：`uv1 = TEXCOORD0 * NoiseTile01 + time * NoiseSpeed01`、`uv2 = (TEXCOORD0 + 0.5) * NoiseTile02 + time * NoiseSpeed02`（纯模型 UV 滚动，不随镜头飘移）。
  - **PS**：颜色 = `lerp(Color02, Color01, Noise01.r)`；透明度 = **`screen(Noise01, Noise02) × UV.y 渐变 × (1 - (1 - |N·V|)^Fresnel)`**。
  - **顶边补偿公式**：自带 `UV.y` 渐变会把下半段吃成透明，仅 `V ∈ [0.9375, 1.0)` 保持高透明覆盖；可将覆盖层 UV 纵坐标压缩到 `[0.9375, 1.0)` 区间（宽 `1/N`，如 `N = 32`），同时将 **`NoiseTile.y` 乘以 `N`** 抵消缩放，从而实现整枪均匀可见的无损模型 UV 滚动（还可拆 RGB 三通道加法叠出全彩流光）。
- **验证状态**：基础流光与速度标定为 ✅ **实测通过**（2026-11）；`UV.y` 顶边压缩补偿公式来自外部开源工具 `l4d2-weapon-porter` 研读，为 📖 **仅见他人代码**（2026-12）。

### 4.4 `translucent_flowing`（`0x110199a9c3401242` / `1225429528025764418`）

- **用法一：半透明全息能量护盾罩**：AQ SDK 内置模板 `translucent_flowing.material`，适合武器/装甲外层半透明能量护盾（参数：`Color`、`OpacityMult`、`Noise01Speed` / `Noise02Speed`）。
- **用法二：零 Lua 精确周期纯正弦呼吸灯配方**（🔍 拆包实证）：
  - `NoiseMap01` / `NoiseMap02` = 4×4 纯白贴图；`Noise01Speed = [0, 0]`、`Noise02Speed = [0, 0]`（关掉噪声滚动）；
  - `UseSinNoise02 = 1.0`、`SinNoiseExp = 1.0`、`SinNoiseMult = 1.0`；
  - **`SinTimeSpeed = 2π / 周期秒数`**（如 `2.0944` = **3 秒一个完整呼吸周期**）；
  - **高亮点缀（灯带）参考**：`Color = [0.9911, 0.4125, 0.6308]`、`ColorMult = 19.77`、`NoiseMult = 79.10`；
  - **柔和文字参考**：`Color = [0.3325, 0.3325, 0.3325]`、`ColorMult = 0.41`、`NoiseMult = 1.62`（压低倍率防白字过曝）；可选叠加 `EnergyLinesSpeed = [0.01, -0.55]`、`Normal01Speed = [0.2, 0.15]`。
- **禁用边界（DXBC 实锤）**：**严禁用于贴近实心内骨架的 100% 透明波带壳！** 其 PS 硬编码深度交界项 `pow(1 - saturate(depth_diff / 15), 25)` 不可关闭，贴近内骨架 `1～2 mm` 时恒约 `+0.996` 且默认 `OuterFresnelMinMax = [0.55, 0.80]` 无条件叠纯白边缘，会导致镂空处永远留亮边框。
- **验证状态**：护盾用法与深度白边边界为 ✅ **实测通过**；正弦呼吸灯参数为 🔍 **拆包实证**（2026-11 ~ 12）。

### 4.5 无边框陷阱半透明 OIT 叠加壳（`0x6b96f4a2b976c32b` / `7752652788298335019`）

- **定位与优势**：`be01f1529f774970` 派生根材质，4 槽严格顺序为 `Slot 0 = Noise01 (0x2fc55200)`、`Slot 1 = Noise02 (0x5a3439d0)`、`Slot 2 = DistortionTex (0xcc3c5ea2)`、`Slot 3 = FlickerTex (0x330902ed)`。`Noise01 × Noise02` 为真·相乘且包裹在 `Alpha` 最外层，波带贴图归 `0` 时无论后方多近有实心骨架都能 **100% 纯透明、零深度白边**。
- **零残边黄金清零参数**：
  - `InterserctionBrightness = BaseOpacity`（精确抵消深度交界白边为 `0`）；
  - `EndFadeExp = 0.0`、`EndFadeTightness = 1.0`（取消 `UV.y` 底部渐隐）；
  - `FadeYAngle = 0.0`、`Scanline01Intensity = Scanline02Intensity = ScanSpeed = 0.0`、`FlickerMin = 1.0`、`FlickerSpd = 0.0`、`Distortion = [0, 0]`、`SkipFacing = 1.0`、`LuminocityExp = 1.0`（随环境光自动明暗）。
- **三项硬件边界（DXBC 实锤）**：
  1. 走 Weighted OIT / 加法混合管线（输出 `SV_TARGET0` + `SV_TARGET1`），**无法遮挡底层不透明物体**（只能做最外层半透明光膜）；
  2. **无军械库 UI Pass**；
  3. **全套仅 1 个刚体 VS、完全无骨骼蒙皮输入**——绑在榴弹换弹滑筒等动件上会原地冻结！凡需跟随动件移动或需军械库可见的外层半透明膜，请直接改用 [§5.3](#53-ultra_translucent0x8472f86a93e9825f全套-sm5-定制工法) 的全骨骼蒙皮 `ultra_translucent` 工法。
- **验证状态**：✅ 实测通过（2026-12）。

### 4.6 `flowing`（`0xe2cc05a4988b951d`）与 3 槽实心扫光（`0x65e8744b38b14ccd`）

- **`flowing`（`16342443352312747293` / `0xe2cc05a4988b951d`）**：AQ SDK 内置模板 `flowing.material`，单层实心不透视表面波浪扫光（`WaveSpeed`、`WaveSize`、`WaveGradient`、`EmissiveColor`、`EmissivePower`），可通过 `SwitchUvspaceLocalspace` 切换 UV 空间或模型本地空间扫光，支持 `Cull Back` 外扩壳。
- **`0x65e8744b38b14ccd`（`7343247058850106573`）**：极简 3 槽实心波浪/呼吸灯（`NormalXyAoRoughMap`、`BaseColorEmissiveMap`、`MetallicIntensityMap`），启用 `EmissiveAnimation = 1` + `EmissiveWave*` 变量。
  - **双 UV 分工实锤**：底色与法线采样 **`UV0`（`UVMap`）**，`EmissiveWave` 流光动画采样 **`UV1`（`UVMap.001`）**；可在不破坏 `UV0` 贴图的前提下，将 `UV1` 按真实 3D 弧长重排来精准控制多根管道的流光速度、宽度与相位差。
  - **军械库 UI 限制**：**缺少军械库 UI 渲染 Pass**，整把枪身使用会导致军械库预览隐身；适合仅用于局部特效件（如能量管），枪身主体应使用 [§2.1 Advanced](#21-advanced17265463703140804126)。
- **验证状态**：✅ 实测通过（2026-11 ~ 12）。

---

## 五、AQ SDK 2.6.0 `ultra` 独立根材质家族大类（含 SM5 二进制着色器定制工法）

### 5.1 `ultra` 独立根材质家族总览与统一 6 槽通道定义

- **家族分类（3 大类 8 模板，武器与角色通用）**：所有模板均为独立根材质（`ParentMaterialID = 0`、`undat2 = len(GpuData)`，自带完整 v179 `.material.gpu_resources` 与军械库 UI `c_ui_3d` Pass）：

| 大类 | 模板名 | 模板内置 ID（十六进制） | 渲染特性与用途 | 可见贴图槽 | 验证状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. 不透明 PBR** | `ultra_cull_back` | `0x4f88d33146158e9c` | 单面（背面剔除）通用 PBR + 多色发光 + `LensCutout` | 5 槽（无 `AlphaMask`） | 📖 源码核验 |
| | `ultra_cull_off` | `0xd477642868ec0693` | 双面不透明 PBR（适合薄片布料/飘带） | 5 槽 | 📖 源码核验 |
| | `ultra` | `0x855d731f65adcd00` | 旧版兼容模板（无新 schema 标注） | 旧结构 | 📖 源码核验 |
| **2. 硬裁剪镂空（AlphaClip）** | `ultra_alphaclip_cull_back` | `0xa12ffe6be664dd5a` | 单面实心 PBR + 硬件 `discard` 镂空（支持 `OpacityThrehold`） | 6 槽（含 `AlphaMask`） | ✅ 实测通过 |
| | `ultra_alphaclip_cull_off` | `0xe4b769a4c014e0d0` | 双面实心 PBR + 硬件 `discard` 镂空（发丝/蕾丝/双面壳） | 6 槽 | 📖 源码核验 |
| **3. 半透明 PBR（`ultra_translucent`）** | `ultra_translucent` | `0x8472f86a93e9825f` | 单面（`CULL_BACK`）92 蒙皮 VS + Weighted-Blended OIT + 军械库 UI Pass（无 `OpacityThrehold`） | 6 槽 | ✅ 实测通过 |
| | `ultra_translucent_depth_prepass` | `0x058e6103f0b54b68` | 带深度预写的单面半透明（缓解多层半透明前后穿帮） | 6 槽 | 📖 源码核验 |
| | `ultra_translucent_depth_prepass_cull_off` | `0x9f0f2524b9a73aa1` | 带深度预写的双面半透明 | 6 槽 | 📖 源码核验 |

- **新版 `ultra` 统一 6 槽通道定义**（底层基于 `AQ_Advanced` 重排，DXBC 反汇编实锤）：
  - `Slot 0 (0xe67ac0c7)`：`BaseColor / Emissive Mask`（`BC7_UNORM_SRGB`，**压缩必加 `-srgbi`**；A 通道控局部发光）；
  - `Slot 1 (0xfe1b13e1)`：`Roughness / Metallic / AO / TintMask`（`BC7_UNORM` 线性）；
  - `Slot 2 (0x6daf643a)`：`NormalX / NormalY (DirectX -Y) / SSS / Varnish`（`BC7_UNORM` 线性）；
  - `Slot 3 (0xd9a8ed0b)`：`EmissiveColor`、`Slot 4 (0x89bbcec2)`：`CutOutMask`（⚠️ **不可留原默认 ID**，它们指向 AQ `materials/ultra_defaults/` 而非游戏归档；独立打包须自备 16×16 纯白 `BC7_UNORM` 贴图防缺失/防冲突）；
  - `Slot 5 (0x2738ffea)`：`AlphaMask`（仅第 2/3 大类有，`BC7_UNORM` 线性；模板默认采样器为 `CLAMP`）。
- **两道必过离线门禁**：修补 v179 `.gpu_resources` 后，① 全部唯一修补 VS/PS 须通过 Windows `d3d11.dll`（WARP）`CreateVertexShader` / `CreatePixelShader` 返回 `S_OK`；② 完整 `.gpu_resources` 须通过 AQ `custom_material_identity.build_identity_manifest` 校验并 `rebind_gpu_identity` 到专属 64 位 ID（多根材质高 32 位互斥）。

### 5.2 `ultra_alphaclip_cull_back`（`0xa12ffe6be664dd5a`）全套 SM5 定制工法

- **适用痛点**：全游戏 497 个原生根材质中不存在“真不透明受光 PBR 遮挡 + GPU `time` 驱动 `discard` 镂空”的组合；本工法通过最小化修补 v179 `.gpu_resources`（全 83 个 PS / 25 个唯一变体：Depth Prepass / Shadow / Velocity / GBuffer / 军械库 UI），实现平时完整盖住内骨架、波带扫过处 100% 镂空露骨架。
- **1. 时间滚动 `AlphaClip` 最小化修补（全 83 PS 同步）**：
  - **采样器改硬件循环**：遍历 `.gpu_resources` 程序段，把所有 `0x2738ffea`（`__tex_ultra_alpha`）采样器 `AddressU/V/W` 从 `3(CLAMP)` 改为 `1(WRAP)`（共 249 处），彻底杜绝 `frc` 折返引发的 Mip 跳变 1px 细线。
  - **注入 1 条 SM5 指令**：全部 83 个 PS 均已绑定 `global_viewport`（816 字节，`time` 固定在偏移 `700` = `cbGV[43].w`）。将 `dcl_constantbuffer` 长度提升到 `>= 44`，在 `AlphaMask` 的 `sample_indexable` 前插入 `mad rN.xy, cbGV[43].wwww, l(speed_x, speed_y, 0.0, 0.0), vUV.xyxx`（**禁止加 `frc`**），并改用 `rN.xyxx` 采样（不新增临时寄存器）。
  - **半色调消融边缘**：波带 `AlphaMask` 用实心白底 + 纯黑波心 + 过渡带半色调网点，经 `OpacityThrehold = 0.50` 硬件裁剪自然打出清晰颗粒消融边，无半透明排序问题。
- **2. `UV0 / UV1` 双通道解耦与二维流动扩展**：
  - 保持按部件分块排布的 `UV0` 不动，仅将壳体 `UV1`（`UVMap.001`）写入连续世界空间坐标（不会在 UV 接缝处新增 GPU 顶点分裂）。
  - 主/GBuffer/UI 变体（22 个 PS）将滚动输入从 `v3.xy` 改为 `v3.zw`（必要时将 `v3` 输入声明与 `ISGN` `rwmask` 从 `.xy` 扩为 `.xyzw`）；阴影/深度类 PS（3 个，`v4.xy` = `TEXCOORD1`）则同步修补对应 9 个 VS（`mov o4.xy, v2.xyxx` → `mov o4.xy, v3.xyxx`）并在 PS 中改用 `v4.xyxx` 采样，支持任意 `[speed_x, speed_y]`（如 `[-0.45, +0.32]`）。
- **3. 88%～90% IGN 蓝噪声微透不透明度**：
  - 在 `ultra_alphaclip` 硬件 `discard` 判定前引入屏幕空间 Interleaved Gradient Noise（IGN）与目标不透明度系数 `BASE_OPACITY`（如 `0.88`，斜率系数 `DITHER_NEG_K = -0.5 / BASE_OPACITY`），配合内置 TAA 在不透明 GBuffer 管线内做出“隐约透出底层金属骨架、保留完整 PBR 受光与阴影”的微透壳体，波心仍由 `Wave.r` 干净裁空。
- **4. 零新增顶点的纯 GPU 贴花双模式故障（Glitch）水平撕裂抖动**：
  - **贴图通道解耦**：`Albedo` 拆分为 `RGB = 纯净底壳` + `A = 4K 白色贴花/文字遮罩`（底壳不抖、只抖贴花）；复用 `Slot 2` `NSV.a`（闲置 `Varnish` 通道，主 PS 免费已采样，用完清零）标记“常驻必抖文字包围盒（`1.0`）”与“普通随机装饰点（`0.0`）”。
  - **双模式驱动**：在全部 8 个反照率 PS（GBuffer + 军械库 UI）中，对 `Slot 0` 贴花采样 `UV0.x` 施加水平扫描带错位——（a）大爆发周期 `5.56s` 中突发 `0.28s` 满幅（`±0.0038 UV`，严守邻近贴图岛安全边距），普通装饰点按 12×12 UV 格每轮随机抽 `~22%`；（b）`NSV.a = 1.0` 文字区额外叠加 `max(burst_amp, rNar.w * 0.55)`，以 `12 Hz`、52 条扫描带和有符号二次方响应 `z * |z|` 持续微抖（`±0.0021 UV`）。
- **5. SM5 操作数级全量硬锁死 `c_per_object` 运行时参数**：
  - 当多部件共用自定义 `ultra_alphaclip` 需排除引擎通过 `c_per_object`（GBuffer/阴影在 `cb1`，军械库 UI 在 `cb2`）按 Unit 覆写粗糙度、金属度、湿润度、微 AO、染色等参数时，按 SM5 二进制操作数格式遍历 `ge/log/mad/max/mov/mul/ne` 指令，将除 `ioffset` 外全部 `c_per_object` 读取替换为 `IMMEDIATE32` 常量并重算每条指令 `ilen`（`(op_tok >> 24) & 0x7F`）。
  - **两处实锤细节**：（a）阴影 PS（含 `shadow_clamp_to_near_plane`）存在 `+4 字节` 偏移，`ioffset` 在 `cb1[0].z`、`opacity_threhold` 在 `cb1[2].y`，须按布局分支处理；（b）`log r1.x, |cb1[10].y|` 与 `log r1.z, |cb1[23].w|`（`SubsurfaceThickness / Diffusion`）替换常量时必须清除扩展操作数的 `abs` 修饰位，并填入 `0.0001` 而非 `0.0`（既避开 `log(0) = -inf`，又经 `pow(0.0001, 0.75)` 与 `ftou` 精确归零）。
- **验证状态**：✅ 实测通过（全 25/25 唯一 PS、83 实例、468 处操作数通过 D3D11 编译与实机验收，2026-12；完整实战排障见 [三层动态武器着色器实录](03_multi-layer-weapon-shader-case.md)）。

### 5.3 `ultra_translucent`（`0x8472f86a93e9825f`）全套 SM5 定制工法

- **适用痛点**：替代无蒙皮、无军械库 Pass 的 `0x6b96f4a2b976c32b`（见 [§4.5](#45-无边框陷阱半透明-oit-叠加壳0x6b96f4a2b976c32b--7752652788298335019)），使用 AQ SDK `ultra_translucent`（92 个完整蒙皮 VS + 单面 `CULL_BACK` + Weighted-Blended OIT + 军械库 `c_ui_3d`）实现**随换弹动件同步移动、局内自适应环境光、军械库同步显示**的动态半透明外膜。
- **1. 34 个颜色 PS 分组与精准槽位映射（严禁漏补军械库 5 个 PS）**：
  - **24 个局内 OIT PS**（特征：含 `__tex_ultra_albedo` 且含 `dcl_output o1.x`）：
    - 槽位：`Slot 0 (__tex_ultra_albedo)` 接网格贴图、`Slot 1 (__tex_ultra_rmo)` 接波形遮罩、两者共用硬件 WRAP 采样器、`cbGV[43].w` 为 `time`、`t1[8]` 为场景环境光亮度（`dp3(..., l(0.2127, 0.7152, 0.0721))`）。
    - 注入锚点：在 `max r1.xyzw, r{5|6}.xyzw, l(0,0,0,0)` 前分配临时寄存器，计算动态 `Alpha` 与 `Color = (env_lum + min_emissive) * ColorIntensity * TintRGB`，写入 `r{5|6}.xyzw`。
  - **5 个前向反射/探针 PS**（特征：含 `__tex_ultra_albedo`、无 `o1.x`）：
    - 注入锚点：在 `cb1` ACES 色调映射（`mad r1.xyz, cb1[0].xxxx, ...`）前按静态基态写入 `r28.w` 与 `r0.xyz`，注意其 `UV0` 位于 `v{uv_v}.zw`。
  - **5 个军械库 `c_ui_3d` PS（Groups 31～35，prog 4 — 极易漏补！）**：
    - 特征：不声明 `__tex_ultra_albedo`，改为 `"c_ui_3d" in asm and "__tex_albedo_emissive" in asm and "dcl_output o0.xyzw" in asm`（共 2 个唯一 SHA，`dcl_temps 35`）。
    - 实测资源哈希映射：`Slot 0 (0xe67ac0c7)` → **`t8`**（`__tex_albedo_emissive`）、`Slot 1 (0xfe1b13e1)` → **`t5`**（`__tex_illuminate_data`）、`Slot 4 (0x2738ffea)` → **`t20`**（`__tex_ultra_alpha`），`t8`/`t5` 均使用 **`s1`**（WRAP 线性采样器），`cb0[43].w` 为 `time`，`v3.xy` 为 `UV0`。
    - 补丁动作：在 `cb3` ACES 色调映射（`mad r1.xyz, cb3[0].xxxx, r0.xyzx, cb3[0].yyyy`）前注入动态计算指令并**删除后续的 `sample_indexable r27.x, v3.xyxx, t20.xyzw, s7`**（防止 `White16` 将 `o0.w` 覆盖为 `1.0` 纯白不透明）。
- **2. 双层动态波带「波心纯透挖空 + 保留波边发光」同步裁剪工法（`.xzxx` 单次采样）**：
  - 在双层动态波带外壳（内层 `ultra_alphaclip` 溶解壳 + 外层 `ultra_translucent` 半透蓝膜）中，若希望波扫过的镂空中心不仅内层溶解、外层半透蓝膜与底网扫光也**完全归零透明（无蓝雾遮挡内构骨架）**，同时保留波带前后缘的发光过渡边，须同时处理贴图与外层着色器两处（缺一不可）：
    1. **主波贴图波心压零**：保持 `R` 通道（内层溶解遮罩）不变，将 `B` 通道（外层主波发光带）乘以 `smoothstep(0.46, 0.68, R)`，使 `R <= 0.46` 波心区内 `B = 0.000`，仅前后缘保留 100% 发光颗粒；
    2. **外层着色器单次采样 `.xzxx` 同步裁剪底网/扫光**：在全部 24 个局内 OIT PS 与 5 个军械库 `c_ui_3d` PS 中，将原有的单通道 `t_wave.zzzz` 采样改为 `.xzxx`（零额外贴图指令，一次取回 `R = Wave.r` 与 `B = Wave.b`），对底网与扫光透明度 `GridScanAlpha` 乘以溶解遮罩 `cutout_fade = saturate((Wave.r - 0.45) / 0.15)`，使波心区总 `Alpha = 0.0`，静置非波区与波带边缘光晕不受影响。
- **验证状态**：✅ 实测通过（12/12 唯一 PS 通过 Windows D3D11 编译与 AQ 身份校验，军械库/舰桥/局内全项实测通过，2026-12）。

---

## 六、跨材质通用实战 SOP 与排障速查表

### 6.1 反面外扩发光描边壳（Inverted Hull）通用建模与开镜双路线

- **通用建模与编译流程**（适用于武器全彩/星云描边壳及角色二次元纯黑描边壳）：
  1. 复制目标网格（保留全部骨骼顶点组权重），分配**全新独立材质 ID**（不覆盖原版材质/贴图）；
  2. 先执行 **`remove_doubles`（焊接拆分硬边/UV 缝顶点，阈值约 `0.0002 m`）** → 重算平滑法线 → 沿法线向外推（武器常用 `1.3～2.0 mm`，角色全身常用 `2.0 mm`、脸部建议收窄至 `0.5～1.0 mm` 避开五官内侧）→ **`reverse_faces` 翻转法线**（或用 `Solidify` `NON_MANIFOLD / EVEN` + `offset = 1.0` + `use_flip_normals = True`）；
  3. 合并回原网格，调用 **`bpy.ops.helldiver2.archive_mesh_save()`** 重新编译。
- **武器开镜（ADS）防穿帮双路线选择**：
  - **路线 A（纯材质零脚本、任意倍率开镜 100% 干净 + 静态全彩渐变高光）**：使用 [§3.3](#33-原生-lenscutout-全彩自发光0x4ce07f2f0f432035) 原生 `LensCutout` 根材质 **`0x4ce07f2f0f432035`**（`Albedo` 放渐变贴图）。
  - **路线 B（完整不删面 + 动态滚动 + 开镜干净）**：使用 [§4.2](#42-dark-fluid0xe1fb9281e831fcf3--16283769964332186867) **`Dark Fluid`（`0xe1fb9281e831fcf3`）** 或 [§4.6](#46-flowing0xe2cc05a4988b951d与-3-槽实心扫光0x65e8744b38b14ccd) `flowing`（`0xe2cc05a4988b951d`），若用于高倍镜需配合轻量脚本在进/退 ADS 瞬间切显隐；若仅用于机瞄/红点/全息/第三人称则无需脚本。
- **验证状态**：建模流程、路线 A 与路线 B 材质层均为 ✅ **实测通过**；路线 B 的 ADS 切显隐脚本层为待验证。

### 6.2 多层动态外壳防穿插、跨 Unit 同步与验收清单

- **多层嵌套外壳防穿插铁律**：外层（第 1 层半透明膜）必须与内层（第 2 层溶解壳）保持 **1:1 同拓扑**严格平行外扩（约 `+0.40～0.60 mm`），严禁对最外层做二次减面（二次减面会导致曲面切弦陷进内层）。
- **跨 Unit 整枪同步**：枪身、弹匣、下挂榴弹、全息瞄具等独立 Unit 统一使用世界坐标或同周期连续 `UV1`（配合 `WRAP` 采样器，**不要截断到 `[0, 1]`**）与完全相同的滚动速度向量，实现波带无缝扫过整枪。
- **角色局部自发光与 4K 贴图原则**：
  - 局部自发光建议先在 Blender 建数字属性驱动强度预览，核对 `0` 熄灭后再换算至游戏材质参数；多部位共享一个游戏强度字段时，用贴图各区亮度比例表达差异并核对共用 UV 是否连带邻近部件发光。
  - 新制图集和交付贴图宽、高建议各不超过 **4096 像素**；打包后从补丁中逐张回读验证分辨率、DXGI 格式、alpha 通道与完整 mip 链。
- **通用交付验证清单**：
  - [ ] 改已有贴图时：`TocData` 与原资源字节级对比 `0` 差异（`UnkID` / `miscFlags2` / `MipMapInfo` 完整保留）；
  - [ ] 贴图像素与编码：`BC7_UNORM_SRGB` 加 `-srgbi` 且往返均值误差 `< 1.0`；2K↔4K 独立通道缩放均值差 `< 2.0 / 255`；局部发光遮罩已写入所有 mip 层；
  - [ ] 自定义根材质：`ParentMaterialID = 0`、`undat2 = len(GpuData)`、高 32 位互斥、D3D11 编译与 AQ `build_identity_manifest` 全绿；派生子材质：`undat2 = 0`、空 `GpuData`；
  - [ ] 多构件 Unit 排查：确认目标 Unit 无重复 `UnreversedLODGroupListData`（`count = 1`，防止 OIT 半透明膜双倍叠绘变亮）；
  - [ ] 游戏实测：军械库 UI 预览、战舰舰桥强光与任务局内暗光三场景亮度、透明度与换弹动件跟随均正常。

### 6.3 常见症状与已排除失败路线速查表

| 症状 / 失败路线 | 根因 | 正确做法与详见章节 |
| :--- | :--- | :--- |
| 重新序列化整条贴图 `TocData`，或用 `texconv` 新生成 DDS 头替换贴图后**枪身/整体发黑** | `StingrayTexture.Serialize` 会把 `UnkID` 清零；`texconv` 默认头会把 `miscFlags2`（`4 = CUSTOM`）清零 | 逐字节保留原始 340B `TocData`，像素从原始 mip 解码后仅替换 `GpuData`（见 [§1.2](#12-贴图资源结构340b-tocdata与原-mip-链最小改动流程)） |
| `texconv` 重新生成完整 mip 链导致**正常距离变暗、贴近才清楚**；或只改 `mip0` 导致**仅极近发光** | 正常距离采样 `mip1+`；重新下采样会改变正常距离亮度，漏改低层 mip 会导致远距无遮罩 | 保留原始各层 mip RGB，局部发光遮罩写入全部 mip 层（见 [§1.2](#12-贴图资源结构340b-tocdata与原-mip-链最小改动流程)、[§2.1](#21-advanced17265463703140804126)） |
| 法线/PBR 线性贴图误编 `BC7_UNORM_SRGB` 导致**光照歪斜**；或 Pillow PNG 压 `BC7_UNORM_SRGB` 未加 `-srgbi` 导致**整图二次伽马漂白发灰** | 法线/PBR 必须线性 `BC7_UNORM`；无 sRGB chunk 的 PNG 压 SRGB 不加 `-srgbi` 会被二次提亮 | 线性贴图用 `BC7_UNORM`；sRGB 彩色 PNG 必加 `-srgbi` 并反向解码校验均值误差 `< 1.0`（见 [§1.3](#13-贴图编码法线朝向与-4k2k-降采样铁律)） |
| 用 Pillow `Image.convert("RGBA").resize()` 把 4K 贴图缩成 2K 后**颜色全黑 / 法线归零** | Pillow 对 RGBA 默认执行预乘 Alpha 缩放，把 `A = 0` 像素的 RGB 清零 | 拆成 4 个独立单通道 `LANCZOS` 缩放后再合并（见 [§1.3](#13-贴图编码法线朝向与-4k2k-降采样铁律)） |
| 根材质转子材质时未清零 `undat2` 导致**游戏直接闪退** | 子材质无 GPU sidecar，非零 `undat2` 触发越界读取 | 子材质必须置 `ParentMaterialID = 根材质 ID` 且 `undat2 = 0`（见 [§1.1](#11-材质资源结构子材质-vs-独立根材质)） |
| 同补丁两个自定义 `ultra` 根材质导致**其中一个材质样式被覆盖失效** | Stingray 根材质（`ParentMaterialID = 0`）按 `MaterialID >> 32` 高 32 位索引着色器表 | 多独立根材质必须分配互斥的高 32 位段（见 [§1.1](#11-材质资源结构子材质-vs-独立根材质)、[§5.1](#51-ultra-独立根材质家族总览与统一-6-槽通道定义)） |
| 反面外扩壳未先焊接硬边顶点导致**壳体撕裂露内壁**；或多层嵌套壳外层二次减面导致**内壳穿出** | HD2 网格沿硬边/UV 缝拆点；二次减面切弦陷进内层 | 先 `remove_doubles` 焊接再外推；多层壳保持 1:1 同拓扑平行外扩（见 [§6.1](#61-反面外扩发光描边壳inverted-hull通用建模与开镜双路线)、[§6.2](#62-多层动态外壳防穿插跨-unit-同步与验收清单)） |
| 通用常驻武器只补单个归档（如 AR-23）导致**局内不生效**；或只调 `Global_TocManager.Save()` **模型不变** | 常驻武器跨多核心归档；网格修改须重新编译 | 导出至 `9ba626afa44a3aa3.patch_0`，并调用 `bpy.ops.helldiver2.archive_mesh_save()`（见 [§1.4](#14-网格编译与高优先级归档规则)） |
| 角色用 `original` 材质后**衣服泛灰发白**或**出现红斑/白洞** | `Slot 0` 是 `CRAS`（`A = Spec`，`F0 = A×0.08`），复用 `A=255` PBR 图会强抬反光；留默认槽位会泄漏虫血/透明遮罩 | 单独打包低 `A` 值 `CRAS` 贴图、Slot 7 填纯黑透明，显式填满全部 13 槽（见 [§2.3](#23-original10333121450921449806)） |
| 武器用 `0x65e8744b38b14ccd` 或 `alphaclip` 做主枪身导致**军械库预览隐身** | 这些原生根材质缺少军械库 UI 渲染 Pass | 枪身主体用 `Advanced`（[§2.1](#21-advanced17265463703140804126)）或 `ultra` 家族（[§5.1](#51-ultra-独立根材质家族总览与统一-6-槽通道定义)），缺 UI Pass 的材质仅限局部特效件 |
| 武器 `2mm` 暗色描边壳**舰桥好看、进任务拉远轮廓断边** | 远视角采样 `mip2/3`，近纯黑底色融进环境阴影 | 保持 `NebulaInt = 110.0` 并抬高暗部底线（Shadow Lift），改用有机星云贴图（见 [§4.2](#42-dark-fluid0xe1fb9281e831fcf3--16283769964332186867)） |
| 用 `translucent_flowing`（`0x110199a9c3401242`）做贴骨波带壳导致**镂空处永远留亮边框** | PS 硬编码深度交界项 `pow(1 - saturate(depth_diff/15), 25)` 不可关闭 | 改用 `0x6b96`（静态壳，[§4.5](#45-无边框陷阱半透明-oit-叠加壳0x6b96f4a2b976c32b--7752652788298335019)）或 `ultra_translucent`（蒙皮壳，[§5.3](#53-ultra_translucent0x8472f86a93e9825f全套-sm5-定制工法)） |
| 用 `0x6b96` 做外层蓝膜导致**换弹滑筒前推时蓝膜冻结在原地、军械库看不见** | DXBC 实锤 `0x6b96` 仅 1 个刚体 VS 无骨骼蒙皮，且无军械库 Pass | 迁移至 92 蒙皮 VS 的 `ultra_translucent` 并补全 5 个军械库 `c_ui_3d` PS（见 [§5.3](#53-ultra_translucent0x8472f86a93e9825f全套-sm5-定制工法)） |
| 在 `CLAMP` 采样器上用 `frc` 滚动 UV 导致**每周期扫出 1px 水平细线** | `frc` 折返边产生 `|ddy|≈1.0` 跳变采到最低级 mip | 修改 v179 采样器 `AddressU/V` 从 `3(CLAMP)` 改为 `1(WRAP)` 并删掉 `frc`（见 [§5.2](#52-ultra_alphaclip_cull_back0xa12ffe6be664dd5a全套-sm5-定制工法)） |
| 双层波带武器**波心溶解后外层仍留一层半透明蓝壳/蓝雾遮挡内构** | 主波贴图 `B` 通道波心非零，且外层底网/扫光未乘 `Wave.r` 溶解遮罩 | 主波 `B` 通道 `smoothstep(0.46, 0.68, R)` 压零 + 外层 `.xzxx` 单次采样同步裁剪底网/扫光（见 [§5.3](#53-ultra_translucent0x8472f86a93e9825f全套-sm5-定制工法)） |
