# FBI Open Up（KKS & KK 维护版）

基于归档仓库 [jim60105/KK](https://github.com/jim60105/KK) 整理的 **Koikatsu Sunshine（`KKS v1.2.1`）** 与 **Koikatu（`KK v1.1.3`）** 插件 `FBI Open Up` 开源维护版本与构建工程。

## 插件功能与效果

- **按比例变换角色体型与面部**：依据模板角色卡，对目标角色身体与脸部的原生滑条数据执行线性插值变换（`新值 = 原值 + (模板值 - 原值) * Change rate`），既可转换为默认萝莉模板，也可自定义御姐、三头身（Chibi）等任意模板。
- **可选 ABMX 覆写模式**：开启 `Effect on ABMX` 后，会将模板角色的 ABMX 数据直接覆写到目标角色，适合制作三头身等特殊身形效果（开启后不支持回退）。
- **多模式红色书包一键触发**：
  - **Studio**：「Add」→「女角色」列表（短按切换并替换 / 还原当前场景角色；长按仅切换启用状态不改动现有角色）。
  - **Maker**：顶部「衣装切换栏」右侧。
  - **Free H**：左上角「服装」子菜单中。
  - **MainGame（主游戏）**：鼠标中键暂停时的右侧按钮栏最下方（附加功能）。
- **自动替换与娱乐过场**：启用状态下在 Studio 与 Maker 中载入新角色会自动套用变换，并内置过场插图与可选 `FBI.mp4` 过场视频。

## 相对上游的修改说明

### 代码修复（KKS `v1.2.1` 与 KK `v1.1.3` 同步）

1. **移除启动阶段提前读卡**：删除 `Start()` 中直接调用的 `SetCharaPath(null, null)`（仅保留 `Sample_chara.SettingChanged += SetCharaPath`），避免游戏启动阶段早于 `ChaListControl.LoadListInfoAll` 读取内嵌示例卡而触发 Sideloader 的 `KeyNotFoundException` 报错。
2. **新增按需延迟加载 `EnsureSampleCharaLoaded()`**：当 `SampleChara.chaFile == null` 时才调用 `SetCharaPath(null, null)`，并在 `Patches.RollbackChara()` 与 `Hooks.InitCharaListPostfix()` 入口补齐调用（`ChangeChara()` 原本已调用 `SetCharaPath`）。
3. **优化默认示例卡读取路径**：`SetCharaPath()` 在 `Sample chara` 为空/空白时直接读取内嵌默认角色卡（不再靠空路径抛异常回退并打印过时的 Sideloader 警告）；自定义路径加载失败时打印明确的警告日志后再回退默认卡（KK 版采用兼容 `.NET 3.5` 的判空写法）。
4. **KK 分支遗漏引用补全**：上游 `KK` 分支拆分 `Extension` 后 `KK_FBIOpenUp.Hooks.cs` 缺少 `using Extension;`，已补回以便正常编译。

### 构建工程调整

- **KKS（`KKS/` 目录，`KKSunshine` 分支 `9d8144d`）**：将原本硬编码在 `KKS/FBIOpenUp/FBIOpenUp.csproj`、`KKS/UIUtility/UIUtility.csproj` 与 `KKS/FBIOpenUp/ILRepack.targets` 中的固定游戏路径替换为可配置属性 `KKSGameDir`（通过 `KKS/Directory.Build.props` 导入，支持命令行 `-p:KKSGameDir`、环境变量 `KKS_GAME_DIR` 或自定义 `Directory.Build.props.user`），并添加 `CheckKKSGameDir` 校验目标。
- **KK（`KK/` 目录，`KK` 分支 `7a155e4`）**：
  - 从原版 `KK_FBIOpenUp.dll` 提取全部 5 份官方内嵌资源（含原版 KK `sample_chara.png`）；
  - 将 `KK_FBIOpenUp.csproj` 与 `UIUtility.csproj` 迁移为 SDK 风格 `net35` 工程，改用 `IllusionLibs.Koikatu.*`、`IllusionLibs.BepInEx`（`5.4.15`）、`IllusionLibs.BepInEx.Harmony`（`2.5.4`）、`ExtensibleSaveFormat.Koikatu`（`16.8.1`）与 `ILRepack.Lib.MSBuild.Task`（`2.0.18.2`）还原构建（无需预先安装 KK 游戏本体）；
  - `ILRepack.targets` 改为显式仅合并 `KK_FBIOpenUp.dll` 与 `UIUtility.dll`；
  - 适配公开化 `IllusionLibs.Koikatu.UnityEngine.UI`（`5.6.2.4`），将 `KK/UIUtility` 中 4 个类（`OneTimeHorizontalLayoutGroup`、`OneTimeVerticalLayoutGroup`、`OneTimeContentSizeFitter`、`MovableWindow`）的 7 处重写方法可见性由 `protected override` 调整为 `public override`（与 `IllusionMods/KK_Plugins` 实践一致）。

## 配置与安装

### 安装位置

| 游戏 | 插件 DLL 路径 | 可选过场视频路径 |
|---|---|---|
| **Koikatsu Sunshine（KKS）** | `<游戏根目录>/BepInEx/plugins/jim60105/KKS_FBIOpenUp.dll` | `<游戏根目录>/UserData/Custom/FBI.mp4` |
| **Koikatu（KK）** | `<游戏根目录>/BepInEx/plugins/jim60105/KK_FBIOpenUp.dll` | `<游戏根目录>/UserData/audio/FBI.mp4` |

> 移除对应的 `FBI.mp4` 即可禁用过场视频播放。

### 常用配置项（`BepInEx/config/com.jim60105.{kks|kk}.fbiopenup.cfg`）

| 配置项 | 说明 |
|---|---|
| `Enable` | 是否启用插件（与红色书包图标明暗状态同步） |
| `Change rate` | 原始角色向模板角色变换的比例（`0` 不改变，`1` 完全改变，默认 `0.77`） |
| `Sample chara` | 模板角色卡路径（留空使用内嵌默认模板，或填写 `UserData/chara/female/*.png` 等路径） |
| `Effect on ABMX` | 是否直接覆写 ABMX 数据（仅建议三头身等特殊身形使用） |
| `Video path` | `FBI.mp4` 视频路径（KKS 默认 `UserData/Custom/FBI.mp4`，KK 默认 `UserData/audio/FBI.mp4`） |
| `Video volume` | 过场视频音量（默认 `0.04`） |

## 仓库结构

```text
FBIOpenUp/
├── KKS/                         # Koikatsu Sunshine (v1.2.1) 工程目录
│   ├── Directory.Build.props    # KKS 游戏目录属性导入（支持 KKS_GAME_DIR / Directory.Build.props.user）
│   ├── KKS_FBIOpenUp.sln        # KKS 解决方案文件
│   ├── FBIOpenUp/               # KKS 插件主工程、资源与 ILRepack 配置
│   ├── UIUtility/               # KKS 内嵌依赖 UI 工具库
│   ├── Extension/               # KKS 通用扩展源码（共享项目）
│   ├── Extension.Unity/         # KKS Unity 扩展源码（共享项目）
│   └── Extension.BepInEx/       # KKS BepInEx 扩展源码（共享项目）
├── KK/                          # Koikatu (v1.1.3) 独立 net35 构建工程
│   ├── nuget.config             # nuget.org / BepInEx / IllusionMods 包源
│   ├── KK_FBIOpenUp.sln         # KK 解决方案文件
│   ├── KK_FBIOpenUp/            # KK 插件主工程、官方内嵌资源与 ILRepack 配置
│   ├── UIUtility/               # KK 内嵌依赖 UI 工具库
│   └── Extension/               # KK 通用扩展源码（共享项目）
├── LICENSE.html                 # 原作者 CC BY-NC-SA 3.0 TW 许可证
├── .gitignore
└── README.md
```

## 从源码编译

由于 `Resources.resx` 包含图片资源，在 `.NET SDK` 下直接运行 `dotnet build` 会报 `MSB3823/MSB3822`；请使用 **Visual Studio MSBuild**（VS Community / Build Tools 自带的 `MSBuild.exe`）分两步执行 `Restore` 与 `Rebuild`。

### 1. 编译 KKS 版本（`KKS_FBIOpenUp.dll`）

通过以下任一方式指定 Koikatsu Sunshine 游戏根目录：

1. 命令行参数：
   ```powershell
   & "<Visual Studio>\MSBuild\Current\Bin\MSBuild.exe" KKS\FBIOpenUp\FBIOpenUp.csproj -t:Restore -p:Configuration=Release -p:KKSGameDir="<你的 KKS 游戏根目录>" -v:minimal
   & "<Visual Studio>\MSBuild\Current\Bin\MSBuild.exe" KKS\FBIOpenUp\FBIOpenUp.csproj -t:Rebuild -p:Configuration=Release -p:KKSGameDir="<你的 KKS 游戏根目录>" -v:minimal
   ```
2. 环境变量：设置 `KKS_GAME_DIR` 指向游戏根目录。
3. 自定义覆盖文件：在 `KKS/` 目录（或仓库根目录）创建 `Directory.Build.props.user`（已被 `.gitignore` 忽略）。

`ILRepack` 合并产物位于 `KKS/FBIOpenUp/bin/KKS_FBIOpenUp.dll`。

### 2. 编译 KK 版本（`KK_FBIOpenUp.dll`）

无需安装 KK 游戏本体，依赖通过 `KK/nuget.config` 自动还原：

```powershell
& "<Visual Studio>\MSBuild\Current\Bin\MSBuild.exe" KK\KK_FBIOpenUp\KK_FBIOpenUp.csproj -t:Restore -p:Configuration=Release -v:minimal
& "<Visual Studio>\MSBuild\Current\Bin\MSBuild.exe" KK\KK_FBIOpenUp\KK_FBIOpenUp.csproj -t:Rebuild -p:Configuration=Release -v:minimal
```

`ILRepack` 合并产物位于 `KK/KK_FBIOpenUp/bin/KK_FBIOpenUp.dll`。

## 原作者与授权许可

- 原作者：`jim60105`
- 上游归档仓库：[jim60105/KK](https://github.com/jim60105/KK)（`KKSunshine` 与 `KK` 分支，均已归档只读）
- 授权许可：遵循原仓库根目录的 [LICENSE.html](LICENSE.html)（創用 CC 姓名標示-非商業性-相同方式分享 3.0 台灣 / **CC BY-NC-SA 3.0 TW**）。
