<div align="center">

<img src="images/icon-256.png" alt="ForeverLan icon" width="128" height="128">

# ForeverLan

**Your home. Your server. Your friends.**

Play WoW Forever together on your home network. One computer hosts its own server and can play along. Your friends find it on the network and join through the WoW Forever launcher.

![Version](https://img.shields.io/badge/version-1.0.0-E9B95C)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-0078D6)
![License](https://img.shields.io/badge/license-freeware-8E6CC8)
![Languages](https://img.shields.io/badge/UI-32%20languages-4CAF50)

**[⬇ Download 1.0.0](https://github.com/OxideGer/ForeverLan-Releases/releases/tag/v1.0.0)** · [Manual](manual.md) · [License](LICENSE.txt)

</div>

![Hosting with ForeverLan](images/host.png)

## What it does

| | |
|---|---|
| 🏰 **Host** | Opens your repack for the home network with one switch and restores everything when you stop |
| ⚔️ **Join** | Finds servers on the network, checks their identity and hands a join code to the launcher |
| 🔍 **Diagnostics** | Shows separately whether login, web login and game world can be reached |

![Joining a server](images/join.png)

<sub>Screenshots show sample data.</sub>

## Getting started

Extract the archive for your system and start ForeverLan. Nothing needs to be installed.

| System | Start | Note |
|---|---|---|
| Windows 10 and 11 (x64) | `ForeverLan.exe` | Not signed. Windows may ask before the first start |
| Linux (x64, with a desktop) | `ForeverLan` | Hosting needs nftables and pkexec |
| macOS 14 or newer (Apple silicon) | `ForeverLan.app` | Not notarized. Allow the first start under System Settings › Privacy & Security |

The [manual](manual.md) explains hosting, joining and every limit.

## Good to know

- Only private networks. ForeverLan never opens router ports, tunnels or internet access.
- Hosting asks for administrator rights once, only for its own firewall rules.
- Every change is shown before it happens and is backed up for the way back.
- No passwords, no account data, no telemetry.

## Status

The complete switch cycle, recovery, discovery and identity checks are covered by automated tests with stand-in servers on Windows, Linux and macOS. A session between two real PCs has not been confirmed yet. Please make a backup of your repack before you host for the first time and report what you find.

German and English were written directly. The other 30 languages were created with AI assistance and have not been reviewed by native speakers yet. Corrections are welcome.

## Help and downloads

- Download only from the [releases of this page](https://github.com/OxideGer/ForeverLan-Releases/releases/tag/v1.0.0) and compare the file with the SHA256SUMS file.
- If your antivirus reports a file, do not run it. Tell us the file name and the name of the detection on Discord.
- Questions and feedback: [ForeverCore Discord](https://discord.gg/vXBKZTMGVr)
- Like the app? [Buy me a coffee](https://www.paypal.com/paypalme/tempritscher/1) ☕

More apps: [Server Manager](https://github.com/OxideGer/ServerManager-Releases) · [RealmForge](https://github.com/OxideGer/RealmForge-Releases)

## License

Free to use, see [LICENSE.txt](LICENSE.txt). The artwork is based on the Forever Launcher ([MIT license](LICENSE-ForeverLauncher.txt)). Other components: [third-party notices](THIRD-PARTY-NOTICES.txt).

This repository holds downloads and documentation. The source code is not public. "Source code" on the release page only contains these pages.

Unofficial fan project. Not affiliated with, endorsed or sponsored by Blizzard Entertainment.
