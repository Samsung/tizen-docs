# Tizen Agent Skills

Tizen Agent Skills (`tizen-agent-skills`) is Samsung's open-source collection of agent skills and plugins that bring the Tizen platform development environment to AI coding assistants. Instead of memorizing `tizen`, `sdb`, and `em-cli` commands, you describe what you want in plain English or Korean. The matching skill then installs the SDK, creates and builds your project, launches an emulator, installs the app, or sets up a remote debugging session.

The collection works with Claude Code, Cline, Codex CLI, Gemini CLI, and Visual Studio Code. The `tizen-sdk-skills` plugin also ships as a standalone `tizen-sdk` command-line tool that runs the same automation without any AI assistant, which makes it useful in shell scripts and CI pipelines.

Tizen Agent Skills is developed by Samsung and published under the Apache License 2.0 in the [tizen-agent-skills](https://github.com/Samsung/tizen-agent-skills) repository on GitHub. This section describes version 1.14.0, the eighteenth release of the collection as a whole. Each plugin in the repository is versioned independently and has its own README and changelog.

## Plugins in this collection

The `tizen-agent-skills` repository contains one directory per plugin. Each plugin covers one area of Tizen development and can be installed on its own.

| Plugin | What it does | Hosts |
|--------|--------------|-------|
| [`tizen-sdk-skills`](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.md) | Automates the Tizen SDK end to end: SDK install, project creation and build, emulator and device management, app installation, remote debugging (GDB / netcoredbg / CDP), certificates, dlog analysis, Playwright testing, and DALi app development in a desktop window. 36 skills, 30 agents, a standalone `tizen-sdk` CLI, and the Tizen AI Extension for VS Code. | Claude Code, Cline, Codex CLI, VS Code, standalone CLI |
| [`tizen-action-skills`](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-action-skills/README.md) | Builds Tizen Action Framework providers: picks a default Action category or authors custom `.action`/`.entity` schemas, generates `actionc`/TIDL stubs for C#, C++, JavaScript or Flutter-Tizen/Dart, registers provider metadata, and verifies with `action-tool`. 1 skill. | Claude Code |

The rest of this section focuses on the `tizen-sdk-skills` plugin, which covers the application development lifecycle. For the `tizen-action-skills` plugin, see its [README on GitHub](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-action-skills/README.md).

> [!NOTE]
> New to `tizen-sdk-skills`? Start with the plugin README, a one-page summary available in [English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.md) and [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.ko.md). It covers what the plugin does, the full development flow, setup per host, and common problems. The full documentation is in [README_FULL.md](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README_FULL.md).

> [!NOTE]
> You do not need to install the Tizen SDK before you start. The `tizen-sdk-install` skill downloads and installs it for you. See [Installing Tizen Agent Skills](install.md).

## What you can do with it

The `tizen-sdk-skills` plugin covers the whole application development lifecycle with 36 skills:

- **Set up the environment**: check Node.js and free disk space, install the Tizen SDK from the public CDN or from your own package repository, install platform, emulator, mobile, and TV SDK packages, add custom rootstraps, update packages, and set up the .NET workload.
- **Create and build projects**: scaffold Native, .NET, Web, RPK resource, TV, and Platform projects from the templates in your installed SDK, import an existing `.wgt` archive as a project, and build `.tpk`, `.wgt`, `.rpk`, or `.rpm` packages. On a Mac, Platform projects build with GBS in a container that the plugin sets up for you.
- **Develop DALi apps on the desktop**: build the DALi3 libraries on macOS, Ubuntu, or Windows, then create, build, run, and debug DALi C++ apps in a desktop window without an emulator, run their unit tests and UI tests, look up DALi3 APIs, and package an app as a Tizen RPM.
- **Manage emulators and devices**: create emulator images with the screen size you want, launch and stop them, find connected devices, connect a TV over the network instead of USB, take screenshots, and control a running emulator through the Emulator Control Panel, for example its battery level.
- **Install and run apps**: install a package on the emulator or device and launch it, push and pull files, and run everyday `sdb` actions such as port forwarding or rebooting.
- **Debug and analyze**: set up remote debugging with GDB for Native apps, netcoredbg for .NET apps, and Remote Web Inspector or Chrome DevTools Protocol (CDP) for Web apps. Collect device logs (dlog) and kernel logs and get an automatic crash and exception analysis. Report a symptom such as high CPU usage or a video that does not play, and the analyzer runs evidence probes, collects logs while you reproduce the problem, and reports the likely root cause. Profile a Native app on a device for memory errors and leaks with AddressSanitizer (ASan) or LeakSanitizer (LSan).
- **Test**: scaffold and run Playwright tests against a Tizen Web app over CDP, and create, build, and run Google Test (gtest) unit tests for a Native app.
- **Sign**: generate author certificates, choose distributor certificates, manage signing profiles, and issue Samsung certificates for TV targets.
- **Hand work over between assistants**: pick up a Tizen project where another assistant, such as Claude Code or Codex CLI, left off, from notes that record each build, install, and device action.
- **Ask how to do something**: ask how a task works, for example how to create a certificate, and get an answer drawn only from the published guides, with links to the documents it used.

For the full list, see [Tizen Agent Skills reference](skills-reference.md).

## Supported hosts

You can use Tizen Agent Skills from any of the following environments. The same skills, agents, and guard rules are installed in every host; only the installation location and the file format differ.

| Host | What is installed | Notes |
|------|-------------------|-------|
| Claude Code | Skills, agents, and PreToolUse guard hooks | Long-running installs run in the background, and you are notified when they finish. |
| Cline | Skills, guard hooks, and an always-on rules file | Long-running installs run as a detached process. The assistant checks the status a few times, then hands control back to you. Ask for the install progress to continue. Hooks are not active on Windows; the rules file covers that case. On Windows, each skill carries a separate runner lookup for the cmd.exe and PowerShell terminals. |
| Codex CLI | Skills, agents in TOML format, hooks, and a guard section in `AGENTS.md` | Hooks must be trusted once with the `/hooks` command after installation. |
| Gemini CLI | Skills, agents, a BeforeTool hook adapter, and a guard section in `GEMINI.md` | |
| Visual Studio Code | The Tizen AI Extension installs and synchronizes the plugin for Claude Code, Cline, and Codex CLI from inside the editor, and runs the bundled `tizen-sdk` CLI from the Command Palette | No scripts to run. Uninstalling the extension removes everything it installed. The SDK commands, such as Install SDK, Create Project, Build Project, and Launch Emulator, and the DALi Desktop commands work without an AI assistant. |
| Standalone `tizen-sdk` CLI | A single executable bundle of all 38 commands | No AI assistant needed. Prints machine-readable JSON, so it fits shell scripts and CI. |

Windows, Linux, and macOS are supported. The log analyzer binary used by `tizen-dlog-analyzer` ships for Linux, Windows, and macOS (Intel and Apple Silicon). The Tizen emulator can also run inside Windows Subsystem for Linux (WSL2) with some extra configuration, which is described in the project repository.

## How it works

Each skill is a small Markdown definition that tells the AI assistant when to use it and which command to run. The real work is done by Node.js command-line runners that are shared by every host.

1. You type a request such as "Build this project and install it on the emulator".
2. The assistant matches the request to a skill, for example `tizen-build-project` followed by `tizen-install-app`.
3. The skill runs the matching Node.js runner from the plugin cache in your home directory.
4. The runner locates your installed Tizen SDK, executes the underlying `tizen`, `sdb`, or `em-cli` commands, and handles OS-specific details for you.
5. The runner returns one Standard JSON Envelope on standard output. The assistant reads the envelope and reports the result, or applies the suggested fix if something failed.

### The Standard JSON Envelope

Every command returns exactly one JSON object with the same shape. Diagnostic text goes to standard error only, so the envelope is always safe to parse.

A successful response looks like this:

```
{
  "status": "success",
  "result": {
    "sdk_path": "/home/user/tizen-sdk",
    "config_file": "/home/user/.tizen.sdk.path.config"
  },
  "warnings": [],
  "errors": [],
  "command": "tizen-sdk sdk-init",
  "duration_ms": 150
}
```

A failed response carries a stable error code, a category, a human-readable message, and, when possible, a suggested fix that the assistant can run for you:

```
{
  "status": "failure",
  "errors": [
    {
      "error_code": "TIZEN_SDK_DEVICE_E001",
      "error_category": "device_not_found",
      "message": "No connected device or emulator found.",
      "suggested_fix": {
        "command": "tizen-sdk create-emulator --vm-name myEmul --size 1080 --launch",
        "auto_fixable": false
      }
    }
  ],
  "command": "tizen-sdk install-app",
  "duration_ms": 50
}
```

Secrets such as certificate passwords are redacted from the envelope before it is printed.

### Guard rules

The plugin installs a few guard hooks in your AI assistant that keep the generated work consistent with the Tizen SDK:

- Project files such as `tizen-manifest.xml` and `config.xml` are never written by hand. They are always generated from the templates in the installed SDK.
- The assistant does not call the `tizen` CLI or run `sdb` directly. It always goes through the skills, which know where the SDK is installed and return a structured result. This includes diagnostics: kernel logs and CPU or memory measurements are taken by the log analyzer, not by hand-typed `dmesg`, `top`, or `ps` commands over `sdb`.
- Any report of a problem, such as a crash, a freeze, or high CPU usage, is routed to `tizen-dlog-analyzer`, even when the request mentions the emulator or a device.
- Destructive actions, such as deleting a project, clearing device logs, uninstalling a package, or rebooting a device, ask for confirmation first.

## Talk to it in natural language

Once the plugin is installed, describe what you want in your AI coding assistant. English and Korean requests both work:

```
Install the Tizen SDK
Create a Tizen web app called HelloTizen
Build this project and install it on the emulator
Launch the emulator and show me the connected devices
Debug this native app with GDB
The app crashed. Analyze the dlog
The emulator CPU went to 300% and the video does not play. Investigate
타이젠 SDK 설치해줘
웹앱 만들어서 에뮬레이터에 설치해줘
```

Each request is routed to a skill such as `tizen-sdk-install`, `tizen-create-project`, `tizen-build-project`, `tizen-install-app`, `tizen-gdb-debug`, or `tizen-dlog-analyzer`. For step-by-step workflows, see [Using Tizen Agent Skills](usage-scenarios.md).

## Release history

This section documents what changed in each release of the `tizen-agent-skills` collection. Each plugin in the repository is versioned independently; for the full plugin changelogs, see [tizen-sdk-skills](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/CHANGELOG.md) and [tizen-action-skills](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-action-skills/CHANGELOG.md) on GitHub.

### v1.14.0 (2027-01-01)

The eighteenth unified release. It ships `tizen-sdk-skills` 1.17.0 and `tizen-action-skills` 1.0.0. `tizen-create-emulator` can now change an emulator's CPU count and choose its GL backend, and a TV emulator on an Apple Silicon Mac boots with its own CPU count. The DALi commits that DALi desktop setup downloads move to the commits the nightly test passed on 2026-12-31.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.16.0 to 1.17.0.
- Tizen AI Extension (vsix) 1.17.0 and the standalone CLI bundle `tizen-sdk-v1.17.0.zip` released alongside. The extension's own commands are unchanged.
- The skill count stays at 36, the agent count at 30, and the standalone CLI at 38 commands.

#### Added
- **Emulator CPU count.** Ask, for example, "Set my-vm to 2 CPUs". `tizen-create-emulator` sets the number of CPUs a powered-off emulator boots with (`modify --cpu-count N`), from 1 to the host's logical CPU count; emulators made from the SDK templates start with 4. The emulator manager has no option for it, so the plugin edits the emulator's `vm_config.xml` and `vm_launch.conf`. It changes nothing when the emulator is running, and the result reports the CPU count read back after the change. In the standalone CLI: `tizen-sdk emulator-manager --action modify --vm-name my-vm --cpu-count 2`.
- **Emulator GL backend.** `--virgl yes` selects virgl and `--virgl no` selects the older YaGL, when you create or modify an emulator. To turn GL acceleration off on a virgl emulator, pass `--hw-gl-acceleration no --virgl no` together. A TV emulator that boots through emulator-v2 on an Apple Silicon Mac always uses VirGL. An SDK whose emulator manager predates the option fails with `'-z' is not a valid option`, and the error tells you to update the SDK packages. See [troubleshooting](troubleshooting.md#creating-or-modifying-an-emulator-fails-because-the-emulator-manager-is-too-old).
- **Emulator CPU count and GL backend guide**: [English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/emulator/emulator-cpu-virgl-guide.en.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/emulator/emulator-cpu-virgl-guide.ko.md).

#### Changed
- **Options that apply to create and modify only.** Other emulator actions, such as launch, detail, and reset, now refuse `--virgl`, `--hw-gl-acceleration`, and `--hw-virtualization` instead of ignoring them. `--cpu-count` applies to modify only.
- **DALi pinned commits.** `setup` now downloads the commits the nightly test built and tested on 2026-12-31: `dali-core` `3d9a1e0`, `dali-adaptor` `e5b58e3`, and `dali-ui` `05b3d1e`.

#### Fixes
- **A TV emulator on an Apple Silicon Mac always had 2 CPUs.** The emulator-v2 launch settings did not copy the CPU count from the emulator, so it always booted with 2. It now boots with the emulator's own CPU count.

### v1.13.0 (2026-12-26)

The seventeenth unified release. It ships `tizen-sdk-skills` 1.16.0 and `tizen-action-skills` 1.0.0. The DALi commits that DALi desktop setup downloads are now tested every night, and the release moves them to commits that passed that test. DALi desktop `check` and `setup` tell you when your workspace is on other commits. The plugin no longer ships the native Basic UI template.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.15.0 to 1.16.0.
- Tizen AI Extension (vsix) 1.16.0 and the standalone CLI bundle `tizen-sdk-v1.16.0.zip` released alongside. The extension's own commands are unchanged.
- The skill count stays at 36, the agent count at 30, and the standalone CLI at 38 commands.

#### Added
- **Nightly test of the newest DALi.** Every day, the project's CI builds the newest `dali-core`, `dali-adaptor`, and `dali-ui` on Ubuntu 24.04 with `tizen-dali-desktop`, then creates, builds, unit-tests, and UI-tests the `counter` sample app and looks up a DALi API. Before each release, the pinned DALi commits are moved to the commits of the last passed run. A new guide describes the nightly test and how the pinned commits are updated: [English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-nightly-ci.en.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-nightly-ci.md).

#### Changed
- **DALi pinned commits.** `setup` now downloads the commits the nightly test built and tested on 2026-12-26: `dali-core` `6d47a75`, `dali-adaptor` `14ba894`, and `dali-ui` `da9a20a`.
- **DALi desktop `check` and `setup` report an outdated workspace.** `setup` never replaces a DALi folder that is already in `~/dali-workspace`, so a workspace made by an earlier plugin version stays on its old commits. `check` and `setup` now list each folder that is not at the pinned commit and warn you which folders to move before `setup --skip-deps`. Nothing is moved for you, and `setup --latest` gives no warning. See [troubleshooting](troubleshooting.md#dali-desktop-warns-that-the-workspace-is-not-at-the-pinned-commits).
- **DALi layers document.** The document shows the layers both as code dependencies and as the drawing flow at run time, describes each layer in more detail, and explains where the Tizen C API sits below `dali-adaptor` and how an app can use it together with the DALi API: [English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.en.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.md).

#### Removed
- **Native Basic UI template.** The plugin no longer ships it, and listing or creating projects no longer copies templates into the SDK. Use a native template that the SDK ships, such as `ServiceApp`. A Basic UI template that an earlier plugin version copied into the SDK is not deleted, but it is no longer listed or created; you can delete `platforms/tizen-X.Y/tizen/samples/Template/Native/BasicUI` from the SDK.

#### Fixes
- **An empty template list in a Codex sandbox.** When no templates are found and the sandbox does not allow writing under the SDK, the error now says so, and Codex re-runs the command with escalated permissions.

### v1.12.0 (2026-12-21)

The sixteenth unified release. It ships `tizen-sdk-skills` 1.15.0 and `tizen-action-skills` 1.0.0. DALi desktop UI tests can now save the app window at any point with a `capture` step, and DALi desktop setup installs its Ubuntu packages itself and works on Ubuntu 24.04. A new document explains how the DALi libraries are layered and where the Tizen API is used.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.14.0 to 1.15.0.
- Tizen AI Extension (vsix) 1.15.0 and the standalone CLI bundle `tizen-sdk-v1.15.0.zip` released alongside. The extension's own commands are unchanged.
- The skill count stays at 36, the agent count at 30, and the standalone CLI at 38 commands.

#### Added
- **Screen captures in DALi desktop UI tests.** A `capture <filename>` step in a `uitests/*.txt` script saves the app window at that point, whether the test passes or fails, as `build-uitest/<filename>` (`.png` is added when missing). `uitest` returns the path of every saved PNG, so the assistant can open the pictures and show you the screen. The name may contain only letters, digits, `.`, `_`, and `-`. An app created before this version keeps its old test hook: `uitest` then stops and says to delete `src/dali-uitest.h` so that a current one is written, and the assistant asks you before deleting it. See [DALi desktop development](skills-reference.md#dali-desktop-development).
- **DALi layers and the Tizen API.** A new document explains how `dali-core`, `dali-adaptor`, and `dali-ui` are layered, where the Tizen API is used, and when a DALi app needs it: [English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.en.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.md).

#### Changed
- **DALi desktop setup installs the Ubuntu packages.** When `setup` runs as root or with passwordless sudo, it runs `apt-get update` and `apt-get install` itself, as it already does with Homebrew on macOS. It never removes an installed package, waits up to 5 minutes for another apt to finish, and keeps configuration files you edited. Otherwise it still returns the `sudo apt-get install` command for you to run. `git` and `cmake` no longer have to be installed before `setup` on Ubuntu.

#### Fixes
- **DALi desktop setup works on Ubuntu 24.04.** The package list asked for `libcurl4-gnutls-dev`, which conflicts with the `libcurl4-openssl-dev` that `libefl-all-dev` needs, so apt refused the install. It now asks for `libcurl4-openssl-dev` and `libfreetype-dev`, and adds `lldb` for debugging. When `libcurl4-gnutls-dev` is already installed, `setup` asks you to remove it first. See [troubleshooting](troubleshooting.md#dali-desktop-setup-fails-with-libcurl4-openssl-dev-is-not-installable).

### v1.11.0 (2026-12-20)

The fifteenth unified release. It ships `tizen-sdk-skills` 1.14.0 and `tizen-action-skills` 1.0.0. It adds two skills. `tizen-dali-desktop` builds the DALi3 libraries on your own machine and lets you create, test, run, debug, and package DALi C++ apps in a desktop window. `tizen-gbs-env` sets up GBS in a container so that Platform projects build to RPMs on a Mac. The Tizen AI Extension adds DALi Desktop commands to the Command Palette, and a build that hits its time limit no longer leaves compilers running.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.13.0 to 1.14.0.
- Tizen AI Extension (vsix) 1.14.0 and the standalone CLI bundle `tizen-sdk-v1.14.0.zip` released alongside.
- The skill count is now 36 and the agent count 30. The standalone CLI has 38 commands; the new one is `dali-desktop`. `tizen-gbs-env` has no command of its own.
- The plugin README is now a one-page summary, formerly the quick guide, and the full documentation moved to `README_FULL.md`. The `quick-guide.md` files no longer exist.

#### Added
- **DALi desktop development (`tizen-dali-desktop`).** Builds the DALi3 libraries (`dali-core`, `dali-adaptor`, and `dali-ui`) on macOS, Ubuntu, or Windows and creates, builds, and runs DALi C++ apps in a desktop window, with no emulator, package, or signing. It also runs an app's unit tests (CTest) and its UI tests, which click views by automation ID and check their text in the real window. It debugs an app under lldb to a breakpoint or a crash, and it looks up DALi3 classes and members in the installed headers. Apps are created in `~/dali-apps` by default, and the window opens at 1280×720. See [DALi desktop development](skills-reference.md#dali-desktop-development).
- **Tizen RPMs from DALi desktop apps.** The `package` action writes an RPM spec for the app and builds a Tizen RPM with GBS, on Linux or on a Mac through `tizen-gbs-env`. The build fails if the binary still carries the UI test hook.
- **GBS on macOS (`tizen-gbs-env`).** Sets up Colima, the Docker CLI, a `tizen-gbs` virtual machine, and an x86_64 Ubuntu 24.04 image with `gbs`. On a Mac without `gbs`, `tizen-build-project` then builds Platform projects in that container and copies the RPMs back to the Mac. A build that starts the stopped virtual machine stops it again when it ends.
- **DALi Desktop commands in Visual Studio Code.** **Check Environment**, **Set Up**, **Create App**, **Run App**, **Run Tests**, **Run UI Tests**, **Package as RPM**, and **Debug App**. **Debug App** writes the app's `.vscode/launch.json` and `tasks.json`, installs CodeLLDB when it is missing, and starts debugging. See [Visual Studio Code](install.md#visual-studio-code).

#### Changed
- **A DALi app request without a target is asked about first.** When you ask for a DALi app without saying where it runs, the assistant asks whether you want a desktop window (`tizen-dali-desktop`) or an emulator or device (a Platform project built with GBS).

#### Fixes
- **A timed-out build no longer leaves compilers running.** On Linux and macOS, a build that reaches its time limit now stops the build script and every process under it, and the error says that the build timed out and after how long.
- **Emulator screenshots are no longer black when the emulator draws with GL.** `tizen-screenshot` falls back to capturing the emulator window from the host on Linux and macOS. On macOS this needs the Screen Recording permission. See [troubleshooting](troubleshooting.md#an-emulator-screenshot-is-black).
- **Tizen 11.0 DALi apps are pointed at GBS.** A Native build that cannot find `dali_application.h`, or cannot resolve `Dali::Application::New`, now explains that the app must be built as a Platform project with GBS. The `dali-demo` Platform template no longer starts with a black window on Tizen 11.0. See [troubleshooting](troubleshooting.md#a-dali-app-for-tizen-110-does-not-build-as-a-native-app).
- **`DISPLAY is not set` names the X server to use.** When an emulator launch on Linux fails because a background service has no `DISPLAY`, the result names the X server that is listening, and the suggested fix relaunches with it. See [troubleshooting](troubleshooting.md#the-emulator-does-not-start-with-display-is-not-set).
- **A nearly silent playback is diagnosed.** `tizen-dlog-analyzer` reports when the output volume is at 9 % or less, so a playback that works but is barely audible is no longer missed.

### v1.10.0 (2026-12-14)

The fourteenth unified release. It ships `tizen-sdk-skills` 1.13.0 and `tizen-action-skills` 1.0.0. The Tizen AI Extension now runs the `tizen-sdk` CLI from the Visual Studio Code Command Palette. Launching an emulator creates one when the SDK has none, and a failed emulator launch on Windows reports the cause. The SDK installer runs the setup scripts that come with the SDK packages and, on Ubuntu, installs the host packages the SDK needs.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.12.0 to 1.13.0.
- Tizen AI Extension (vsix) 1.13.0 and the standalone CLI bundle `tizen-sdk-v1.13.0.zip` released alongside.
- The counts are unchanged: 34 skills, 28 agents, and 37 standalone CLI commands.

#### Added
- **`tizen-sdk` commands in the Visual Studio Code Command Palette.** **Tizen AI: Run SDK Command...** runs any `tizen-sdk` command. **Install SDK**, **Install TV SDK**, **Create Project**, **List Templates**, **Build Project**, **Install App**, **List Devices**, and **Launch Emulator** run the common ones directly. Every option of a command is offered, a progress notification lets you cancel, and the output goes to the **Tizen AI: SDK** output channel. The commands run only in a trusted workspace. See [Visual Studio Code](install.md#visual-studio-code) and the [Command Palette guide](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/vscode/docs/command-palette-guide.md) on GitHub.
- **Administrator steps open in a terminal.** When an install leaves a step that needs administrator rights, the Command Palette result offers **Open in Terminal**, which types the command into a new terminal without running it. On Windows it offers **Copy Admin Command** instead, for an elevated PowerShell.
- **Launch Emulator creates an emulator when there is none.** Launching without a name on an SDK that has no emulator at all creates `tizen-vm` (`tv-vm` for the TV profile) with a 1080 screen on the newest installed platform, and boots it. This also applies to **Tizen AI: Launch Emulator**. A missing profile among existing emulators and an emulator name that does not exist are still errors.
- **The SDK installer runs the packages' setup scripts.** The SDK installer and `tizen-update-package` now run the install scripts that SDK packages carry, when a script changes only the SDK folder or your shell profile. Scripts that need administrator rights, such as the emulator networking, KVM, or HAXM setup, are not run; the result gives the command for you to run. See [troubleshooting](troubleshooting.md#an-sdk-install-asks-you-to-run-an-administrator-command).
- **Ubuntu host packages.** On Ubuntu, the SDK installer installs the host packages that the SDK lists, for example `libsdl1.2debian` and `bridge-utils` for the emulator, when it runs as root or with passwordless `sudo`. Otherwise it prints the `sudo apt-get install` command and still finishes the install.

#### Changed
- **The extension's install commands name what they manage.** **Install / Re-sync**, **Show Install Status**, **Remove Installed Files**, and **Show Log** are renamed **Install / Re-sync Skills**, **Show Skill Install Status**, **Remove Installed Skills**, and **Show Skill Install Log**.

#### Fixes
- **A failed emulator launch on Windows says why.** The result used to stop at `Error: Failed to start this VM.` It now names the cause and the fix: a missing skin, a missing `emulator-v2` program, or an emulator created from another SDK installation. See [troubleshooting](troubleshooting.md#an-emulator-does-not-start-on-windows).
- **Script installs keep one plugin cache version.** The setup scripts now remove the older version folders under `~/<dot-dir>/plugins/cache/tizen-platform/tizen-sdk-skills/` after copying the new version, as the Tizen AI Extension already did. Restart assistant sessions that were open during the update.
- **Only one Visual Studio Code window installs at a time.** After an extension update, every open window used to start the automatic sync at once, which could leave some skills and agents missing. A window that finds another install running now skips its sync.
- **Package-list downloads stop waiting for a server that does not answer.** The platform, emulator, mobile, TV SDK, and package update installers give up on a connection after 180 seconds. A slow download that keeps receiving data is not cut off.
- **The `tizen-sanitizer` symbolizer warning points at a package that exists.** When `llvm-symbolizer` is missing, the warning now points at the SDK's `tools/user-demand/symbolizer_<version>_<arch>.tar.gz` instead of a package that the SDK does not ship.

### v1.9.0 (2026-12-07)

The thirteenth unified release. It ships `tizen-sdk-skills` 1.12.0 and `tizen-action-skills` 1.0.0. It adds the `tizen-sanitizer` skill, which profiles a Native app on a device for memory errors and leaks with AddressSanitizer (ASan) or LeakSanitizer (LSan). `--arch` now builds Native `.tpk` packages for the requested CPU, a Native build on an Apple Silicon Mac stops early with a clear message when the SDK toolchain cannot start, and listing the app templates is faster.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.11.0 to 1.12.0.
- Tizen AI Extension (vsix) 1.12.0 and the standalone CLI bundle `tizen-sdk-v1.12.0.zip` released alongside.
- The skill count is now 34 and the agent count 28. The standalone CLI still has 37 commands; `tizen-sanitizer` has no command of its own.

#### Added
- **`tizen-sanitizer` skill and agent: ASan and LSan for Native apps.** Ask "Check my native app for memory leaks with LSan" or "Run ASan on this app". The skill checks that the project is a Native Debug build that uses a supported compiler: GCC for platform 10.0 and later, LLVM for 9.0 and earlier. It adds the sanitizer flags to `tizen_native_project.yaml` for one instrumented build, installs and launches the app on the device, and removes the flags again. While you use the app, the errors are logged on the device. When you say you are done, the skill pulls the report into the project as `reportASAN.txt`, uninstalls the instrumented package, and returns the errors with their stack frames and the `file:line:column` locations in your code. If a run is interrupted, the next run restores the project file first. You can also analyze an existing `reportASAN.txt` again without a device. Real devices only; emulators are not supported.
- **Apple Silicon toolchain check.** On an Apple Silicon Mac, the Intel GCC toolchains in the Tizen SDK look for libraries at Intel Homebrew paths that do not exist, so every compile used to fail with `internal compiler error: Abort trap: 6`. A Native build now compiles a small test file first and stops with `toolchain_host_libs_missing` (`TIZEN_SDK_BUILD_E003`). The message gives the command that confirms the cause and the ways to fix the SDK host. See [troubleshooting](troubleshooting.md#a-native-build-stops-on-an-apple-silicon-mac-with-a-toolchain-error).
- **Reviewing gtest results.** The `tizen-gtest` skill explains how to read the test output: which test passed or failed, the `file:line` of each failure, and how to rerun only the failed tests with `--gtest_filter`.

#### Fixes
- **`--arch` builds Native `.tpk` packages for that CPU.** It used to apply only to Platform (GBS) builds, so `--arch armv7l` on a Native project still produced an x86_64 package. The build now writes the architecture into `tizen_native_project.yaml` (`armv7l` becomes `arm`, `i586` becomes `x86`) before it builds. The value stays in the file for later builds, and the result warns about it; build with `--arch x86_64` to return to the emulator. If the build fails, for example `i586` on Tizen 10.0, which has no x86 rootstrap, the previous value is restored. Without `--arch`, a Native build uses the architecture already in the file.
- **Listing app templates is faster.** `list-templates` reads the SDK's template list once instead of up to seven times. On a Windows PC the listing went from about 51 seconds to 21 seconds.

### v1.8.0 (2026-11-27)

The twelfth unified release. It ships `tizen-sdk-skills` 1.11.0 and `tizen-action-skills` 1.0.0. It adds three skills: `tizen-ecp` controls a running emulator through the Emulator Control Panel, `tizen-gtest` runs Google Test unit tests for Native apps, and `tizen-guide` answers how-to questions from the published guides. Emulator creation can now make the SDK's own default emulator, and `TIZEN_SDK_PATH` now follows the configured SDK path.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.10.0 to 1.11.0.
- Tizen AI Extension (vsix) 1.11.0 and the standalone CLI bundle `tizen-sdk-v1.11.0.zip` released alongside.
- The skill count is now 33 and the agent count 27. The standalone CLI has 37 commands; the new one is `ecp`.

#### Added
- **`tizen-ecp` skill and agent: Emulator Control Panel.** Runs one Emulator Control Panel (`ecp-cli`) request against a running emulator. Ask which devices a platform version supports ("What devices are available for version 9.0, profile tv?"), list the available commands, or control a device such as the battery: `battery level <n>`, `battery charger on|off`, and `battery status`. At least one emulator must be running; otherwise the skill points you to `tizen-launch-emulator`. The standalone CLI gains the `tizen-sdk ecp` command.
- **`tizen-gtest` skill and agent: Google Test for Native apps.** Creates a gtest project from the SDK's `gtest` template, builds it with the `Test` build type, installs it on the emulator or device, runs it, and captures the gtest output. A test app that exits right after it starts is expected and is not reported as a crash. It uses the existing runners, so no new CLI command is added.
- **`tizen-guide` skill: how-to answers from the published guides.** Ask how to do something, for example "How do I create a certificate?" or "Where is the TV emulator guide?", and the skill answers only from the user guides that the repository's `llms.txt` indexes, cites each document it used, and says so when the guides do not cover the question. It reads the guides from GitHub, so it works in any workspace. Requests to actually run something still go to the matching skill.
- **`--default` emulator creation.** `create --default --platform <image>` creates the SDK's own default emulator under its canonical name, for example `T-10.0-x86_64` for `tizen-10.0-x86_64`, which the native Emulator Manager and the Tizen VS Code extension also use. `tizen-download-emulator-package` and `tizen-tv-sdk-install` now create the installed platform's default emulator when it is missing.

#### Fixes
- **`TIZEN_SDK_PATH` follows the configured SDK path.** The runners read the SDK location only from `~/.tizen.sdk.path.config`, so a `TIZEN_SDK_PATH` left behind by an earlier install pointed shells, and an `sdb` typed by hand, at a different SDK. `sdk-init` and the SDK installers now update `TIZEN_SDK_PATH` to the configured path. On Windows they update the user environment variable and replace the previous SDK's `bin` and `tools` entries in the user `Path`, keeping `%VAR%` entries and non-ASCII folder names intact. On Linux and macOS they update an existing `export TIZEN_SDK_PATH=` line in the shell profile. Open a new terminal afterward; a shell that is already open keeps the old value.
- **`tizen-ecp` battery commands use the grammar that `ecp-cli` accepts.** "Set the battery level to 50" now runs `battery level 50` instead of failing with "Not supported commands.", and `help battery` prints the battery commands.
- `tizen-sdk --doctor` no longer prints a Node.js `DEP0190` deprecation warning.

### v1.7.0 (2026-11-20)

The eleventh unified release. It ships `tizen-sdk-skills` 1.10.0 and `tizen-action-skills` 1.0.0. It adds the `tizen-handoff` skill, so Claude Code, Codex CLI, and Cline can continue each other's Tizen work, lists every connected device, installs the plugin and the standalone CLI without cloning the repository, and ships a native log analyzer for Apple Silicon Macs.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.9.0 to 1.10.0.
- Tizen AI Extension (vsix) 1.10.0 and the standalone CLI bundle `tizen-sdk-v1.10.0.zip` released alongside.
- The skill count is now 30. The standalone CLI has 36 commands; earlier documentation said 35.

#### Added
- **`tizen-handoff` skill and automatic handoff notes.** Each Tizen project gets a folder of plain Markdown notes in `~/.tizen-sdk-skills/handoff/<project>-<id>/`, outside the project, so the notes are never packaged into a `.wgt` and never appear in git. The runners append every build, install, emulator and device action, file transfer, screenshot, log collection, debugging session, and SDK, platform, package, or certificate change on their own; read-only calls such as list and check are skipped. The assistant writes the task and its progress to `STATE.md` and its choices to `DECISIONS.md`. When the previous entry came from a different assistant, the envelope carries a warning that starts with `Handoff notes:` and names the folder to read first. Certificate commands record only the action and its status, and a failure to write a note never changes the envelope or the exit code. Set `TIZEN_HANDOFF=0` to turn recording off, `TIZEN_HANDOFF=existing` to record only for projects that already have notes, or `TIZEN_HANDOFF_HOME` to move the notes folder.
- **`device-manager --action list` shows every connected device.** It lists each device that `sdb devices` reports with its serial, state (`device`, `offline`, `locked`, `unauthorized`, or another sdb state such as `no permissions`), and type (`emulator`, `usb`, or `remote`), together with `device_count` and `online_count`. No devices is a success with a warning, not `device_not_found`. The default action still returns a single device.
- **Install without cloning.** `common/setup/setup-remote.sh` (`.ps1`, `.bat`) downloads the source from GitHub, runs the regular setup, and deletes the download when the setup succeeds. `common/setup/setup-tizen-sdk.sh` (`.ps1`, `.bat`) installs the standalone `tizen-sdk` CLI from the `tizen-sdk-v<version>.zip` asset of a release. See [Installing Tizen Agent Skills](install.md#install-without-cloning).
- **`--path <dir>` on `sdk-install`.** The pre-check examines `<dir>` instead of the configured SDK path, the installer installs there, and the re-run hint in the envelope repeats the option. It also works together with `--repo-url`.
- **`--full` on `tizen-dlog-analyzer`.** The analyzer caps its text output to protect the assistant's context window. `--full` turns the cap off for `error-analyze`, `app-log`, `search`, `investigate`, and `kernel analyze`, including their `--file` modes. The assistant uses it only when you ask for the complete output.

#### Changed
- **The SDK install pre-check measures free space on the install drive**, not on the home drive, so an SDK path on another drive is checked against the right disk.
- **The bundled log analyzer is updated to 0.3.0 and runs natively on Apple Silicon.** The macOS binary is picked by CPU architecture. When the native build is missing, the Intel build runs under Rosetta and every result carries a warning that names the fallback.

#### Fixes
- Every device command reads `sdb devices` with the same rules as `device-manager list`. A message such as `target device not found` is no longer taken for a device named `target`, and devices in states such as `no permissions` are no longer dropped. An sdb `error:` line is reported as `io_error` instead of "no device", a serial that is not shell-safe is never picked, and the Samsung DUID lookup returns the device name instead of its state.

### v1.6.0 (2026-11-16)

The tenth unified release. It ships `tizen-sdk-skills` 1.9.0 and `tizen-action-skills` 1.0.0. No new skills were added; the release adds a script that installs the plugin for every host in one run, makes Gemini CLI share its skills folder with Codex CLI, and fixes skill and agent loading in Gemini CLI and Cline.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.8.0 to 1.9.0.
- Tizen AI Extension (vsix) 1.9.0 and the standalone CLI bundle `tizen-sdk-v1.9.0.zip` released alongside.

#### Added
- **`setup-all` installs the plugin for every host in one run.** `common/setup/setup-all.sh` (`.ps1`, `.bat`) runs the setup for Claude Code, Cline, Codex CLI, and Gemini CLI in turn with the same options (`--repo`, `--skip-validation`, `--no-restart`). A failed host does not stop the others; the summary names the failed hosts, and the exit code is `1` if any failed.

#### Changed
- **Gemini CLI skills are installed to `~/.agents/skills`.** Gemini CLI reads skills from both `~/.gemini/skills` and `~/.agents/skills`, and the Codex CLI setup already installs to `~/.agents/skills`, so with both hosts installed every skill was found twice and Gemini CLI printed `Skill conflict detected` for each one. The Gemini setup now installs to `~/.agents/skills` as well and removes the plugin's skill folders from `~/.gemini/skills`, leaving other folders there untouched. Gemini CLI older than 0.28.0 does not read `~/.agents/skills`, so for those versions the setup keeps installing to `~/.gemini/skills`. When the setup cannot read the Gemini CLI version, it installs to `~/.agents/skills`, keeps the old copies, and warns. Codex CLI and Gemini CLI now share one copy of the skills; see [Installing Tizen Agent Skills](install.md#update-or-remove) before removing one of them.
- **Agent conversion stops on an invalid name or description.** Converting the agents for Gemini CLI or Codex CLI now fails with an error that names the file when `name` or `description` is missing or empty, or is a double-quoted value with an escape that YAML rejects, such as `"C:\Tizen"`.

#### Fixes
- Gemini CLI loads every converted agent again. A description that contained `": "` was read as a YAML mapping, so the agent failed to load. `name` and `description` are now written as YAML single-quoted strings.
- Cline lists the `tizen-device-manager` skill again. The same `": "` made its frontmatter invalid YAML, and Cline dropped the skill without an error. A new test checks that every skill and agent frontmatter is strict YAML.
- Gemini CLI no longer blocks the runner lookup in a skill as "Command injection detected". Gemini CLI refuses shell commands that contain `$(...)`, a backtick, or `<(...)`, and every Bash lookup used `$(...)`. The lookup is now built from shell builtins and keeps the same order: this host's own cache first, then `~/.claude`, `~/.cline`, `~/.codex`, and `~/.gemini`.

### v1.5.0 (2026-11-14)

The ninth unified release. It ships `tizen-sdk-skills` 1.8.0 and `tizen-action-skills` 1.0.0. No new skills were added; the release boots TV emulators on Apple Silicon Macs, lets remote device scans probe only your own devices, reports installer hand-offs and missing GBS with dedicated statuses, and fixes GBS builds, TV SDK ZIP installs, and installer scripts on macOS.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.7.0 to 1.8.0.
- Tizen AI Extension (vsix) 1.8.0 and the standalone CLI bundle `tizen-sdk-v1.8.0.zip` released alongside.

#### Added
- **TV emulator launch on Apple Silicon Macs.** `em-cli` cannot boot a TV (`tv-samsung`) VM on an ARM Mac, because image version 3.0 and later requires HAXM, which is Intel-only. `launch` and `create --launch` for a TV VM on macOS arm64 now start the platform's emulator-v2 (QEMU 9.x with VirGL) instead: the runner rebases the disk on the v2 base image, writes the launch configuration with the VM's own resolution, skin, and RAM, restores the execute bit on the v2 binaries, and waits for `sdb` as usual. The envelope reports `launch_method: "emulator-v2"`. Recreating an existing VM's disk and clearing the macOS quarantine need your consent; without it the runner changes nothing and returns `user_input_required` with the command to re-run with `--rebase-disk` or `--clear-quarantine`. Set `TIZEN_TV_V2_LAUNCH=off` to keep using `em-cli`. Verified for Tizen 10.0 on an M2 MacBook Pro.
- **`remote-device scan --connected-only` and `--saved-only`.** A plain `scan` sweeps every address of each local /24 subnet and reports every developer-mode Tizen device on it, including other people's. `--connected-only` probes only the remote devices that `sdb devices` lists, and `--saved-only` only the bookmarked list; together they probe both. No other address is touched. `tizen-cli` gains the same two flags.

#### Changed
- **Pre-check installer hand-offs report `status: "needs_action"`.** When a pre-check passes and only the installer still has to run (SDK, TV SDK, custom repository, emulator, platform, mobile platform, and rootstrap), the envelope now reports `needs_action` with the new `install_required` category (`TIZEN_SDK_PRECHECK_E001`) instead of `failure` with `execution_error`. The `errors[]` and `suggested_fix` shape and the exit code `1` are unchanged.
- **A Platform build without GBS reports `gbs_not_found`** (`TIZEN_SDK_BUILD_E002`) instead of a generic `build_failed`. `suggested_fix.command` adds the Tizen tools apt repository and installs `gbs`.
- **A failed or short-lived app launch points to `tizen-dlog-analyzer`.** When `install-app --run` cannot launch the app, or the app exits right after starting (`app_running: false`), the envelope warnings name `tizen-dlog-analyzer` and its startup flow, and the assistant offers the log analysis without being asked. A failed `sdb-helper` launch adds the same hint.
- **`list-templates` no longer lists the native `BasicUI` template**, so the assistant no longer offers it. It can still be created by name, for example `create-project --type native --template BasicUI`.

#### Fixes
- A GBS build with a custom `buildroot` no longer fails with "Package file not found". The RPM lookup now searches the local repository that `gbs build` prints, then the build root resolved the way GBS resolves it, and only then `~/GBS-ROOT`. Source RPMs are not reported as build artifacts.
- Platform projects whose `CMakeLists.txt` is up to three levels below the root, such as `build/tizen/CMakeLists.txt`, are detected instead of being rejected as "Not a valid Tizen project".
- TV emulator creation on Apple Silicon Macs no longer fails with `TIZEN_SDK_EMULATOR_E003` (HAXM) when an Intel Homebrew bash runs under Rosetta.
- `tizen-tv-sdk-install-from-zip` detects the TV version from current bundle names such as `TV-SAMSUNG-Public_10.0.0_macos-64.zip` again.
- TV emulator binaries keep their execute bit after a ZIP install on Linux and macOS, so the TV emulator no longer fails to start with `Permission denied`.
- Installer scripts no longer stop with `declare: -A: invalid option` on the bash 3.2 that ships with macOS. They re-run themselves with a bash 4 or later found on `PATH` or at a Homebrew path, or stop before installing anything and say to run `brew install bash`.
- Platform install records with a UTF-8 BOM are read correctly on macOS.
- `sdb-helper` hands Korean device-list requests and `sdb devices` to `tizen-device-manager` instead of failing with `Could not match request`, and classifies a multi-line request the same way as its single-line form.

### v1.4.0 (2026-11-03)

The eighth unified release. It ships `tizen-sdk-skills` 1.7.0 and `tizen-action-skills` 1.0.0. No new skills were added; the release raises the Node.js requirement to 22, reports the platforms the user actually installed, lets TV SDK ZIPs of different versions install side by side, and fixes platform reporting and the certificate password store.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.6.1 to 1.7.0.
- Tizen AI Extension (vsix) 1.7.0 and the standalone CLI bundle `tizen-sdk-v1.7.0.zip` released alongside.

#### Changed
- **Node.js 22 or later is now required**, because Node.js 20 reached end-of-life on 2026-04-30. `check-node`, the `sdk-install` preflight, and `tizen-sdk doctor` share one check: Node.js 22 or later passes, Node.js 18 to 21 still runs with an upgrade warning, and a version below 18 fails with `node_version_unsupported` (`TIZEN_SDK_ENV_E003`).
- The Node.js install hint suggests a command only when it knows how the running Node.js was installed (nvm, nvm-windows, fnm, volta, the Windows installer, or Homebrew). Other installs, including a Linux system Node.js, get a link to the nodejs.org download page instead.
- `sdk-install`, `sdk-install-custom-repo`, and `platform-install --list` report the platforms the user installed, read from `<sdk>/.platform-installed`, instead of every `platforms/tizen-X.Y` folder. Entries are named `Tizen SDK X.Y` and list their profiles, so the TV extension's bundled `tv` folders for older versions are no longer reported as installed versions.
- TV SDK ZIPs of different versions install side by side without `--force`. The new `--tv-version <X.Y>` option (`-TvVersion` in PowerShell) names the TV version the ZIP is for.
- In Ask or Plan mode, Cline now asks the user to switch to Act mode instead of handing over the runner commands to run by hand.

#### Fixes
- `sdk-install --tizen-version 9.0` and `platform-install --platform-version 9.0` no longer answer "already installed" when the folder holds only the TV extension's `tv` and `tv-samsung` folders.
- `sdk-install` reports one `Tizen Platform X.Y` entry per version, with its status and profiles, instead of a single `Tizen Platforms (N)` entry with only the newest version.
- A platform or profile directory that is a symbolic link or Windows junction now counts as installed, and the bash installers find a mixed-case `Tizen-X.Y` directory on case-sensitive file systems.
- After the background install, the agent re-runs the `sdk-install` pre-check with the same version, so a missing platform version is reported with the `platform-install` fix.
- Samsung certificate password store: a warning from `security` on macOS no longer fails a successful store, an empty password fails on every platform, leading and trailing spaces are kept, non-ASCII characters from `secret-tool` on Linux stay intact, passwords read on Windows no longer end in `\r`, and a password containing a NUL character is refused without echoing it.

### v1.3.1 (2026-10-26)

The seventh unified release, a patch release. It ships `tizen-sdk-skills` 1.6.1 and `tizen-action-skills` 1.0.0. No new skills were added; the release makes the new-release notice work behind HTTPS-re-signing proxies and on slow machines, records why an update check failed, updates the bundled DLog Analyzer, and adds a one-page quick guide.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.6.0 to 1.6.1.
- Tizen AI Extension (vsix) 1.6.1 and the standalone CLI bundle `tizen-sdk-v1.6.1.zip` released alongside.

#### Added
- A one-page quick guide ([English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.ko.md); the plugin README since version 1.14.0) summarizes what the plugin does, the development flow with all 36 commands, setup per host, common problems, and key locations, so a new user does not have to read the full README first.

#### Changed
- The bundled DLog Analyzer binaries for Linux, Windows, and macOS are updated to 0.2.9a0. The update validates `exception-detect --category` values in every mode, and the `tls-trust` probe now finds Tizen trust stores, including hash-named certificates and bundle files.
- The update-check cache (`~/.tizen.agent.update.json`) also stores `checkedAtText` and `notifiedAtText`, the check and notice times in local time, for a person reading the file.
- A failed update check now records an `error` code in the cache (for example, `UNABLE_TO_VERIFY_LEAF_SIGNATURE`, `TIMEOUT`, `HTTP_404`, or `PROXY_NEEDS_NODE_22_21`), which is cleared on the next success. A new README troubleshooting entry, _No update notice_, explains each code.

#### Fixes
- Behind a corporate proxy that re-signs HTTPS with a root certificate trusted by the OS but not by Node.js, the catalog fetch failed and no notice was shown. The proxy re-run now trusts the OS certificate store for that request only (`--use-system-ca`), without changing the user's environment. Without a proxy, `NODE_USE_SYSTEM_CA=1` or `NODE_EXTRA_CA_CERTS` remains the fix.
- The proxy re-run was capped at 4 s, which was too short for a second `node` process to start on Windows machines with on-access virus scanning. The cap is now 13 s.
- The `SessionStart` hook for the update check was registered with a 5 s timeout, so on slow machines it was killed before it wrote the cache and no notice could be shown. The timeout is now 20 s on every host; the hook still exits as soon as it finishes. Run the setup script again to update the registered entry.

#### Internal
- The repository's pull request review skill gained Codex and Cline entrypoints that point to the single canonical procedure, and every review comment now ends with a line naming the model that wrote it.

### v1.3.0 (2026-10-25)

The sixth unified release. It ships `tizen-sdk-skills` 1.6.0 and `tizen-action-skills` 1.0.0. No new skills were added; the release adds a session-start notice that tells the user when a newer release is available.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.5.0 to 1.6.0.
- Tizen AI Extension (vsix) 1.6.0 and the standalone CLI bundle `tizen-sdk-v1.6.0.zip` released alongside.

#### New-release notice at session start
- The setup scripts now register a session-start hook for every host (Claude Code, Codex CLI, and Gemini CLI `SessionStart`, Cline `TaskStart`). It compares the installed plugin versions with `.claude-plugin/marketplace.json` on the GitHub `main` branch and shows a one-line notice when a newer version is out. Where the UI does not display hook output (the Claude Code extension for Visual Studio Code, Cline), the assistant is asked to mention the notice in its first reply.
- The catalog is fetched at most once a day (cached in `~/.tizen.agent.update.json`, 3 s timeout), and the same notice is shown at most once a day. Any failure prints nothing and is retried after 4 hours.
- Behind `HTTPS_PROXY`, the check uses Node.js built-in proxy support (Node.js 22.21 or later, or 24 or later) and is skipped on older Node.js versions.
- The Visual Studio Code extension does not register the check, but its uninstall now also removes the `SessionStart` entry and the Cline `TaskStart` adapter.

### v1.2.0 (2026-10-25)

The fifth unified release. It ships `tizen-sdk-skills` 1.5.0 and `tizen-action-skills` 1.0.0. No new skills were added; the release lets several Tizen platform versions be managed side by side, adds screenshot fallbacks for Wayland/HWC targets and a dlog-analyzer `crash-report` action, and fixes SDK, TV SDK, and platform installation issues.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.4.5 to 1.5.0.
- Tizen AI Extension (vsix) 1.5.0 and the standalone CLI bundle `tizen-sdk-v1.5.0.zip` released alongside.

#### Multiple platform versions
- `platform-install --list` (tizen-cli `platform-list`, a new read-only command) reports each `platforms/tizen-X.Y` as `installed`, `incomplete` (an unfinished `platform-install`), or `not_installed`, with its profiles and emulator images, plus the newest installed version.
- `create` and `list-templates` accept `--platform-version <X.Y>`. A version that is not installed fails with `platform_version_not_found` and names the `platform-install` command. Without the option, both use the newest installed platform; previously they could pick a version that held only the shared `common` data.
- For `--type tv`, an explicit version also selects the matching `tv-samsung-X.Y` profile and fails when that TV extension is missing, naming the versions that have it.

#### Screenshot fallbacks for Wayland/HWC targets
- On targets such as DA appliances, where HWC puts the UI on overlay planes and on-device dumps came back solid black, the `enlightenment_info` step now also finds the client when it ships as `winfo` and retries a solid-color dump once with HWC turned off, restoring HWC afterwards.
- A new host-side VNC fallback runs after every on-device method. It forwards the device's port 5900 over sdb, or uses `TIZEN_VNC_SERVER`, with vncdotool on any host or `vncsnapshot` on Linux. The script timeout goes from 60 s to 90 s, and the envelope warning says what to install or why the VNC connection failed.

#### dlog-analyzer crash reports
- The new `crash-report` action lists the crash-worker dumps in `/opt/usr/share/crash/dump`, `/run/crash/dump`, and any `--dump-dir`, and matches them by app ID or by process name (`--process`), so system daemons without an app ID are covered. For the newest dumps (`--limit`, default 3) it returns the signal, executable, and call stack, saves the `.info` report and the packed dlog, and gives the matching `error-analyze` call. If no dump directory is readable, it fails with `permission_denied` and suggests `root on`.

#### Fixes
- TV hints from `create` and `list-templates --type tv --platform-version X.Y` now offer both `tizen-tv-sdk-install` and `tizen-tv-sdk-install-from-zip`, so a missing TV extension of a version the online repository does not carry can be installed from a ZIP. `--force` is added when a TV SDK is already marked installed.
- A platform version counts as installed only when `platforms/tizen-X.Y` holds real platform content and no in-progress marker is left. `tizen-platform-install` no longer re-downloads versions that are present, `--force` no longer wipes the record of other versions, and a failed run is resumed instead of being treated as finished.
- TV SDK installs work under Cline: the installer gained the `--detach` and `--status` options the skill already used, the Cline launch commands keep `--force` (and `-ZipPath` on Windows), the Linux pollers no longer report `STATUS=running` when nothing is running, and the Windows detached launch quotes paths that contain spaces.
- `--force` / `-Force` now reinstalls an installed SDK instead of skipping every package with an existing manifest, so newer packages and a `--repo-url` switch take effect. A forced run that fails partway is no longer reported as installed.
- The SDK and TV SDK install skills now report the result envelope on every completion path, including a failed Cline install.

### v1.1.2 (2026-10-21)

The fourth unified release. It ships `tizen-sdk-skills` 1.4.5 and `tizen-action-skills` 1.0.0. No new skills were added; the release scopes the command guard hook to Tizen work, targets Platform (GBS) builds at ARM devices, and fixes emulator, debug, and install issues.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.4.4 to 1.4.5.
- Tizen AI Extension (vsix) 1.4.5 and the standalone CLI bundle `tizen-sdk-v1.4.5.zip` released alongside.

#### Command guard hook
- The hook is now scoped to Tizen work: its Tizen tooling rules (tz flags, sdb paths, gdbserver, em-cli, dlog probes, timer waits) apply only when the SDK has been configured through the plugin (`~/.tizen.sdk.path.config`). In a project without that file the hook only keeps its host shell-syntax rules, so ordinary environment checks such as `which sdb` or `tizen version` are no longer denied.
- The hook no longer forbids the Tizen Studio `tizen` CLI or looking up where sdb is.
- A hand-typed sdb must be the configured SDK's `tools/sdb`. An sdb from any other directory (a second SDK install, `tools/tizen-core/`, a stray copy) is denied with a message naming the configured path and `tizen-sdk-init`.

#### Platform (GBS) builds
- `tizen-build-project` can now target ARM devices. The skill maps the request to `--arch x86_64` (emulator), `armv7l` (32-bit ARM) or `aarch64` (64-bit ARM), asks when a device build names no architecture, and reads the architecture from the device's `uname -m` and whether `/usr/lib64` exists. Previously Platform builds always produced the emulator-only x86_64 RPM.

#### Fixes
- `launch-emulator --timeout 0` waited 300 s instead of failing. Only an absent `--timeout` takes the 300 s default; `0` is rejected with `invalid_parameters` like any value outside 1–540.
- `emulator-manager modify --size` without `--platform` resolved the size against the wrong template list. It now looks up the VM's own platform with `list-vm --detail` and lists templates for that platform.
- `tizen-gdb-debug` accepted an empty `GDB init file:` marker; an empty one no longer reports success or reads the next output line as the init file.
- `tizen-dotnet-debug` reported any "package … not found" output as a missing netcoredbg. Only netcoredbg-specific output is classified that way.
- `tizen-playwright-test` accepted partial numbers such as `9222abc`, `1.9`, or `30s` for `--port`, `--setup-timeout`, and `--timeout`. Whole numbers only are accepted now.
- Early validation failures of `tizen-install-app`, `tizen-playwright-test`, project creation, deletion, build, template listing, and the Samsung certificate flows now measure `duration_ms` from the call instead of from a later point.

#### Internal
- The emulator, debug, install-app, playwright-test, dlog-analyzer, sdb-helper, and Samsung certificate modules were split into module-private helpers to lower cyclomatic complexity. No behavior change: the exported APIs, envelopes, messages, and error codes are unchanged.
- The repository gained a pull request check (`check-pr.js`) that validates changed files against the mechanical contribution rules and reports `ERROR` / `WARN` by rule ID, plus an agent skill that reviews `tizen-sdk-skills` pull requests with it.

### v1.1.1 (2026-10-18)

The third unified release. It ships `tizen-sdk-skills` 1.4.4 and `tizen-action-skills` 1.0.0. No new skills were added; the release adds features to existing skills and fixes routing and emulator issues.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.4.3 to 1.4.4.
- Tizen AI Extension (vsix) 1.4.4 and the standalone CLI bundle `tizen-sdk-v1.4.4.zip` released alongside.

#### tizen-dlog-analyzer
- The runner now exposes the feature set of the bundled v0.2.8a0 analyzer binary. The binary itself is unchanged from v1.1.0.
- New `rules` action: `rules list`, `rules show <id>`, `rules validate [path]`, and `rules test <fixture.json>` inspect the 24 built-in analysis rules read-only. `--rules-dir <path>` loads additional user rule YAML files.
- `investigate` accepts the v0.2.8a0 options (`--rules-dir`, `--parallel`, `--max-workers`, `--deduplicate`, `--similarity-threshold`, `--allow-heavy`, `--no-noise-filter`, `--fuzzy-symptoms`, `--symptom-map`). Its result now includes ranked `conclusions` (confidence, role, evidence, and fix), `ruled_out`, `unexplained`, `consent_needed`, and `redaction_summary`.
- `probe run` accepts `--app-id` to scope probes to one app and `--allow-network-probe` to run network probes only with your consent.
- Existing capture files can be analyzed offline in file mode.
- The analysis report template adds `Confidence` and `Role` fields to each root cause, plus `Ruled Out` and `Unexplained Anomalies` sections.
- A new guard rule denies hand-typed `openssl s_client`, `curl`, or `wget` over `sdb shell` and points to the consent-gated `--allow-network-probe` options instead.

#### Emulator management
- A request such as "list the available emulators" is now routed to `tizen-create-emulator`, which runs `list-vm --detail`, instead of the assistant searching for VMs by hand. A new guard rule denies running `em-cli` directly and listing the emulator VM directory with `ls`, `find`, or `Get-ChildItem`.
- `list-vm --detail` reports each VM's `profile`, derived from its platform image name (`tizen-*` is `tizen`, `tv-*` is `tv`), so a `tizen-10.0-x86_64` VM is no longer reported as a Mobile emulator.
- When no VM name is given, `tizen-launch-emulator` compares platform versions segment by segment and filters by profile, so `10.0` is chosen over `9.0` and a `tizen` request never picks a TV image.
- The emulator home-screen recovery for WSL also covers headless Linux hosts.

#### Runner lookup
- Every CLI runner lookup section in SKILL.md now notes that the `node` line must be run as is.

#### Test runner
- The plugin's test runner always runs the locally built `tizen-sdk` launcher instead of looking up globally installed `tizen-cli` or `tizen-sdk` binaries on `PATH`, which could pick a stale install.

### v1.1.0 (2026-10-14)

The second unified release. It ships `tizen-sdk-skills` 1.4.3 and `tizen-action-skills` 1.0.0. No new skills were added; the release is a patch and improvement update.

#### tizen-sdk-skills plugin
- Plugin version bumped from 1.4.2 to 1.4.3.
- Tizen AI Extension (vsix) 1.4.3 released alongside.

#### tizen-dlog-analyzer
- Bundled analyzer binary updated to v0.2.8a0 (Linux / Windows / macOS).

#### PowerShell runner lookup improvement
- Added a `FullName` secondary sort key to the PowerShell runner lookup block in every SKILL.md: mitigates the case where wrapping the lookup in `powershell -Command "..."` causes the outer shell to expand `$_` to an empty string, which defeats the `[version]` sort.
- The fallback is correct for same-digit versions (1.4.0 vs 1.4.2) but may pick the lower version for different digit counts (1.4.2 vs 1.4.10), so wrapping the lookup in `powershell -Command` is still not recommended.
- The guard rules now document this limitation.

#### Repository documentation
- Added a repository-level `AGENTS.md` for AI coding agents: covers plugin structure, versioning model, documentation conventions, security, commit/PR style, and per-plugin validation commands.

### v1.0.0 (2026-10-07)

The first unified release of the `tizen-agent-skills` collection. It ships `tizen-sdk-skills` 1.4.2 and `tizen-action-skills` 1.0.0. No new skills were added; the release is a patch update.

#### tizen-dlog-analyzer
- Bundled analyzer binary updated to v0.2.5a0 (Linux / Windows / macOS).
- Collector lock (`_meta/collector.lock`) handling fixed: when another collector held the lock, `start` reported success and then deleted the lock file. It now returns `already_running` with the owning PID and a stop command. The runner never touches the lock file.
- When a previous session's collector held the lock, the PID's executable name is checked so that only a `tizen-dlog-analyzer` process is targeted for shutdown; a reused PID is reported as a stale lock.
- The runner now prefers the binary that ships with its own plugin version and falls back to the newest cached version only when that binary is missing. Previously it used the first binary found, which could be an older version from an earlier plugin install.
- On Windows cp949 code page, if `UnicodeEncodeError` truncates the report, the printed report is returned as `success` + warning + `output_truncated: true` instead of returning only the traceback.

#### Cline on Windows (PowerShell terminal)
- SKILL.md runner lookup block titles now name the shell they are for (the cmd.exe chain is cmd.exe-only; the PowerShell block is run directly in the terminal).
- Added an `$CLI is empty` guard to the PowerShell `node "$CLI" …` line, preventing a misleading `MODULE_NOT_FOUND` such as `Cannot find module '<cwd>\list-templates'` when the line is run on its own.
- The guard rules (Korean 7/9, English 8/10) now document both failure modes and restrict the encoding wrapper to commands without `$` variables.

#### Setup scripts
- `setup.ps1` now accepts the `setup.sh` spelling of the options (`--harness … --repo … --skip-validation --no-restart`).

## In this section

- [Installing Tizen Agent Skills](install.md): prerequisites, setup for each host, the VS Code extension, and the standalone `tizen-sdk` CLI.
- [Tizen Agent Skills reference](skills-reference.md): every skill grouped by task, with example requests.
- [Using Tizen Agent Skills](usage-scenarios.md): end-to-end walkthroughs from a fresh machine to a debugged app.
- [Troubleshooting Tizen Agent Skills](troubleshooting.md): common messages and how to resolve them.
- [Tizen Agent Skills 요약 (한국어)](tizen-agent-skills-summary-ko.md): Korean-language summary of Tizen Agent Skills.

## Related information
* Dependencies
  - Node.js 22 or higher
  - Tizen SDK 10.0 and higher (installed by the plugin if missing)
* [tizen-agent-skills on GitHub](https://github.com/Samsung/tizen-agent-skills)
* [tizen-sdk-skills plugin README](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README.md)
* tizen-sdk-skills full README: [English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README_FULL.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/README_FULL.ko.md)
* [tizen-action-skills plugin README](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-action-skills/README.md)
* [Command Line Interface](../../../baseline-sdk/common-tools/command-line-interface.md)
* [Smart Development Bridge](../../../baseline-sdk/common-tools/smart-development-bridge.md)
* [Emulator Manager](../../../baseline-sdk/common-tools/emulator-manager.md)
