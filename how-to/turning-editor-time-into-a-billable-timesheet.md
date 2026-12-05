---
title: Turn editor time into a billable timesheet
description: Turn a week of Local Time Ledger records into a billable timesheet using the files on your machine. You do not need a Pro license for this method.
---

# Turn editor time into a billable timesheet

This guide turns a week of local editor records into a billable timesheet you can put on an invoice, using only the files on your machine. You do not need a Pro license for this method.

## 1. Get a week of tracked time

Install Local Time Ledger and work in your usual workspace for the week you want to bill. See [Offline time tracking in VSCodium](offline-time-tracking-in-vscodium.html) if you are starting from scratch.

## 2. Open the month file

Run `Local Time Ledger: Open Data Folder` and open the `ledger-YYYY-MM.jsonl` file for that month in any text editor or spreadsheet tool that can read JSON Lines. Each line has a `start` and `end` in UTC, plus `project` and `language`.

## 3. Keep one row per day and project

For each line in the range you are billing:

1. Convert `start` and `end` to your local time zone.
2. Split a line that crosses midnight onto both days, using local midnight as the cut.
3. Add the duration in minutes. If two lines overlap in the same window of time, count the overlap only once.
4. Group by local date and by project.

You now have a table of date, project, hours and minutes. Hours for invoices are usually decimal hours, for example 90 minutes as 1.50.

## 4. Add client, rate and amount

Add a client name and an hourly rate per project from your own records. Amount is billable minutes divided by 60, times the rate, rounded the way you already invoice (many people bill to the nearest minute). Keep currencies separate. Do not add a USD line and a EUR line into one total.

If some time was unpaid (research, fixes you do not charge for), leave it in the total hours column and put 0 in the billable hours column for those rows.

## 5. Check the result against the report

Run `Local Time Ledger: Show Report` and compare today's or this week's totals with your table. If a stretch looks wrong, edit the JSON Lines file (broken lines are skipped) or use Pause next time. [Where your data is stored](../docs/data-location.html) describes the format.

<div class="pro-box">

Optional: Local Time Ledger Pro exports this table for you as CSV, Markdown or printable HTML, with clients, rates and billable tags already applied. Details and the license check are on [What Pro adds](../what-pro-adds.html).

</div>
