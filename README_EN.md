# Claude Code CLI & Codex CLI Installation Guide

> [中文版](ClaudeCodeCLI与CodexCLI安装流程.md) | **English**

> **Note**: This guide describes how to install **Claude Code CLI** and **Codex CLI** **outside the C: drive** (using drive `E:` as an example). Adjust the paths to your own setup as needed.
>
> - Codex CLI can be installed directly to a folder on drive `E:`.
> - Claude Code CLI is installed to `C:\Users\<username>\` by default, so it must then be migrated to drive `E:` by following the steps below.
>
> | Tool | Install Directory | Config Directory | Environment Variable |
> | --- | --- | --- | --- |
> | Claude Code CLI | `E:\ClaudeCodeCLI` | `E:\ClaudeCodeCLI\Config` | `CLAUDE_CONFIG_DIR` |
> | Codex CLI | `E:\CodexCLI` | `E:\CodexCLI` | `CODEX_HOME` |

## Table of Contents

- [Part 1: Installing Claude Code CLI](#part-1-installing-claude-code-cli)
- [Part 2: Installing Codex CLI](#part-2-installing-codex-cli)
- [Part 3: Configuring API Keys with cc switch (Common)](#part-3-configuring-api-keys-with-cc-switch-common)

---

## Part 1: Installing Claude Code CLI

### Step 1: Create the folders

Create the following directories:

```text
E:\ClaudeCodeCLI
E:\ClaudeCodeCLI\Config
```

### Step 2: Set the user environment variable

Open **Environment Variables**, then under **User variables** click **New**:

| Variable | Value |
| --- | --- |
| `CLAUDE_CONFIG_DIR` | `E:\ClaudeCodeCLI\Config` |

### Step 3: Download and install

Open PowerShell and run the install command:

```powershell
irm https://claude.ai/install.ps1 | iex
```

If you see `√ Claude Code successfully installed!`, the installation succeeded.

> [!TIP]
> If the installation is slow or fails, use a VPN/proxy (with global proxy mode enabled). Alternatively, set a proxy only for the current PowerShell session — replace the port with your own proxy port (Clash commonly uses `7890`):

```powershell
$env:HTTPS_PROXY = "http://127.0.0.1:7890"
$env:HTTP_PROXY  = "http://127.0.0.1:7890"
```

> [!NOTE]
> If the download is interrupted or files are locked, delete the download folder to clean up leftovers and run the install command again:

```powershell
Remove-Item -Recurse -Force "$env:USERPROFILE\.claude\downloads"
irm https://claude.ai/install.ps1 | iex
```

### Step 4: Migrate the installed files

After installation, the files are located in `C:\Users\<username>\` by default. Open that folder and **cut** the following folders from `.local` and paste them into `E:\ClaudeCodeCLI\`:

| Folder in `.local` | What to move |
| --- | --- |
| `bin` | Move only `claude.exe` — leave any other files in `bin` behind |
| `share` | Move only the `claude` folder — leave any other folders in `share` behind |
| `state` | Move only the `claude` folder — leave any other folders in `state` behind |

```text
Before moving                                        After moving
C:\Users\<username>\.local\bin\claude.exe    →      E:\ClaudeCodeCLI\bin\claude.exe
C:\Users\<username>\.local\share\claude\     →      E:\ClaudeCodeCLI\share\claude\
C:\Users\<username>\.local\state\claude\     →      E:\ClaudeCodeCLI\state\claude\
```

### Step 5: Clean up leftover files (optional)

You can now delete the following from `C:\Users\<username>\`:

- The `.claude` folder
- `claude` inside `.cache` (if that `claude` folder is the only thing in `.cache`, delete the whole `.cache` folder)
- The `.local` folder (if it contains nothing else, delete the `.local` folder)
- The `.claude.json` file (if present)

### Step 6: Configure PATH

Open **Environment Variables**, under **User variables** select `Path` and click **New**, then enter:

```text
E:\ClaudeCodeCLI\bin
```

Then **move it to the top** of the list.

You can now open `cmd` and run `claude`.

---

## Part 2: Installing Codex CLI

### Step 1: Create the folders

Create the following directories:

```text
E:\CodexCLI
E:\CodexCLI\bin
```

### Step 2: Set the user environment variable

Open **Environment Variables**, then under **User variables** click **New**:

| Variable | Value |
| --- | --- |
| `CODEX_HOME` | `E:\CodexCLI` |

### Step 3: Upgrade to PowerShell 7

Open PowerShell and install PowerShell 7:

```powershell
winget install --id Microsoft.PowerShell --source winget
```

> [!NOTE]
> If you don't need PowerShell 7, you can uninstall it at the last step once everything is done.

Start PowerShell 7 and verify the version:

```powershell
pwsh                          # Start PowerShell 7 and make sure it is 7.x
$PSVersionTable.PSVersion     # Verify PowerShell 7
```

### Step 4: Set temporary environment variables for the current session

```powershell
$env:CODEX_HOME = "E:\CodexCLI"
$env:CODEX_INSTALL_DIR = "E:\CodexCLI\bin"
```

### Step 5: Download and install

```powershell
irm https://chatgpt.com/codex/install.ps1 | iex
```

> [!TIP]
> If your network is unstable, slow, or the download fails, use a VPN/proxy.
>
> When prompted after installation, enter `n` first to skip launching Codex CLI.

### Step 6: Refresh PATH and verify

Refresh `PATH` for the current session:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable("Path", "Machine") + ";" + [Environment]::GetEnvironmentVariable("Path", "User")
```

Check where the command comes from:

```powershell
(Get-Command codex).Source
```

Check the Codex CLI version:

```powershell
codex --version
```

### Step 7: Uninstall PowerShell 7 (optional)

If you don't want to keep PowerShell 7, run:

```powershell
winget uninstall --id Microsoft.PowerShell
```

---

## Part 3: Configuring API Keys with cc switch (Common)

Using **cc switch** to manage your API keys is recommended.

In cc switch, go to **Settings → App Settings** and configure:

| Tool | Config Directory |
| --- | --- |
| Claude Code CLI | `E:\ClaudeCodeCLI\Config` |
| Codex CLI | `E:\CodexCLI` |

For details on using cc switch, see the official documentation:

- [cc-switch README (Chinese)](https://github.com/farion1231/cc-switch/blob/main/README_ZH.md)

---

> If this guide was helpful to you, please give it a Star ⭐ — it means a lot and is the greatest support you can give me!
