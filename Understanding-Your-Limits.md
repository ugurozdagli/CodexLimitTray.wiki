# Understanding your limits

## Remaining versus used

CLT shows **remaining**, not consumed, percentages. If the service reports 28% used, the display shows 72% remaining. Fractional remaining values are rounded down and values are bounded to 0–100.

English writes **72%**; Turkish writes **%72**. These mean the same thing.

| Remaining | Display color |
| --- | --- |
| Above 35% | Green |
| 16–35% | Amber |
| 0–15% | Red |

These colors are independent of editable notification thresholds.

## Quota windows

Accounts can expose different windows. Five-hour and weekly windows are common examples, not promises for every account. CLT reads the duration supplied by Codex rather than assuming that the second window is always weekly. Unknown durations use a neutral label. A missing window is not invented or shown as zero remaining.

The panel can show multiple returned limit buckets. The taskbar widget follows the main Codex bucket's available primary/secondary windows. CLT does not currently provide a widget limit picker, a credit ledger, or support every provider-specific field.

## Reset times

Dates use local time. The widget can show the date/time, a compact countdown, or no reset details in Detailed view. The panel includes a longer countdown. Expired countdowns wait for a new server reading; CLT does not refill quota itself or guess recovery.

A limit reset does not necessarily reset every other window. Session and weekly allowances can be independently constrained.

## Freshness

Healthy usage polling runs every **60 seconds**. The panel and widget clock text also update between fetches. After failures, automatic retries back off up to five minutes. Manual refreshes have a short ten-second cooldown, and resuming Windows requests a controlled refresh.

Data older than three minutes, or a failed fetch, is not presented as current. A dash or outdated label is different from 0% remaining.

## What CLT cannot tell you

A percentage is not a guaranteed number of prompts, minutes of coding, tokens, or dollars. General ChatGPT chat/image allowances and API billing balances are different from the Codex subscription limits returned here. CLT currently has no usage-history chart or cost estimate.

For connection problems, see [Troubleshooting and FAQ](https://github.com/ugurozdagli/CodexLimitTray/wiki/Troubleshooting-and-FAQ).