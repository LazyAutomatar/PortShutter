<img src="Logo.png" alt="PortShutter" width="80">

# PortShutter

[![Version](https://img.shields.io/badge/version-2.1.0-0078D4.svg)](CHANGELOG.md)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-555555.svg)](#downloads)
[![Runtime](https://img.shields.io/badge/.NET-10.0-512BD4.svg)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-Freeware%20EULA-brightgreen.svg)](EULA.txt)
[![Developer](https://img.shields.io/badge/developer-Yash%20Nalawde-blue.svg)](#support-and-license)

---

Audit Cisco access switches over read-only SSH or recorded offline captures to identify patched-but-inactive Ethernet ports using IEEE 802.3 TDR cable diagnostics and multi-layer uplink safeguards. Review eligible candidates, generate durable pre-mutation action journals and rollback scripts, and execute confirmed port shutdowns safely across maintenance windows.

[Downloads](#downloads) · [Quickstart](#quickstart) · [Safety Architecture](#safety-architecture) · [Feature Guide](#feature-guide) · [Credential Vault](#credential-vault) · [Rollback & Recovery](#rollback-and-recovery) · [Updating](#updating) · [System Requirements](#system-requirements) · [Support & License](#support-and-license)

![PortShutter Audit Workspace in Dark theme showing target switch inputs, protection filters, and port eligibility grid](assets/screenshots/audit-dark.png)

*PortShutter Audit Workspace in v2.1.0 with invented data. Every port begins unselected; here Gi1/0/1 was ticked for review. Only non-protected, administratively enabled down ports with confirmed neighbor coverage and TDR cable length `>= 2m` become review candidates.*

> [!NOTE]
> **What's new in v2.1.0** (25 December 2026)
> - **New: a Linux version.** Version 2.0.0 was for Windows only. Now there are packages for Linux x64 and ARM64 that install with one command and without root. See [Install on Linux](#install-on-linux).
> - **Tidier window.** The menu button sits in the title bar, so pages no longer leave an empty strip beside it. The port table fits the default window, and **Audit Devices** stays visible in a short one.
> - **New logo** in the window, the menu and the installer.
> - The safety checks and audit results are the same as in 2.0.0.
>
> See [CHANGELOG.md](CHANGELOG.md) for the complete release history.

<a id="feature-guide"></a>

## Feature Guide

| If you want to… | Open this view | What to look for |
| --- | --- | --- |
| Audit switches or replay an offline JSON capture | **Audit & Shutdown** | [Quickstart](#quickstart) and [Target formats](#target-formats) |
| Crawl neighboring switches automatically from a seed | **Audit & Shutdown → CDP / LLDP Discovery** | [Seed neighbor traversal](#seed-discovery) |
| Store or reuse SSH logins and enable secrets | **Saved Credentials** | [Encrypted credential vault](#credential-vault) |
| Adjust Dark/Light/System theme, DPI scale, or worker limits | **Settings** | Interface scaling, worker count, and keyword guards |
| Check for updates, inspect logs, or read offline release notes | **About & System** | Version identity, update review, and changelog history |

<details>
<summary><b>View Light theme, Credential Vault, Settings, and About views</b></summary>

![PortShutter Audit Workspace in Light theme](assets/screenshots/audit-light.png)

![PortShutter Encrypted Credential Vault in Dark theme](assets/screenshots/credentials-dark.png)

| Dark | Light |
| --- | --- |
| ![Settings in Dark theme](assets/screenshots/settings-dark.png) | ![Settings in Light theme](assets/screenshots/settings-light.png) |
| ![About & System in Dark theme](assets/screenshots/about-dark.png) | ![About & System in Light theme](assets/screenshots/about-light.png) |

</details>

<a id="downloads"></a>

## Download and Install

Select the self-contained package for the workstation **running the audits**. Everything needed to run the app is included—no extra runtime installation is required. Target switches only need to be reachable over SSH (TCP 22) with an account that can run `show` commands and, for changes, privileged EXEC. Recorded JSON captures can be replayed fully offline.

| Platform | Architecture | Package (v2.1.0) | How to Start |
| --- | --- | --- | --- |
| **Windows** | x64 (Installer) | [PortShutter_Setup.exe](https://github.com/LazyAutomatar/PortShutter/releases/download/v2.1.0/PortShutter_Setup.exe) | Run the setup wizard and launch **PortShutter** from the Start menu. |
| **Windows** | x64 (Portable) | [PortShutter-win-x64.zip](https://github.com/LazyAutomatar/PortShutter/releases/download/v2.1.0/PortShutter-win-x64.zip) · [PortShutter.exe](https://github.com/LazyAutomatar/PortShutter/releases/download/v2.1.0/PortShutter.exe) | Extract the ZIP or run `PortShutter.exe` directly. |
| **Linux** | x64 / ARM64 | [linux-x64.tar.gz](https://github.com/LazyAutomatar/PortShutter/releases/download/v2.1.0/PortShutter-linux-x64.tar.gz) · [linux-arm64.tar.gz](https://github.com/LazyAutomatar/PortShutter/releases/download/v2.1.0/PortShutter-linux-arm64.tar.gz) | Extract and run `./install.sh`. No root needed, see [Install on Linux](#install-on-linux). |

> [!TIP]
> **Display Scaling & Theme Shortcuts:** PortShutter automatically adapts to high-DPI laptop displays (125% / 150% / 175%). Use <kbd>Ctrl</kbd> + <kbd>+</kbd>, <kbd>Ctrl</kbd> + <kbd>-</kbd>, or <kbd>Ctrl</kbd> + <kbd>0</kbd> (or the titlebar zoom pill) to adjust scale on the fly. Open **About & System** to verify your installed build and SHA-256-verified release channel.

<details>
<summary>Verify Windows installer integrity (SHA-256)</summary>

The Windows files of this version are not signed, so Windows may show a warning the first time you start them.

Compare the installer hash against the `sha256` field published in [update_manifest.json](https://github.com/LazyAutomatar/PortShutter/releases/download/v2.1.0/update_manifest.json):

```powershell
Get-FileHash .\PortShutter_Setup.exe -Algorithm SHA256
```

</details>

### Install on Linux

1. Download `PortShutter-linux-x64.tar.gz` from the table above. For an ARM computer, take `PortShutter-linux-arm64.tar.gz` and use `linux-arm64` below.
2. Extract it and run the installer. It installs for your own user under `~/.local`, so you do not need `sudo`:
   ```bash
   tar -xzf PortShutter-linux-x64.tar.gz
   cd linux-x64
   ./install.sh
   ```
3. Start **PortShutter** from your applications menu, or run `portshutter`. If the command is not found, `~/.local/bin` is not in your `PATH`: run `~/.local/bin/portshutter`.

**Update:** extract the newer package and run its `./install.sh`. Your saved credentials and logs stay.

**Uninstall:** run `~/.local/share/portshutter-app/uninstall.sh`. Your data stays in `~/.config/PortShutter`.

**For all users:** run `sudo ./install.sh --system`. It installs to `/opt/portshutter`.

<a id="quickstart"></a>

## Quickstart Workflow

```text
┌─────────────────────────┐      ┌──────────────────────────┐      ┌──────────────────────────┐      ┌─────────────────────────┐
│ 1. Target Ingestion     │ ───► │ 2. Read-Only Audit & TDR │ ───► │ 3. Human Plan Review     │ ───► │ 4. Journal & Execute    │
│ IPs, CIDR, Ranges, Seed │      │ Trunk/CDP/LLDP + TDR     │      │ 6-Point Eligibility Gate │      │ Atomic Undo + Shutdown  │
└─────────────────────────┘      └──────────────────────────┘      └──────────────────────────┘      └─────────────────────────┘
```

1. **Define Targets:** Open **Audit & Shutdown** and enter switch IPv4 addresses, hostnames, CIDR blocks, or dash ranges—or click **Recorded** to replay an offline capture JSON safely.
2. **Audit Devices:** Supply SSH credentials (or select an unlocked preset from **Saved Credentials**) and click **Audit Devices**. PortShutter collects interface status, descriptions, trunk status, CDP/LLDP neighbor coverage, and optional IEEE 802.3 TDR cable lengths.
3. **Review Candidates:** Filter to **Review Candidates**, inspect each port's VLAN, description, and cable length, and explicitly check the ports to shut down. Click **Review Selected Shutdowns** to generate the exact CLI change plan and recovery script.
4. **Apply with Durable Recovery:** Click **Apply Plan...**, confirm the preview dialog, and save the pre-mutation `shutdown-journal.json` (plus `.rollback.cfg`) before any `shutdown` + `write memory` command is sent.

<a id="target-formats"></a>

### Target Formats

| Input Format | Example | Behavior |
| --- | --- | --- |
| Single host / IP | `192.0.2.1` | Audits the specified address directly. |
| IPv4 CIDR block | `192.0.2.0/30` | Expands `/20` through `/32` subnets into deduplicated host targets. |
| Dash range | `192.0.2.10-25` or `192.0.2.10-192.0.2.25` | Expands inclusive host ranges cleanly. |

<a id="seed-discovery"></a>

### Seed Neighbor Discovery

Enable **Recursive neighbor crawl from seed** to traverse neighboring infrastructure switches over CDP and LLDP up to the configured hop depth (`1–8`, bounded at 256 devices). You can restrict traversal with **Discovery subnet filter** (e.g., `10.10.0.0/16`) and optionally include access points. IP phones (`SEP...`, `Phone` capability) and workstation/server endpoints are never contacted, and a neighbor is only crawled when it advertises switch/router capabilities or a recognised network OS. Neighbors without a usable management IPv4 address are reported in the log instead of being guessed.

<a id="safety-architecture"></a>

## Safety Architecture & Eligibility Gate

PortShutter never selects ports automatically and blocks mutations unless **all six** safety conditions hold true at both audit time and fresh pre-execution re-verification:

| Guard | Requirement | Outcome When Unmet |
| --- | --- | --- |
| **Admin State** | Port is administratively enabled | Marked `Already shut` — skipped from TDR and shutdown. |
| **Operational State** | Port is operationally down | Active links are excluded from candidate selection. |
| **Uplink Protection** | No trunking mode, no CDP/LLDP neighbor on port, no protected keyword (`uplink`, `router`, `esxi`, `ap`, `trunk`) | Marked `Excluded`. |
| **Neighbor Evidence Gate** | CDP or LLDP is enabled and returned neighbor records or an explicit entry count | Disabled, rejected, empty, or prompt-only output marks every port `Incomplete evidence` — **zero ports** on that switch become eligible. |
| **IEEE 802.3 TDR Cable Test** | Measured pair length `>= 2` meters (`null` = unsupported, `< 2m` = open/reflection) | `< 2m` marked `Unpatched`; `null` marked `TDR unknown` — blocked. |
| **Physical Interface Check** | Physical Ethernet interface (`Gi`, `Te`, `Twe`, `Fa`, `Eth`, `Fo`, `Hu`) | Virtual/logical interfaces (`Port-channel`, `Vlan`, `Loopback`) rejected. |

```text
ACCESS-01# show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Gi1/0/1   Office jack        notconnect   10           auto   auto 10/100/1000BaseTX
Gi1/0/2   Spare              disabled     10           auto   auto 10/100/1000BaseTX
Gi1/0/3   Uplink core        notconnect   trunk        auto   auto 10/100/1000BaseTX

ACCESS-01# show cable-diagnostics tdr interface Gi1/0/1
Gi1/0/1   1000M Pair A  12 +/- 1 meters  Pair B  Normal
```

> [!IMPORTANT]
> When capturing offline device transcripts or running live audits, ensure the account has privilege to execute `show cdp neighbors detail` or `show lldp neighbors detail`. If both neighbor protocols are disabled or return prompt-only output, PortShutter refuses all shutdown operations to prevent accidental uplink isolation.

<a id="credential-vault"></a>

## Encrypted Credential Vault

Open **Saved Credentials** to create or unlock a portable local vault (`<AppData>/PortShutter/Credentials/vault.json`):

- **Cryptography:** AES-256-GCM authenticated encryption with PBKDF2-SHA256 key derivation (`600,000` iterations) and a 12-character minimum master password.
- **Memory Hygiene & Locking:** Encryption keys are zeroed in RAM immediately when you click **Lock Vault** or exit PortShutter.
- **Session Presets & Failover:** Apply any stored preset in one click from **Audit & Shutdown**, or enable **Failover to unlocked vault presets** so SSH authentication retries alternate site credentials automatically.

<a id="rollback-and-recovery"></a>

## Durable Action Journal & Rollback

- **Pre-Mutation Journal:** Before sending `configure terminal`, PortShutter writes an atomic JSON journal recording every planned port and generates a companion `.rollback.cfg` script containing exact `interface <port>` / `no shutdown` / `write memory` commands.
- **Guided Rollback:** Click **Rollback...**, select an original `shutdown-journal.json`, confirm the preview, and save a separate `rollback-journal.json` to restore only ports that were originally enabled and attempted.

<a id="updating"></a>

## Review Changes Before Upgrading

Open **About & System → Release Changelog & History** to read installed release notes offline. Choose **Check for Updates** to see the latest published version and its notes. On Windows, **Download & Install** fetches the installer from the official release page only, verifies its SHA-256 checksum and executable header, then closes PortShutter, upgrades silently, and relaunches it. On Linux, download the newer package from the release page and run its `./install.sh`.

<a id="system-requirements"></a>

## System Requirements

| Component | Requirement |
| --- | --- |
| Workstation OS | Windows 10/11 x64, or a 64-bit Linux desktop (x64 or ARM64) |
| Runtime | None — packages are self-contained |
| Display | 1280 × 720 or larger; 100%–175% display scaling is detected automatically |
| Switches | Cisco Catalyst IOS / IOS-XE access switches reachable over SSH (TCP 22) |
| Account | `show` privileges for audits; privileged EXEC (enable) for TDR tests, shutdowns, and rollbacks |
| TDR | Platforms that support `test cable-diagnostics tdr`; unsupported ports stay `TDR unknown` and are never eligible |

<a id="support-and-license"></a>

## Support, Attribution & License

For a bug report, include the PortShutter version from **About & System**, your workstation OS, the switch model and IOS release, and the sanitized command output. **About & System → Open Logs Folder** opens the local logs; review them for internal identifiers before posting. [Public issue tracker](https://github.com/LazyAutomatar/PortShutter/issues)

Designed and engineered by **Yash Nalawde**, independent developer. PortShutter is distributed as closed-source freeware for personal and commercial use under its EULA. Redistribution of unmodified binary packages requires the accompanying EULA and attribution.

> [!TIP]
> **Want to contribute or access the source code?** Connect with Yash on [LinkedIn](https://www.linkedin.com/in/yash-nalawde) to request repository access.
>
> **Support the project:** [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

[License agreement](EULA.txt) · [License summary](LICENSE.md) · [Releases](https://github.com/LazyAutomatar/PortShutter/releases) · [LinkedIn](https://www.linkedin.com/in/yash-nalawde) · [Buy Me a Coffee](https://buymeacoffee.com/yashn0303)

Cisco and Catalyst are trademarks of Cisco Systems, Inc. This independent project has no affiliation with Cisco. Network administrators remain responsible for reviewing every shutdown plan against their change-control policies before running it on production equipment. Audit results are evidence for human review, not automated proof that a cable can be disabled.
