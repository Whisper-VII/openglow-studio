# OpenGlow Studio 安装与更新

本说明供在用户电脑上执行安装的 Codex 或终端操作者使用。安装包自带 Node.js。使用支持本地插件和嵌入式界面的桌面版 Codex，先确认终端可以运行 `codex plugin --help`。如果只能访问云端环境，或当前环境无法使用本机插件管理命令，请向用户说明需要在哪台电脑、哪个终端继续。

## 选择安装包

识别本机操作系统与处理器架构。从项目的 [GitHub Releases](https://github.com/Whisper-VII/openglow-studio/releases) 选择用户指定的正式版本，未指定时选择最新正式版。在该版本的 **Assets** 中选择对应的 OpenGlow Studio 安装包。

| 系统 | 选择的附件 |
| --- | --- |
| Windows x64 | 文件名标明 win32-x64 的 ZIP 包 |
| macOS Apple Silicon（arm64） | 文件名标明 darwin-arm64 的 TAR.GZ 包 |

确认版本、平台和架构均匹配。若发布页不可访问、找不到对应附件或下载失败，请报告停止位置。GitHub 自动生成的 Source code 归档不能用于此流程。

从同一版本的发布页下载 `SHA256SUMS.txt`。在安装包所在目录运行对应平台的命令，以下以 1.0.0 为例。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\openglow-studio-1.0.0-win32-x64.zip
```

```sh
shasum -a 256 openglow-studio-1.0.0-darwin-arm64.tar.gz
```

找到 `SHA256SUMS.txt` 中与安装包文件名完全对应的一行，逐位核对完整摘要，字母大小写均可。匹配后再继续。

## 首次安装

1. 检查已有安装与来源。运行 `codex plugin list --json` 和 `codex plugin marketplace list`，查看 `openglow-studio@openglow-local` 和 `openglow-local`。如果已经启用同一版本，核实登记的来源，并按已校验安装包中的 `plugins/openglow-studio/resource-index.json` 校验已安装的插件文件。同一版本号可能对应不同构建。来源和文件均吻合时，直接按“打开 Studio”验证。遇到差异时说明具体差异，由用户决定是否更新。
2. 将安装包完整解压到新建的空目录并长期保留，例如个人“文档”下的 `OpenGlow-Studio/<版本号>-<目标平台>-<归档摘要前12位>`。保留隐藏文件与执行权限，包括 Mac 包内 Node 的执行权限。检查解压后包根目录中的 `PLATFORM.json`，确认 `version` 为所选版本，`target` 为本机对应的 `win32-x64` 或 `darwin-arm64`。任意一项不符时，停止登记安装包。
3. 找到同时包含 `.agents/plugins/marketplace.json` 和 `plugins/openglow-studio/` 的那一层目录。将终端工作目录切换到这里，再依次执行下面两条命令。第一条成功后继续执行第二条。

   ```text
   codex plugin marketplace add .
   codex plugin add openglow-studio@openglow-local
   ```

4. 运行 `codex plugin list --json`，核对插件标识、已安装和启用状态、版本。报告实际安装结果与来源目录。安装后应保留该解压目录。如果命令报错，请在本机保留错误信息。反馈问题时请说明出错的步骤，并隐去错误信息中的个人路径、账号和凭证。

## 打开 Studio

如 Codex 提示重启，请让用户先完成手头任务，再正常退出并重新打开应用。在用户准备用来作图的工作项目中新建聊天，打开 **OpenGlow Studio** 并点击 **Enter Studio**。以实际进入 Studio 作为首次打开成功的依据。

## 更新已有安装

先用新版本发布页的 `SHA256SUMS.txt` 核对同平台安装包，再按上述步骤解压到独立空目录并检查 `PLATFORM.json`。确认用户要更新后，请用户先保存工作，等正在运行的任务完成，再备份每个需要保留的项目中的整个 `.openglow-studio/` 目录。Windows 上需完全退出桌面版 Codex，再从外部终端执行替换，避免运行中的文件被占用。若需用户接手，请在退出应用前给出新版的实际目录和待执行命令。

1. 通过 `codex plugin remove openglow-studio@openglow-local` 卸载旧插件。
2. 成功后运行 `codex plugin marketplace remove openglow-local` 移除旧来源。
3. 切换到新版解压目录中的 marketplace 根目录，再执行“首次安装”中的两条安装命令和状态检查。
4. 正常打开 Codex，按“打开 Studio”验证新版。

若移除操作失败，先核对插件登记和安装文件的实际状态，再决定如何恢复。请保留旧版本的解压目录，直到确认新版能在工作项目中正常打开。
