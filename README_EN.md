[ClaudeCodeCLI-and-CodexCLI-Installation-Guide.md](https://github.com/user-attachments/files/36683645/ClaudeCodeCLI-and-CodexCLI-Installation-Guide.md)
# Claude Code CLI and Codex CLI Installation Guide

> **Scope**: This guide explains how to install **Claude Code CLI** and **Codex CLI** **outside the C: drive**, using drive `E:` as an example. Adjust the paths to match your own environment.
>
> - **Claude Code CLI**: Installs to `C:\Users\<username>\` by default. After installation, migrate it to your target directory.
> - **Codex CLI**: You can specify the installation directory directly during installation.

## Installation Plan

| Tool | Installation directory | Configuration directory | Environment variable |
| :--- | :--- | :--- | :--- |
| Claude Code CLI | `E:\ClaudeCodeCLI` | `E:\ClaudeCodeCLI\Config` | `CLAUDE_CONFIG_DIR` |
| Codex CLI | `E:\CodeXCLI\bin` | `E:\CodeXCLI\Config` | `CODEX_HOME` |

## Contents

- [1. Claude Code CLI Installation](#1-claude-code-cli-installation)
- [2. Codex CLI Installation](#2-codex-cli-installation)
- [3. Managing Configuration with cc switch (Common)](#3-managing-configuration-with-cc-switch-common)

---

## 1. Claude Code CLI Installation

### 1.1 Create the folders

Create the following directories on drive `E:`:

```text
E:\ClaudeCodeCLI
E:\ClaudeCodeCLI\Config
```

### 1.2 Configure the user environment variable

Open **System Properties → Environment Variables**, click **New** under **User variables**, and add:

| Variable name | Variable value |
| :--- | :--- |
| `CLAUDE_CONFIG_DIR` | `E:\ClaudeCodeCLI\Config` |

### 1.3 Download and install

Open **PowerShell** and run:

```powershell
irm https://claude.ai/install.ps1 | iex
```

If you see `√ Claude Code successfully installed!`, the installation succeeded.

> [!TIP]
> If the download is slow or fails, enable a proxy (global mode). To configure a proxy only for the current PowerShell session, replace the port with your own proxy port (for example, Clash commonly uses `7890`):
>
> ```powershell
> $env:HTTPS_PROXY = "http://127.0.0.1:7890"
> $env:HTTP_PROXY  = "http://127.0.0.1:7890"
> ```

> [!NOTE]
> If the download is interrupted or a file is locked, delete the leftover files in the download folder, then run the installation command again:
>
> ```powershell
> Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\downloads"
> irm https://claude.ai/install.ps1 | iex
> ```

### 1.4 Move the installed files

After installation, the files are located under `C:\Users\<username>\.local\` by default. **Cut** and move only the items listed below to `E:\ClaudeCodeCLI\`:

| Original location | Item to move | Destination | Notes |
| :--- | :--- | :--- | :--- |
| `C:\Users\<username>\.local\bin` | `claude.exe` | `E:\ClaudeCodeCLI\bin\` | Move only `claude.exe`; leave any other files in this directory untouched |
| `C:\Users\<username>\.local\share` | `claude` folder | `E:\ClaudeCodeCLI\share\` | Move only the `claude` folder; leave any other folders at the same level untouched |
| `C:\Users\<username>\.local\state` | `claude` folder | `E:\ClaudeCodeCLI\state\` | Move only the `claude` folder; leave any other folders at the same level untouched |

The directory mapping before and after the move is as follows:

```text
Before migration                             After migration
C:\Users\<username>\.local\bin\claude.exe  →  E:\ClaudeCodeCLI\bin\claude.exe
C:\Users\<username>\.local\share\claude\   →  E:\ClaudeCodeCLI\share\claude\
C:\Users\<username>\.local\state\claude\   →  E:\ClaudeCodeCLI\state\claude\
```

### 1.5 Clean up leftover files (optional)

After confirming that the migration is complete, you can delete the following items from `C:\Users\<username>\`:

- The `.claude` folder
- The `claude` folder inside `.cache` (if `claude` is the only folder left in `.cache`, you can delete the entire `.cache` folder)
- The `.local` folder (if there are no other files in `.local`, you can delete the entire `.local` folder)
- The `.claude.json` file, if present

### 1.6 Configure PATH

Open **Environment Variables**, click **New** under `Path` in **User variables**, and enter:

```text
E:\ClaudeCodeCLI\bin
```

Then **move this entry to the top** of the list.

Once complete, configure your API in **cc switch**, open `cmd`, and run `claude`. You can also disable automatic updates for Claude Code CLI in **cc switch**.

---

## 2. Codex CLI Installation

### 2.1 Create the folders

Create the following directories:

```text
E:\CodeXCLI\Config
E:\CodeXCLI\bin
```

### 2.2 Configure the user environment variable

Open **System Properties → Environment Variables**, click **New** under **User variables**, and add:

| Variable name | Variable value |
| :--- | :--- |
| `CODEX_HOME` | `E:\CodeXCLI\Config` |

### 2.3 Upgrade to PowerShell 7

Open PowerShell and install PowerShell 7:

```powershell
winget install --id Microsoft.PowerShell --source winget
```

> [!NOTE]
> If you do not need PowerShell 7, you can uninstall it in the final step after installation is complete.

Launch PowerShell 7 and verify the version:

```powershell
pwsh                          # Start PowerShell 7 and make sure it is version 7.x
$PSVersionTable.PSVersion     # Verify the PowerShell 7 version
```

### 2.4 Set temporary environment variables for the current session

Run the following in the current PowerShell session:

```powershell
$env:CODEX_HOME = "E:\CodeXCLI\Config"
$env:CODEX_INSTALL_DIR = "E:\CodeXCLI\bin"
```

### 2.5 Download and install

```powershell
irm https://chatgpt.com/codex/install.ps1 | iex
```

> [!TIP]
> If your network is unstable, downloads are slow, or installation fails, enable a proxy and try again.
>
> When installation finishes, enter `n` at the prompt to skip launching Codex CLI for now.

### 2.6 Refresh PATH and verify

Refresh `PATH` in the current session:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")
```

Check the command source:

```powershell
(Get-Command codex).Source
```

Check the Codex CLI version:

```powershell
codex --version
```

### 2.7 Disable Codex CLI automatic updates (optional)

Open `E:\CodeXCLI\Config\config.toml` and add the following **at the top** of the file:

```toml
check_for_update_on_startup = false
```

### 2.8 Uninstall PowerShell 7 (optional)

If you no longer need PowerShell 7, run:

```powershell
winget uninstall --id Microsoft.PowerShell
```

---

## 3. Managing Configuration with cc switch (Common)

Using **cc switch** to manage API keys is recommended.

In **cc switch**, open **Settings → App Settings** and configure the corresponding configuration directory for each tool:

| Tool | Configuration directory |
| :--- | :--- |
| Claude Code CLI | `E:\ClaudeCodeCLI\Config` |
| Codex CLI | `E:\CodeXCLI\Config` |

For detailed instructions on using **cc switch**, refer to the official documentation:

- [cc-switch README (Chinese)](https://github.com/farion1231/cc-switch/blob/main/README_ZH.md)

---

> If this guide was helpful to you, please give it a Star ⭐ — it means a lot!
