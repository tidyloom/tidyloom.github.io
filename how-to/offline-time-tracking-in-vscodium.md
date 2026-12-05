---
title: Offline time tracking in VSCodium, step by step
description: Set up offline time tracking in VSCodium with Local Time Ledger. Install the free extension, work as usual, and keep a private time log in a local file.
---

# Offline time tracking in VSCodium

This guide gets you from a clean VSCodium window to a private, offline record of your coding time, with no account.

## 1. Install the extension

Open the Extensions view and search for `tidyloom.local-time-ledger`, or see the [install notes](../docs/install.html). Confirm the publisher is tidyloom.

## 2. Open a project and work as usual

Open a workspace folder. Edit a file, move around, save, or use the terminal. After a short stretch of activity, the status bar shows today's total. Hover it for this project today and this week. Click it to open the Markdown report.

There is no start or stop button. Time is recorded for the open workspace while the window is focused and you are active.

## 3. Confirm the data stays local

Run `Local Time Ledger: Open Data Folder`. You should see a `ledger-YYYY-MM.jsonl` file and a `FORMAT.txt` note. Those files never leave the machine. The extension makes no network call unless you later paste a Pro license key and confirm the check. See [Privacy and network use](../privacy.html).

## 4. Adjust idle detection if you need to

The default idle limit is 5 minutes. Change `localTimeLedger.idleMinutes` if that is too short or too long. Time also stops when the window loses focus. Use Pause Tracking if you want the window focused but not counted. Details: [How idle detection works](../docs/idle-detection.html).

## 5. Read the report

Run `Local Time Ledger: Show Report` for today, this week and the last 30 days, broken down by project, language and day. The free edition stops the views at 30 days. The files themselves stay on disk, so you can still open older months by hand.

That is a complete offline setup. You can keep using it this way for as long as you want.

<div class="pro-box">

Optional: if you later want CSV or printable timesheets, or a session editor, see [What Pro adds](../what-pro-adds.html).

</div>
