[ClaudeCodeCLI与CodexCLI安装流程.md](https://github.com/user-attachments/files/36616299/ClaudeCodeCLI.CodexCLI.md)
[ClaudeCodeCLI与CodexCLI安装流程.md](https://github.com/user-attachments/files/36616294/ClaudeCodeCLI.CodexCLI.md)# Claude Code CLI 与 Codex CLI 安装流程

> **说明**：本文档介绍的是将 **Claude Code CLI** 与 **Codex CLI** **安装到 C 盘以外**（以 `E:` 盘为例）的操作流程，实际路径请根据自己情况调整。
>
> - Codex CLI 可以直接指定安装到 `E:` 盘的目录；
> - Claude Code CLI 默认会先安装到 `C:\Users\用户名\`，需要再按步骤迁移到 `E:` 盘。
>
> | 工具 | 安装目录 | 配置目录 | 环境变量 |
> | --- | --- | --- | --- |
> | Claude Code CLI | `E:\ClaudeCodeCLI` | `E:\ClaudeCodeCLI\Config` | `CLAUDE_CONFIG_DIR` |
> | Codex CLI | `E:\CodexCLI` | `E:\CodexCLI` | `CODEX_HOME` |

## 目录

- [一、Claude Code CLI 安装](#一claude-code-cli-安装)
- [二、Codex CLI 安装](#二codex-cli-安装)
- [三、cc switch 配置管理（通用）](#三cc-switch-配置管理通用)

---

## 一、Claude Code CLI 安装

### 1. 创建文件夹

创建以下目录：

```text
E:\ClaudeCodeCLI
E:\ClaudeCodeCLI\Config
```

### 2. 配置用户环境变量

打开 **环境变量**，在 **用户变量** 中点击 **新建**：

| 变量名 | 变量值 |
| --- | --- |
| `CLAUDE_CONFIG_DIR` | `E:\ClaudeCodeCLI\Config` |

### 3. 下载安装

打开 PowerShell，执行下载命令：

```powershell
irm https://claude.ai/install.ps1 | iex
```

出现 `√ Claude Code successfully installed!` 表示下载成功。

> [!TIP]
> 如果安装慢或失败，可以使用梯子（开启全局代理）。也可以只在当前 PowerShell 会话中临时配置代理，将端口替换为你的代理端口（如 Clash 常用 `7890`）：

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:HTTP_PROXY  = "http://127.0.0.1:7890"
```

> [!NOTE]
> 如果下载中断或文件被占用，可以先删除下载文件夹清理残留，再重新运行安装命令：

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\downloads"
irm https://claude.ai/install.ps1 | iex
```

### 4. 迁移安装文件

下载成功后，文件默认位于 `C:\Users\用户名\`。打开该目录，将 `.local` 文件夹中的以下文件夹 **剪切** 到 `E:\ClaudeCodeCLI\` 下：

| `.local` 中的文件夹 | 剪切时的注意事项 |
| --- | --- |
| `bin` | 只剪切 `claude.exe`，不要带走其中除 `claude.exe` 以外的文件 |
| `share` | 只剪切 `claude` 文件夹，不要带走其中除 `claude` 文件夹以外的文件夹 |
| `state` | 只剪切 `claude` 文件夹，不要带走其中除 `claude` 文件夹以外的文件夹 |

```text
剪切前                                   剪切后
C:\Users\用户名\.local\bin\claude.exe  →  E:\ClaudeCodeCLI\bin\claude.exe
C:\Users\用户名\.local\share\claude\   →  E:\ClaudeCodeCLI\share\claude\
C:\Users\用户名\.local\state\claude\   →  E:\ClaudeCodeCLI\state\claude\
```

### 5. 清理残留文件（可选）

之后可以删除 `C:\Users\用户名\` 中的以下内容：

- `.claude` 文件夹
- `.cache` 文件夹里的 `claude`（如果 `.cache` 里面只剩这一个 `claude` 文件夹，则直接删除 `.cache` 文件夹）
- `.local` 文件夹（如果 `.local` 文件夹没有其他文件，则删除 `.local` 文件夹）
- `.claude.json` 文件（如果有的话）

### 6. 配置 PATH

打开 **环境变量**，在 **用户变量** 的 `Path` 中点击 **新建**，填写：

```text
E:\ClaudeCodeCLI\bin
```

并将其 **上移到第一层**。

完成后即可打开 `cmd`，输入 `claude` 使用。

---

## 二、Codex CLI 安装

### 1. 创建文件夹

创建以下目录：

```text
E:\CodexCLI
E:\CodexCLI\bin
```

### 2. 配置用户环境变量

打开 **环境变量**，在 **用户变量** 中点击 **新建**：

| 变量名 | 变量值 |
| --- | --- |
| `CODEX_HOME` | `E:\CodexCLI` |

### 3. 升级到 PowerShell 7

打开 PowerShell，安装 PowerShell 7：

```powershell
winget install --id Microsoft.PowerShell --source winget
```

> [!NOTE]
> 如果不需要 PowerShell 7，安装完成后可以在最后一步卸载。

启动 PowerShell 7 并确认版本：

```powershell
pwsh                          # 启动 PowerShell 7，确保是 7.x 版本
$PSVersionTable.PSVersion     # 验证 PowerShell 7
```

### 4. 设置当前会话临时环境变量

```powershell
$env:CODEX_HOME = "E:\CodexCLI"
$env:CODEX_INSTALL_DIR = "E:\CodexCLI\bin"
```

### 5. 下载安装

```powershell
irm https://chatgpt.com/codex/install.ps1 | iex
```

> [!TIP]
> 网络不好、速度慢或下载失败时，请挂梯子。
>
> 安装完成后先输入 `n`，暂不进入 Codex CLI。

### 6. 刷新 PATH 并验证

刷新当前会话的 `PATH`：

```powershell
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")
```

检查命令来源：

```powershell
(Get-Command codex).Source
```

查看 Codex CLI 版本：

```powershell
codex --version
```

### 7. 卸载 PowerShell 7（可选）

如果不想继续使用 PowerShell 7，可以执行：

```powershell
winget uninstall --id Microsoft.PowerShell
```

---

## 三、cc switch 配置管理（通用）

建议使用 **cc switch** 配置管理 API Key。

在 cc switch 的 **设置 → 应用设置** 中，分别配置：

| 工具 | 配置目录 |
| --- | --- |
| Claude Code CLI | `E:\ClaudeCodeCLI\Config` |
| Codex CLI | `E:\CodexCLI` |

cc switch 的使用方法请参考官方文档：

- [cc-switch README（中文）](https://github.com/farion1231/cc-switch/blob/main/README_ZH.md)
