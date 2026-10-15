# Troubleshooting and FAQ

## I see a dash instead of usage

Open Codex and confirm that your ChatGPT account is signed in. Check the connection, then choose Refresh now. API-key billing may not return subscription quota windows. Missing data is never assumed to mean zero usage.

CLT first looks for the desktop app's local codex.exe, then searches PATH. If discovery fails, an advanced user can set **CLT_CODEX_PATH** to the absolute path of a trusted codex.exe and restart CLT. Do not point it to an untrusted executable.

## The widget is missing

Check **Two-line taskbar widget** in the context menu, exit full-screen content, and check your selected display. An unavailable selected display/taskbar falls back to primary. The fallback icon may be inside the Windows **^** overflow menu.

Choose Reset widget position if it was moved out of a useful area. Unlock it before dragging. If Explorer has just restarted, allow a moment for position recovery. If it remains missing, exit and relaunch CLT and include the steps in a bug report.

## It overlaps buttons, the clock, or another widget

CLT uses a transparent overlay; Windows does not reserve taskbar space for it. Move it into a clear area, use Simple view or smaller text, and adjust/reset its position. Transparent outer margins should pass clicks through. Report any invisible area that blocks taskbar controls.

## The panel is English, or I want Turkish

CLT follows Windows display language. Turkish selects Turkish; all other languages select English. Regional format alone does not change the UI language. Restart CLT after changing the display language.

## Notifications do not arrive

Enable them in Settings and check Windows notification permissions/Focus settings. The first reading is intentionally silent. Old Codex versions may not supply account-continuity or replenishment-permission information. See [Notifications](https://github.com/ugurozdagli/CodexLimitTray/wiki/Notifications) for the exact conditions.

## Startup launches an old version

Exit it, run the intended new copy, then turn Start with Windows off and on. Startup points to one executable path, not to the latest release automatically.

## Settings will not close in v1.4.0

Update to **v1.4.1 or newer**. The patch explicitly fixes close and Cancel handling. Exit CLT before replacing the EXE.

## Windows says the publisher is unknown

Published EXEs are currently unsigned. Check the official repository, manifest, and build attestation; do not disable security protections. These checks do not guarantee safety or replace Windows publisher signing. See [Privacy and Security](https://github.com/ugurozdagli/CodexLimitTray/wiki/Privacy-and-Security).

## Reporting a useful bug

Include Windows version, CLT/Codex versions, display scaling and monitor layout, selected view, and exact reproduction steps. Use fictional demo screenshots where possible. Remove tokens, account identifiers, personal paths, unrelated desktop content, and raw authentication files.

Report ordinary bugs through [Issues](https://github.com/ugurozdagli/CodexLimitTray/issues). For vulnerabilities, follow the repository's [security policy](https://github.com/ugurozdagli/CodexLimitTray/blob/main/SECURITY.md).