<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/social/nivora-banner-dark.png">
  <img src="docs/social/nivora-banner-light.png" width="840" alt="Nivora: see every connection on your Mac. Which app talks to what, over which interface.">
</picture>

[![Release](https://img.shields.io/github/v/release/zyvorai/nivora?label=release&color=0071e3)](https://github.com/zyvorai/nivora/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/nivora/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/nivora/) &nbsp;·&nbsp; [Documentation](https://zyvorai.github.io/nivora/docs/)

</div>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/native-dark-flows.png">
  <img alt="The Flows pane of the native app, showing connections from simulated demo data." src="docs/ux/native-light-flows.png">
</picture>

*The screenshot is the native app on simulated telemetry (demo data).*

<a id="download-trial"></a>

## Quickstart

1. Download the DMG and its `.sha256` checksum from the [latest release](https://github.com/zyvorai/nivora/releases/latest). The app needs macOS 15 or later on Apple silicon, is signed with our Apple Developer ID and notarized.
2. Drag Nivora to Applications and open it. [Install](docs/INSTALL.md)
3. The app runs without a key. For a 30-day trial key, email **sales@zyvor.dev** and enter it under **Nivora > Licence…**

## What you get

| Feature | What it does |
|---|---|
| **Applications and flows** | Traffic grouped by app with live rates; each connection with protocol, endpoint, state, interface and RTT. |
| **Health** | A 0-100 score from route, DNS, latency, interfaces and safety, each part explained, with a local, offline investigator. |
| **Time Machine** | DNS, VPN, listener, interface and traffic-spike events, stored locally in SQLite. |
| **Insights and alerts** | A per-app trust score from visible checks; alerts for exposed services and DNS or tunnel surprises. They explain and never block. |
| **Exports** | CSV, JSON or NDJSON, with optional redaction of private IPs, MACs, SSID and hostname. |
| **FluxVM** | When FluxVM is running, its VMs and sandboxes appear beside host traffic. |
| **Private by design** | No account, no cloud, no telemetry upload, no payloads. Nothing is blocked unless you say so. |

**Limit:** the notarized build has no content filter or capture helper (Apple's NetworkExtension entitlement is not available to us), so per-app attribution uses the built-in collector. See [NetworkExtension](docs/NETWORKEXTENSION.md).

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/INSTALL.md) · [Website](https://zyvorai.github.io/nivora/) |
| Reference | [API, command line and MCP](docs/API.md) · [Architecture](docs/ARCHITECTURE.md) |
| Features | [Packet capture](docs/CAPTURE.md) · [NetworkExtension](docs/NETWORKEXTENSION.md) · [FluxVM](docs/FLUXVM.md) · [Widget and Shortcuts](docs/WIDGETS.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) |

## Trial and licence

- The app runs without a key. For a 30-day trial key, email sales@zyvor.dev. No data is lost when it ends; after the trial, up to 3 devices are free for your own internal operations, production included, under the [Free Use Addendum](FREE-USE-ADDENDUM.md); any other continued use needs a commercial license beyond the free grants of the [Free Use Addendum](FREE-USE-ADDENDUM.md).
- **Licence:** INR 999 incl. 18% GST in India (about US$10 excl. tax outside India), one-time: https://zyvor.dev/buy#nivora. 30-day trial above. Prices: INR incl. 18% GST in India; US dollars excl. tax elsewhere (VAT, GST or sales tax added where applicable). Pay online by UPI, card or netbanking; international cards work (charged in rupees). Orders of USD 5,000 or more and quotes are invoiced in USD through Skydo. Custom pricing: contact sales@zyvor.dev. Earlier paid purchases keep their perpetual licence and need no key.
- Terms: [docs/COMMERCIAL-LICENSE.md](docs/COMMERCIAL-LICENSE.md). Licensed under the [Zyvor Production Licence v2.0](LICENSE). Under the [Free Use Addendum](FREE-USE-ADDENDUM.md), evaluation is free for 60 days on any number of nodes (no production use), and use on up to 3 nodes for your own internal operations, production included, is free; beyond that a paid Order is needed. See also [NOTICE](NOTICE).

## License

**Free, with no order** ([Nivora Free Use Addendum](FREE-USE-ADDENDUM.md)): evaluate on any number of nodes for 60 days (no production use), or run up to 3 nodes, production included. This applies where other text here says a paid order is needed.
