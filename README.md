<div align="center">

<img src="assets/bacbus-icon.png" alt="BACbus" width="84" height="84" />

# BACbus

**Zero-BBMD BACnet/IP & Modbus TCP Native Engineering Workbench**

[![Latest Release](https://img.shields.io/github/v/release/AfterTwo/bacbus-releases?style=flat-square&color=2563eb&label=release)](https://github.com/AfterTwo/bacbus-releases/releases/latest)
![Windows x64](https://img.shields.io/badge/Windows-x64-0284c7?style=flat-square)
![Linux x64](https://img.shields.io/badge/Linux-x64-059669?style=flat-square)
![Pure Rust](https://img.shields.io/badge/Engine-Pure%20Rust-d97706?style=flat-square)
![License](https://img.shields.io/badge/License-Proprietary-475569?style=flat-square)

</div>

---

**BACbus** is a fast, self-contained desktop commissioning tool built in pure Rust for BMS, HVAC, and industrial automation engineers. Inspect BACnet/IP controllers and Modbus TCP gateways across routed Layer-3 VPNs or local LANs, edit weekly schedules, monitor live COV & trends, and export clean engineering tables to Ignition SCADA, Niagara 4, EDE 2.3, or CSV—without installing Java, .NET, WebView2, or runtime frameworks.

---

## Downloads

Get the latest pre-built binaries and checksums from the [**Latest Release**](https://github.com/AfterTwo/bacbus-releases/releases/latest):

| Platform | Archive | Notes |
| :--- | :--- | :--- |
| **Windows 10 / 11 (x64)** | [`BACbus-win-x64.zip`](https://github.com/AfterTwo/bacbus-releases/releases/latest/download/BACbus-win-x64.zip) | Single standalone `.exe` — zero WebView2, JVM, or .NET runtime required |
| **Linux (x64)** | [`BACbus-linux-x64.tar.gz`](https://github.com/AfterTwo/bacbus-releases/releases/latest/download/BACbus-linux-x64.tar.gz) | Native X11 / Wayland OpenGL binary — zero GTK3 or WebKitGTK required |
| **Integrity Manifest** | [`checksums.sha256`](https://github.com/AfterTwo/bacbus-releases/releases/latest/download/checksums.sha256) | SHA-256 checksums for verifying every published release archive |

---

## Key Capabilities

- **Zero-BBMD Layer-3 VPN Discovery** — Unicast dual-probe (`Who-Is` + ASHRAE 135 wildcard `ReadProperty`) discovers BACnet/IP controllers reliably over WireGuard, NetBird, Tailscale, and routed VLANs without requiring a BBMD, alongside standard Broadcast and BBMD/FDR modes.
- **Unified BACnet/IP & Modbus TCP Workbench** — Explore single controllers or browse all discovered controllers simultaneously via **Explore All** and **All BACnet Devices**, plus add controllers manually (including MS/TP `SNET`/`SADR` routing) with built-in communication testing.
- **Full-Parity Point Inspector & Priority Array** — View and command all 16 ASHRAE 135 priority slots (`P1`–`P16`) with active slot highlighting, `Relinquish_Default`, per-slot and main relinquish, Binary `Active_Text`/`Inactive_Text` toggles, MultiState `State_Text` (`1..N`) pickers, `Out_Of_Service` writes, live COV subscriptions, and a YABE-style arbitrary `PropertyId` reader.
- **Compact 7-Day Weekly Schedule Editor** — Visual 24-hour Mon–Sun timeline bars with inline transition add/edit/delete, `Copy Mon–Fri` / `Copy All 7`, `Schedule_Default` & `Effective_Period` editing, and confirmation-gated controller writes.
- **Modbus TCP Browser & 4-Register Decoder** — Read/write Coils & Registers (`FC 01–06`, `15`, `16`) with reusable register templates, live multi-endian decoding (`ABCD`/`CDAB`/`BADC`/`DCBA` across `Int16`–`Float64` and ASCII), and safe write confirmation.
- **Device Ping & On-Demand Network Scanner** — Built-in ICMP + protocol RTT ping for BACnet/Modbus devices and an on-demand subnet host scanner (cached across tab switches) identifying BMS, Niagara Fox, Ignition, SSH, and Web UI hosts.
- **1-Click Disconnect for SCADA Coexistence** — Release all bound/ephemeral UDP & TCP sockets immediately so Ignition SCADA or other BMS supervisors can operate cleanly on the same workstation.
- **Engineering Exporters** — Export current device, selected devices, all devices (with automatic exploration of unloaded controllers), or site favorites directly to **CSV (UTF-8 BOM)**, **EDE 2.3 (BIG-EU)**, **Ignition 8.1+ Tag/UDT JSON**, and **Niagara 4 Template XML**.

---

## Quick Start

### Windows (x64)

1. Download and extract [`BACbus-win-x64.zip`](https://github.com/AfterTwo/bacbus-releases/releases/latest/download/BACbus-win-x64.zip).
2. Run `bacbus-gui.exe` (no installer required).

### Linux (x64)

```bash
tar -xzf BACbus-linux-x64.tar.gz
chmod +x bacbus-gui
./bacbus-gui
```

### USB Portable Mode

Create an empty file named **`portable.flag`** in the same folder as the BACbus executable:

```text
BACbus/
├── bacbus-gui.exe      (or bacbus-gui on Linux)
├── portable.flag       <-- enables Portable USB Mode
├── data/               <-- site profiles, favorites, templates & preferences
└── exports/            <-- default export output folder
```

When `portable.flag` is present, BACbus stores all site profiles, favorites, Modbus templates, and preferences inside `./data/` and defaults exports to `./exports/`. In-app updates strictly replace only the executable and never modify `portable.flag`, `data/`, or `exports/`.

---

## SHA-256 Verification

Compare your downloaded archive against [`checksums.sha256`](https://github.com/AfterTwo/bacbus-releases/releases/latest/download/checksums.sha256) before running:

**Windows (PowerShell):**

```powershell
Get-FileHash .\BACbus-win-x64.zip -Algorithm SHA256
Get-Content .\checksums.sha256
```

**Linux:**

```bash
sha256sum -c checksums.sha256 --ignore-missing
```

---

## In-App Auto-Updates & Air-Gapped Sites

- **Strict SHA-256 Verification** — When installing an update via **Download & Restart**, BACbus downloads `checksums.sha256` and verifies the archive's SHA-256 digest in memory **before** modifying any file on disk.
- **Air-Gapped & Offline Safe** — Startup update checks use a short timeout and fail silently when no internet connection is available, producing zero popups or error toasts on isolated field networks.
- **Opt-Out Control** — Toggle **Check for updates on startup** or run a manual check anytime from the **About** dialog.

---

## Network & Firewall Notes

| Protocol | Default Port(s) | Purpose |
| :--- | :--- | :--- |
| **BACnet/IP** | `UDP 47808` (`0xBAC0`) & ephemeral UDP | Unicast/Broadcast/BBMD discovery, `ReadProperty`/`RPM`, `WriteProperty`, COV, Schedules |
| **Modbus TCP** | `TCP 502` | Holding/Input registers & Coils (`FC 01–06`, `15`, `16`) |
| **ICMP** | Echo Request / Reply | Optional device & network host reachability ping |

---

## License & Credits

**Proprietary — All Rights Reserved.**  
© 2026 **Ilyas Derrar** · with **A. Mokhtari** & **Neon**
