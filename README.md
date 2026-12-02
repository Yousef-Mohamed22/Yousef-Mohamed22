<img src="https://raw.githubusercontent.com/Yousef-Mohamed22/Yousef-Mohamed22/main/assets/banner.svg" alt="Yousef Mohamed, Rust developer and Linux enthusiast" width="100%">

I write Rust, contribute to Linux gaming tools, and test and debug the layers that run Windows software on Linux: Wine, Proton, DXVK, WineD3D, D7VK and DxWrapper. I use CachyOS with KDE Plasma on Wayland.

## dnsrace

[![Release](https://img.shields.io/github/v/release/Yousef-Mohamed22/dnsrace?style=flat-square&labelColor=0E2A33&color=00A8A8)](https://github.com/Yousef-Mohamed22/dnsrace/releases/latest)
![Language: Rust](https://img.shields.io/badge/Language-Rust-00A8A8?style=flat-square&logo=rust&logoColor=white&labelColor=0E2A33)
![Platforms](https://img.shields.io/badge/Platform-Linux%20%7C%20Windows%20%7C%20macOS%20%7C%20Android-00A8A8?style=flat-square&labelColor=0E2A33)
![License: MIT](https://img.shields.io/badge/License-MIT-00A8A8?style=flat-square&labelColor=0E2A33)

**[dnsrace](https://github.com/Yousef-Mohamed22/dnsrace)** finds the fastest DNS resolver for your own connection, then applies it in one click on desktop. It measures public resolvers from your machine, ranks them by real lookup latency, and checks DNSSEC validation and NXDOMAIN hijacking. A resolver that accepts a bogus DNSSEC answer is never recommended.

- Runs on Linux, Windows, macOS and Android 8.0+, with a headless CLI
- Benchmarks over UDP, TCP, DNS-over-TLS and DNS-over-HTTPS
- Applies and reverts DNS settings on desktop; guides Private DNS setup on Android
- Arabic interface with full right-to-left layout
- No telemetry, no account, no root

<a href="https://github.com/Yousef-Mohamed22/dnsrace"><img src="https://github.com/user-attachments/assets/486b0131-caeb-4f0d-a6bd-bb2033ae7d20" alt="dnsrace main window" width="100%"></a>

## Open source

Merged pull requests:

- **[Goverlay](https://github.com/benjamimgois/goverlay)**, a graphical interface for configuring Linux gaming tools
  - [#490](https://github.com/benjamimgois/goverlay/pull/490): right-click on a game card opens its actions menu
  - [#491](https://github.com/benjamimgois/goverlay/pull/491): create the About, Blacklist and Howto dialogs on demand to speed up startup
- **[Faugus Launcher](https://github.com/Faugus/faugus-launcher)**, an app for running Windows games with UMU-Launcher
  - [#1069](https://github.com/Faugus/faugus-launcher/pull/1069): fix shortcut launch handling, backup collisions and stale metadata

## Stack

| Area | Tools |
| :--- | :--- |
| Languages | Rust, Bash, Zsh |
| Linux | CachyOS, KDE Plasma, Wayland, systemd |
| Windows on Linux | Wine, Proton, DXVK, WineD3D, D7VK, DxWrapper |
| Networking | DNS (UDP, TCP, DoT, DoH), DNSSEC, NetworkManager, systemd-resolved |
| Tooling | Cargo, Git, AppImage |
