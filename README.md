# Nocturnet — Early Access

**Network ops toolkit for Starlink + mesh home networks. By Umbra Viscera.**

Know whether it's your router, your mesh, or your ISP — with a report you can hand to support. Windows 11. Read-only. No telemetry.

> This repository hosts **release downloads, release notes, and the issue tracker only**. Source code is not published here.

---

## ⚠️ Early Access — please read

Nocturnet is early software that has not been through formal QA. It observes your network and reports what it sees. It does not change your settings, does not scan other devices, and does not send data anywhere — there is no telemetry and no cloud upload.

Results are advisory and can be wrong. Verify before acting on them or before contacting your ISP.

**Windows 11 tested. Windows 10 and other versions are untested.**

The download is **unsigned**, so Windows SmartScreen will warn you. Check the SHA-256 hash and the VirusTotal link below, then choose **More info → Run anyway** only if they match.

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

## Download

**Live:** [Nocturnet Early Access v0.9.1-ea](https://github.com/EnderzFury/nocturnet-releases/releases/tag/v0.9.1-ea) (prerelease, unsigned portable ZIP). Earlier build: [v0.9.0-ea](https://github.com/EnderzFury/nocturnet-releases/releases/tag/v0.9.0-ea).

| | |
|---|---|
| Download | [Nocturnet-EA-v0.9.1-Windows-x64.zip](https://github.com/EnderzFury/nocturnet-releases/releases/download/v0.9.1-ea/Nocturnet-EA-v0.9.1-Windows-x64.zip) |
| SHA-256 | `050623a087fe156c6b1a43bd39a91943c9bd0306007ad198fb92f774bbfab262` |
| VirusTotal | _pending_ |
| Requirements | Windows 11, x64 |

Verify the hash in PowerShell before running:

```powershell
Get-FileHash .\Nocturnet-EA-v0.9.1-Windows-x64.zip -Algorithm SHA256
```

## Feedback

GitHub **Issues are the feedback channel**. Two forms:

- **Bug** — something crashed, hung, or didn't work.
- **Wrong advice** — Nocturnet said one thing and the truth was another.

Please attach the report from **Finish & report** when you can, and remove anything you don't want public (IP addresses, network names, MAC addresses of other devices).

## Pricing

Early Access is free. Pay-what-you-want support links will be added at launch. Anyone who pays during Early Access gets v1.0 free.
