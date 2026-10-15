# Appearance and settings

Open the panel's **gear** button, or right-click the widget/tray icon and choose **Settings**. Press **Save** to apply preferences. Cancel or the close button leaves the edited controls unapplied.

<img src="https://raw.githubusercontent.com/ugurozdagli/CodexLimitTray/v1.4.1/docs/images/settings.png" alt="English CLT settings" width="520" />

## Available settings

| Setting | Behavior |
| --- | --- |
| Widget view | Simple shows compact duration labels and remaining percentages. Detailed adds longer labels and optional reset information. |
| Panel theme | Dark, Light, or System. The original dark theme is the default. |
| Widget text size | Small, Normal, or Large. Widget bounds grow with the text. This setting affects the taskbar widget, not the whole panel. |
| Reset in Detailed view | Date and time, Countdown, or Hidden. Simple view stays compact. |
| Display | Follow the primary display, or select one detected monitor. |
| Low-quota notifications | Enable editable warning and critical remaining-percentage thresholds. |
| Quota replenished notification | Enable notices for a backend-confirmed replenishment. |
| Start with Windows | Register or remove startup for your current Windows user. |

## Theme and contrast

The panel follows your chosen theme. The widget follows the Windows taskbar theme independently so its text remains readable. Changing panel theme does not change Windows settings.

<img src="https://raw.githubusercontent.com/ugurozdagli/CodexLimitTray/v1.4.1/docs/images/usage-panel-light.png" alt="Light panel with fictional usage" width="360" />

## Placement

Drag the widget horizontally while it is unlocked. The context menu includes **Lock widget position** and **Reset widget position**. CLT overlays the taskbar; Windows does not reserve space for it. Move it to a clear area if another taskbar button overlaps.

Only one selected horizontal taskbar is used at a time. A saved monitor choice is retained; if its screen or taskbar is unavailable, CLT falls back to the primary taskbar. Full-screen content on that screen can hide the widget. Normal maximized windows are treated separately.

Primary-display behavior and fallback were checked locally. Mixed-DPI multi-monitor, Remote Desktop, Windows 10, vertical taskbars, and native ARM64 still need wider testing or are outside the verified target.

## Language and saved preferences

Turkish Windows display language selects Turkish; other display languages select English. Regional number/date settings do not choose the UI language. Restart CLT after changing Windows display language.

Preferences stay in **%LOCALAPPDATA%\CodexLimitTray\settings.json**, with a previous-copy **settings.json.bak**. They remain separate from the EXE and Codex authentication. See [Updating CLT](https://github.com/ugurozdagli/CodexLimitTray/wiki/Updating-CLT).