# Nocturnet — Early Access

**Network ops toolkit for Starlink + mesh home networks. By Umbra Viscera.**

Know whether it's your router, your mesh, or your ISP — with a report you can hand to support. Windows 11. The corrected Early Access release is required to be read-only and to make no changes to your network settings. No telemetry.

> This repository hosts **release downloads, release notes, and the issue tracker only**. Source code is not published here.

> **Notice — v0.9.1-ea and v0.9.0-ea temporarily withdrawn (November 30, 2026).** See [Download status](#download-status) below.

---

## ⚠️ Early Access — please read

Nocturnet is early software that has not been through formal QA. The corrected Early Access release is required to be read-only and to make no changes to your network settings. It is intended to observe your network and report what it sees, not to scan other devices, and not to send data anywhere — there is no telemetry and no cloud upload.

Results are advisory and can be wrong. Verify before acting on them or before contacting your ISP.

**Windows 11 tested. Windows 10 and other versions are untested.**

Provided **"as is", without warranty of any kind**. All rights reserved — see [LICENSE](LICENSE).

Found a bug or wrong advice? [Open an issue](https://github.com/EnderzFury/nocturnet-releases/issues/new/choose).

---

## What's in Early Access v0.9 (home profile)

- Gateway / WAN / DNS reachability monitoring
- Filtered-vs-outage detection — won't call it an outage just because a router ignores ping
- Mesh handoff / gateway-flip observation
- Wi-Fi observation
- USB phone tether recognised as an uplink
- **Finish & report** — a summary you can hand to your ISP's support

**Labs — coming after testing:** scheduled scans, device discovery, Starlink dish module, traffic tools. These are not in v0.9.

## Download status

**No build is currently offered for download.**

**Nocturnet Early Access v0.9.1-ea has been temporarily withdrawn.** A user-confirmed network modification capability (an ARP cache reset, available after a confirmation prompt) was found in the build. That conflicts with the documented read-only Early Access scope, so the release was withdrawn on November 30, 2026, pending a corrected build. This is a temporary withdrawal, not the end of Early Access.

**If you downloaded v0.9.1-ea, please stop using it until a corrected release is published.** You can identify the affected build by its file name and hash:

| | |
|---|---|
| Affected file | `Nocturnet-EA-v0.9.1-Windows-x64.zip` |
| SHA-256 | `050623a087fe156c6b1a43bd39a91943c9bd0306007ad198fb92f774bbfab262` |

**Nocturnet Early Access v0.9.0-ea has been temporarily withdrawn as a precaution pending independent qualification.** This precautionary withdrawal does not mean that v0.9.0-ea has the same defect as v0.9.1-ea. You can identify the withdrawn build by its file name and hash:

| | |
|---|---|
| Affected file | `Nocturnet-EA-v0.9-Windows-x64.zip` |
| SHA-256 | `3ea0e647f23be1e34e789f9033a15399bf6356b60f8ee416defb6e91ee1b381b` |

A corrected release will be announced here after independent verification. Questions or reports: [open an issue](https://github.com/EnderzFury/nocturnet-releases/issues/new/choose).

## Feedback

GitHub **Issues are the feedback channel**. Two forms:

- **Bug** — something crashed, hung, or didn't work.
- **Wrong advice** — Nocturnet said one thing and the truth was another.

Please attach the report from **Finish & report** when you can, and remove anything you don't want public (IP addresses, network names, MAC addresses of other devices).

## Pricing

Early Access is free. Pay-what-you-want support links will be added at launch. Anyone who pays during Early Access gets v1.0 free.
