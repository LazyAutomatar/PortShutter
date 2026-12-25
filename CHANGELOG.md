# Changelog

All notable changes to PortShutter are documented here.

## [2.1.0] - 2026-12-25

A tidier window and the first Linux version. The safety checks and audit results are the same as in 2.0.0.

### Added
- Linux packages for x64 and ARM64. `./install.sh` installs for your own user under `~/.local` and needs no `sudo`. Run it from a newer package to update.
- Linux: `./uninstall.sh` removes the app and keeps your saved credentials and logs.

### Changed
- New logo.
- The menu button moved into the title bar. Pages no longer leave an empty strip beside it, also in a small window.
- Audit & Shutdown: port states and assessments are no longer cut off at the default window size, and **Audit Devices** stays visible in a short window.
- The audit prepares its text patterns once instead of again for every line and port.

### Good to know
- The Windows files of this version are not signed, so Windows may show a warning the first time you start them. Compare the SHA-256 with `update_manifest.json` before you continue.
- On Linux, **Check for Updates** tells you about a new version, but you download and install the package yourself.

## [2.0.0] - 2026-12-06

### Added
- Cross-platform Halvonia desktop experience with synchronized Light, Dark, and System theme switching, custom titlebar, and automatic high-DPI scaling (`Ctrl` + `+` / `-` / `0`).
- Portable AES-256-GCM + PBKDF2-SHA256 (600,000 iterations) encrypted credential vault with quick session presets and multi-credential failover.
- Multi-dialect CDP and LLDP recursive discovery supporting CIDR subnets, IP ranges, optional subnet filters, access point gating, and strict exclusion of IP phones and endpoints.
- Hardened in-app auto-updater with startup background update checks, clickable titlebar update pill, HTTPS origin lock, mandatory SHA-256 verification, and unattended Windows installer upgrades.
- 4-card About & System view featuring embedded offline release history, support links, and Buy Me a Coffee support CTA.
- Offline recorded-capture replay, CSV import/export, and durable per-port rollback journals.

### Security & Safety
- Enforces 6-point port eligibility gate (`admin up`, `oper down`, unprotected, neighbor evidence present, TDR cable length `>= 2m`, physical Ethernet interface).
- Blocks all shutdown actions automatically when both CDP and LLDP return disabled or prompt-only output.
- Writes durable JSON action journals and companion `.rollback.cfg` scripts before any device configuration change is attempted.
- Device sessions are SSH-only. Login handling fails closed on rejected or expiring passwords, answers welcome prompts, and requires privileged EXEC before any command runs.
- Neighbor discovery only crawls devices that advertise switch/router capabilities or a recognised network OS; phones, hosts, and neighbors without positive infrastructure evidence are never contacted.
- Credential vault rejects tampered or foreign vault files, refuses to overwrite changes made in another session, and writes each save atomically.
- Shared diagnostic text redacts passwords, enable secrets, SNMP communities and SNMPv3 keys, TACACS+/RADIUS keys, tokens, and private-key blocks.

## [1.0.0] - 2026-09-17

### Added
- Initial PortShutter release with Cisco IOS SSH auditing, IEEE 802.3 TDR cable-length checks, CDP/LLDP uplink protection, bulk port shutdown, `write memory`, and rollback script generation.
