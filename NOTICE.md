# Public Sharing Notice / 公开边界与免责声明

本仓库仅分享《绝地潜兵 2》（Helldivers 2）模型、材质、着色器与动画 Mod 制作过程中沉淀的**方法论、技术观察、工作流规范与排障经验**，旨在为 Mod 制作社区提供可复用的开源文档。

## 零资产再分发原则

- 本仓库**不包含、也不授予**任何游戏本体资源、第三方商业/同人模型、贴图、着色器二进制、音频、参考 Mod 或第三方工具的再分发权。
- 仓库内不收录任何 `.blend`、`.fbx`、`.pmx`、`.dds`、`.cast`、`.patch_*`、`.gpu_resources`、`.stream`、`.rigbin`、`.hd2phys` 或压缩发布包。
- 文中出现的游戏归档哈希、Unit ID、材质 ID、数值参数与文件路径均用于技术说明和版本对照，属于 **build-sensitive（随游戏更新变化）** 或 **case-specific（依具体模型而异）** 信息，请勿未经核验直接复制到新版本或不同模型中。

## 第三方工具与社区致谢

本手册中提及的以下开源/社区工具、插件与资料均归各自原作者所有，并遵循其原有许可协议：

- **HD2SDK Community Edition** (`Boxofbiscuits97/HD2SDK-CommunityEdition`)
- **HD2SDK AQ Edition** (`Estecsky/HD2SDK-AQ-Edition`)
- **HD2-BatchTool** (`Estecsky/HD2-BatchTool`)
- **HD2-PhysBoneTool** 与 **AQ_Toolkit**
- **FileDiver**（Helldivers 2 资源列表扫描与提取工具）
- **CATS Blender Plugin** / **Modder Batch Tool**
- **DirectXTex (`texconv.exe`)**
- 社区公开文档与框架参考：`Blink Framework`、`HD2 Face Framework`、`l4d2-weapon-porter` 等（文中均已标明来源与“仅见他人代码 / 外部公开资料”验证边界）。

## 免责声明

- 所有 Mod 制作与测试均应严格遵守游戏厂商与平台条款，建议始终在只读模式下读取游戏资源，将所有修改输出隔离在独立工作目录中，切勿直接覆盖游戏原始安装文件。
- 因游戏版本更新、工具链变动或不当操作导致的工程损坏与游戏异常，本仓库不承担责任。制作前请务必做好版本备份与独立回读校验。
