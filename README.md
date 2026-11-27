# Unlimited TickTick - Windows

> [!TIP]
> 你还可以在 [Unlimited TickTick - MacOS ](https://github.com/yazdipour/unlimited-ticktick-macos) 仓库中找到 MacOS 版本的补丁。

> [!TIP]
> 如果你想了解如何为 Linux🐧/Electron 版本的 TickTick 实现同样的功能，[请参考社区的说明。](https://github.com/yazdipour/unlimited-ticktick-windows/issues/12)

### 功能特性

- 日历视图
- 小组件
- 提醒
- 主题
- ⚠️ 无限习惯（可能无法正常同步）
- ⚠️ **部分功能如果被服务器端限制，可能无法使用**

## 如何自行打补丁？

### 使用 GitHub Actions 打补丁安装包

![GitHub Actions](<GAction.png>)

0. Fork 此仓库并在你的 fork 上启用 Actions。
1. 打开 **Actions > Patch TickTick Installer > Run workflow**。
2. 从工作流 artifacts 中下载 `TickTick-Patched-Installer`，或从新建的 draft release 中下载 `TickTick Unlimited.exe`。

该工作流会单独下载安装包，在不运行安装程序的情况下提取其负载内容，对 `TickTick.exe` 打补丁，然后构建一个新的安装包。发布前，它会提取结果并根据 SHA-256 哈希校验每个负载文件。现有的仅可执行文件工作流保持不变。

<details>
<summary>使用 GitHub Actions 直接对 exe 文件打补丁</summary>
### 使用 GitHub Actions 直接对 exe 文件打补丁

如果你没有本地 .NET 开发环境，或者只是更倾向于在云端构建打过补丁的应用，你可以使用 GitHub Actions 生成自己的补丁可执行文件。

1. 点击右上角的 Fork 按钮 **Fork 此仓库**。
2. 前往你新 fork 的仓库的 **Actions** 标签页。如果出现提示，点击按钮启用工作流。
3. 在左侧边栏 “All workflows” 下，点击 **Build Patched TickTick**。
4. 点击右侧的 **Run workflow** 按钮。
5. 提供原始 `TickTick.exe` 文件的直接下载 URL
    - **⚠️ 使用从 Program Files 安装的 exe，而不是安装程序**
    - **⚠️ 你可以将其上传到 [filebin.net](https://filebin.net) 或任何其他提供直接下载链接的托管服务（例如 Google Drive 不行）**
    - **⚠️ 你可能需要将 .exe 部分重命名为 .ANYTHING 才能上传到那些在线服务，脚本会自动将其重命名为 exe。**
6. 点击 **Run workflow** 并等待构建完成。
7. 前往仓库主页右侧的 **Releases** 区域。你会找到一个新建的 **Draft release**，其中包含可下载的 `TickTick_Patched.zip` 文件。
8. 下载 ZIP，解压出 `TickTick_Patched.exe` 文件，并替换你 TickTick 安装文件夹中的原始 `TickTick.exe`（通常位于 `C:\Program Files (x86)\TickTick`）。
</details>

## 开发者指南

### 使用 .NET 打补丁（直接方式）
```bash
# 构建并运行
dotnet run -- "D:\TickTick.exe"

# 或先构建再运行
dotnet build
dotnet bin/Debug/net8.0/TTPatcher.dll "D:\TickTick.exe"
```

### 使用 Docker 打补丁

#### 构建
```bash
docker build -t ttpatcher .

docker run --rm -v "/path/to/directory:/data" ttpatcher "/data/TickTick.exe"
```

### 使用脚本为安装包打补丁

```powershell
# 使用你下载的安装程序；原始文件永远不会被修改。
./scripts/Build-PatchedInstaller.ps1 -InstallerPath ./tick_win_setup_release_x64_8215.exe

# 或从直接 URL 下载安装程序。
./scripts/Build-PatchedInstaller.ps1 -InstallerUrl "https://example.com/ticktick-setup.exe"
```

输出：`artifacts/installer/TickTick Unlimited.exe`。后续运行时，请传入一个新的 `-OutputDirectory`；已存在的安装程序不会被覆盖。工作文件会保留在该目录中供检查，之后可以手动删除。仓库根目录的 `tick_win_setup*.exe` 文件和 `artifacts/` 已被 Git 忽略。

即使使用本地输入也需要互联网连接：脚本会下载校验和锁定的便携版 [Inno Unpacker](https://github.com/jrathlev/InnoUnpacker-Windows-GUI) 和 [Inno Setup 6.7.0](https://github.com/jrsoftware/issrc/releases/tag/is-6_7_0) 工具。这两个工具都不会系统级安装。提取器支持 Inno Setup 至 6.7.3；不支持的格式或文件复制规则会直接失败，而不会生成不完整的包。重复的文件目标会按照原始安装顺序处理。

> [!IMPORTANT]
> 这是一个**新的未签名安装程序**，不是原始的已签名安装包。它面向 Windows 10+ x64 兼容系统，按用户安装到 `%LOCALAPPDATA%\Programs\TickTick Patched`，拥有自己的卸载条目和开始菜单快捷方式。厂商安装代码、协议注册、启动任务和 prerequisite 安装均未复现。所需的运行时（包括 .NET Framework 和 WebView2）必须已可用。它不会在卸载时故意删除用户数据，但应用仍与官方安装共享正常的数据位置。安装或使用此副本前请关闭 TickTick。应用更新可能会替换补丁，服务器端限制仍然存在。

### 运行补丁程序的集成测试

**Test Patched TickTick Installer** 在每次分支推送、pull request 以及从 Actions 手动触发时运行。它会下载安装程序，运行完整的打包流水线，校验每个重新打包的负载哈希，并检查最终安装包中打过补丁的 getter。它不会安装或启动 TickTick，也不会创建 release。日志和生成的安装程序会作为 `installer-test-results` 上传，保留 7 天。

01. 默认测试输入：`https://download.ticktick.app/download/win64/tick_win_setup_release_x64_8215.exe`。
02. 要在不修改代码的情况下更改自动运行的 URL，请在 **Settings > Secrets and variables > Actions > Variables** 下设置仓库变量 **`TICKTICK_TEST_INSTALLER_URL`**。手动运行可以使用可选的 `installer_url` 输入覆盖它。优先级：手动输入、仓库变量、`scripts/Test-PatchedInstaller.ps1` 中的默认值。下载失败会导致测试失败；没有静默回退。
03. 要阻止 PR 合并，请配置目标分支 ruleset 或分支保护，**要求 pull request** 以及 **`Installer integration test`** 状态检查。如果检查尚不可选，请先运行一次工作流。启用 **Require branches to be up to date before merging** 以要求针对最新目标分支通过检查。仅靠工作流触发器不会强制执行合并限制；仓库设置必须单独配置。Fork PR 可能需要根据仓库的 Actions 策略获得工作流批准。

```powershell
# 使用默认 URL（或 TICKTICK_TEST_INSTALLER_URL）运行完整集成测试。
./scripts/Test-PatchedInstaller.ps1

# 为单次本地测试运行覆盖输入。
./scripts/Test-PatchedInstaller.ps1 -InstallerUrl "https://example.com/ticktick-setup.exe"
```

### 了解它是如何制作的

- 使用 dnSpy
- 更新以下内容：

<details>
<summary>方案 1：UserModel 属性修改</summary>

```csharp
// 在 ticktick_WPF.Models.UserModel 中
proEndDate=>DateTime.MaxValue;
pro=>true;
```
</details>

<details>
<summary>方案 2：LocalSettings 和 UserDao 修改</summary>

```csharp
// 在 ticktick_WPF.Resource.LocalSettings 中
public bool IsPro
{
  get
  {
    return this.SettingsModel.IsPro;
  }
  set
  {
    this.SettingsModel.IsPro = true; //强制设为 true
    this.OnPropertyChanged("IsPro");
  }
}
```
</details>

## 免责声明

此仓库仅供信息参考和教育目的提供。
