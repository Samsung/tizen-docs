# Tizen Agent Skills reference

Tizen Agent Skills provides 36 skills. Each skill is triggered by natural language in your AI coding assistant, and most skills also exist as an agent that can run as a separate task. The standalone `tizen-sdk` CLI exposes the same functionality as 38 commands. This page lists every skill grouped by task, with an example of how to ask for it.

All skills return a Standard JSON Envelope. If a step fails, the envelope includes an error code and, when possible, a suggested fix. See [How it works](index.md#how-it-works).

## SDK setup and packages

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-sdk-install` | Installs the Tizen SDK in two phases. A pre-check verifies Node.js, free disk space, and whether an SDK is already present. The install itself then runs as a background job. Also answers questions about the package repository. | "Install the Tizen SDK" |
| `tizen-sdk-install-custom-repo` | Installs the SDK from a package repository URL that you supply, such as a team mirror or a local HTTP server, instead of the public CDN. Validates the URL first. | "Install the SDK from http://mirror.example.com/tizen" |
| `tizen-sdk-init` | Registers an existing SDK installation by writing its path to `~/.tizen.sdk.path.config`. Checks that the path exists and is readable and writable. | "Set the Tizen SDK path to /opt/tizen-sdk" |
| `tizen-update-package` | Downloads the latest package list, compares it with the installed packages, and updates the outdated ones. | "Update the Tizen SDK packages" |
| `tizen-platform-install` | Installs a Tizen platform package (`TIZEN-<version>`), which is required for Native builds. | "Install the Tizen 10.0 platform" |
| `tizen-download-emulator-package` | Installs the emulator package (`TIZEN-<version>-Emulator`) so that emulator images can be created. Reports the emulator images that are already on disk, including those that came with the SDK or TV SDK. | "Download the emulator package" |
| `tizen-download-mobile-platform` | Installs the Tizen Mobile platform package (`MOBILE-<version>`), optionally with the IoT Headed extension. | "Install the Mobile platform" |
| `tizen-tv-sdk-install` | Installs the Samsung TV SDK extension (TV-SAMSUNG-Public) on top of an existing SDK. | "Install the TV SDK" |
| `tizen-tv-sdk-install-from-zip` | Installs the TV SDK extension offline from a local ZIP file. | "Install the TV SDK from tv-sdk.zip" |
| `tizen-install-rootstrap` | Installs a custom rootstrap from a ZIP file, for example for a device or architecture that is not in the standard SDK. Rejects unsafe archives and recognizes a rootstrap that is already installed. | "Install this rootstrap ZIP" |
| `tizen-dotnet-setup` | Finds the .NET SDK, installs one in user scope if none exists, and installs the Tizen .NET workload. Required before you create or build a .NET project. You can pin a specific SDK with `--dotnet-root`. | "Set up the .NET environment for Tizen" |

Notes:

- The public CDN mirror is chosen automatically from your time zone. The mirrors are `download.tizen.org`, `usa.sdk-dl.tizen.org`, `brazil.sdk-dl.tizen.org`, and `singapore.sdk-dl.tizen.org`. Hosts in UTC+9, which covers Korea and Japan, use `download.tizen.org` because it is hosted in Seoul and is the closest origin for those regions. The selected URL is recorded in `<sdk>/.package/repository.info`, and later package downloads reuse it.
- A custom repository URL must serve a `pkg_list_<OS>-64` or `pkg_list_<OS>-32` file. Otherwise the install is refused before anything is downloaded. Use `--force` to switch repositories when an SDK is already installed. If the custom repository does not serve the extension catalog, the IoT Headed extension step of `tizen-download-mobile-platform` reads the catalog from the official repository and still downloads the packages from the repository the catalog names.
- The SDK installer and `tizen-update-package` run the setup scripts that SDK packages carry when a script changes only the SDK folder or your shell profile. Scripts that need administrator rights are not run; the result gives their command, and a status check repeats it until you run it. On Ubuntu, the installer also installs the host packages that the SDK lists when it runs as root or with passwordless `sudo`. See [Troubleshooting](troubleshooting.md#an-sdk-install-asks-you-to-run-an-administrator-command).
- The default SDK location is `~/tizen-sdk`. Every skill reads the SDK location from `~/.tizen.sdk.path.config`, not from the `TIZEN_SDK_PATH` environment variable. `tizen-sdk-init` and the SDK installers update `TIZEN_SDK_PATH` to match, so your shell and the skills agree; open a new terminal after a change.
- `tizen-dotnet-setup` ranks the .NET SDKs it finds in this order: `PATH`, `DOTNET_ROOT`, the official install roots such as `C:\Program Files\dotnet`, `%LOCALAPPDATA%\Microsoft\dotnet`, or `~/.dotnet`, and finally a dotnet bundled inside a Tizen extension. An official SDK is wired into your user environment permanently. A bundled dotnet is used for the current run only, because an extension update can move it, unless you ask to persist it with `--persist-env`. The result lists every SDK found and reports a stale `DOTNET_ROOT` together with the command that clears it.

## Environment checks

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-check-node` | Reports whether Node.js is installed, its version, and its path. If it is missing, it returns the install command for your operating system. | "Is Node.js installed?" |
| `tizen-check-disk-space` | Reports the free space on your home drive and whether it meets the 15 GB threshold for an SDK install. | "Do I have enough disk space for the SDK?" |

## Projects

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-create-project` | Discovers the templates in your installed SDK and scaffolds a Native, .NET, Web, RPK resource, TV, or Platform project. Also lists templates, imports an existing `.wgt` archive as a Web project, and deletes a project directory after confirmation. | "Create a Tizen web app called HelloTizen" |
| `tizen-build-project` | Detects the project type and builds and packages it: `.tpk` for Native and .NET, `.wgt` for Web, `.rpk` for resource packages, and `.rpm` for Platform projects built with GBS. On a Mac without `gbs`, it builds Platform projects in the container that `tizen-gbs-env` sets up. | "Build this project" |
| `tizen-gbs-env` | Sets up GBS on a Mac: installs Colima and the Docker CLI with Homebrew, creates a `tizen-gbs` virtual machine, and builds an x86_64 Ubuntu 24.04 image with `gbs`. Also checks, starts, stops, and removes that environment. macOS only. | "Set up GBS on my Mac" |

Notes:

- Project files such as `tizen-manifest.xml` and `config.xml` are always generated from SDK templates. The guard rules stop the assistant from writing them by hand.
- The app name must contain at least 10 ASCII letters or digits, because the Tizen package ID is built from the first 10 of them. Hyphens, underscores, spaces, and non-ASCII characters do not count. `HelloTizen` and `MyTizenNativeApp` pass, `MyApp` and `dali-demo` are rejected. The assistant states this rule when it asks for the name and only offers names that pass.
- Ask "Show me the app templates" to list the templates before you choose one. If you only say "templates", the assistant asks whether you mean app templates or emulator templates.
- Native projects use the templates that the installed SDK ships, such as `ServiceApp`. From version 1.16.0 the plugin no longer ships its own Basic UI template.
- Creating a project with `--force` validates the name, template, and target path before it removes an existing project directory.
- Deleting a project runs on the SDK side and refuses any directory that does not contain a Tizen project marker.
- A build targets one CPU architecture. Ask for `armv7l`, `aarch64`, `i586`, or `x86_64` (for example "Build this native app for aarch64"). For a Native project the architecture is written into `tizen_native_project.yaml` (`armv7l` becomes `arm`, `i586` becomes `x86`) and stays there for later builds; build for `x86_64` to return to the emulator. If the build fails, the previous value is restored. A Platform project builds `x86_64` unless you ask otherwise. .NET, Web, and RPK projects ignore the architecture.
- A build that reaches its time limit (30 minutes, or `TIZEN_TOOL_TIMEOUT` in milliseconds) is stopped together with every process under it, and the error says that it timed out.
- On a Mac, `tizen-build-project` runs `gbs` in the `tizen-gbs-env` container with the project at its own path, so the build output and the RPM paths are the same as on Linux. A build that starts the stopped `tizen-gbs` virtual machine stops it again when it ends; a virtual machine you started yourself stays running. Start it first when you build several times in a row or run two builds at once. `tizen-gbs-env` has no command in the standalone `tizen-sdk` CLI.
- DALi apps for Tizen 11.0 build as Platform projects with GBS, not as Native projects. When you ask for a DALi app without saying where it runs, the assistant asks whether you want a desktop window (see [DALi desktop development](#dali-desktop-development)) or an emulator or device.
- On an Apple Silicon Mac, a Native build first checks that the SDK's GCC toolchain can start, and stops with `toolchain_host_libs_missing` if it cannot. See [Troubleshooting](troubleshooting.md#a-native-build-stops-on-an-apple-silicon-mac-with-a-toolchain-error).

## Emulators and devices

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-create-emulator` | Creates an emulator image with the screen size you choose (1080 by default), a platform, and a profile. Also lists platforms, emulator templates, and existing images, and deletes images. | "Create a 720p Tizen emulator" |
| `tizen-launch-emulator` | Boots an existing emulator image and waits until it is connected through `sdb`. If you give no name, it picks an image of the requested profile (`tizen` by default) and prefers the newest platform version. If the SDK has no emulator at all, it first creates `tizen-vm` (`tv-vm` for the TV profile) with a 1080 screen on the newest installed platform. | "Launch the emulator" |
| `tizen-ecp` | Runs one Emulator Control Panel (`ecp-cli`) request against a running emulator: lists the devices a platform version supports, lists the available commands, or controls a device such as the battery (`battery level <n>`, `battery charger on\|off`, `battery status`). At least one emulator must be running. | "Set the emulator battery level to 50" |
| `tizen-device-manager` | Finds a connected device or emulator, lists every device that `sdb` reports with its state and type, or shuts down running emulators. Supports both standard Tizen and Samsung TV emulator profiles. Does not analyze problems. | "Show me the connected devices" |
| `tizen-remote-device` | Scans your local network for Tizen devices, connects or disconnects them over the network instead of USB, and manages the bookmarked remote device list. | "Connect to the TV at 192.168.0.20" |
| `tizen-install-app` | Installs a `.tpk`, `.wgt`, `.rpk`, or `.rpm` package on the connected device or emulator and optionally launches the app. | "Install the app and run it" |
| `tizen-file-transfer` | Pushes files and directories to the device or pulls them back to the host through `sdb`. | "Copy data.json to the device" |
| `tizen-sdb-helper` | Runs a single `sdb` action for you: open a shell, run a command, forward a port, reboot or shut down the device, launch or kill an app, uninstall a package, list installed packages, show package information, or check disk usage. Destructive actions ask for confirmation. | "Forward port 8080 to the device" |
| `tizen-screenshot` | Captures the screen of a device, emulator, or TV and saves it as a PNG file. Tries several capture methods and stops at the first one that works. When the emulator draws with GL and the on-device capture is black, it captures the emulator window from the host on Linux and macOS. | "Take a screenshot of the emulator" |

Notes:

- Emulator templates are screen sizes and resolutions. App templates belong to `tizen-create-project`.
- On Windows, a failed emulator launch reports the cause found in that launch's `emulator.log`, such as a missing skin or a missing `emulator-v2` program, together with the fix. See [Troubleshooting](troubleshooting.md#an-emulator-does-not-start-on-windows).
- `tizen-create-emulator` can also create the SDK's own default emulator under its canonical name, for example `T-10.0-x86_64` for the `tizen-10.0-x86_64` image (`--default --platform <image>`). `tizen-download-emulator-package` and `tizen-tv-sdk-install` create the installed platform's default emulator when it is missing.
- `tizen-create-emulator` changes the CPU count of a powered-off emulator (`modify --cpu-count N`, from 1 to the host's logical CPU count) and selects virgl or YaGL as its GL backend (`--virgl yes|no` when you create or modify it). Other actions refuse these options instead of ignoring them. See the emulator CPU count and GL backend guide ([English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/emulator/emulator-cpu-virgl-guide.en.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/emulator/emulator-cpu-virgl-guide.ko.md)).
- An RPK package contains resources only and cannot be launched. An RPM package from a Platform build can be launched with its `/usr/bin` binary.
- Requests to view, save, or clear device logs, and requests for the kernel log, are handled by `tizen-dlog-analyzer`, not by `tizen-sdb-helper`. The same applies to any problem report. `tizen-device-manager` only answers which devices are connected and stops emulators.
- Asking to restart or reboot the emulator stops the emulator with `tizen-device-manager` and starts it again with `tizen-launch-emulator`. A reboot from inside the guest is not used, because on Windows it terminates the emulator process and the emulator never reconnects. When you ask to reboot or shut down a device whose serial belongs to an emulator, the confirmation carries the same warning.
- `tizen-sdb-helper` accepts the 10-character package ID that `pkgcmd -l` prints, for example when you ask for package information or an uninstall. Uninstalling takes the package ID, not the app ID.
- When several devices are connected and you do not name one, every device skill returns a `multiple_devices` error that lists the online serials, together with the command to run again with a serial.
- Pass device paths to `tizen-file-transfer` exactly as they are on the device, for example `/opt/usr/apps/x`. In Git Bash on Windows, which Claude Code uses, the shell rewrites such a path to a location under the Git installation before the runner sees it. The runner detects and undoes that rewrite, and reports it in `warnings`. Do not add a second leading slash and do not set `MSYS_NO_PATHCONV`.

## Debugging and logs

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-gdb-debug` | Sets up remote GDB debugging for a Native app: checks the device, starts the app, finds its PID, starts `gdbserver`, forwards the port, and attaches the host GDB. | "Debug this native app with GDB" |
| `tizen-dotnet-debug` | Sets up remote debugging for a .NET app with netcoredbg: installs the debugger on the device on demand, starts the app, and gives you either an attach command or a Debug Adapter Protocol server for Visual Studio Code. When the project directory is known, it writes `.vscode/launch.json` and `tasks.json` for you. Requires a Debug build. | "Debug this .NET app" |
| `tizen-webapp-debug` | Launches a Web app in debug mode, forwards the Remote Web Inspector port, verifies the CDP endpoint, and returns snippets for Chrome DevTools and Playwright. | "Debug this web app" |
| `tizen-dlog-analyzer` | Dumps, saves, or clears the device log buffer, collects device, app, and kernel logs in the background, detects crashes and exceptions, and suggests root causes. Investigates a reported symptom with evidence probes for CPU, memory, freezes, media, and graphics, and can take and compare system snapshots. | "The app crashed. Analyze the logs" |
| `tizen-sanitizer` | Profiles a Native app on a device for memory errors and leaks with AddressSanitizer (ASan) or LeakSanitizer (LSan): builds an instrumented Debug package, installs and launches it, and after you use the app, pulls `reportASAN.txt` into the project and returns the errors with stack frames and the source locations in your code. Can also analyze an existing report without a device. | "Check my native app for memory leaks with LSan" |

Notes:

- Each debugging skill is bound to one app type. GDB works only for Native apps, netcoredbg only for .NET apps, and Remote Web Inspector only for Web apps. The skills refuse the wrong project type.
- `tizen-sanitizer` works only for Native projects with a Debug build on a real device, not on the emulator. The compiler must be GCC for platform 10.0 and later, or LLVM for 9.0 and earlier. The sanitizer flags are added to `tizen_native_project.yaml` only for the instrumented build and removed afterward, also when an earlier run was interrupted. The skill has no command in the standalone `tizen-sdk` CLI.
- Any report of a crash, freeze, high CPU or memory usage, slow emulator, or video or audio that does not play is routed to `tizen-dlog-analyzer` first, even if you do not mention logs and even if you mention the emulator or a device.
- For a symptom report, the analyzer first runs a one-shot investigation that matches your words to probe bundles. It then starts the log collectors, including the kernel log collector for platform-level symptoms, and hands the device back to you so that you can reproduce the problem. Tell it whether the problem occurred or nothing happened. It then stops the collectors and analyzes the errors first, the crash detections second, and the kernel findings third, and only widens to the full app log if the symptom is still unexplained. The final report is always rendered in English and Korean.
- Collected logs are stored in the SDK data directory under `dloganalyzer/`, for example `<sdk>-data/dloganalyzer/app/<app-id>/`. The SDK path must therefore be configured before you collect logs. If it is not, the skill returns `sdk_path_not_set`, and `tizen-sdk-init` fixes it. Only temporary files such as the one-shot log dump stay in the system temporary directory.
- Stopping a monitoring session keeps its analysis. The stop result carries the last lines that were captured, and a later check returns the whole output until the next monitoring session starts.
- The analyzer runs one device log collector at a time and records the owner in a lock file under the log directory. When you start monitoring or app log collection while another collector holds the lock, the result is `already_running` and names the holder process together with the command that stops it. If the app-scoped collector is refused because system-wide monitoring already runs, the monitor keeps running and its capture is analyzed instead. A holder that no session is tracking is a collector left over from an earlier session. The runner checks that the process is still the analyzer before it suggests terminating it, and reports a lock whose process ID now belongs to a different program as stale. The lock file is never deleted while its holder runs.
- The analyzer caps its text output so that a long log does not fill the assistant's context window, and marks what it cut with `... N more omitted`. Ask for the complete, untruncated output when you need it, and the analyzer runs with `--full`.
- The analyzer binary that runs is the one shipped with the installed plugin version. If the runner has to look in a plugin cache that holds several versions, it picks the newest.
- On Windows, a `warnings` entry that mentions `UnicodeEncodeError` is not a failure. The analyzer binary writes through the system code page, such as cp949, and can stop on a character outside that code page after it has already printed the report. The result is returned as a success with the printed output and `output_truncated` set to `true`. Use the output as it is. Changing the code page with `chcp 65001` or setting `PYTHONUTF8` does not reach the binary, so retrying with them has no effect.
- `.vscode/launch.json` written by `tizen-dotnet-debug` contains a configuration named `Tizen .NET (netcoredbg)`. Other configurations in an existing file are preserved. The companion `tasks.json` contains a task that relaunches the app before each debug session, because stopping a session in Visual Studio Code ends both the app and the debugger on the device. The configuration uses the `coreclr` debug type, which needs the C# extension for Visual Studio Code.

## Testing

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-playwright-test` | Scaffolds a Playwright test file for a Tizen Web app, or runs an existing test. It sets up debug mode and port forwarding through the Web app debug flow and then runs the test with Node.js in your test project. Web apps only. | "Run the Playwright tests against my web app" |
| `tizen-gtest` | Creates a Google Test (gtest) project for a Native app from the SDK's `gtest` template, builds it with the `Test` build type, installs and runs it on the emulator or device, and returns the gtest output. A test app that exits right after it starts is expected, not a crash. | "Create a gtest project and run the tests" |

Notes:

- `tizen-gtest` uses the project, build, install, and `sdb` runners of the other skills, so it has no command of its own in the standalone `tizen-sdk` CLI.

## DALi desktop development

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-dali-desktop` | Builds the DALi3 libraries (`dali-core`, `dali-adaptor`, and `dali-ui`) on macOS, Ubuntu, or Windows, then creates, builds, runs, and debugs DALi C++ apps in a desktop window, without an emulator, package, or signing. Also runs an app's unit tests and UI tests, looks up DALi3 APIs in the installed headers, and packages an app as a Tizen RPM. | "Create a DALi app and run it on my desktop" |

The skill works through these actions:

| Action | What it does |
|--------|--------------|
| `check` | Reports the host tools, the workspace, and the DALi build, and says what to run next. |
| `setup` | Installs the host dependencies, clones the three DALi repositories into `~/dali-workspace`, and builds them. The first run takes 30 to 90 minutes and about 6 GB of disk on macOS; later runs rebuild only what changed. |
| `create` | Creates an app in `~/dali-apps/<AppName>` with `CMakeLists.txt`, `src/main.cpp`, and Visual Studio Code debug files. The `counter` template adds app logic with a unit test and a UI test script. |
| `build`, `run` | Builds the app, or builds and starts it in a 1280×720 window. |
| `test` | Runs the app's CTest unit tests and reports each failed check as `file:line`. |
| `uitest` | Runs each `uitests/*.txt` script in the app window: clicks views by automation ID, checks label text, saves the window at each `capture <filename>` step, and saves a screenshot of each failed step. Returns the paths of the saved PNGs. |
| `debug` | Runs the app under lldb until a breakpoint, a crash, or a timeout, and returns the stack, the local variables, and the expressions you ask for. |
| `vscode` | Writes the missing `.vscode/launch.json` and `tasks.json` for debugging with CodeLLDB. Never overwrites existing files. |
| `package` | Writes an RPM spec and builds a Tizen RPM with GBS on Linux, or on a Mac through `tizen-gbs-env`. Windows is not supported. |
| `api` | Looks up a DALi3 class, member, namespace, or enum value in the installed headers and returns its declaration, `#include` line, and examples from `dali-ui/samples`. |

Notes:

- The desktop app uses the DALi3 API of `dali-ui`, which differs from the DALi2 samples in places such as `Color`, view geometry, and `Timer`. The assistant looks an API up before it writes DALi code.
- The UI test hook compiles to nothing outside UI test builds, so `build`, `run`, `debug`, and RPM packages carry no test code. A packaged binary that still names the hook fails the RPM build.
- On Ubuntu, `setup` installs missing apt packages itself when it runs as root or with passwordless sudo; otherwise it returns the `sudo apt-get install` command for you to run. The assistant never runs `sudo` itself. On Windows, `setup` installs Visual Studio 2022 Build Tools, CMake, Ninja, and Git with `winget`.
- `setup` downloads DALi commits that are pinned in the plugin and tested every night; `setup --latest` downloads the newest commits instead, which may not build together. When a DALi folder in `~/dali-workspace` is not at its pinned commit, `check` and `setup` return it in `pin_drift` with a warning that names the folders to move. See the nightly test guide ([English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-nightly-ci.en.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-nightly-ci.md)).
- In the standalone CLI, the skill is the `dali-desktop` command, for example `tizen-sdk dali-desktop --action run`.
- For how the DALi libraries are layered and where the Tizen API is used, see the DALi layers document ([English](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.en.md), [Korean](https://github.com/Samsung/tizen-agent-skills/blob/main/tizen-sdk-skills/docs/dali-desktop/dali-desktop-architecture.md)).

## Certificates

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-certificate-manager` | Generates local author certificates, lists the bundled distributor certificates, creates and activates signing profiles, imports and inspects certificates, and issues Samsung certificates for TV targets after a Samsung Account login. | "Create a signing profile called dev" |

Notes:

- Local certificates need no network and no account.
- Samsung certificates are for TV targets. They require a Samsung Account and the device unique ID (DUID) of a connected TV or TV emulator, which the skill can read for you.

## Documentation

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-guide` | Answers questions about how to use the Tizen Agent Skills plugins and points you to the right guide. It answers only from the user guides that the repository's `llms.txt` indexes, cites each document it used, and says so when the guides do not cover the question. | "How do I create a Tizen certificate?" |

Notes:

- `tizen-guide` reads the guides from GitHub, so it works in any workspace. It falls back to a local clone of the repository only when GitHub cannot be reached.
- It only answers questions. A request to do something, such as building or installing, goes to the matching skill.
- `tizen-guide` is not part of the standalone `tizen-sdk` CLI.

## Working across assistants

| Skill | What it does | Example request |
|-------|--------------|-----------------|
| `tizen-handoff` | Shows the handoff notes of a Tizen project so that one assistant can continue another assistant's work, and updates the task state when an assistant stops or switches. The runners of the other skills record builds, installs, device and emulator actions, debugging, and SDK and certificate changes automatically. | "Continue where Codex left off" |

Notes:

- The notes are stored outside the project, in `~/.tizen-sdk-skills/handoff/<project>-<id>/`, so they are never packaged into the app and never appear in git. `STATE.md` and `DECISIONS.md` are written by the assistant; `BUILDS.md`, `DEVICES.md`, `DEBUG.md`, `ENVIRONMENT.md`, and `LOG.md` are written by the runners.
- The assistant treats the notes as a hint, not as proof. It checks the real package, device, or file before it relies on an entry.
- Set `TIZEN_HANDOFF=0` to turn recording off, or `TIZEN_HANDOFF=existing` to record only for projects that already have notes.
- `tizen-handoff` is not part of the standalone `tizen-sdk` CLI.

## Standalone CLI command names

In the standalone `tizen-sdk` CLI, most skills map to a command with the same name without the `tizen-` prefix, for example `tizen-sdk build-project`. Seven extra commands expose actions that belong to a larger skill:

| CLI command | Skill that owns it | Purpose |
|-------------|--------------------|---------|
| `sdk-repo-info` | `tizen-sdk-install` | Shows the package repository information. |
| `platform-list` | `tizen-platform-install` | Lists the installed Tizen platform versions. |
| `validate-repo-url` | `tizen-sdk-install-custom-repo` | Validates a repository URL without installing. |
| `list-templates` | `tizen-create-project` | Lists the available project templates. |
| `import-wgt` | `tizen-create-project` | Imports a `.wgt` archive as a Web project. |
| `project-delete` | `tizen-create-project` | Deletes a project directory. |
| `emulator-manager` | `tizen-create-emulator` and `tizen-launch-emulator` | Exposes the full `em-cli` surface, including modify, reset, and image capture. |

Run `tizen-sdk --help` for the full list and `tizen-sdk <command> --help` for the options of one command. Both print a JSON envelope with the text in `result.help_text`, so scripts can parse every response the same way. `tizen-sdk --schema` prints the option catalog for every command and marks password options as sensitive, so that tool hosts can mask them. The complete mapping is documented in the project repository under `docs/SKILLS_COMMANDS_MAPPING.en.md`.

## Related information
* Dependencies
  - Node.js 22 or higher
  - Tizen SDK 10.0 and higher
* [Tizen Agent Skills](index.md)
* [Using Tizen Agent Skills](usage-scenarios.md)
* [Command Line Interface](../../../baseline-sdk/common-tools/command-line-interface.md)
* [Smart Development Bridge](../../../baseline-sdk/common-tools/smart-development-bridge.md)
