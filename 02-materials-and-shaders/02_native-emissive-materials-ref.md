# 原生动态发光根材质参数解析 & 全量玩家武器归档速查表

> 整理基准：`FileDiver v0.7.62` 资源扫描 + `HD2SDK AQ Edition` 反射变量哈希映射（2026-11-23 ~ 11-24 实测基准）。  
> 时效提示：游戏更新可能新增武器或调整部分归档分布，替换前建议用当前版本的 `FileDiver --list` 二次核对。

---

## 第一部分：原生 GPU 时间驱动发光根材质参数详解

以下根材质均为纯 GPU `time` 驱动（`.material.gpu` 含 `time` 反射字段与 DXBC 字节码），**无需 Lua 逐帧改参数**。套用方式与避坑边界请配合阅读 [HD2 材质研究手册 §四](01_material-research-handbook.md#四原生动态流光与能量护盾根材质大类零编写-shader改参数即用)。

### 1. 原生双层 UV 滚动流光根材质（`4185807444414679779` / `0x3a16f9b17e85cae3`）

- **所在归档**：`be01f1529f774970`（`ParentID = 0`，`.material.main` = 528 B，`.material.gpu` = 200,224 B，含 22 个 DXBC 块）
- **GPU 反射关键词**：`emissive, fresnel, mask, opacity, time`
- **实测结论**：✅ 透明加法叠加、`Noise01/02` 仅读单通道灰度亮度（黑底全透明）、纯模型 UV 滚动；注意受自带 `UV.y` 渐变影响（详见 [材质手册 §4.3](01_material-research-handbook.md#43-透明双色流光0x3a16f9b17e85cae3--4185807444414679779)）。

**贴图槽（2 个）**

| 槽位 | 名称 | 哈希 | 默认贴图 ID |
| :---: | :--- | :--- | :--- |
| 0 | `Noise01` | `0x2fc55200` | `0xe66b1775b99cca57` (`16603390245624138327`) |
| 1 | `Noise02` | `0x5a3439d0` | `0xe66b1775b99cca57` (`16603390245624138327`) |

**全部变量（14 个）**

| 变量名 | 类型 | 默认值 | 用途说明 |
| :--- | :--- | :--- | :--- |
| `NoiseSpeed01` | Vector2 | `[0.1, 0.3]` | 贴图 1 的 UV 滚动速度（U, V） |
| `NoiseSpeed02` | Vector2 | `[-0.05, 0.4]` | 贴图 2 的 UV 滚动速度（U, V） |
| `NoiseTile01` | Vector2 | `[0.2, 0.04]` | 贴图 1 的 UV 平铺倍率 |
| `NoiseTile02` | Vector2 | `[0.3, 0.04]` | 贴图 2 的 UV 平铺倍率 |
| `Color01` | Vector3 | `[1, 0.9564, 0.75]` | 颜色 1（RGB） |
| `Color02` | Vector3 | `[1, 0.773, 0.4891]` | 颜色 2（RGB） |
| `EmissiveMult` | Scalar | `3` | 发光亮度倍乘 |
| `MinEmissive` | Scalar | `0` | 最低保底发光值 |
| `Fresnel` | Scalar | `1.3` | 边缘菲涅尔衰减指数 |
| `OpacityMult` | Scalar | `1` | 透明度倍乘 |
| `OpacityRampExp` | Scalar | `4.25` | 透明度曲线指数 |
| `TexExp` | Scalar | `4` | 贴图对比度指数 |
| `LumonocityCurve` | Scalar | `0` | 亮度曲线参数（原拼写如此） |
| `LuminocityExp` | Scalar | `0` | 亮度指数 |

---

### 2. Dark Fluid 暗流体原生根材质（`16283769964332186867` / `0xe1fb9281e831fcf3`）

- **所在归档**：`18235e0c9ec0e636`（`ParentID = 0`，`.material.main` = 544 B，`.material.gpu` = 1,813,760 B，含 220 个 DXBC 块）
- **GPU 反射关键词**：`detail, fresnel, mask, nebula, opacity, screenspace, time`
- **实测结论**：✅ 实心不透视，原生集成 `Mask` 四通道控制（`R = Eye`、`G = Fresnel`、`B+A 同时非零 = Detail 屏幕空间多彩星云`），支持单面 `Cull Back` 外扩描边壳（详见 [材质手册 §4.2](01_material-research-handbook.md#42-dark-fluid0xe1fb9281e831fcf3--16283769964332186867)）。

**贴图槽（4 个）**

| 槽位 | 名称 | 哈希 | 默认贴图 ID |
| :---: | :--- | :--- | :--- |
| 0 | `Detail` | `0x20977eed` | `0xf4ef9bef746c4944` (`17649496917441005892`) |
| 1 | `NormalMap` | `0xf5c97d31` | `0x01e3747d9c4356fe` (`136080496592639742`) |
| 2 | `Mask` | `0xc2048121` | `0xf37a4e756300ab32` (`17544421564454316850`) |
| 3 | `NAR` | `0x07b6ad0d` | `0xbf281073a422022c` (`13774277549173637676`) |

**全部变量（13 个）**

| 变量名 | 类型 | 默认值 | 用途说明 |
| :--- | :--- | :--- | :--- |
| `PanSpeed` | Scalar | `0` | 星云纹理滚动速度 |
| `NebulaColor` | Vector3 | `[0, 0.501961, 1]` | 星云颜色 |
| `NebulaInt` | Scalar | `0` | 星云发光强度 |
| `NebulaScale` | Scalar | `0` | 星云缩放 |
| `ScreenspaceOffset` | Vector2 | `[0, 0]` | 屏幕空间投影偏移（官方背包默认 `[0.4816, 0.2303]`） |
| `FresnelColor` | Vector3 | `[0.1848, 0.2648, 0.7391]` | 模型外轮廓菲涅尔颜色 |
| `FresnelPow` | Scalar | `5` | 菲涅尔边缘锐度（指数） |
| `FresnelInt` | Scalar | `55.575001` | 菲涅尔发光强度 |
| `EyeColor` | Vector3 | `[0, 0.5, 1]` | 局部常亮辅助发光色（由 Mask.R 控制） |
| `EyeInt` | Scalar | `64` | 辅助发光强度 |
| `PivotOffset01` | Vector3 | `[0, 0, 0]` | 锚点偏移 |
| `Roughness` | Scalar | `0` | 粗糙度 |
| `ResolutionSetting` | Scalar | `3` | 分辨率等级标记 |

---

### 3. 其他高价值原生动态发光根材质（均位于 `18235e0c9ec0e636`）

| 十六进制 ID | 十进制 ID | 贴图槽 | 核心动态参数 | 定位与状态 |
| :--- | :--- | :--- | :--- | :--- |
| `0x65e8744b38b14ccd` | `7343247058850106573` | 3 槽：`NormalXyAoRoughMap`、`BaseColorEmissiveMap`、`MetallicIntensityMap` | `EmissiveAnimation`、`EmissiveWaveSpeed`、`EmissiveWaveSize`、`EmissiveWaveGradient`、`EmissiveUvdirection` | ✅ 实测通过（`UV0` 采底色法线、`UV1` 采波浪扫光；缺军械库 Pass，限局部特效件） |
| `0xe1d0e58aa7a28580` | `16271757837370295680` | 1 槽：`EmissiveMap` | `FlickerSpeed`（默认 3）、`EmissiveColor`、`EmissiveIntensity` | 🔍 扫描发现（极简闪烁/呼吸灯候选，待实机验证） |
| `0xf8074ddca3c2ac58` | `17872339256278690904` | 1 槽：`BaseData` | `PulseIntensity`（V4）、`GlitchIntensity`（V4）、`EmissiveColorCuravture`（V3）、`UseUvForColoring` | 🔍 扫描发现（脉冲/故障/曲率高亮候选，待实机验证） |

---

## 第二部分：全量玩家武器 Unit ID 与归档速查表（122 把主体）

> 来源：`filediver --list` 扫描 `content/fac_helldivers/equipment/`（2026-11-24）。  
> **多归档重要规则**：表中标注「共 N 归档 → 汇总 `9ba626afa44a3aa3`」的常驻武器，切勿只修改单个普通归档，请统一导出至高优先级通用归档 **`9ba626afa44a3aa3.patch_0`**，否则在舰桥或任务局内可能被其他核心归档覆盖而失效。

### 主武器 (Primary) — 主体 61 把 / 附属件 9 个

| # | 武器路径（主体） | Unit ID | 归档数 | 首选归档 / 多归档汇总 |
| ---: | :--- | :--- | ---: | :--- |
| 1 | `arc_shotgun/arc_shotgun.unit` | `0x076dd5d4f4360204` | 1 | `55938279f6ef8664` |
| 2 | `assault_rifle/assault_rifle.unit` | `0x968211c0033dce64` | 6 | `047c26f2f11d253e`（共6归档→汇总 `9ba626afa44a3aa3`） |
| 3 | `assault_rifle_explosive/assault_rifle_explosive.unit` | `0xab2a2b390c539f18` | 2 | `3b2c86dd5b316eb2`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 4 | `assault_rifle_grenadier/assault_rifle_grenadier.unit` | `0xa955c4ea6f6d4203` | 1 | `49f1972458f7ccec` |
| 5 | `assault_rifle_helghast/assault_rifle_helghast.unit` | `0xcdf28be026bb7d84` | 1 | `40f2a2ce5c20418f` |
| 6 | `assault_rifle_karbin/assault_rifle_karbin.unit` | `0xbc29613666df696b` | 1 | `82751a054bdfd075` |
| 7 | `assault_rifle_large_calibre_01/assault_rifle_large_calibre_01.unit` | `0x84354339522c932d` | 1 | `ebc7888cf3886e91` |
| 8 | `assault_rifle_legacy/assault_rifle_legacy.unit` | `0xb80951732a5f58f4` | 1 | `9e7172866dcca25d` |
| 9 | `assault_rifle_nacho/assault_rifle_nacho.unit` | `0x4dbd74f49c8ffc13` | 1 | `fd3eef9a0329b2c2` |
| 10 | `assault_rifle_patriot/assault_rifle_patriot.unit` | `0xa7ee1ebf58fcdf1f` | 1 | `c46cf24278594a7d` |
| 11 | `assault_rifle_penetrator/assault_rifle_penetrator.unit` | `0x0c197bbd8d2c725b` | 2 | `3b2c86dd5b316eb2`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 12 | `assault_rifle_rico/assault_rifle_rico.unit` | `0xce063aa33d95a812` | 1 | `d1968909ea085527` |
| 13 | `assault_rifle_risk/assault_rifle_risk.unit` | `0xa8a91eb54892b6b2` | 1 | `f90a06c6e291692d` |
| 14 | `assault_rifle_whisper/assault_rifle_whisper.unit` | `0x708ea298c82093d0` | 1 | `4709331e1a3c3ac9` |
| 15 | `assault_shotgun/assault_shotgun.unit` | `0x46183b50961d1328` | 2 | `c5a05d09369d0670`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 16 | `assault_shotgun_incendiary/assault_shotgun_incendiary.unit` | `0xc12a34f375bd5a87` | 1 | `2fe755e42b659f64` |
| 17 | `assault_shotgun_sprayandpray/assault_shotgun_sprayandpray.unit` | `0x6228d0242bde56b6` | 1 | `c5a05d09369d0670` |
| 18 | `battle_rifle/battle_rifle.unit` | `0x5fecab819f96a3e8` | 1 | `a66d7cf238070ca7` |
| 19 | `battle_rifle_ceremonial/battle_rifle_ceremonial.unit` | `0x0f83639ab8c86165` | 1 | `e829d44fb5653ec4` |
| 20 | `bolt_action_rifle/bolt_action_rifle.unit` | `0x7b75e5132ffd4ca6` | 1 | `68aa9a343aa4333c` |
| 21 | `bolt_action_rifle_simo/sniper_rifle_simo.unit` | `0x41f2def484634b59` | 1 | `ff0ada8dd2ee32cc` |
| 22 | `crossbow_greyfax/crossbow_greyfax.unit` | `0xf49227a0630a3f7f` | 1 | `ba40a2814d01bda0` |
| 23 | `flamethrower_ripley/flamethrower_ripley.unit` | `0x4fb0f8c02f55c82b` | 1 | `49fd919a67a5db66` |
| 24 | `jet_rifle/jet_rifle.unit` | `0x80f1a156d9fa1e36` | 2 | `10a7605527187ef5`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 25 | `jet_rifle_phoenix/jet_rifle_phoenix.unit` | `0x8dc91f277c6096ee` | 1 | `e0807831d6f456c8` |
| 26 | `laser_rifle/laser_rifle.unit` | `0x27ee1ed8f6fb6356` | 3 | `3a49b4448eaa94fe`（共3归档→汇总 `9ba626afa44a3aa3`） |
| 27 | `laser_rifle_charge/laser_rifle_charge.unit` | `0x7e3145a5baa4b948` | 1 | `487bcf38276eb725` |
| 28 | `laser_rifle_long/laser_rifle_long.unit` | `0x8645f167b3c813a2` | 1 | `6db0c562c2bc10b3` |
| 29 | `laser_rifle_long_hotshot/laser_rifle_long_hotshot.unit` | `0x295beb26dc4f8ff1` | 1 | `7f927f50fa6c50e8` |
| 30 | `laser_shotgun/laser_shotgun.unit` | `0x3c86e871923f3970` | 1 | `f79b65e482594bef` |
| 31 | `laser_smg_blaster/laser_smg_blaster.unit` | `0xc85f576d5e086147` | 1 | `28569b6c8c641298` |
| 32 | `lever_action_rifle_01/lever_action_rifle_01.unit` | `0xe6d932be83729076` | 1 | `03b4b7a46856ccb2` |
| 33 | `lmg_stalwart/lmg_stalwart.unit` | `0xa6a735accb4a327f` | 2 | `3b2c86dd5b316eb2`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 34 | `marksman_rifle_drake/marksman_rifle_drake.unit` | `0xe5796355a8fd67e0` | 1 | `2404fa21fe49c32d` |
| 35 | `marksman_rifle_justice/marksman_rifle_justice.unit` | `0xf0338468dcdb6a6c` | 1 | `9974f498c67d5e20` |
| 36 | `marksman_rifle_shark/marksman_rifle_shark.unit` | `0x1abbff60d26ba391` | 1 | `0cbb8fc14f7d3433` |
| 37 | `marksman_rifle_vigilance/marksman_rifle_vigilance.unit` | `0x03e67a19b07c6523` | 1 | `2404fa21fe49c32d` |
| 38 | `marksman_rifle_vigilance_counter_sniper/marksman_rifle_vigilance_counter_sniper.unit` | `0x6e68194b95d60145` | 1 | `2404fa21fe49c32d` |
| 39 | `personal_defense_weapon/personal_defense_weapon.unit` | `0x4e4a613eb9bf5c24` | 6 | `5193b8a6d77f5a0a`（共6归档→汇总 `9ba626afa44a3aa3`） |
| 40 | `personal_defense_weapon_pepper/personal_defense_weapon_pepper.unit` | `0xc4232a0e62166d91` | 1 | `0827284b048bed82` |
| 41 | `plasma_rifle/plasma_rifle.unit` | `0xeea5e3cef1e12c14` | 1 | `c51f160470b34ae3` |
| 42 | `plasma_rifle_charge/plasma_rifle_charge.unit` | `0xefdcef306cea63fe` | 1 | `c51f160470b34ae3` |
| 43 | `pump_grenade_launcher/pump_grenade_launcher.unit` | `0x006e44327bb953fe` | 1 | `e566e3aaf90db459` |
| 44 | `pump_shotgun/pump_shotgun.unit` | `0x41eac4a03987faa0` | 3 | `0b831a7dd55e8736`（共3归档→汇总 `9ba626afa44a3aa3`） |
| 45 | `pump_shotgun_02/pump_shotgun_02.unit` | `0x11ec8e2296a3d662` | 1 | `522be23400cc6086` |
| 46 | `pump_shotgun_dragon/pump_shotgun_dragon.unit` | `0xd323de60855898ac` | 1 | `7af5df78217fd645` |
| 47 | `pump_shotgun_plasma/pump_shotgun_plasma.unit` | `0x05d8d8c073b9d502` | 1 | `ca8d89f4fb0ce5ef` |
| 48 | `pump_shotgun_slug/pump_shotgun_slug.unit` | `0x53eebe75cd6e26df` | 1 | `695ba4a2683b4ce3` |
| 49 | `pump_shotgun_trench/pump_shotgun_trench.unit` | `0xdcd1c835407ef7ba` | 1 | `933148104d23a322` |
| 50 | `shotgun_double_freedom/shotgun_double_freedom.unit` | `0x72170a55a1f37ff1` | 1 | `793a472e127520d3` |
| 51 | `shotgun_nacho/shotgun_nacho.unit` | `0x90ddc374f4e3d756` | 1 | `44dd33af0ef2b0d1` |
| 52 | `smg_defender/smg_defender.unit` | `0x9571ca51f0daf35b` | 1 | `0601a2f91ec178a9` |
| 53 | `smg_flamer/smg_flamer.unit` | `0x8a307bd1811a5fe9` | 1 | `a275324ae43dfd50` |
| 54 | `smg_flamer/smg_flamer_attachment/smg_flamer_attachment.unit` | `0x72fe4b13f726c344` | 2 | `63bd4fd7d65199fe`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 55 | `smg_helghast/smg_helghast.unit` | `0x4ba41b6f9f405cc2` | 1 | `9494c346e564d15f` |
| 56 | `smg_nacho/smg_nacho.unit` | `0xbe70ee0d8d44028e` | 1 | `e0d35fe7ce80e3f0` |
| 57 | `smg_rhino/smg_rhino.unit` | `0x94bd931b5fb4ee95` | 1 | `0edad8ddec238bd9` |
| 58 | `smg_solvent/smg_solvent.unit` | `0x186ea95de7306b1a` | 1 | `94eaeaffd878dd6d` |
| 59 | `sniper_rifle_helghast/sniper_rifle_helghast.unit` | `0x30061f91af477f5e` | 1 | `351506bb55187cf9` |
| 60 | `triple_barrel_breakshotgun/triple_barrel_breakshotgun.unit` | `0x2b28e17ffed05f7c` | 1 | `2350348a9acf49c4` |
| 61 | `volley_gun/volley_gun.unit` | `0xf992ce97577c8a7f` | 1 | `9ceed8ae1331d7bf` |

<details><summary>主武器附属件（9 个）</summary>

- `assault_rifle_karbin/assault_rifle_karbin_default_muzzle.unit` (`0xbfe35746f5084222`, arcs=2)
- `assault_rifle_penetrator/assault_rifle_penetrator_default_muzzle.unit` (`0x8039834a4b7489b9`, arcs=3)
- `assault_rifle_rico/assault_rifle_rico_default_muzzle.unit` (`0x2383b0439f0bc465`, arcs=2)
- `assault_shotgun_incendiary/assault_shotgun_incendiary_default_muzzle.unit` (`0xcdf733b0106a23c3`, arcs=1)
- `battle_rifle/battle_rifle_default_muzzle.unit` (`0xffc18b2ce10ca381`, arcs=2)
- `battle_rifle_ceremonial/battle_rifle_ceremonial_default_muzzle.unit` (`0xbf9504e95c0103a1`, arcs=1)
- `bolt_action_rifle/bolt_action_rifle_default_muzzle.unit` (`0x8a35c1dc19f41870`, arcs=3)
- `jet_rifle_phoenix/jet_rifle_phoenix_default_muzzle.unit` (`0x719f42b7d137789c`, arcs=1)
- `smg_rhino/smg_rhino_default_muzzle.unit` (`0x16051937941bb709`, arcs=1)
</details>

### 副武器 (Sidearm) — 主体 22 把 / 附属件 2 个

| # | 武器路径（主体） | Unit ID | 归档数 | 首选归档 / 多归档汇总 |
| ---: | :--- | :--- | ---: | :--- |
| 1 | `automatic_pistol/automatic_pistol.unit` | `0x3575aabc5f1f9326` | 1 | `99f20df1c4cf885a` |
| 2 | `caustic_dart_gun/caustic_dart.unit` | `0xbb8e970248330bdb` | 1 | `1b006880ac88d1cd` |
| 3 | `caustic_dart_gun/caustic_dart_gun.unit` | `0x0b882808c6f498e8` | 1 | `1b006880ac88d1cd` |
| 4 | `caustic_dart_gun/caustic_dart_gun_cylinder.unit` | `0xe2177e205d9a7a55` | 1 | `1b006880ac88d1cd` |
| 5 | `energy_revolver/energy_revolver.unit` | `0x416d053372c4e433` | 1 | `82dcd83d81a385f3` |
| 6 | `flamer_pistol/flamer_pistol.unit` | `0x3f92ba65ef65cca9` | 1 | `41ce78fe8f96bebe` |
| 7 | `grenade_pistol/grenade_pistol.unit` | `0x52e4334e6a128caf` | 1 | `b29a2fa06fdd99d2` |
| 8 | `hornet_pistol/hornet_pistol.unit` | `0xe91f569c2ad8af01` | 1 | `f3174ef31b118a55` |
| 9 | `laser_pistol/laser_pistol.unit` | `0x7b06196e90154c88` | 1 | `82dcd83d81a385f3` |
| 10 | `machine_pistol_bull/machine_pistol_bull.unit` | `0x027dec442cc26a90` | 1 | `7160179c08dd7d81` |
| 11 | `magnum_pistol/magnum_pistol.unit` | `0x1a437158e1b8d2a1` | 1 | `b47514ae19a494f0` |
| 12 | `pistol_broomhandle/pistol_broomhandle.unit` | `0xc780bcd79547da0f` | 1 | `58038f21c4334481` |
| 13 | `pistol_cricket/pistol_cricket.unit` | `0x9eb160830321bfd6` | 1 | `b779a2f9d0928e03` |
| 14 | `pistol_nacho/pistol_nacho.unit` | `0x4d58c77087b774c5` | 1 | `2a5298e1c2f70c82` |
| 15 | `pistol_shark/pistol_shark.unit` | `0xdbb6c961c59fadc1` | 1 | `9514615d563612f1` |
| 16 | `plasma_pistol/plasma_pistol.unit` | `0xaa69a60d74a3ec54` | 1 | `9effc1c882578baf` |
| 17 | `revolver_pistol/revolver_pistol.unit` | `0x8d3d52a3b2f19402` | 3 | `5193b8a6d77f5a0a`（共3归档→汇总 `9ba626afa44a3aa3`） |
| 18 | `revolver_pistol_long/revolver_pistol_long.unit` | `0xbde1f2534280300d` | 1 | `8c3b838d05731044` |
| 19 | `smart_pistol/smart_pistol.unit` | `0xcf8934ff6567a42d` | 1 | `5d5c93ef05a46880` |
| 20 | `smart_pistol_missile/smart_pistol_missile.unit` | `0x14d5d4506056c7a4` | 1 | `64c37a90c0d906de` |
| 21 | `standard_pistol/standard_pistol.unit` | `0x05e4e5c2db6e44a2` | 4 | `3b2c86dd5b316eb2`（共4归档→汇总 `9ba626afa44a3aa3`） |
| 22 | `stim_pistol_01/stim_pistol.unit` | `0xd6b1fb05b9109353` | 3 | `2844da91583db0f4`（共3归档→汇总 `9ba626afa44a3aa3`） |

<details><summary>副武器附属件（2 个）</summary>

- `revolver_pistol/revolver_speedloader.unit` (`0xb96cc3b704a76464`, arcs=4)
- `stim_pistol_01/stim_pistol_speedloader.unit` (`0x7de84a343186671f`, arcs=1)
</details>

### 近战武器 (Melee) — 主体 10 把 / 附属件 3 个

| # | 武器路径（主体） | Unit ID | 归档数 | 首选归档 |
| ---: | :--- | :--- | ---: | :--- |
| 1 | `ceremonial_saber/ceremonial_saber.unit` | `0xfcd8a6e67eac635a` | 1 | `3cfc68e6bf19f67d` |
| 2 | `chainsaw_greatsword/chainsaw_greatsword.unit` | `0xbf4cfd2aeabfb5a4` | 1 | `eeebc5fd26fe0f40` |
| 3 | `electric_baton/electric_baton.unit` | `0xc5793b23852109f0` | 1 | `f3c65eaab75f1fc2` |
| 4 | `flag/melee_flag.unit` | `0xb0f1b354ba1d38d8` | 1 | `c40e3b3fa79052ec` |
| 5 | `hand_axe/hand_axe.unit` | `0x75816077c139c850` | 1 | `1982853d15d996da` |
| 6 | `machete/machete.unit` | `0x792d5d2a340fd6e6` | 1 | `f5014993c8402d87` |
| 7 | `sledge_hammer/sledge_hammer.unit` | `0x5f3ec9bda2bd8553` | 1 | `39ddd2e6f131c873` |
| 8 | `stun_spear/stun_spear.unit` | `0xe3b6aedd07fcb464` | 1 | `56aa04adbbeea69f` |
| 9 | `survival_shovel/survival_shovel.unit` | `0xe85e623f93f96fb3` | 1 | `49de16e1343250e4` |
| 10 | `survival_shovel/survival_shovel_trench.unit` | `0x7e1f76163c667e4b` | 1 | `49de16e1343250e4` |

<details><summary>近战武器附属件（3 个）</summary>

- `ceremonial_saber/ceremonial_saber_scabbard.unit` (`0x4198db818d9f1522`, arcs=1)
- `machete/machete_sheath.unit` (`0xaa020c60af358a32`, arcs=1)
- `survival_shovel/survival_shovel_marker.unit` (`0x412d4da144cc6f8b`, arcs=37)
</details>

### 支援武器 (Support) — 主体 29 把 / 附属件 5 个

| # | 武器路径（主体） | Unit ID | 归档数 | 首选归档 / 多归档汇总 |
| ---: | :--- | :--- | ---: | :--- |
| 1 | `air_burst_rocket_launcher/air_burst_rocket_launcher.unit` | `0x26e40437ea275296` | 1 | `f7646e79610c124d` |
| 2 | `arc_thrower/arc_thrower.unit` | `0x96de9cd50f7306e6` | 1 | `2a9fb8f5d0576eae` |
| 3 | `automatic_cannon/automatic_cannon.unit` | `0xa8cffb316f0b5c5f` | 1 | `6ad7cc21015a5f85` |
| 4 | `belt_fed_grenade_launcher/belt_fed_grenade_launcher.unit` | `0x88c2d09ad85a7c9f` | 1 | `f24cfa612428175b` |
| 5 | `chemgun/chemgun.unit` | `0x43b2d7766120203b` | 1 | `750605cfc0173701` |
| 6 | `energy_weapon_shark/energy_weapon_shark.unit` | `0x6cfcc7f8801a0266` | 1 | `ae4f2e79b546847c` |
| 7 | `expendable_machinegun/expendable_machinegun.unit` | `0xb16c9d490aa59b77` | 1 | `b75f652bed19144a` |
| 8 | `expendable_massive_rocket_launcher/expendable_massive_rocket_launcher.unit` | `0x7617642765ac38c7` | 1 | `fde8230c79315087` |
| 9 | `expendable_napalm_launcher/expendable_napalm_launcher.unit` | `0xb2b5e0d185605f9e` | 1 | `5d68e55823acd1bf` |
| 10 | `faf_missile_launcher/faf_missile_launcher.unit` | `0x25aa2fd4643cf4ee` | 1 | `530bb611a14b6ce3` |
| 11 | `faf_missile_launcher_helghast/faf_missile_launcher_helghast.unit` | `0xcc786f6491fe7e65` | 1 | `5795e99a988d10b7` |
| 12 | `flamethrower/flamethrower.unit` | `0x39ab99895147a3bf` | 2 | `784671f2b3a4da79`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 13 | `grenade_launcher/grenade_launcher.unit` | `0x02eecd0b1fa49630` | 2 | `0089bbe3e284fcaa`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 14 | `grenade_launcher_tactical/grenade_launcher_tactical.unit` | `0xfe3b29b2cfa63f9b` | 1 | `4fee9cc13c0b4cec` |
| 15 | `harpoon_gun/harpoon_gun.unit` | `0x3828e2051aa9e897` | 1 | `70d708e5fd627493` |
| 16 | `heavy_flamethrower/heavy_flamethrower.unit` | `0x78a8185f63a70795` | 1 | `df16f5c644edc2b1` |
| 17 | `heavy_mg/heavy_mg.unit` | `0x2152d5147b0ac418` | 1 | `902c54afb4ed396f` |
| 18 | `laser_cannon/laser_cannon.unit` | `0xd54b9505c0f72873` | 1 | `cf1acde501ccfa1b` |
| 19 | `laser_guided_missile_launcher/laser_guided_missile_launcher.unit` | `0x5990123d142b16cb` | 1 | `c0052e5b38e18c33` |
| 20 | `laser_pulse_cannon/laser_pulse_cannon.unit` | `0x35a61296619cc47e` | 1 | `cf1acde501ccfa1b` |
| 21 | `laser_rifle_ion/laser_rifle_ion.unit` | `0x73d84eaae8c75342` | 1 | `601d726de9c3962f` |
| 22 | `lat_oneshot/lat_oneshot.unit` | `0x80932fa0ed6901d3` | 2 | `792b2a2ba11ae85d`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 23 | `machinegun/machinegun.unit` | `0x11c27d3babb38956` | 5 | `3b2c86dd5b316eb2`（共5归档→汇总 `9ba626afa44a3aa3`） |
| 24 | `minigun/minigun.unit` | `0x43a58cb89cfa197c` | 1 | `b2c627b3ba7e0c0a` |
| 25 | `plasma_blaster/plasma_blaster.unit` | `0xe8d5f49ad7780e54` | 1 | `a7b23b55209766ae` |
| 26 | `railgun/railgun.unit` | `0x2e9d0bdc48b09e60` | 1 | `7f37db9b767844c2` |
| 27 | `recoilless_rifle/recoilless_rifle.unit` | `0x9f80d67a12a7e40f` | 1 | `6ca87637eaeb5923` |
| 28 | `sniper_rifle/sniper_rifle.unit` | `0x89c5493e08ca4207` | 2 | `a37891d879cb3b1d`（共2归档→汇总 `9ba626afa44a3aa3`） |
| 29 | `sniper_rifle_duo/sniper_rifle_duo.unit` | `0xb814eece17533bc4` | 1 | `a193a00ce4bbd529` |

<details><summary>支援武器附属件（5 个）</summary>

- `automatic_cannon/autocannon_clip/autocannon_clip.unit` (`0x9bc319730887bdd8`, arcs=1)
- `faf_missile_launcher/faf_scope.unit` (`0x8666e5f49f440d44`, arcs=2)
- `faf_missile_launcher_helghast/faf_missile_launcher_helghast_scope.unit` (`0x46427f2630a80d88`, arcs=1)
- `lat_oneshot/lat_oneshot_sight.unit` (`0x692eb345969d368e`, arcs=1)
- `railgun/railgun_sabot.unit` (`0xe8ffad77b73c221c`, arcs=2)
</details>
