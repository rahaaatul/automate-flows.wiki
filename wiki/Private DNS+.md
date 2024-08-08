# Introduction

> **Enable Private DNS and change the host using a QS tile.**

- [Introduction](#introduction)
  - [Features](#features)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [Configuration](#configuration)
    - [Adding DNS'](#adding-dns)
    - [Removing DNS'](#removing-dns)
  - [Troubleshoot](#troubleshoot)

## Features

- Tap to enable/disable Private DNS.
- Long press to get a list of DNS hosts to set.

## Requirements

- Android 9 or later.
- Permissions:
  - Modify System Settings.
  - Ignore Battery Optimizations.
- Empty Tile added in Quick Switcher.

## Installation

1. Download [Private DNS+](https://llamalab.com/automate/community/flows/48530) from Automate community.
2. Add one empty Automate QS Tile.
3. Start flow.

## Configuration

> [!TIP]
>
> - We are using `key`:`value` solution for `title`:`host`.
> - Title is used to show DNS name and Host is to set the DNS.

You'll see this code snippet in `block 2`:

```sh
{"Adguard": "dns.adguard-dns.com", 
"Cloudflare": "one.one.one.one", 
"Google DNS": "dns.google", 
"Quad9": "dns.quad9.net"}
```

### Adding DNS'

> [!IMPORTANT]
>
> - Make sure the `key`:`value` pairs are seperated by `,` commas.
> - Last `key`:`value` should not contain `,` commas at the end.

1. Add a pair like `"NextDNS":"9****b.dns.nextdns.io"` after/before any `key:value` pair; it may look like this:

    ```diff
    - {"Adguard": "dns.adguard-dns.com", "Cloudflare": "one.one.one.one", "Google DNS": "dns.google", "Quad9": "dns.quad9.net"}
    + {"Adguard": "dns.adguard-dns.com", "Cloudflare": "one.one.one.one", "Google DNS": "dns.google", "NextDNS":"9****b.dns.nextdns.io", "Quad9": "dns.quad9.net"}
    ```

2. Save and start the flow. You should now have `Adguard DNS`, `Cloudflare DNS`, `Google DNS`, `Next DNS` & `Quad9 DNS`.

### Removing DNS'

1. Select the DNS you want to remove; let's select `Google DNS` for example.
2. Delete `"Google DNS": "dns.google",` including commas since it's before another `key`:`value` pair. It should look like this:

    ```diff
    - {"Adguard": "dns.adguard-dns.com", "Cloudflare": "one.one.one.one", "Google DNS": "dns.google", "Quad9": "dns.quad9.net"}
    + {"Adguard": "dns.adguard-dns.com", "Cloudflare": "one.one.one.one", "Quad9": "dns.quad9.net"}
    ```

3. Save and start the flow. You should now have `Adguard DNS`, `Cloudflare DNS` & `Quad9 DNS`.

## Troubleshoot

Found an issue? Report [here](https://github.com/rahaaatul/automate-flows/issues/new/choose).
