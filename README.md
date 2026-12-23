# MieMiePreset / 咩咩预设

这里发布 SillyTavern 聊天补全预设和配套正则。预设提供提示词与设置，正则按平台和显示需求单独选择。

[原始项目](https://github.com/SheepSheepLab/MieMie-Presets) · [下载与更新日志](https://github.com/SheepSheepLab/MieMie-Presets/releases) · [资源目录](catalog.json) · [反馈问题](https://github.com/SheepSheepLab/MieMie-Presets/issues) · [发行流程](docs/RELEASE_PROCESS.md)

| 项目身份 / Project identity | |
| --- | --- |
| 创始人及作者 / Founder and author | SheepSheep |
| 仓库及维护方 / Repository and maintenance | [SheepSheepLab](https://github.com/SheepSheepLab/MieMie-Presets) |

## 选择下载文件 / Downloads

**预设本体** · [2027.1.0 更新说明](https://github.com/SheepSheepLab/MieMie-Presets/releases/tag/miemie-preset-v2027.1.0)

- **咩咩预设-ver2027.1.0**<br>
  [`MieMiePreset-ver2027.1.0.json`](https://github.com/SheepSheepLab/MieMie-Presets/releases/download/miemie-preset-v2027.1.0/MieMiePreset-ver2027.1.0.json)

**专用正则** · [8.0 更新说明](https://github.com/SheepSheepLab/MieMie-Presets/releases/tag/miemie-preset-regex-v8.0)

- **咩咩预设-专用正则-ver8.0**<br>
  [`MieMiePreset-Regex-ver8.0.json`](https://github.com/SheepSheepLab/MieMie-Presets/releases/download/miemie-preset-regex-v8.0/MieMiePreset-Regex-ver8.0.json)
- **咩咩预设-专用正则-ver8.0-非SillyTavern**<br>
  [`MieMiePreset-Regex-ver8.0-NonSillyTavern.json`](https://github.com/SheepSheepLab/MieMie-Presets/releases/download/miemie-preset-regex-v8.0/MieMiePreset-Regex-ver8.0-NonSillyTavern.json)

**早期正则** · [7.7 更新说明](https://github.com/SheepSheepLab/MieMie-Presets/releases/tag/miemie-preset-regex-v7.7)

- **咩咩预设-专用正则-ver7.7**<br>
  [`MieMiePreset-Regex-ver7.7.json`](https://github.com/SheepSheepLab/MieMie-Presets/releases/download/miemie-preset-regex-v7.7/MieMiePreset-Regex-ver7.7.json)
- **咩咩预设-专用正则-ver7.7-大字体版(PC端推荐)**<br>
  [`MieMiePreset-Regex-ver7.7-LargeFont.json`](https://github.com/SheepSheepLab/MieMie-Presets/releases/download/miemie-preset-regex-v7.7/MieMiePreset-Regex-ver7.7-LargeFont.json)

7.7 是首个配套正则版本。大字体文件属于 7.7，8.0 提供标准版和非 SillyTavern 版。同一版本按平台选一份，变体无需叠加。

This is the official repository for MieMiePreset and its companion regex resources for SillyTavern. The first companion regex release, [MieMiePreset Regex 7.7](https://github.com/SheepSheepLab/MieMie-Presets/releases/tag/miemie-preset-regex-v7.7), is available in Standard and LargeFont variants. The first official preset, [MieMiePreset 2027.1.0](https://github.com/SheepSheepLab/MieMie-Presets/releases/tag/miemie-preset-v2027.1.0), is now available.

[MieMiePreset Regex 8.0](https://github.com/SheepSheepLab/MieMie-Presets/releases/tag/miemie-preset-regex-v8.0) is available in Standard and NonSillyTavern variants.

## 导入与搭配 / Installation

1. **使用 SillyTavern**。在聊天补全的预设管理中导入预设 JSON，并选中它。需要配套正则时，在酒馆的正则扩展中导入对应版本的标准版或大字体版，核对生效范围。
2. **使用其他前端**。需要非 SillyTavern 适配时请查看 8.0 的发行说明，按目标前端的正则导入方式操作。先确认该前端支持此格式。
3. **使用咩咩预设管理**。也可按下方在线下载说明一次选择预设与正则。已经导入过正则时，先核对现有规则，避免重复追加。

预设与正则独立版本化。预设升级时，可继续使用已确认兼容的正则版本。

Presets and regex resources are versioned independently. A preset update can continue to use a regex version whose compatibility has been confirmed.

`catalog.json` 列出发行文件与变体，不提供每个预设和每个正则版本的兼容配对表。

<a name="在线分发计划--planned-online-distribution"></a>

## 在线下载 / Online distribution

咩咩预设管理（MieMie Preset Manager）是独立的软件工具。

从 [预设管理 1.2.0](https://github.com/SheepSheepLab/MieMie-Preset-Manager/releases/tag/v1.2.0) 起，可以在「更多预设操作 → 预设下载」查看更新日志，单独下载预设或同时选择配套正则并绑定到新预设。单独下载正则也可保存原始文件或绑定到已有预设，已有规则会保留，新增规则按顺序追加。详见 [使用说明](https://github.com/SheepSheepLab/MieMie-Preset-Manager)。

MieMie Preset Manager is a separate software tool.

Since [version 1.2.0](https://github.com/SheepSheepLab/MieMie-Preset-Manager/releases/tag/v1.2.0), Preset Manager can download a preset on its own or bind companion regex rules during import. You can also save the regex file separately or append its rules to an existing preset.

## 仓库结构 / Repository layout

| 路径 / Path | 用途 / Purpose |
| --- | --- |
| [`presets/`](presets/) | 正式预设文件，按 `presets/ver<version>/` 分目录 / Official presets, grouped under `presets/ver<version>/` |
| [`regex/`](regex/) | 配套正则文件，按 `regex/ver<version>/` 分目录 / Companion regex resources, grouped under `regex/ver<version>/` |
| [`catalog.json`](catalog.json) | 在线资源索引 / Online resource catalog |
| [`docs/EVOLUTION.md`](docs/EVOLUTION.md) | 预设功能与设计演化史，待作者整理 / Preset feature and design history, pending author review |
| [`docs/RELEASE_PROCESS.md`](docs/RELEASE_PROCESS.md) | 资源发行与目录维护流程 / Resource release and catalog maintenance |

## 参与维护 / Contributing

反馈问题请注明前端、预设版本、正则版本和变体。提交修改前请查阅 [发行与目录维护流程](docs/RELEASE_PROCESS.md)，保留原始来源、署名和修改说明。

## 资源身份与命名 / Resource identity and naming

预设本体和配套正则均属于 MieMiePreset。各自独立维护版本和发行记录。版本目录和 JSON 文件名使用 `ver` 前缀，Git Tag 使用 `v` 前缀，Release Title 使用英文产品名和裸版本号。以下版本用于说明命名规则。

The preset and its companion regex both belong to MieMiePreset. Each has its own versions and releases. Version directories and JSON filenames use the `ver` prefix. Git tags use `v`. Release titles use the English product name and the bare version number. The examples below show the naming rules.

- **预设本体 / Preset** · `miemie.preset` · CalVer `YYYY.N.P`<br>
  `miemie-preset-v2027.1.0` → `MieMiePreset 2027.1.0` → `MieMiePreset-ver2027.1.0.json`
- **专用配套正则 / Preset Regex** · `miemie.preset.regex` · `X.X`<br>
  `miemie-preset-regex-v7.7` → `MieMiePreset Regex 7.7` → `MieMiePreset-Regex-ver7.7.json`

从 2027 年号起，预设本体使用 CalVer `YYYY.N.P`，配套正则继续独立使用两段式 `X.X`。首个正式预设版本 `2027.1.0` 已发布，路径为 [`presets/ver2027.1.0/MieMiePreset-ver2027.1.0.json`](presets/ver2027.1.0/MieMiePreset-ver2027.1.0.json)。测试版编号、实际迭代编号和发行状态由 Owner 决定。

The first stable preset, `2027.1.0`, is available now. Presets follow `YYYY.N.P` from the 2027 series. Regex releases keep their independent `X.X` versions. The owner decides iteration numbers and release status.

同一正则版本可包含标准版及不同适配变体。所有经 Owner 批准并实际发行的同版本变体，共用资源 ID、版本号、Git Tag、Release 和发行说明，各自作为独立 JSON 附件发布。标准版文件名不添加变体后缀；大字体版使用 `-LargeFont`；非 SillyTavern 版使用 `-NonSillyTavern`。其他变体的名称和后缀须经 Owner 确认。下载列表中的完整中文展示名称以 `catalog.json` 中对应变体的 `variants[].name` 为准，不得根据英文文件名或 Release Title 自动生成。

A regex version may include the standard variant and additional compatibility variants. All Owner-approved variants actually published under the same version share one resource ID, version number, Git tag, GitHub release, and release notes. Each variant is distributed as a separate JSON asset. The standard variant has no filename suffix; the large-font variant uses `-LargeFont`, and the non-SillyTavern variant uses `-NonSillyTavern`. Additional variant names and suffixes require Owner approval. Download lists must use the exact Chinese display name recorded in the corresponding `variants[].name` entry in `catalog.json`, rather than deriving it from filenames or release titles.

## 授权 / Licensing

**Copyright © 2026 SheepSheep**，限其依法享有相应权利的原创贡献。SheepSheep 是原作者和项目发起者，SheepSheepLab 是官方 GitHub 开发、维护与发布命名空间。贡献者和第三方保留各自署名及权利。

咩咩预设（MieMiePreset）及专用正则中 SheepSheep 有权授权的原创文本、配置、正则表达式及适用的内嵌 JavaScript、HTML、CSS，按 [CC BY-NC-SA 4.0](LICENSE) 分享。许可范围内的非商业使用和改编无需逐次申请。分享时保留适用的署名、来源、许可和免责信息，注明修改，分享改编作品时按许可要求相同方式共享。

单独分享二改预设 JSON 时，请在预设条目内部保留原作者 SheepSheep 的署名及原始项目名称咩咩预设（MieMiePreset），让使用者导入后仍能查到来源。可自选条目与排版，无需开启或发送给 AI。官方角色与指定美术另行授权，嵌入 JSON 不改变授权范围。

[原始项目](https://github.com/SheepSheepLab/MieMie-Presets) · [完整许可](LICENSE) · [二创与署名规范及示例](ATTRIBUTION.md) · [保留素材政策](ASSETS-LICENSE.md) · [品牌政策](https://github.com/SheepSheepLab/MieMie-Hub/blob/main/BRAND.md)

**Copyright © 2026 SheepSheep** covers original contributions to the extent SheepSheep holds the relevant rights. SheepSheep is the original author and project initiator. SheepSheepLab is the official GitHub namespace for development, maintenance and releases. Contributors and third parties retain their credits and rights.

[CC BY-NC-SA 4.0](LICENSE) covers the original preset and companion regex text, settings, expressions and applicable embedded JavaScript, HTML and CSS that SheepSheep can license. Noncommercial use and adaptation within the license need no separate approval. When sharing, retain applicable credits, source, license and disclaimer notices, indicate changes and apply ShareAlike to adaptations.

When sharing an adapted preset as a standalone JSON file, please credit SheepSheep as the original author and name 咩咩预设 (MieMiePreset) as the original project in a preset entry. Choose any suitable format. The entry can stay disabled and out of AI prompts. [Attribution and examples](ATTRIBUTION.md) explain the options. [Reserved art](ASSETS-LICENSE.md) has separate terms, including when embedded in JSON.
