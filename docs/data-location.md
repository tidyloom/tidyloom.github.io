---
title: Where Local Time Ledger stores your time data
description: Local Time Ledger stores every record in plain JSON Lines files on your machine. Open the data folder, back up the files, and read what each line contains.
---

# Where your data is stored

Every record stays on your machine in a folder of plain JSON Lines files, one file per month, named `ledger-YYYY-MM.jsonl`. The same folder has a `FORMAT.txt` note that describes the line format.

## Open the folder

Run `Local Time Ledger: Open Data Folder`. The command reveals the current month's file in your file manager.

The folder lives in the editor's global storage for this extension on this machine. It is not synced, and nothing in it is sent anywhere.

## What a line looks like

Each line is one JSON object with a start and end in UTC, a project name (the workspace name, unless you set `localTimeLedger.projectName`) and a language id. Optional fields may include a note, a client label and a billable tag if you added them later. Lines that cannot be read are skipped, so a hand edit never breaks the extension. Overlapping lines are counted once.

You may copy, delete or back up these files at any time. A simple backup is to copy the folder to another disk or into a repository you already keep private.

## History window

The free edition shows the last 30 days in the Time Ledger panel and the report. Files older than that stay on disk. They are included in the views if you use the optional Pro all-time history. See [What Pro adds](../what-pro-adds.html).
