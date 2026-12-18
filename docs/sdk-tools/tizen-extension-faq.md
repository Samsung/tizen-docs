# Tizen extensions FAQ

## Where can I find the logs?

The Tizen extensions for Visual Studio and Visual Studio Code store server logs under `<SDK_PATH>/server/logs/`, where `<SDK_PATH>` is the Tizen SDK installation directory. Server debug logs are in the `logs` directory. In Visual Studio Code, the extension log is in the `extension` subdirectory.

## How do I report an issue?

Report the problem on the [Tizen issue creation page](https://github.com/Samsung/Tizen.Issues/issues/new/choose). Describe the problem, the steps to reproduce it, the expected and actual results, and your operating system. Attach the relevant logs.

1. For Visual Studio Code, the latest extension log from `<SDK_PATH>/server/logs/extension/`, named `tizen-full-*.log`.
2. The relevant server debug log from `<SDK_PATH>/server/logs/`, named `server-debug-*.log`.
3. The latest log for the affected tool from its directory under `<SDK_PATH>/server/logs/`. For example, for a package manager issue, include the latest log from `<SDK_PATH>/server/logs/package-manager/`.

**Recommended: Compress and attach the entire `<SDK_PATH>/server/logs/` directory. It may be approximately 5 MB.**
