---
title: Track coding time in Cursor with no account
description: Track coding time in Cursor with Local Time Ledger and no account. Time stays in a local file on your machine. Install from Open VSX and read the report.
---

# Track coding time in Cursor with no account

This guide gets you from a clean Cursor window to a private coding time log that stays on your machine. There is no account and no cloud.

## 1. Install Local Time Ledger in Cursor

Cursor installs extensions from [Open VSX](https://open-vsx.org/extension/tidyloom/local-time-ledger).

1. Open the Extensions view.
2. Search for "Local Time Ledger" or the id `tidyloom.local-time-ledger`.
3. Confirm the publisher is tidyloom.
4. Install the extension and reload if asked.

Cursor's extension API is compatible with the VS Code range this extension declares (`^1.126.0`). More detail: [Install in Cursor, Windsurf and VSCodium](../docs/install.html).

## 2. Open a project and work as usual

Open a workspace folder. Edit a file, move around, save, or use the terminal. After a short stretch of activity, the status bar shows today's total. Hover it for this project today and this week. Click it to open the Markdown report.

There is no start or stop button. Time is recorded for the open workspace while the window is focused and you are active.

## 3. Confirm the data stays local

Run `Local Time Ledger: Open Data Folder`. You should see a `ledger-YYYY-MM.jsonl` file and a `FORMAT.txt` note. Those files never leave the machine. The extension makes no network call unless you later paste a Pro license key and confirm the check. See [Privacy and network use](../privacy.html).

## 4. Adjust idle detection if you need to

The default idle limit is 5 minutes. Change `localTimeLedger.idleMinutes` if that is too short or too long. Time also stops when the window loses focus. Use Pause Tracking if you want the window focused but not counted. Details: [How idle detection works](../docs/idle-detection.html).

## 5. Read the report

Run `Local Time Ledger: Show Report` for today, this week and the last 30 days, broken down by project, language and day. The free edition stops the views at 30 days. The files themselves stay on disk, so you can still open older months by hand.

That is a complete setup in Cursor, with no account.

<div class="pro-box">

Optional: if you later want CSV or printable timesheets, or a session editor, see [What Pro adds](../what-pro-adds.html).

</div>
