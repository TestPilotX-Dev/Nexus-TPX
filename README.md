<p align="center">
  <img src="assets/hero.jpg" alt="Nexus TPX: Atmosphère, extended. Install and play your Switch games from a USB drive or hard drive." width="100%">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/TestPilotX-Dev/Nexus-TPX?include_prereleases&style=for-the-badge&label=release&labelColor=15111C&color=DF204D" alt="Latest release"></a>
  <a href="../../releases"><img src="https://img.shields.io/github/downloads/TestPilotX-Dev/Nexus-TPX/total?style=for-the-badge&label=downloads&labelColor=15111C&color=DF204D" alt="Downloads"></a>
  <a href="#-license"><img src="https://img.shields.io/badge/license-GPL--2.0-39384A?style=for-the-badge&labelColor=15111C" alt="License: GPL-2.0"></a>
  <a href="https://discord.gg/Q4bS9faTJA"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=15111C" alt="Join our Discord"></a>
</p>

<p align="center">
  <b>English</b> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <b>Nexus TPX</b> is Atmosphère with the Nexus USB layer, built by TestPilotX.<br>
  Install your games on a USB drive or an external hard drive and play them from HOME, like any other game.
</p>

## What is Nexus TPX?

<p align="center">
  <img src="assets/layers.jpg" alt="Three layers: Atmosphère, the official source of one exact version; the Nexus USB layer by TR4UNEXUS, its original creator; and Nexus TPX on top, with fixes, error screens and updates." width="100%">
</p>

Nexus TPX brings three things together:

- **Atmosphère at its core.** Every release is built from the official Atmosphère source of one specific version and supports the same system versions.
- **The Nexus USB layer.** USB and hard drive support comes from [Nexus](https://github.com/TR4UNEXUS/Nexus-Atmosphere) by TR4UNEXUS and works the way Nexus does: games load through the Nexus Loader, which is what lets them come from a drive.
- **Nexus TPX on top.** Fixes and improvements to the USB layer, error screens that explain what happened and our own boot logo. We also ship a new release for every Atmosphère update.

Each version name tells you what's inside. For example, `v1.12.2-tpx.1` is the first Nexus TPX build on Atmosphère 1.12.2.

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 💾 Games from USB or hard drive

Install your games on a USB drive or an external hard drive. They show up on HOME with a small USB badge and open like any other game, so your microSD stays free for everything else.

</td>
<td width="50%" valign="top">

### 🧰 Nexus Manager

Install and manage the games on your drive right on the console. It's built from its source code and updated together with Nexus TPX, never on its own.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⏏️ Safe eject

An Ultrahand overlay shows the state of your drive and ejects it safely before you unplug it.

</td>
<td width="50%" valign="top">

### 🩺 Error screens that help

If something closes, Nexus TPX tells you what it was and what to do next, in English or Spanish. The key data from Atmosphère's screen and the exact Nexus TPX version stay on screen.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔄 Always on the latest Atmosphère

When Atmosphère ships an update, Nexus TPX follows with a build on that exact version. You get every improvement listed here.

</td>
<td width="50%" valign="top">

### 🏷️ Easy to recognize

Nexus TPX shows its own logo while the console boots (with fusee, or in hekate with the `logopath=` line below), and System Settings › System shows `23.5.0|AMS 1.12.2+TPX|E`: the Atmosphère version, with our tag next to it.

</td>
</tr>
</table>

## ✅ All of Atmosphère, and more

| | Atmosphère | Nexus TPX |
| :-- | :--: | :--: |
| Built from the official Atmosphère source | ✅ | ✅ |
| Supports the same system versions | ✅ | ✅ |
| Updated with every Atmosphère release | ✅ | ✅ |
| Play games from a USB drive or hard drive | — | ✅ |
| Install games on your drive from the console | — | ✅ |
| Safe-eject overlay | — | ✅ |
| Error screens with next steps, in English and Spanish | — | ✅ |

## 🩺 When something goes wrong

<p align="center">
  <img src="assets/error-screen.jpg" alt="The Nexus TPX error screen: the game closed, three steps to fix it, and the error code, program, firmware, version and registers." width="85%">
</p>

The screen tells you what closed (a game, HOME, a homebrew app, a system module or the USB feature) and the steps that usually fix it. It also shows the error code, the program, the firmware, the exact Nexus TPX version and the key registers, so one photo is enough to ask for help. The full report is saved in `atmosphere/fatal_reports/`.

## 🎮 Requirements

| | |
| :-- | :-- |
| **Console** | A Nintendo Switch that can run custom firmware |
| **Bootloader** | [hekate](https://github.com/CTCaer/hekate) or [NX ARTEMIS](https://github.com/TestPilotX-Dev/NX-ARTEMIS) |
| **System version** | Up to the version listed in each release. Atmosphère 1.12.2 supports up to 23.5.0. |
| **Drive** | A USB flash drive, or an external hard drive or SSD, formatted as exFAT. FAT32 also works if no file is larger than 4 GB. NTFS is not supported. |
| **Power** | A 3.5" desktop hard drive needs its own power supply. |
| **Safe eject** | [Ultrahand](https://github.com/ppkantorski/Ultrahand-Overlay), to use the safe-eject overlay. |

## ⬇️ Download

<a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-latest%20release-DF204D?style=for-the-badge&labelColor=15111C" alt="Download the latest release"></a>

Get `nexus-tpx-<version>.zip` from the [latest release](../../releases/latest). It has everything: Nexus TPX, Nexus Manager and the safe-eject overlay. Each release lists what's new and the highest system version it supports.

## 🛠️ Installation

<p align="center">
  <img src="assets/steps.jpg" alt="Your games from USB in 3 steps: install Nexus TPX on your microSD, connect your drive, play from HOME." width="100%">
</p>

1. **Install Nexus TPX on your microSD.**
   - Extract the `.zip` to the root of your microSD and merge the folders.
   - Turn on the USB feature: open (or create) `atmosphere/config/system_settings.ini` and add these two lines in the `[atmosphere]` section:
     ```ini
     [atmosphere]
     enable_usb_content = u8!0x1
     enable_usb_content_route = u8!0x1
     ```
   - Coming from Nexus? Delete `atmosphere/kips/nexus-loader.kip` and, if you used a HOC pack, also `atmosphere/kips/hoc.kip` and `atmosphere/exosphere.bin`. Remove every `kip1=` and `secmon=` line that Nexus added to your hekate entries. Even without those lines, fusee loads those files if they're still on your microSD. Nexus TPX carries its Loader inside `package3`. It doesn't include overclocking: if you used HOC, you can also delete the `atmosphere/contents/00FF0000636C6BFF` folder (the HOC sysmodule) and `switch/.overlays/horizon-oc-overlay.ovl`.
2. **Connect your drive** to the dock's USB port, or to the USB-C port with an OTG adapter. Boot Nexus TPX from hekate, the same way you boot Atmosphère, and install your games on the drive with Nexus Manager.
3. **Play from HOME.** The games on your drive show up with a USB badge.

> [!TIP]
> To see the Nexus TPX logo while hekate boots, add `logopath=atmosphere/nexus-tpx/bootlogo.bmp` to your boot entry. hekate shows it during the boot wait, so `bootwait` must not be 0.

> [!NOTE]
> One-click setup with [NX Paradox](https://testpilotx.net/nx-paradox/) is coming soon. It will prepare your microSD and your drive for you.

## ⚠️ Known limitations

- **Sleep mode:** with the USB feature on, a Mariko console can crash when it wakes up (a known Nexus issue). Until it's solved, turn the console off instead of putting it to sleep while a drive is connected.
- **Unplugging:** eject the drive from the overlay, or turn the console off, before you unplug it.
- **NX Duo:** NX Duo and a USB drive can't be used at the same time, because both need the console's USB-C port.
- **Network shares:** playing games from a network share (SMB or NFS), Nexus's Direct Play, isn't included.
- **Homebrew menu with R:** holding R while opening a game on the drive closes it with an error. To open the homebrew menu with full memory, hold R on a game from the microSD or the console instead.

## ❓ FAQ

**Is Nexus TPX really Atmosphère?**
It's built from the official Atmosphère source of the version in its name, with the Nexus USB layer and the Nexus TPX changes on top, and it supports the same system versions. The main change is how games load: as in Nexus, they go through the Nexus Loader, which is what lets them come from a drive (and, like Nexus, it doesn't check ACID signatures). The Nexus layer also brings Nexus's changes to the cheat engine (dmnt), the error reports (erpt) and the kernel scheduler. `atmosphere/nexus-tpx/NOTICE.txt` lists the changes.

**How does it relate to Nexus?**
Nexus TPX is built on the USB layer of Nexus, by TR4UNEXUS, so the games on your drive work the way they do in Nexus. It adds improvements and fixes, error screens, its own boot logo and a release for every Atmosphère update. Nexus's Direct Play over the network, overclocking and branding aren't included.

**My drive doesn't show up. What can I check?**
Give it a few seconds: Nexus TPX starts the USB drive once HOME has loaded, so Nexus Manager may say there is no drive if you open it right away. If it still doesn't appear, check the format first: many drives come formatted as NTFS, which isn't supported, and need to be formatted as exFAT (formatting erases everything on the drive, so back it up first). A 2.5" hard drive may also need more power than the port gives: try the dock's USB port or a powered USB hub. A 3.5" drive needs its own power supply.

**Can I go back to regular Atmosphère?**
Yes, anytime. Copy the official Atmosphère files over Nexus TPX. Games installed on your drive need Nexus TPX to be played from there.

**Does it include games, keys or firmware?**
No. Nexus TPX doesn't include any games, keys, firmware or console files. Use your own games, legally obtained.

**Is this an official Atmosphère or Nexus release?**
No. Nexus TPX is an independent build by TestPilotX and isn't affiliated with Atmosphère or Nexus. If you have a problem with Nexus TPX, report it here, not to those projects.

## 🙏 Credits

Nexus TPX stands on the work of these projects and their authors:

- **[Atmosphère](https://github.com/Atmosphere-NX/Atmosphere)**, the open-source custom firmware for the Nintendo Switch, by SciresM, TuxSH, hexkyz, fincs and all of its contributors.
- **[Nexus](https://github.com/TR4UNEXUS/Nexus-Atmosphere)** by TR4UNEXUS: the USB layer and the USB Content overlay. It also carries work from [Atmosphere-CNX](https://github.com/CostelaCNX/Atmosphere-CNX).
- **[Nexus Manager](https://github.com/TR4UNEXUS/Nexus-Manager-Source)** by TR4UNEXUS (TechRepairs4U), the console installer, based on sphaira 1.0.7: [sphaira](https://github.com/NaGaa95/sphaira) is by ITotalJustice and its contributors, and is now maintained by NaGaa95.
- **[libultrahand](https://github.com/ppkantorski/libultrahand)** by ppkantorski, **switchbrew** ([libnx](https://github.com/switchbrew/libnx), hbl and hbmenu), **devkitPro**, and the **[Inter](https://github.com/rsms/inter)** typeface.

All credit for their work goes to them. Thank you!

## 📄 License

Nexus TPX is free software under the [GNU General Public License v2.0](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html), like Atmosphère and Nexus. Nexus Manager is under the GPL-3.0. Its complete source is what `atmosphere/nexus-tpx/nexus-manager/BUILDINFO-NexusManager.txt` lists: its public commit, the patches that ship with it in `atmosphere/nexus-tpx/nexus-manager/parches/`, and zstd's `build/cmake/` from [facebook/zstd](https://github.com/facebook/zstd) at the commit that file names.

Every release includes the licenses, the copyright notices and a written offer for the complete source code, in `atmosphere/nexus-tpx/`. To get the source of your version, open an [issue](../../issues) titled "Código fuente" (source code) and include the version from `atmosphere/nexus-tpx/BUILDINFO.txt`.

## 💬 Support

- **Discord:** join our [community](https://discord.gg/Q4bS9faTJA) for help, news and a heads-up on every release.
- **Website:** the whole ecosystem at [testpilotx.net](https://testpilotx.net).
- **Bug reports:** open an [issue](../../issues) with your Nexus TPX version (the first line of `atmosphere/nexus-tpx/BUILDINFO.txt`) and a photo of the error screen, if there is one.

---

<p align="center">
  <sub>Nexus TPX is part of the <a href="https://testpilotx.net">TestPilotX</a> ecosystem · NX Paradox · NX ARTEMIS · NX Duo</sub>
</p>
