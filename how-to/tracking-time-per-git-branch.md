---
title: Track coding time per git branch in your ledger
description: Estimate coding time per git branch from your local ledger files and git history. The method works with the free edition and stays on your machine.
---

# Track coding time per git branch from your local ledger

This guide shows how to estimate coding time per git branch using the local ledger files and your repository history. It works with the free edition. It does not send any data anywhere.

## What you need

- A workspace that is a git repository
- Local Time Ledger already recording time for that workspace (see [Offline time tracking in VSCodium](offline-time-tracking-in-vscodium.html))
- The month file from `Local Time Ledger: Open Data Folder`

## 1. Read the ledger intervals

Each line in `ledger-YYYY-MM.jsonl` is a stretch with a UTC `start` and `end` and a `project` name. Convert those times to your local zone, or keep them in UTC and do the same for git.

## 2. Read when you were on each branch

In the repository, a command such as `git reflog --date=iso-strict --pretty='%gd %gs %gD'` (or a log of checkouts) shows when you switched branches on this machine. You can also use `git log --all --pretty='%H %ci %D'` if you only care about commits.

Build a list of intervals: from each checkout or commit, the current branch holds until the next checkout.

## 3. Intersect the two lists

For each ledger stretch, find the branch intervals that overlap it. Split the stretch at the branch switch, then add the minutes to that branch. Overlapping ledger lines should still be counted once, the same way the report does.

Sessions recorded when the folder was not a git repo, or when `HEAD` was detached, will not have a clean branch name. Keep those in a separate "unknown" or "detached" bucket rather than guessing.

## 4. Present the result

Group by branch, and optionally by day or by project, and write decimal hours. This is enough to answer questions such as "how much time did I spend on `feat/invoice` this week?"

Keep this spreadsheet or script next to your private backups. Do not commit ledger files to a public repository if they contain client names or notes.

<div class="pro-box">

Optional: if you also want CSV timesheets, clients and rates, or a session editor, see [What Pro adds](../what-pro-adds.html).

</div>
