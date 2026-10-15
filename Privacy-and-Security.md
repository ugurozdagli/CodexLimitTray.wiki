# Privacy and security

CLT uses the Codex installation and signed-in session of the person running it. No maintainer account or shared authentication is included.

## Local data

| Data | Handling |
| --- | --- |
| Current percentages, durations, reset times, plan/limit labels | Current snapshot in memory |
| Account continuity for alerts | A one-way SHA256 fingerprint in memory; raw account ID is not retained in the usage model |
| Notification baseline | Memory only; reset on restart/errors/account changes |
| Appearance and notification preferences | Local settings.json and previous-copy settings.json.bak |
| Selected monitor | Saved as a monitor identity with other preferences |
| Optional startup | Current-user Windows Run entry containing the executable path |

Preferences live in **%LOCALAPPDATA%\CodexLimitTray**. There is no CLT usage-history database or telemetry endpoint.

## Authentication and connections

CLT does not directly open Codex's auth.json, ask for a password/API key, or store authentication tokens. It requests usage through a short-lived local Codex app-server process. Codex manages authentication and service connections under its own configuration.

On that connection CLT sends initialization and rate-limit-read messages, rejects unsolicited tool requests, and closes the helper afterward. It does not start a model turn or open a network listener.

A manual **Check for updates** request contacts GitHub's public Releases API with the app version. GitHub receives ordinary connection metadata such as your IP address. No quota/account information is sent. Opening the release page uses your default browser.

## Verify a download

Download the EXE or ZIP and **SHA256SUMS.txt** from the same [official release](https://github.com/ugurozdagli/CodexLimitTray/releases/latest). In PowerShell, using the filename you actually downloaded:

```powershell
Get-FileHash .\CodexLimitTray-v1.4.1-win-x64.exe -Algorithm SHA256
```

Compare the complete hash with its line in the manifest. If you use the official GitHub CLI, you can also check the build provenance:

```powershell
gh attestation verify .\CodexLimitTray-v1.4.1-win-x64.exe --repo ugurozdagli/CodexLimitTray
```

Public release EXEs/ZIPs receive GitHub build attestations. Local development builds do not. Review the repository, source commit, and workflow reported by verification.

A checksum checks integrity against a manifest. An attestation records build provenance. Neither is a guarantee of safety or a Windows code-signing certificate; the executable is currently unsigned.

## Diagnostics and removal

Explicit diagnose/preview commands can write usage/reset details or images to a chosen file. Error text can include local paths. Review outputs before sharing. Never publish auth.json, the .codex directory, tokens, or raw server output.

To remove CLT, disable Start with Windows, exit it, remove its application folder, and optionally remove its local app-data folder. CLT does not sign you out of Codex or delete Codex's files.

The canonical policies are [PRIVACY.md](https://github.com/ugurozdagli/CodexLimitTray/blob/main/PRIVACY.md) and [SECURITY.md](https://github.com/ugurozdagli/CodexLimitTray/blob/main/SECURITY.md). Follow the security policy for private vulnerability reporting. CLT runs with ordinary user permissions; it is not a sandbox or a claim of zero vulnerabilities.