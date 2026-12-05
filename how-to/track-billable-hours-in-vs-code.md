---
title: Track billable hours in VS Code or Cursor
description: Track billable hours in VS Code or Cursor with Local Time Ledger. Read hours from the report, then build a timesheet by hand or with the free spreadsheet.
---

# Track billable hours in VS Code or Cursor

This guide shows how to get billable hours from a VS Code-compatible editor using the free Local Time Ledger extension and, if you want, the free timesheet spreadsheet. You do not need a Pro license.

## 1. Install the extension

Local Time Ledger is published on [Open VSX](https://open-vsx.org/extension/tidyloom/local-time-ledger). The extension id is `tidyloom.local-time-ledger`, and the publisher is tidyloom.

- In Cursor, Windsurf (Devin Desktop) or VSCodium, open the Extensions view, search for that id, and install it. More detail: [Install in Cursor, Windsurf and VSCodium](../docs/install.html).
- In VS Code, download the `.vsix` from the [GitHub releases](https://github.com/tidyloom/local-time-ledger/releases) page and install it from a VSIX file. Check the sha256 on that release against the file you downloaded.

There is no account and no sign up. Tracking starts for the open workspace as soon as you begin work.

## 2. Track time on the project you will invoice

Open the workspace for that project. Edit, move around, save, or use the terminal as you normally would. After a short stretch of activity, the status bar shows today's total. Hover it for this project today and this week. Click it to open the Markdown report.

Time is recorded while the window is focused and you are active. If you switch to a browser, or if there is no activity for 5 minutes, that stretch ends at your last activity. Use `Local Time Ledger: Pause Tracking` when you want the window focused but the time should not be billed, then `Local Time Ledger: Resume Tracking` when you are back. Details: [How idle detection works](../docs/idle-detection.html).

## 3. Read the hours from the report

Run `Local Time Ledger: Show Report`. The free edition shows today, this week and the last 30 days, broken down by project, language and day. Use those totals as the hours you will invoice for that period.

If you need a day-by-day table, run `Local Time Ledger: Open Data Folder` and read the `ledger-YYYY-MM.jsonl` file. [Where your data is stored](../docs/data-location.html) describes the line format. [Turn editor time into a billable timesheet](turning-editor-time-into-a-billable-timesheet.html) walks through building that table by hand.

## 4. Put the hours on a timesheet

You can copy the report totals into your own invoice.

You can also use the free [Freelance timesheet and billable hours](https://tidyloomdev.gumroad.com/l/fgilbo?utm_source=site&utm_medium=own&utm_campaign=freelance-timesheet-and-billable-hours) spreadsheet. It works on its own in Excel and Google Sheets: add your clients and rates, log hours per day and project, and get a monthly total per currency. Currencies are never added together. If some time was unpaid, log it as hours and put 0 in the billable hours column for those rows.

That is a complete path from editor time to billable hours, with no license key.

<div class="pro-box">

Optional: Local Time Ledger Pro exports a timesheet as CSV, Markdown or printable HTML, with clients, rates and billable tags already applied. The spreadsheet note says that Pro CSV export pastes straight in. Details and the license check are on [What Pro adds](../what-pro-adds.html).

</div>
