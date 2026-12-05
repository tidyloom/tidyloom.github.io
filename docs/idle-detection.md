---
title: How Local Time Ledger idle detection works
description: Local Time Ledger counts time only while you are active in a focused window. Idle time is not counted. You can change the idle limit or pause tracking.
---

# How idle detection works

Local Time Ledger counts time only while you are active in a focused editor window.

Activity includes editing, moving the cursor, scrolling, saving, switching files, using the terminal, or starting a debug session. You do not start or stop a timer.

## The idle limit

If there is no activity for 5 minutes, the current stretch ends at your last activity. Idle time is never counted. You can change the limit with the `localTimeLedger.idleMinutes` setting (from 1 to 60).

Time also stops when the editor window loses focus, for example when you switch to a browser.

## Pause and resume

Use `Local Time Ledger: Pause Tracking` when you want to leave the window focused but not count the time, and `Local Time Ledger: Resume Tracking` when you are back.

## If a stretch looks wrong

The free edition keeps the last 30 days in the report, and you can edit the JSON Lines files by hand. The optional Pro edition adds a session editor so you can correct, split, merge or delete a recorded session without editing files. See [What Pro adds](../what-pro-adds.html).
