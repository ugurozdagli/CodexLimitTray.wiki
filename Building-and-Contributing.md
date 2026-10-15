# Building and contributing

CLT is a C# WinForms application targeting .NET 10 on Windows. The repository is MIT licensed. Use the [source repository](https://github.com/ugurozdagli/CodexLimitTray) and a Windows .NET 10 SDK for development.

## Build

```powershell
git clone https://github.com/ugurozdagli/CodexLimitTray.git
cd CodexLimitTray

# Requires the matching Windows Desktop Runtime on the target computer.
.\build.ps1

# Includes the runtime.
.\build.ps1 -SelfContained

# Creates a distribution EXE, documentation ZIP, and checksums.
.\package.ps1
```

There are no third-party NuGet package references; the SDK still restores Microsoft's runtime/framework packages. Generated release, distribution, bin, obj, and work folders do not belong in source commits.

## Validate

```powershell
$check = Start-Process .\release\CodexLimitTray.exe -ArgumentList '--self-test', 'checks.json' -Wait -PassThru
if ($check.ExitCode -ne 0) { throw 'Checks failed' }

# Fictional usage previews: no Codex login needed.
Start-Process .\release\CodexLimitTray.exe -ArgumentList '--demo-previews', 'work\demo-previews' -Wait
```

v1.4.1 has 116 offline checks covering parsing, localization, notification transitions, rendering, preferences, display fallback, and settings close controls. Run the checks for your change and inspect affected layouts. Mixed-DPI/multi-monitor/RDP behavior benefits from real-device testing.

Live smoke tests need your own installed/signed-in Codex. Never place credentials in CI or assume a maintainer account is available.

## Make a focused contribution

1. Describe the user-visible issue or improvement.
2. Keep the change small and explain the resulting behavior.
3. Preserve read-only Codex communication, clear unavailable states, and quiet taskbar defaults.
4. Run relevant checks and include validation details in the pull request.
5. Use fictional screenshots and remove personal information from reports.

English and Turkish UI are already supported. Translation work spans L10n.cs and bilingual L10n.Text calls. Additional languages, accessibility, monitor/scaling coverage, and Codex discovery resilience are welcome.

Keep preferences separate from credentials. Use process argument lists rather than shell-built Codex commands. New dependencies should solve a concrete need. For details, see [CONTRIBUTING.md](https://github.com/ugurozdagli/CodexLimitTray/blob/main/CONTRIBUTING.md); report vulnerabilities through [SECURITY.md](https://github.com/ugurozdagli/CodexLimitTray/blob/main/SECURITY.md).