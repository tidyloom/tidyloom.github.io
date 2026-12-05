---
title: Local Time Ledger privacy and network use
description: Local Time Ledger makes no network calls on its own. Your time data stays on your machine. The only exception is a Pro license check that you run yourself.
---

# Privacy and network use

Local Time Ledger makes no network calls on its own. It has no telemetry, no analytics, no crash reporting, no update checks and no background license checks. Your time data never leaves your machine unless you copy it yourself.

There is exactly one exception, and it only happens when you run it yourself.

**Pro activation sends the Pro product id and the license key you entered to api.gumroad.com, only when you run `Local Time Ledger: Enter Pro License Key` or `Local Time Ledger: Re-check Pro License`.**

That is one HTTPS POST request to `https://api.gumroad.com/v2/licenses/verify` with three form fields: `product_id`, `license_key` and `increment_uses_count` (true when you activate, false when you re-check, so a re-check does not use up a machine). The reply says whether the key is valid and whether the purchase was refunded, disputed or charged back. Nothing about your projects, files or tracked time is sent. If you never enter a key, the extension never makes a network call.

The shipped code is plain, readable JavaScript with no minification, so you can check this yourself.

See also [Where your data is stored](docs/data-location.html).
