# Chroma 色彩扩展（Chroma）简体中文汉化

Beat Saber 插件 [Chroma](https://github.com/Aeroluna/Heck) 的简体中文汉化。Chroma 自定义颜色与灯光环境扩展模组（方块、灯光、光剑、墙体的多色自定义）。

- 游戏内显示名：**Chroma 色彩扩展**
- 上游基线：Aeroluna/Heck `7a0a9cf`，版本 `2.9.20`
- manifest 声明适配游戏版本：`1.40.3`
- 汉化：**super-lsp**
- 发布仓库：<https://github.com/super-lsp/Chroma_CN>（分支 `汉化-1.40.3`，Release `v2.9.20-zh`）

## 汉化内容

- 汉化设置面板 `Settings/modifiers.bsml` 全部 6 个开关、自定义环境下拉项与 5 条悬停提示；无自定义环境时下拉项显示为「无」。
- 汉化 `Settings/ChromaSettingsUI.cs` 的游戏内设置标签页名称为「Chroma 色彩」，并汉化 `Settings/Config.cs` 中 `SettableSettings` 的 5 个玩家可见显示名（内部注册键 `_chroma` 等保持不变）。
- manifest 显示名改为「Chroma 色彩扩展」，作者追加「汉化：super-lsp」，简介中文化。

- 新增 `Chroma/Util/CjkFontFallback.cs` 并在插件入口调用初始化，在系统字体加载且主菜单出现后将微软雅黑等中文字体挂到 BSML 主字体，避免中文显示为方块。
- 为便于公开/离线构建，将 `Chroma.csproj` 的 Aeroluna 私有 Luna 构建任务替换为标准 `BeatSaberModdingTools.Tasks` 2.0.0-beta7，直接引用游戏内 `Plugins/Heck.dll`，补充 `Unity.TextMeshPro` 引用与 1.40.3 的 `LATEST` 预编译符号；`Directory.Build.targets` 尊重 `DisableZipRelease`。

详细修改文件清单见 [`docs/汉化说明.md`](docs/汉化说明.md)，术语对照见 [`docs/术语表.md`](docs/术语表.md)。

## 安装

1. 退出 Beat Saber，备份 `Beat Saber\Plugins\Chroma.dll`（若存在）。
2. 下载 Release 中的 `Chroma.dll` 复制到 `Beat Saber\Plugins\`，或解压 `Chroma-2.9.20-zh.zip` 到游戏根目录（内含 `Plugins/Chroma.dll`）。
3. 启动游戏即可看到中文界面。

依赖：

- `Heck` ^1.7.0
- `BeatSaberMarkupLanguage` ^1.6.3
- `BSIPA` ^4.2.2
- `CustomJSONData` ^2.6.3
- `LookupID` ^1.0.1
- `SiraUtil` ^3.0.5

完整步骤与卸载说明见 [`docs/安装说明.md`](docs/安装说明.md)。

## 发布附件

- `Chroma.dll`：可直接放入 `Plugins/` 的汉化 DLL
- `Chroma-2.9.20-zh.zip`：安装包（`Plugins/Chroma.dll`）
- `Chroma-2.9.20-zh-src.zip`：汉化源码包
- `Chroma-zh.diff`：相对上游 `7a0a9cf` 的补丁

## 构建说明

源码基于上游工程结构，仅本地化玩家可见文本、manifest 元数据并加入 CJK 字体兜底。如需本地重新构建，按上游 README 配置 Beat Saber 引用路径与 .NET SDK 后编译即可；本地化版本在 1.40.8 参考程序集环境构建通过。构建产物的本地校验见 [`docs/交付证明.md`](docs/交付证明.md)。

## 身份策略

与官方同名替换（`id=Chroma`、`Chroma.dll`、显示名「Chroma 色彩扩展」），配置目录与其他模组依赖自然沿用；管理器更新官方版后重新覆盖汉化 DLL 即可。

## 上游与授权

上游代码与许可证见 <https://github.com/Aeroluna/Heck> 与仓库内 `LICENSE`（如有）；本仓库仅提供简体中文汉化，遵循上游许可证。
