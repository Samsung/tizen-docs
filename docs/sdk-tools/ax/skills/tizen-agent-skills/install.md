# Installing Tizen Agent Skills

This page explains how to install Tizen Agent Skills for each supported host, how to verify that the installation works, and how to update or remove it. Pick the section for the AI coding assistant you use, or install the standalone `tizen-sdk` CLI if you do not use an assistant at all.

## Prerequisites

- **Node.js 22 or higher** on your `PATH`. Every skill is backed by a Node.js runner. Download it from [nodejs.org](https://nodejs.org/) or use your package manager, for example `winget install OpenJS.NodeJS.LTS` on Windows or `brew install node` on macOS.
- **Git** to clone the repository.
- **One supported host**: Claude Code, Cline, Codex CLI, Gemini CLI, or Visual Studio Code. None is needed for the standalone CLI.
- **Git Bash on Windows** if you want the guard hooks. The hooks are shell scripts and need `bash` on `PATH`.
- **pnpm** only if you build the standalone `tizen-sdk` CLI.
- Windows, Linux, or macOS. About 15 GB of free space on your home drive is needed for the Tizen SDK itself.

> [!NOTE]
> The Tizen SDK does not need to be installed first. After the plugin is set up, ask your assistant to "Install the Tizen SDK" and the `tizen-sdk-install` skill takes care of it. If you already have an SDK at a non-default path, ask it to "Set the SDK path to `<path>`" instead. The path is stored in `~/.tizen.sdk.path.config`.

## Get the source

The script-based installs below start from a clone of the public repository. To install without a clone, see [Install without cloning](#install-without-cloning). The plugin lives in the `tizen-sdk-skills` subdirectory:

```
git clone https://github.com/Samsung/tizen-agent-skills.git
cd tizen-agent-skills/tizen-sdk-skills
```

Every host has a thin wrapper script in its own directory. All wrappers call the same shared setup implementation, so the result is identical across hosts. You can also call the shared script directly with the host name as an argument:

```
bash common/setup/setup.sh --harness <claude|cline|codex|gemini> [--repo <path>] [--skip-validation] [--no-restart]
.\common\setup\setup.ps1 -Harness <claude|cline|codex|gemini> [-RepoPath <path>] [-SkipValidation] [-NoRestart]
```

The PowerShell script also accepts the Bash spelling of the options (`--harness`, `--repo`, `--skip-validation`, `--no-restart`), so the same command line works in both shells.

## Install for every host at once

From version 1.6.0, `setup-all` installs the plugin for Claude Code, Cline, Codex CLI, and Gemini CLI in one run. It needs no options:

Windows:

```
common\setup\setup-all.bat
```

Linux and macOS:

```
bash common/setup/setup-all.sh
```

It runs the setup for each host in turn with the same options (`--repo`, `--skip-validation`, `--no-restart`, or `-RepoPath`, `-SkipValidation`, `-NoRestart` in PowerShell). A failed host does not stop the others. At the end it prints a summary that names the failed hosts, and it exits with `1` if any failed. The `.bat` file starts PowerShell with `-ExecutionPolicy Bypass`; running `setup-all.ps1` directly needs an execution policy that allows local scripts. `--no-restart` only hides the notes printed at the end. The scripts never restart a host, so restart each host yourself after installing.

## Install without cloning

From version 1.7.0, `setup-remote` installs the plugin without a local clone. It downloads the source from GitHub, runs the regular setup scripts from the extracted copy, and deletes the download when the setup succeeds. A failed setup keeps the download for debugging.

Linux and macOS:

```
bash <(curl -fsSL https://raw.githubusercontent.com/Samsung/tizen-agent-skills/main/tizen-sdk-skills/common/setup/setup-remote.sh)
```

Windows (cmd.exe or PowerShell):

```
curl -fsSL -o setup-remote.ps1 https://raw.githubusercontent.com/Samsung/tizen-agent-skills/main/tizen-sdk-skills/common/setup/setup-remote.ps1
powershell -ExecutionPolicy Bypass -File setup-remote.ps1
```

Without options, it installs the plugin for all four hosts. The script accepts the following options:

| Option | PowerShell | Meaning |
|--------|------------|---------|
| `--harness <name>` | `-Harness <name>` | Installs for one host only: `claude`, `cline`, `codex`, or `gemini`. |
| `--ref <branch or tag>` | `-Ref <branch or tag>` | Downloads a branch or a release tag, for example `tizen-agent-skills-v1.12.0`, instead of `main`. |
| `--keep` | `-Keep` | Keeps the download after a successful setup. |
| `--skip-validation`, `--no-restart` | `-SkipValidation`, `-NoRestart` | Passed on to the setup script. |

## Claude Code

1. Run the setup script from the `tizen-sdk-skills` directory.

   Windows (PowerShell):

   ```
   .\claude\setup\setup.ps1
   ```

   Linux and macOS:

   ```
   bash claude/setup/setup.sh
   ```

2. The script installs the plugin as user-level components:
   - Mirrors skills, agents, runners, and scripts to `~/.claude/plugins/cache/tizen-platform/tizen-sdk-skills/<version>/`.
   - Copies each skill to `~/.claude/skills/tizen-*/` and each agent to `~/.claude/agents/tizen-*.md`.
   - Merges three PreToolUse guard hooks into `~/.claude/settings.json`. If the file cannot be parsed, the script prints the JSON snippet for you to merge by hand.

3. Restart your Claude Code session so that the new skills are loaded.

## Cline

1. Run the setup script from the `tizen-sdk-skills` directory.

   Windows (PowerShell):

   ```
   .\cline\setup\setup.ps1
   ```

   Linux and macOS:

   ```
   bash cline/setup/setup.sh
   ```

2. The script installs the shared runners to `~/.cline/plugins/cache/tizen-platform/tizen-sdk-skills/<version>/`, the skills to `~/.cline/skills/tizen-*/`, a PreToolUse hook adapter under `Documents/Cline/Hooks`, and an always-on rules file under `Documents/Cline/Rules`.

3. Enable Hooks and Subagents once in the Cline settings, on Cline builds that support them. On Windows the hooks are inactive, and the rules file provides the same guard rules.

4. Restart Cline or reload the VS Code window.

On Windows, Cline runs commands in either a cmd.exe or a PowerShell terminal. Every skill contains a runner lookup for each shell, and the rules file tells the assistant to use the block that matches the terminal, because the cmd.exe form is a syntax error in PowerShell and the PowerShell form only works when its lines run directly in the terminal. If the assistant reports that it cannot find the runner, see [Troubleshooting Tizen Agent Skills](troubleshooting.md#the-runner-is-not-found-in-a-cline-terminal-on-windows).

> [!NOTE]
> Cline stops a tool after five identical calls in a row and does not wake the assistant when a background job finishes. SDK and package installs therefore run as a detached process. The assistant checks the status up to four times, then tells you that the install continues in the background and ends its turn. No completion notice arrives on its own. When you want to continue, ask "Tell me the install progress" or "설치 진행 상태를 알려줘".

## Codex CLI

1. Run the setup script from the `tizen-sdk-skills` directory.

   Windows (PowerShell):

   ```
   .\codex\setup\setup.ps1
   ```

   Linux and macOS:

   ```
   bash codex/setup/setup.sh
   ```

2. The script installs the cache under `~/.codex`, the skills to `~/.agents/skills/tizen-*/`, the agents as `~/.codex/agents/tizen-*.toml`, the guard hooks in `~/.codex/hooks.json`, and a marker-delimited guard section in `~/.codex/AGENTS.md`.

3. Restart Codex and run `/hooks` to trust the newly written hooks. If they still do not run, enable hooks in `~/.codex/config.toml`:

   ```
   [features]
   hooks = true
   ```

4. Check that `/skills` lists the `tizen-*` skills and `/agent` lists the `tizen-*` agents.

## Gemini CLI

1. Run the setup script from the `tizen-sdk-skills` directory.

   Windows (PowerShell):

   ```
   .\gemini\setup\setup.ps1
   ```

   Linux and macOS:

   ```
   bash gemini/setup/setup.sh
   ```

2. The script installs the cache under `~/.gemini`, the skills to `~/.agents/skills/tizen-*/`, the agents to `~/.gemini/agents/tizen-*.md`, a BeforeTool hook entry in `~/.gemini/settings.json`, and a guard section in `~/.gemini/GEMINI.md`.

   `~/.agents/skills` is the folder Codex CLI also uses, so both hosts share one copy of the skills. Gemini CLI reads it from version 0.28.0. When `gemini --version` reports an older version, the script installs the skills to `~/.gemini/skills/tizen-*/` instead. When the version cannot be read, for example because `gemini` is not on the `PATH` of the shell that runs the script, it installs to `~/.agents/skills` and warns. Before version 1.6.0 the skills went to `~/.gemini/skills`; the script removes those copies when it moves them.

3. Restart Gemini CLI. `/skills list` and `/agents` should show the Tizen entries.

## Visual Studio Code

The **Tizen AI Extension** installs and synchronizes Tizen Agent Skills for Claude Code, Cline, and Codex CLI from inside Visual Studio Code, without running any script.

1. Download `tizen-ai-extension-vX.Y.Z.vsix` from the [Releases](https://github.com/Samsung/tizen-agent-skills/releases) page.

2. Install it:

   ```
   code --install-extension tizen-ai-extension-vX.Y.Z.vsix
   ```

3. The extension installs the plugin automatically on activation. In the default `auto` mode it detects which hosts are present on your machine (`~/.claude`, `~/.cline`, `~/.codex`) and installs only for those. It also merges the Claude Code hooks into `settings.json` for you and backs up your original file once.

The extension adds these commands to the Command Palette for the installed skills. They also appear in the **Tizen AI** view in the Activity Bar:

| Command | Description |
|---------|-------------|
| **Tizen AI: Install / Re-sync Skills** | Re-runs the installation. Safe to run at any time. |
| **Tizen AI: Show Skill Install Status** | Validates the installed files against the bundled version. |
| **Tizen AI: Remove Installed Skills** | Removes only the files the extension installed. |
| **Tizen AI: Show Skill Install Log** | Opens the install and validation log. |

The extension also bundles the standalone `tizen-sdk` CLI and runs it with the Node.js that comes with Visual Studio Code, so you can work with the SDK without an AI assistant:

| Command | Description |
|---------|-------------|
| **Tizen AI: Install SDK** | Installs the Tizen SDK. |
| **Tizen AI: Install TV SDK** | Adds the Samsung TV SDK extension from the package repository, or offline from a local ZIP file. |
| **Tizen AI: Create Project** | Creates an app from an SDK template. You choose the project type, the platform version, and the template, and you can open the project when it is created. |
| **Tizen AI: List Templates** | Lists the project templates in the installed SDK. |
| **Tizen AI: Build Project** | Builds and packages a project, with every build option such as `--build-type`, `--arch`, and `--sign-profile`. |
| **Tizen AI: Install App** | Installs a package on a device or emulator, and optionally launches it. |
| **Tizen AI: List Devices** | Lists the devices and emulators that `sdb` reports. |
| **Tizen AI: Launch Emulator** | Starts an emulator. If the SDK has no emulator at all, it creates one first. |
| **Tizen AI: Run SDK Command...** | Runs any `tizen-sdk` command and offers each of its options. |

These commands run only in a trusted workspace. Each one shows a progress notification with a **Cancel** button and writes its log to the **Tizen AI: SDK** output channel. When an install leaves a step that needs administrator rights, the result offers **Open in Terminal**, or **Copy Admin Command** on Windows. For what each command asks and returns, see the [Command Palette guide](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/vscode/docs/command-palette-guide.md) ([Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/vscode/docs/command-palette-guide.ko.md)) on GitHub.

The **DALi Desktop** commands run the `dali-desktop` command of the same CLI, so you can build DALi3 and develop DALi C++ apps in a desktop window without an AI assistant:

| Command | Description |
|---------|-------------|
| **Tizen AI: DALi Desktop: Check Environment** | Reports the host tools, the workspace, and the DALi build, with the branch or tag and commit of each DALi repository. |
| **Tizen AI: DALi Desktop: Set Up** | Installs the host dependencies and builds the DALi3 libraries. |
| **Tizen AI: DALi Desktop: Create App** | Creates an app from the `basic` template, or from `counter` with a unit test, and offers to open it. |
| **Tizen AI: DALi Desktop: Run App** | Builds the app and starts it in a desktop window. |
| **Tizen AI: DALi Desktop: Run Tests** | Runs the app's CTest unit tests. |
| **Tizen AI: DALi Desktop: Run UI Tests** | Runs the app's `uitests/*.txt` scripts in the app window. |
| **Tizen AI: DALi Desktop: Package as RPM** | Builds the app as a Tizen RPM with GBS for the architecture you pick. |
| **Tizen AI: DALi Desktop: Debug App** | Writes the missing `.vscode/launch.json` and `tasks.json`, installs CodeLLDB when it is missing, and starts debugging. |

For the whole flow, see the [DALi desktop development guide](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-guide.en.md) ([Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-guide.md)) on GitHub.

And these settings:

| Setting | Default | Description |
|---------|---------|-------------|
| `tizenAiExtension.targets` | `auto` | Which hosts to install for: `auto`, `claude`, `cline`, `codex`, `both` (Claude Code and Cline), or `all`. |
| `tizenAiExtension.installHooks` | `true` | Whether to install the guard hooks and rules. |
| `tizenAiExtension.autoSyncOnUpdate` | `true` | Re-install automatically when the extension is updated. |

## Standalone tizen-sdk CLI

`tizen-sdk` runs every command of the plugin from a terminal, a shell script, or CI without any AI assistant. It executes the same runners the skills use and prints a single Standard JSON Envelope.

1. Build it from the `tizen-cli` directory of the clone:

   ```
   cd tizen-cli
   pnpm install && pnpm run build
   ```

   The build produces `dist/tizen-sdk.js` and the launcher `bin/tizen-sdk.js`.

2. Try it:

   ```
   node bin/tizen-sdk.js --doctor           # SDK path, cache, and runner status
   node bin/tizen-sdk.js --capabilities     # which commands are usable right now
   node bin/tizen-sdk.js --help             # list every command
   node bin/tizen-sdk.js check-node
   node bin/tizen-sdk.js build-project --project ~/tizen-apps/MyTizenWebApp
   ```

   `--help`, `--version`, and `<command> --help` also answer with a JSON envelope. The text is carried in `result.help_text`.

3. Optionally put `tizen-sdk` on your `PATH`:

   ```
   pnpm add -g .
   tizen-sdk --doctor
   ```

If you run the launcher before building, it prints a `PLUGIN_NOT_BUILT` envelope that contains the build command. Prebuilt bundles are also attached to each GitHub release as `tizen-sdk-vX.Y.Z.zip`.

To install a prebuilt bundle without cloning or building, run `setup-tizen-sdk`. It needs only Node.js 22 or higher:

Linux and macOS:

```
bash <(curl -fsSL https://raw.githubusercontent.com/Samsung/tizen-agent-skills/main/tizen-sdk-skills/common/setup/setup-tizen-sdk.sh)
```

Windows (cmd.exe or PowerShell):

```
curl -fsSL -o setup-tizen-sdk.ps1 https://raw.githubusercontent.com/Samsung/tizen-agent-skills/main/tizen-sdk-skills/common/setup/setup-tizen-sdk.ps1
powershell -ExecutionPolicy Bypass -File setup-tizen-sdk.ps1
```

The script downloads the bundle of the latest release, installs it into `~/.tizen-sdk-cli` with a `tizen-sdk` command, checks it with `--capabilities`, and deletes the download. Use `--release <tag>` (`-Release <tag>`) to pin a release, `--dir <path>` to install somewhere else, and `--tizen-cli` (`-TizenCli`) to also register the plugin with a `tizen-cli` host.

> [!NOTE]
> When you run the Node.js launcher, the installer commands (`sdk-install`, `platform-install`, `tv-sdk-install`, `update-package`, and the other package installers) return the installer command in `suggested_fix.command` instead of running it, so that you can start it in the background. Set the environment variable `TIZEN_SDK_INLINE_INSTALLER=1` to have them run the installer inline. The prebuilt bundle attached to a release always runs the installer inline.

## Verify the installation

- In your assistant, ask **"Check whether Node.js is installed"**. The `tizen-check-node` skill should answer with the detected version and path.
- Check that a runner is present in the plugin cache. The path is the same for every host, only the dot-directory differs:

  ```
  ls ~/.claude/plugins/cache/tizen-platform/tizen-sdk-skills/*/lib/cli/sdk-init-cli.js
  ```

- For the standalone CLI, run `tizen-sdk --doctor`.

## Update or remove

The setup is idempotent. To update, pull the latest repository and run the same setup script again. The cache is replaced with a clean mirror, personal skill folders are replaced per skill, and the guard section in `AGENTS.md` or `GEMINI.md` is replaced in place without touching the rest of the file. From version 1.13.0 of the plugin, the setup scripts also remove the older version folders under `~/<dot-dir>/plugins/cache/tizen-platform/tizen-sdk-skills/`, as the Tizen AI Extension does. Restart assistant sessions that were open during the update.

To remove a script-based installation, delete the following and then remove the plugin's hook entries from `settings.json` or `hooks.json` and its section from `AGENTS.md` or `GEMINI.md`:

```
rm -rf ~/<dot-dir>/plugins/cache/tizen-platform/tizen-sdk-skills
rm -rf <skills-dir>/tizen-*
rm -f  <agents-dir>/tizen-*.md <agents-dir>/tizen-*.toml
rm -rf ~/<dot-dir>/hooks/tizen-sdk-skills
```

Replace `<dot-dir>`, `<skills-dir>`, and `<agents-dir>` with the paths listed for your host above. If you installed through the Tizen AI Extension, uninstalling the extension removes everything it installed and leaves your own skills and agents untouched.

> [!NOTE]
> Codex CLI and Gemini CLI read the same `~/.agents/skills/tizen-*` folders, and neither installation tracks the other. When you remove only one of them, keep those folders; delete them once neither host is installed. Removing the Tizen AI Extension's Codex CLI installation also removes the skills Gemini CLI reads, so run the Gemini CLI setup script again afterwards. Do not install Codex CLI both through the extension and with `codex/setup`. If skills go missing or are out of date after you remove or update one host, run that host's setup script again.

## Related information
* Dependencies
  - Node.js 22 or higher
  - Tizen SDK 10.0 and higher (installed by the plugin if missing)
* [Tizen Agent Skills](index.md)
* [Tizen Agent Skills reference](skills-reference.md)
* [Installing the Tizen SDK](../../../baseline-sdk/setup/install-sdk.md)
