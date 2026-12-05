---
title: Install Local Time Ledger in Cursor or VSCodium
description: Install Local Time Ledger from Open VSX in Cursor, Windsurf or VSCodium, or from a VSIX file. The extension id is tidyloom.local-time-ledger.
---

# Install in Cursor, Windsurf and VSCodium

Local Time Ledger is published on [Open VSX](https://open-vsx.org/extension/tidyloom/local-time-ledger). Cursor, Windsurf (Devin Desktop) and VSCodium install extensions from that registry. The extension id is `tidyloom.local-time-ledger`.

## VSCodium

1. Open the Extensions view.
2. Search for "Local Time Ledger".
3. Confirm the publisher is tidyloom and the id is `tidyloom.local-time-ledger`.
4. Install and reload if asked.

If the Open VSX marketplace is not already enabled, follow the VSCodium docs for adding Open VSX, then search again.

You can also download the `.vsix` from the [GitHub releases](https://github.com/tidyloom/local-time-ledger/releases) page and install it from a VSIX file. Check the sha256 on that release against the file you downloaded.

## Cursor

1. Open the Extensions view.
2. Search for "Local Time Ledger" or the id `tidyloom.local-time-ledger`.
3. Install the extension published by tidyloom.

Cursor's extension API is compatible with the VS Code range this extension declares (`^1.126.0`).

## Windsurf (Devin Desktop)

1. Open the Extensions view.
2. Search Open VSX for `tidyloom.local-time-ledger`.
3. Install and reload if asked.

## After install

The status bar shows today's total once the window is focused and you start editing. There is no account and no sign up. Tracking starts for the open workspace as soon as you begin work.

For a first session walkthrough, see [Offline time tracking in VSCodium](../how-to/offline-time-tracking-in-vscodium.html).
