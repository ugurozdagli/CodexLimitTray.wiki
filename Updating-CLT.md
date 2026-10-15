# Updating CLT

## Check the installed version

The usage panel and Settings show the installed version. Choose **Check for updates** in Settings or the context menu to compare it with this repository's latest public GitHub release.

The check runs only when requested. It sends an ordinary version/API request to GitHub, without quota or account information. If a newer version is available, CLT asks before opening its release page in your browser. It does not download or execute an updater.

## Replace a portable copy

1. Download the new Windows x64 EXE or ZIP from [Releases](https://github.com/ugurozdagli/CodexLimitTray/releases/latest).
2. [Verify its download](https://github.com/ugurozdagli/CodexLimitTray/wiki/Privacy-and-Security#verify-a-download).
3. Right-click the running CLT icon/widget and choose **Exit**. Starting a second copy while the old one is running opens the old instance.
4. Replace the old EXE at its permanent location. For a ZIP, extract the new package first.
5. Run the new EXE and check its displayed version.

If you change the executable's path or filename while using **Start with Windows**, disable and re-enable that option from the new copy to update the startup path. Keeping a stable filename such as **CodexLimitTray.exe** in a permanent folder makes future replacement easier.

## Your preferences

Display, position, theme, monitor, and notification preferences live outside the application folder at **%LOCALAPPDATA%\CodexLimitTray**. Replacing the EXE preserves them. Writes use atomic replacement with a previous-copy backup; a corrupt primary settings file can fall back to that backup.

CLT does not bundle, migrate, or replace your Codex login files.

## Which update do I need?

A new CLT feature or bug fix requires the new EXE. A documentation-only change or a GitHub build-tool update does not by itself change the version already running on your PC. Use release notes to see whether a new application build was published.

**v1.4.1** includes the v1.4 settings/notification features and fixes the Settings close/Cancel buttons. Prefer it over v1.4.0. Read the [changelog](https://github.com/ugurozdagli/CodexLimitTray/blob/main/CHANGELOG.md) for later changes.