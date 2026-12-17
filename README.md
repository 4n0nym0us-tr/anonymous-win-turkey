# Anonymous Windows Turkey

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Platform: Windows](https://img.shields.io/badge/Platform-Windows-0078D6.svg)](#)
[![Version](https://img.shields.io/badge/Version-5.2-blue.svg)](#)
[![GitHub release](https://img.shields.io/github/v/release/4n0nym0us-tr/anonymous-win-turkey)](https://github.com/4n0nym0us-tr/anonymous-win-turkey/releases)

**Published by:** Anonymous — `4n0nym0us-tr`
**Repository:** https://github.com/4n0nym0us-tr/anonymous-win-turkey
**Mirror:** https://git.anonsec.tr/anonsec/anonymous-win-turkey

> 🇹🇷 Türkçe sürüm için: [README.tr.md](README.tr.md)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Important Note: OOB and Syndata Strategies](#important-note-oob-and-syndata-strategies)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Engines](#engines)
- [DNS Handling](#dns-handling)
- [Blockcheck](#blockcheck)
- [Hostlist & Excludelist](#hostlist--excludelist)
- [Local Network Sharing (Consoles / Other Devices)](#local-network-sharing-consoles--other-devices)
- [Conflict Prevention](#conflict-prevention)
- [Troubleshooting](#troubleshooting)
- [Credits](#credits)
- [License](#license)
- [Star History](#star-history)

---

## Overview

**Anonymous Windows Turkey** is a Windows GUI wrapper and management tool built on top of the
[zapret-win-bundle](https://github.com/bol-van/zapret-win-bundle) project. Its goal is to make it easier for
Turkish users to bypass DPI (Deep Packet Inspection) based internet censorship and restrictions imposed by
their ISPs.

Instead of running command-line tools manually, users get a single, dark-themed application that can detect
DNS tampering, run blockchecks, apply ready-made strategies, run as a Windows service, filter traffic by
hostlist/excludelist, and even share the active tunnel with other devices on the local network (PlayStation,
Xbox, Nintendo Switch, Smart TVs, etc.).

## Features

- **DNS Tampering Detection:** Detects whether your ISP interferes with your DNS. To secure DNS, installing
  YogaDNS and configuring Google DoH is recommended.
- **dnscrypt-proxy Service:** Although YogaDNS is generally recommended, you can also use encrypted DNS via
  dnscrypt-proxy. Handy for users who want everything in a single program.
- **Blockcheck:** Run a blockcheck to find a working strategy for your specific ISP.
- **Ready-Made Strategies:** A set of ready-to-use strategies is bundled; you can try them without running
  blockcheck.
- **Multi-Engine Support:** Integrates both the classic Anonymous engine and the next-generation LUA-based
  Anonymous2 engine.
- **Manual Usage:** Start Anonymous instantly from within the program. All processes are cleaned up when the
  program is closed.
- **Service Support:** Install as a Windows Service with one click — starts automatically on boot, no need to
  keep the program open.
- **Hostlist Support:** Filter only the blocked sites (automatically or manually) via hostlist; your normal
  internet traffic is never burdened.
- **Excludelist Support:** Domains where Anonymous should stay inactive can be written to `excludelist.txt`.
  By default, `.com.tr` and `.gov.tr` sites are excluded.
- **Local Network Sharing:** Thanks to the `go-pcap2socks` integration, the Anonymous engine running on your
  PC can be shared with other devices on your LAN (PlayStation, Xbox, Nintendo Switch, Smart TV, …). This is
  the most stable way to bypass restrictions (Discord, Roblox, …) on consoles.
- **Conflict Prevention:** Automatically detects, cleans and safely starts up in the presence of other DPI
  bypass tools (GoodbyeDPI, etc.) or leftover WinDivert driver residues.
- **Auto-Update Check:** The application checks GitHub for newer releases and notifies the user.

## Important Note: OOB and Syndata Strategies

OOB and Syndata strategies, as also noted by the application, are **not compatible** with hostname-based
filtering options.

The following parameters do not work together with these strategies:

- `--hostlist`
- `--hostlist-auto`
- `--hostlist-domains`
- `--hostlist-exclude`
- `--hostlist-exclude-domains`

### How to run these strategies with filtering

If you want to run these strategies with filtering, you must filter by **IP address** instead of hostname.

For example, for Discord and Roblox:

1. Open the relevant strategy file (e.g. `strategy2.txt`).
2. Append the following parameter to the end of the file:

   ```text
   --ipset-ip=128.116.0.0/16,2.20.245.0/24,23.194.190.0/24,65.9.130.0/24,104.18.2.0/23,162.159.128.0/20,34.126.226.51/32
   ```

### Important warnings

- These IP ranges may also be used by services other than Discord and Roblox, so the filtering may not be
  limited to those two services.
- IP addresses and ranges can change over time. Keeping the IP list up to date is your responsibility.

## Requirements

- **Operating System:** Windows 10 / 11 (x64).
- **Privileges:** Administrator rights (the app requests elevation automatically).
- **For go-pcap2socks sharing:** [Npcap](https://npcap.com/) driver must be installed.
- **Disk space:** ~100 MB (including bundled tools).
- Do **not** run the program directly from inside a ZIP archive — extract all files to a normal folder first.

## Installation

1. Download the latest release from the
   [Releases page](https://github.com/4n0nym0us-tr/anonymous-win-turkey/releases).
2. Extract the archive to a normal folder (e.g. `C:\AnonymousTurkey`).
3. Run `anonymous-win-turkey.exe` (or `anonymous-win-turkey-lite.exe` for the lite build).
4. Approve the UAC (administrator) prompt.
5. (Optional) Install [Npcap](https://npcap.com/) if you plan to use local network sharing via go-pcap2socks.

> ⚠️ Running the executable directly from within a ZIP file is detected and blocked by the application.

## Usage

1. Launch the application with administrator rights.
2. Pick an engine: **Anonymous** (classic) or **Anonymous2** (LUA-based).
3. Select a strategy from the ready-made list, or run **Blockcheck** to discover one for your ISP.
4. Set the filter mode (Hostlist / Excludelist / disabled).
5. Click **Start Anonymous** for on-demand use, or **Install as Service** for automatic startup on boot.
6. To share with other devices on your LAN, open **Share with devices on the network** and choose a method
   (see below).
7. When finished, stop the engine — all processes are cleaned up automatically.

## Engines

| Engine | Description |
|---|---|
| **Anonymous** | Classic engine based on `winws` / WinDivert. |
| **Anonymous2** | Next-generation LUA-based engine (`winws2`), more flexible and extensible. |

Both engines are bundled and selectable from the GUI.

## DNS Handling

- **DNS Tampering Detection:** The app can detect if your ISP tampers with DNS responses.
- **YogaDNS + Google DoH:** Recommended approach to secure DNS.
- **dnscrypt-proxy:** Bundled; can be used as an encrypted DNS service directly from the app.

## Blockcheck

Blockcheck probes your ISP to find a working bypass strategy. Two variants are bundled:

- `blockcheck.cmd` — classic engine blockcheck.
- `blockcheck2.cmd` — Anonymous2 engine blockcheck.

Run them from the `bin\zapret\blockcheck\` folder, or trigger blockcheck from the GUI.

## Hostlist & Excludelist

- **Hostlist** (`config\hostlist.txt`, `config\autohostlist.txt`): only blocked sites are filtered; normal
  traffic passes through untouched.
- **Excludelist** (`config\excludelist.txt`): domains where Anonymous stays inactive. By default `.com.tr`
  and `.gov.tr` are listed.

## Local Network Sharing (Consoles / Other Devices)

The **Share with devices on the network** feature lets you use the Anonymous configuration running on your
PC on a PlayStation, Xbox, Smart TV and similar devices. Two methods are offered: **go-pcap2socks** and
**V2Ray + MaraDNS**. The best choice depends on how the PC is connected to the network and which apps you
use.

> [!CAUTION]
> Sharing over Wi-Fi — especially with go-pcap2socks — can cause a noticeable speed drop. If you experience
> performance issues, connect the PC to the modem/router via Ethernet.

### Method 1: go-pcap2socks

This method forwards traffic from LAN devices through the PC via go-pcap2socks.

#### Requirements and setup

- **[Npcap](https://npcap.com/)** driver must be installed on the PC.
- The PC and the target device must be on the same LAN.
- Enable **Share with devices on the network** in the app and select go-pcap2socks.
- Approve the required permissions and wait for sharing to start.

Configure the other device's network settings manually:

- **IP Address:** an unused address between `172.24.2.10` and `172.24.2.255`. Example: `172.24.2.50`
- **Subnet Mask:** `255.255.0.0`
- **Default Gateway:** `172.24.2.1`
- **Primary DNS:** `1.1.1.1`
- **Secondary DNS:** `8.8.8.8`

These IP settings belong to the go-pcap2socks method. Do not reuse the same IP on another device.

#### Pros

- Suitable for using Discord alongside games.
- Better NAT/traffic-forwarding compatibility than V2Ray + MaraDNS.
- Preferred when more comprehensive traffic forwarding is needed.

#### Cons

- Requires **Npcap** installation.
- Noticeable speed loss over Wi-Fi.

### Method 2: V2Ray + MaraDNS

This method works via DNS redirection using V2Ray and MaraDNS. Required configuration is performed by the
application.

#### Setup and configuration

1. Enable **Share with devices on the network** in the app and select V2Ray + MaraDNS.
2. Wait for the required components to start.
3. Approve the Windows Firewall prompt if shown.
4. Note the IP address shown in the message box.
5. Use that IP address as the DNS server on the other device.

#### Pros

- **Does not require Npcap.**
- Practical alternative over Wi-Fi.
- Suitable when you only play a specific game and close sharing afterwards.
- Reduces the need for manual network configuration.

#### Cons

- Some apps and online services may not work properly.
- NAT behavior may be affected, which can cause connection/matchmaking issues in online games.

### Which method should I choose?

**Scenario 1 — I want to use Discord while gaming.**

If you can connect the PC to the modem/router via Ethernet, prefer **go-pcap2socks**. It is more suitable
for using games and apps like Discord together.

**Scenario 2 — I will only play Roblox, close sharing when done, and use the PC over Wi-Fi.**

In this case prefer **V2Ray + MaraDNS**. It does not require Npcap and is a practical alternative over
Wi-Fi.

### Method comparison

| Feature | go-pcap2socks | V2Ray + MaraDNS |
|---|---|---|
| Npcap requirement | Required | Not required |
| Wi-Fi performance | Speed drop possible | No speed drop expected |
| Discord + game together | Preferable | Some services may have issues |
| NAT compatibility | No NAT issues expected | NAT issues possible |
| Extra configuration | Manual IP and DNS entry | Manual DNS entry |

> **Note:** Sharing always goes through the PC, so the PC must stay powered on. Performance and
> compatibility vary with network configuration and the services used.

## Conflict Prevention

The application automatically detects, cleans and safely starts up in the presence of other DPI bypass tools
(such as GoodbyeDPI) or leftover WinDivert driver residues running in the background.

## Troubleshooting

- **"Running from archive detected" error:** Extract the ZIP to a normal folder first.
- **Service won't start:** Make sure no other DPI bypass tool (GoodbyeDPI, etc.) is running; close them and
  retry. Check Windows Event Viewer for service errors.
- **Sharing is slow over Wi-Fi:** Connect the PC via Ethernet, or switch to V2Ray + MaraDNS.
- **Strategy works in blockcheck but not normally:** The strategy may be incompatible with `--hostlist`
  filtering — see the [OOB and Syndata note](#important-note-oob-and-syndata-strategies).
- **DNS still tampered:** Install YogaDNS and configure Google DoH, or enable dnscrypt-proxy.

## Credits

- **Anonymous** core engine — [@bol-van](https://github.com/bol-van)
- Automatic blockcheck logic and inspiration — [splitwire-turkey](https://github.com/cagritaskn/splitwire-turkey)
  by [@cagritaskn](https://github.com/cagritaskn)
- [go-pcap2socks](https://github.com/DaniilSokolyuk/go-pcap2socks) — [@DaniilSokolyuk](https://github.com/DaniilSokolyuk)
- [dnscrypt-proxy](https://github.com/dnscrypt/dnscrypt-proxy) — [@jedisct1](https://github.com/jedisct1)
- [V2Ray + MaraDNS method](https://ntc.party/t/%D0%BE%D0%B1%D1%85%D0%BE%D0%B4-%D0%B1%D0%BB%D0%BE%D0%BA%D0%B8%D1%80%D0%BE%D0%B2%D0%BA%D0%B8-youtube-%D0%B4%D0%BB%D1%8F-%D0%BB%D1%8E%D0%B1%D1%8B%D1%85-smart-tv-%D1%81-goodbyedpi-v2ray-maradns/9415)
  — [@valdikss](https://github.com/valdikss)
- Rebranded and republished by Anonymous (`4n0nym0us-tr`).

See [CREDITS.md](CREDITS.md) for the full list of upstream projects and licenses.

## License

This project is released under the [MIT License](LICENSE).

> Note: The AutoIt GUI wrapper in this repository is derived from the "zapret-win-turkey" project by
> alimali54. That project did not include an explicit license at the time of reuse; permission from the
> original author may be required for redistribution. This repository is provided for educational/research
> purposes.

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=4n0nym0us-tr/anonymous-win-turkey&type=date&legend=top-left)](https://www.star-history.com/#4n0nym0us-tr/anonymous-win-turkey&Date)
