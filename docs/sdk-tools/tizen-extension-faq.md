# Tizen extensions FAQ

## Where can I find the logs?

The Tizen extensions for Visual Studio Code store server logs under `<SDK_PATH>/server/logs/`, where `<SDK_PATH>` is the Tizen SDK installation directory. Server debug logs are in the `logs` directory. In Visual Studio Code, the extension log is in the `extension` subdirectory.

## How do I report an issue?

Report the problem on the [Tizen issue creation page](https://github.com/Samsung/Tizen.Issues/issues/new/choose). Describe the problem, the steps to reproduce it, the expected and actual results, and your operating system. Attach the relevant logs.

1. For Visual Studio Code, the latest extension log from `<SDK_PATH>/server/logs/extension/`, named `tizen-full-*.log`.
2. The relevant server debug log from `<SDK_PATH>/server/logs/`, named `server-debug-*.log`.
3. The latest log for the affected tool from its directory under `<SDK_PATH>/server/logs/`. For example, for a package manager issue, include the latest log from `<SDK_PATH>/server/logs/package-manager/`.

**Recommended: Compress and attach the entire `<SDK_PATH>/server/logs/` directory. It may be approximately 5 MB.**

## The emulator does not finish booting after I install another TV version from a local ZIP file

In the current version, installing an additional TV platform from a local ZIP file can prevent the emulator of a previously installed TV version from booting.

The problem occurs in the following scenario:

1. Install a TV SDK with the Package Manager through **Advanced SDK Installation**, for example **10 TV**. The installation succeeds, the default emulator profile is downloaded, and the emulator launches.
2. Install another TV version from a local ZIP file: in the Package Manager, go to **Repository** > **TV repository**, and select **Apply**.
3. Launch the emulator of the previously installed TV version from the Emulator Manager. The boot process never finishes.

Perform a factory reset of the affected emulator profile:

1. Open the Emulator Manager.
2. Select the three-dot menu (:) of the affected emulator profile.
3. Select **Factory reset**.
4. Launch the emulator again. It now boots normally.

## The Advanced SDK Installation tab does not update after changing the Tizen repository

In the current version, changing the Tizen repository in the Package Manager does not refresh the list of installable SDK versions in the Advanced SDK Installation tab. The tab keeps showing the list from the previously selected repository.

The problem occurs in the following scenario:

1. In the Package Manager, go to **Repository**, select a different Tizen repository, and select **Apply**.
2. Open the **Advanced SDK Installation** tab. It still shows the item list of the previous repository.

To display the correct list:

1. Close Visual Studio Code and all baseline tools.
2. Open the existing `<SDK_PATH>/server/sdktools/platform-version/platform-version.json` file, where `<SDK_PATH>` is the Tizen SDK installation directory. Add the required versions to `platformVersions`, `tvSamsungPlatformVersion`, or both, as needed. If a required field is missing, add it. Put each version in double quotation marks and separate entries with commas. Keep any existing entries. For example, a file containing both fields can look like this:

   ```json
   {
     "platformVersions": ["10.0", "9.0", "8.0"],
     "tvSamsungPlatformVersion": ["10.0"]
   }
   ```
3. Open Visual Studio Code and the Package Manager again. The Advanced SDK Installation tab now shows the correct list.
