<div align="center">

<img src="banner.en.svg" alt="Marian" width="100%"/>

🇦🇷 [Español](https://github.com/marianrd/marianrd/blob/main/README.md) · 🇬🇧 **English**

</div>

I'm an engineering student, and outside of class I build software I use every day: a full desktop environment for Linux, security and monitoring tools in Rust, ESP32 firmware, and the self-hosted infrastructure that keeps it all running.

I'm drawn to whatever sits close to the system: how things work under the hood, and making them work end to end.

I work with coding agents (Claude Code and Codex): I decide what to build and how, and I review and test what comes out.

🔭 **Now:** almost full time on **StealWish**, a self-hosted streaming aggregator.

---

## 🚀 Projects

| Project | What it is | Stack |
| --- | --- | --- |
| **PommeShell** *(private)* | A macOS-style desktop for Hyprland: real global menu bar, Dock, Launchpad, Spotlight, Control Center, Stage Manager, Quick Look and Settings. | QML · Quickshell · Python · Lua |
| **Pomme Mail** *(private)* | IMAP/SMTP mail client modelled on macOS Mail, with a background service for notifications. | Rust · GTK |
| **Argus** *(private)* | Security auditor for Linux hosts: an event-driven daemon that logs SSH logins, `sudo`, package changes and critical file edits, ranks them by severity and alerts. | Rust · SQLite |
| **Atalaya** *(private)* | Monitoring for a fleet of VPSs over Tailscale: a node agent, a central server and a web dashboard. | Rust · Tailscale |
| **StealWish** *(private)* | Self-hosted streaming aggregator with per-account history, a custom proxy and HLS transcoding. | FastAPI · Go · HLS · PWA |
| **Nido** *(private)* | Graphical DMG-style installer (drag to Applications): turns `.deb`, `.rpm` and tarballs into pacman packages, and drops AppImages into `~/Applications`. | Python · PySide6 · QML |
| **Centinela** *(private)* | Uptime monitor in the spirit of Uptime Kuma, in plain Node with no external database: ping, HTTP, Pi-hole and MQTT checks with push alerts. | Node.js |
| [**cppvector**](https://github.com/marianrd/cppvector) | Header-only dynamic vector in C++20 with STL algorithm support and bilingual method names. | C++ |

---

## 🛠️ Tech

**Languages**

![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=for-the-badge&logo=lua&logoColor=white)
![Shell](https://img.shields.io/badge/Shell-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

**Web & backend**

![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)

**Desktop & systems**

![Qt](https://img.shields.io/badge/Qt%20%2F%20QML-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![GTK](https://img.shields.io/badge/GTK-7FE719?style=for-the-badge&logo=gtk&logoColor=black)
![Hyprland](https://img.shields.io/badge/Hyprland-58E1FF?style=for-the-badge&logo=hyprland&logoColor=black)
![Arch Linux](https://img.shields.io/badge/CachyOS%20%2F%20Arch-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**Agentic development**

![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=for-the-badge&logo=claude&logoColor=white)
![Codex](https://custom-icon-badges.demolab.com/badge/Codex-000000?style=for-the-badge&logo=openai&logoColor=white)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-4433E1?style=for-the-badge&logo=tailscale&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?style=for-the-badge&logo=raspberry-pi&logoColor=white)
![Oracle Cloud](https://custom-icon-badges.demolab.com/badge/Oracle%20Cloud-F80000?style=for-the-badge&logo=oracle&logoColor=white)

---

## 🏠 Home Lab

A Tailscale tailnet ties together a Raspberry Pi at home and several ARM VPSs on Oracle Cloud. Everything is managed over SSH and watched by my own tools (Atalaya and Centinela, with Argus on the way).

- **Network & DNS**: Pi-hole with Unbound, blocking ads and trackers across the whole network, and CrowdSec protecting the Nextcloud VPS.
- **Services**: Nextcloud, Minecraft servers on Pterodactyl and Wings, and StealWish, all in Docker behind Caddy.
- **Local AI**: llama.cpp models spread across the nodes, with a load balancer in front.
- **Home automation**: the doorbell is an ESP8266 with custom firmware that publishes over MQTT.

---

## 🎯 Off the clock

What keeps me company while it compiles.

| | |
| :--- | :--- |
| 🎮 **Gaming** | Counter-Strike 2 · Minecraft |
| 📺 **Anime** | Monster · Suzumiya Haruhi no Yuuutsu · Ginga Eiyuu Densetsu |
| 🎵 **Music** | Taylor Swift · Sabrina Carpenter · Chappell Roan · Olivia Rodrigo |
| 🗣️ **Languages** | Spanish (native) · English (Cambridge C1 Advanced, Grade A · C2 level) |

---

<div align="center">

<img src="banner-footer.svg" alt="Everything you lose is a step you take" width="100%"/>

</div>
