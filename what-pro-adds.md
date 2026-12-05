---
title: What Pro adds for timesheets and history
description: What Local Time Ledger Pro adds: all-time history, timesheet export, clients and rates, session edits and billable tags, plus price and refund.
---

# What Pro adds

The free edition of Local Time Ledger is the full tracker: automatic tracking, idle detection, a status bar timer, today and this week views, and 30 days of history. It needs no key, has no time limit and shows no reminders. Nothing in the free edition will move behind the paywall.

Pro is optional. It adds tools for people who invoice from editor time.

## All time history

The Time Ledger panel and the report show every day you have tracked, not only the last 30 days. Older files already on disk are included.

## Timesheet export

`Export Timesheet (Pro)` writes a timesheet as CSV, Markdown or printable HTML. You pick a date range, all projects or one project, and a format. Each row is one day and one project, with decimal hours for invoices. The HTML page is self contained, so you can print it or save it as PDF from a browser.

## Clients and hourly rates

The `localTimeLedger.clients` setting maps a project to a client, an hourly rate and a currency. The timesheet then adds rates and amounts, billed per minute. Currencies are never added together. Projects without a rate stay listed as not priced. Rates live only in your settings.

## Manual session edits

`Edit Sessions (Pro)` lets you correct, split, merge or delete a recorded session, and add a note or a client label. `Undo Last Session Edit (Pro)` takes back the most recent edits, one at a time. Edits stay on your machine and use no network.

## Billable tags

You can mark a session billable, not billable, or back to the default. The timesheet then shows billable hours and billable amounts per client next to the total time. Untagged sessions follow the `localTimeLedger.billableDefault` setting, so older ledgers keep working.

## Price, refund and license check

Pro is a one-time purchase of 19 USD. One purchase covers up to 3 machines. Refunds are available within 14 days.

Gumroad sends a license key with the receipt. You paste it with `Enter Pro License Key`. To check the key, the extension sends the Pro product id and the key you entered to api.gumroad.com, once, after you confirm. Nothing else is sent, and nothing is sent at any other time. Your time data never leaves this machine. The 3 machine limit is checked when you first activate a key. Re-checks do not count as a new machine.

[Get Local Time Ledger Pro](https://tidyloomdev.gumroad.com/l/hsflch?utm_source=site&utm_medium=own&utm_campaign=local-time-ledger)
