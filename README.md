<div align="center">

<img src="docs/assets/hero.svg" width="100%" alt="Nivora: see every connection on your Mac. Which app talks to what, over which interface.">

[![Release](https://img.shields.io/github/v/release/zyvorai/nivora?label=release&color=0071e3)](https://github.com/zyvorai/nivora/releases)
[![License: Zyvor Production Licence v2.0](https://img.shields.io/badge/license-Zyvor_Production_Licence_v2.0-0071e3)](LICENSE)

[Quickstart](#quickstart) &nbsp;·&nbsp; [Download](https://github.com/zyvorai/nivora/releases/latest) &nbsp;·&nbsp; [Website](https://zyvorai.github.io/nivora/) &nbsp;·&nbsp; [Documentation](https://zyvorai.github.io/nivora/docs/)

</div>

<p align="center"><b>Know what your Mac is talking to, without sending that answer anywhere.</b></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ux/native-dark-flows.png">
  <img alt="The Flows pane of the native app, showing connections from simulated demo data." src="docs/ux/native-light-flows.png">
</picture>

*The screenshot is the native app on simulated telemetry (demo data).*

<a id="download-trial"></a>

## Quickstart

1. Download the DMG from the [latest release](https://github.com/zyvorai/nivora/releases/latest). The release notes list its SHA-256; compare it with `shasum -a 256 Nivora-*.dmg`. The app needs macOS 15 or later on Apple silicon, is signed with our Apple Developer ID and notarized.
2. Drag Nivora to Applications and open it. [Install](docs/INSTALL.md)
3. The app runs without a key. For a 30-day trial key, email **sales@zyvor.dev** and enter it under **Nivora > Licence…**

## What you get

<table>
<tr>
<td width="33%" valign="top">

**Applications and flows**

Traffic grouped by app with live rates; each connection with protocol, endpoint, state, interface and RTT.

</td>
<td width="33%" valign="top">

**Health**

A 0-100 score from route, DNS, latency, interfaces and safety, each part explained, with a local, offline investigator.

</td>
<td width="33%" valign="top">

**Time Machine**

DNS, VPN, listener, interface and traffic-spike events, stored locally in SQLite.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Insights and alerts**

A per-app trust score from visible checks; alerts for exposed services and DNS or tunnel surprises. They explain and never block.

</td>
<td width="33%" valign="top">

**Exports**

CSV, JSON or NDJSON, with optional redaction of private IPs, MACs, SSID and hostname.

</td>
<td width="33%" valign="top">

**FluxVM**

When FluxVM is running, its VMs and sandboxes appear beside host traffic.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**Private by design**

No account, no cloud, no telemetry upload, no payloads. Nothing is blocked unless you say so.

</td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

**Limit:** the notarized build has no content filter or capture helper (Apple's NetworkExtension entitlement is not available to us), so per-app attribution uses the built-in collector. See [NetworkExtension](docs/NETWORKEXTENSION.md).

## How it works

```mermaid
flowchart LR
  C["Collectors<br/>nettop, lsof, macOS network state,<br/>FluxVM, NetworkExtension when entitled"] --> N[Normalized flows]
  N --> I["Health, diagnosis,<br/>behaviour, exposure, alerts"]
  I --> S[("Local SQLite history")]
  S --> U["Mac app, API,<br/>command line, MCP"]
```

Details: [Architecture](docs/ARCHITECTURE.md). The notarized build uses the built-in collector (see the limit above).

## Documentation

| Topic | Pages |
|---|---|
| Start | [Install](docs/INSTALL.md) · [Website](https://zyvorai.github.io/nivora/) |
| Reference | [API, command line and MCP](docs/API.md) · [Architecture](docs/ARCHITECTURE.md) |
| Features | [Packet capture](docs/CAPTURE.md) · [NetworkExtension](docs/NETWORKEXTENSION.md) · [FluxVM](docs/FLUXVM.md) · [Widget and Shortcuts](docs/WIDGETS.md) |
| Project | [Changelog](CHANGELOG.md) · [Security](SECURITY.md) |

## Licence

**Free** on up to 3 nodes for your own use, production included.\
**Free to evaluate** for 60 days on any number of nodes (not for production).\
**Anything else** needs a paid order: [pricing](https://zyvor.dev/pricing) · sales@zyvor.dev

Covered by the [Zyvor Production Licence v2.0](LICENSE) with the
[Free Use Addendum](FREE-USE-ADDENDUM.md). Those files are the terms; this is a summary.
Earlier releases keep the licence they shipped with.

The app runs without a key; for a 30-day trial key write to sales@zyvor.dev. No data is lost when it ends. Earlier paid purchases keep their perpetual licence and need no key. Commercial licence terms: [docs/COMMERCIAL-LICENSE.md](docs/COMMERCIAL-LICENSE.md).
