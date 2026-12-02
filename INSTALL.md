# OpenGlow Studio Installation and Updates

These instructions are for Codex or a terminal operator installing the plugin on the user's computer. The package includes Node.js. Use a Codex desktop environment that supports local plugins and embedded interfaces, and first confirm that the terminal can run `codex plugin --help`. If only a cloud environment is available, or the current environment cannot run local plugin management commands, tell the user which computer and terminal they need to use.

## Choose a package

Identify the computer's operating system and processor architecture. From the project's [GitHub Releases](https://github.com/Whisper-VII/openglow-studio/releases), select the stable release requested by the user, or the latest stable release if none is specified. Select the matching OpenGlow Studio package from that release's **Assets**.

| System | Release asset |
| --- | --- |
| Windows x64 | ZIP package with win32-x64 in the filename |
| macOS Apple Silicon (arm64) | TAR.GZ package with darwin-arm64 in the filename |

Confirm that the version, platform, and architecture match. If the release page is inaccessible, the matching asset is missing, or the download fails, report where the process stopped. GitHub's automatically generated Source code archives cannot be used for this workflow.

Download `SHA256SUMS.txt` from the same release. From the directory containing the download, use the command for your platform (examples for 1.0.0).

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\openglow-studio-1.0.0-win32-x64.zip
```

```sh
shasum -a 256 openglow-studio-1.0.0-darwin-arm64.tar.gz
```

Compare the full hash with the line for the exact filename in `SHA256SUMS.txt`, ignoring letter case. Proceed only if they match.

## First installation

1. Check existing installations and sources. Run `codex plugin list --json` and `codex plugin marketplace list`, and look for `openglow-studio@openglow-local` and `openglow-local`. If the version is already enabled, confirm its registered source and check installed plugin files against `plugins/openglow-studio/resource-index.json` from the verified package. Different builds can share a version number. If both source and files match, proceed to “Open Studio.” If they differ, explain the difference and let the user choose whether to update.
2. Extract the entire package to a new, empty directory you can keep, for example `OpenGlow-Studio/<version>-<target>-<first 12 characters of the archive hash>` inside Documents. Preserve hidden files and executable permissions, including the bundled Node executable on Mac. In the extracted package root, check that `PLATFORM.json` has the requested `version` and the correct `target` (`win32-x64` or `darwin-arm64`). Stop before registering the package if either value differs.
3. Locate the directory containing both `.agents/plugins/marketplace.json` and `plugins/openglow-studio/`. Set the terminal's working directory to this location and run the following commands in order. Run the second command only after the first succeeds.

   ```text
   codex plugin marketplace add .
   codex plugin add openglow-studio@openglow-local
   ```

4. Run `codex plugin list --json` and verify the plugin ID, installed and enabled status, and version. Report the actual installation result and source directory. Keep the extracted directory after installation. If a command fails, keep the error message locally. When reporting the problem, identify the step that failed and remove personal paths, account details, and credentials from the message.

## Open Studio

If Codex requests a restart, ask the user to finish their current tasks, then quit and reopen the app normally. In the project the user wants to use for their images, start a new chat, open **OpenGlow Studio**, and click **Enter Studio**. Confirm that Studio actually opens before reporting a successful first launch.

## Update an existing installation

Verify the new archive against its release's `SHA256SUMS.txt`, then extract it into its own empty directory and check `PLATFORM.json` as described above. Once the user confirms the update, ask them to save their work and wait for running tasks to finish. Then back up the entire `.openglow-studio/` folder for each project they want to keep. On Windows, fully quit the Codex desktop app and perform the replacement from an external terminal to avoid locked files. If the user needs to take over, provide the actual new directory and commands before they quit the app.

1. Uninstall the old plugin with `codex plugin remove openglow-studio@openglow-local`.
2. Once that succeeds, remove the old source with `codex plugin marketplace remove openglow-local`.
3. Switch to the marketplace root inside the new extracted directory, then run the two installation commands and status check from “First installation.”
4. Open Codex normally and verify the new version using “Open Studio.”

If removal fails, check the actual plugin registration and installed files before deciding how to recover. Keep the old version’s extracted directory until the new version opens successfully in the working project.
