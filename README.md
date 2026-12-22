[ClaudeCodeCLI与CodexCLI安装流程.md](https://github.com/user-attachments/files/36683588/ClaudeCodeCLI.CodexCLI.md)
# Claude Code CLI 与 Codex CLI 安装流程

> **适用说明**：本文介绍如何将 **Claude Code CLI** 与 **Codex CLI** 安装到 **C 盘以外的位置**（以 `E:` 盘为例）。实际操作时，请根据自己的环境调整路径。
>
> - **Claude Code CLI**：默认先安装到 `C:\Users\<用户名>\`，安装完成后再迁移到目标目录。
> - **Codex CLI**：安装时可直接指定目标目录。

## 安装规划

| 工具 | 安装目录 | 配置目录 | 环境变量 |
| :--- | :--- | :--- | :--- |
| Claude Code CLI | `E:\ClaudeCodeCLI` | `E:\ClaudeCodeCLI\Config` | `CLAUDE_CONFIG_DIR` |
| Codex CLI | `E:\CodeXCLI\bin` | `E:\CodeXCLI\Config` | `CODEX_HOME` |

## 目录

- [一、Claude Code CLI 安装](#一claude-code-cli-安装)
- [二、Codex CLI 安装](#二codex-cli-安装)
- [三、cc switch 配置管理（通用）](#三cc-switch-配置管理通用)

---

## 一、Claude Code CLI 安装

### 1. 创建文件夹

在 `E:` 盘创建以下目录：

```text
E:\ClaudeCodeCLI
E:\ClaudeCodeCLI\Config
```

### 2. 配置用户环境变量

打开 **系统属性 → 环境变量**，在 **用户变量** 中点击 **新建**，添加：

| 变量名 | 变量值 |
| :--- | :--- |
| `CLAUDE_CONFIG_DIR` | `E:\ClaudeCodeCLI\Config` |

### 3. 下载并安装

打开 **PowerShell**，执行以下命令：

```powershell
irm https://claude.ai/install.ps1 | iex
```

看到 `√ Claude Code successfully installed!` 即表示安装成功。

> [!TIP]
> 如果下载缓慢或失败，可以开启代理（全局模式）。如果只想在当前 PowerShell 会话中临时配置代理，可将端口替换为自己的代理端口（如 Clash 常用的 `7890`）：
>
> ```powershell
> $env:HTTPS_PROXY = "http://127.0.0.1:7890"
> $env:HTTP_PROXY  = "http://127.0.0.1:7890"
> ```

> [!NOTE]
> 如果下载中断或文件被占用，可以先删除下载目录中的残留文件，再重新执行安装命令：
>
> ```powershell
> Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\downloads"
> irm https://claude.ai/install.ps1 | iex
> ```

### 4. 迁移安装文件

安装完成后，文件默认位于 `C:\Users\<用户名>\.local\`。请按以下规则，将对应内容 **剪切** 到 `E:\ClaudeCodeCLI\`：

| 原位置 | 移动内容 | 目标位置 | 注意事项 |
| :--- | :--- | :--- | :--- |
| `C:\Users\<用户名>\.local\bin` | `claude.exe` | `E:\ClaudeCodeCLI\bin\` | 仅移动 `claude.exe`，保留该目录中的其他文件 |
| `C:\Users\<用户名>\.local\share` | `claude` 文件夹 | `E:\ClaudeCodeCLI\share\` | 仅移动 `claude` 文件夹，保留同级的其他文件夹 |
| `C:\Users\<用户名>\.local\state` | `claude` 文件夹 | `E:\ClaudeCodeCLI\state\` | 仅移动 `claude` 文件夹，保留同级的其他文件夹 |

移动前后的目录对应关系如下：

```text
剪切前                                     剪切后
C:\Users\<用户名>\.local\bin\claude.exe  →  E:\ClaudeCodeCLI\bin\claude.exe
C:\Users\<用户名>\.local\share\claude\   →  E:\ClaudeCodeCLI\share\claude\
C:\Users\<用户名>\.local\state\claude\   →  E:\ClaudeCodeCLI\state\claude\
```

### 5. 清理残留文件（可选）

确认迁移完成后，可以删除 `C:\Users\<用户名>\` 中的以下内容：

- `.claude` 文件夹
- `.cache` 文件夹里的 `claude` 文件夹（如果 `.cache` 中只剩这一个 `claude` 文件夹，可以直接删除 `.cache` 文件夹）
- `.local` 文件夹（如果 `.local` 中没有其他文件，可以直接删除 `.local` 文件夹）
- `.claude.json` 文件（如果存在）

### 6. 配置 PATH

打开 **环境变量**，在 **用户变量** 的 `Path` 中点击 **新建**，填写：

```text
E:\ClaudeCodeCLI\bin
```

并将该条目 **上移到第一层**。

完成后，在 **cc switch** 中配置好 API，即可打开 `cmd`，输入 `claude` 使用。也可以在 **cc switch** 中关闭 Claude Code CLI 的自动升级。

---

## 二、Codex CLI 安装

### 1. 创建文件夹

创建以下目录：

```text
E:\CodeXCLI\Config
E:\CodeXCLI\bin
```

### 2. 配置用户环境变量

打开 **系统属性 → 环境变量**，在 **用户变量** 中点击 **新建**，添加：

| 变量名 | 变量值 |
| :--- | :--- |
| `CODEX_HOME` | `E:\CodeXCLI\Config` |

### 3. 升级到 PowerShell 7

打开 PowerShell，安装 PowerShell 7：

```powershell
winget install --id Microsoft.PowerShell --source winget
```

> [!NOTE]
> 如果不需要 PowerShell 7，可以在完成安装后，于最后一步将其卸载。

启动 PowerShell 7 并确认版本：

```powershell
pwsh                          # 启动 PowerShell 7，确保是 7.x 版本
$PSVersionTable.PSVersion     # 验证 PowerShell 7 版本
```

### 4. 设置当前会话临时环境变量

在当前 PowerShell 会话中执行：

```powershell
$env:CODEX_HOME = "E:\CodeXCLI\Config"
$env:CODEX_INSTALL_DIR = "E:\CodeXCLI\bin"
```

### 5. 下载并安装

```powershell
irm https://chatgpt.com/codex/install.ps1 | iex
```

> [!TIP]
> 如果网络不佳、下载缓慢或失败，请开启代理后重试。
>
> 安装完成后，根据提示先输入 `n`，暂不进入 Codex CLI。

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

### 7. 关闭 Codex CLI 自动更新（可选）

打开 `E:\CodeXCLI\Config\config.toml`，在文件 **最上方** 添加：

```toml
check_for_update_on_startup = false
```

### 8. 卸载 PowerShell 7（可选）

如果不再需要使用 PowerShell 7，可以执行：

```powershell
winget uninstall --id Microsoft.PowerShell
```

---

## 三、cc switch 配置管理（通用）

建议使用 **cc switch** 统一管理 API Key。

在 **cc switch** 中打开 **设置 → 应用设置**，分别为两个工具配置对应的配置目录：

| 工具 | 配置目录 |
| :--- | :--- |
| Claude Code CLI | `E:\ClaudeCodeCLI\Config` |
| Codex CLI | `E:\CodeXCLI\Config` |

**cc switch** 的详细使用方法请参考官方文档：

- [cc-switch README（中文）](https://github.com/farion1231/cc-switch/blob/main/README_ZH.md)

---

> 如果本操作流程对您有帮助，欢迎点亮 Star ⭐，这是对我最大的支持！
