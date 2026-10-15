# Notifications

CLT can warn when quota runs low and report confirmed replenishment. Both options are **off by default**. Open Settings to enable either one independently.

## Low-quota alerts

Default thresholds are **20% remaining** for Warning and **5% remaining** for Critical. You can edit both; Critical must be lower than Warning.

Alerts fire when a fresh live reading crosses a threshold downward. Each threshold is delivered once per tracked limit window; small percentage fluctuations around it do not repeatedly notify. If a reading crosses both thresholds, CLT uses the critical notice for that window. Multiple window notices from a refresh are grouped.

The green/amber/red display colors have their own fixed boundaries and do not move when you edit notification thresholds.

## Replenishment alerts

A countdown reaching zero is not proof that usage is available again. CLT waits for a new live response. The replenishment notice requires all of these:

- Continuity of the same account, plan, and comparable limit window.
- The previously reported reset time has passed and the new reset time is later.
- Remaining quota has increased by at least **10 percentage points**.
- Codex explicitly confirms permission for ordinary included usage.

Missing permission is not treated as permission. A percentage correction within the same reset window does not trigger a replenishment notice.

## Why the first reading is silent

Launching CLT, changing notification settings, switching accounts, a fetch failure, or an observation gap longer than three minutes establishes a fresh baseline. The first reading after that baseline is silent, even if it is already low. CLT does not compare across app restarts or report replenishments that happened while it was closed.

Notifications require account-continuity information from Codex. Older Codex versions can still provide usage while not providing enough information for safe alerts. Update Codex if needed.

## If nothing appears

1. Check the relevant option in Settings and save it.
2. Make sure CLT is running and receiving live usage.
3. Allow notifications in Windows and check Focus/Do Not Disturb settings.
4. Remember that the first reading and repeated same-threshold readings are intentionally silent.
5. For replenishment, wait for server confirmation, not just the local countdown.

Notices are evaluated locally from the existing usage refreshes. There is no extra notification backend, polling loop, or stored account identifier. See [Privacy and Security](https://github.com/ugurozdagli/CodexLimitTray/wiki/Privacy-and-Security).