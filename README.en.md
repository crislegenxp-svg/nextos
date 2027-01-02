# NextOS

**A Linux distribution made to feel familiar if you come from Windows.** Try it from a USB stick without installing; afterwards it keeps itself up to date.

[Download the latest version](../../releases/latest) · [Changes (Spanish)](CHANGELOG.md) · [Report a problem](../../issues) · [Español](README.md)

![The NextOS desktop](images/escritorio.png)

## Contents

[What it is](#what-it-is) · [Requirements](#requirements) · [Verify the ISO](#verify-the-iso) · [Install](#install) · [Updates](#updates) · [Desktops](#desktops) · [Nexty](#nexty) · [Known problems](#known-problems) · [In development](#in-development) · [Contributing](#contributing) · [Licence](#licence)

## What it is

Fedora Linux 45 with SELinux on, the unmodified kernel of Ubuntu 26.04 LTS (Linux 7.0), and a desktop built on Niri and Serpantinum with NextOS's own store, files, terminal, music, screenshots and task manager. Steam comes with Proton turned on for Windows games, though not all of them work. "Windows programs" opens .exe, .msi and .msix files with a double click: it installs Wine with one button, without a virtual machine, and not every program works. It sends no usage data.

## Requirements

A 64-bit (x86_64) computer with UEFI (Secure Boot may be on, except with an NVIDIA card), 2 GB of memory (4 GB or more recommended), 20 GB of disk and a 4 GB USB stick. No legacy BIOS, no ARM.

## Verify the ISO

Compare the result with the **SHA-256** in the text of the release:

```bash
sha256sum NextOS-*.iso            # Linux
Get-FileHash .\NextOS-*.iso       # Windows, PowerShell
```

To check the signature too, download this repository, copy the ISO into `checksums/VERSION` and, from there:

```bash
gpg --import ../../RPM-GPG-KEY-nextos
gpg --verify SHA256SUMS.asc SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing
```

Key fingerprint: `41FE 2762 E228 39F8 12A6  1E3C 47D3 5C2B 52BF 5704`.

## Install

> **Installing erases the disk you choose.** Back up first.

1. Write the ISO to the stick with Fedora Media Writer, Rufus (DD mode) or balenaEtcher. **Everything on the stick is erased.**
2. In the firmware settings, turn UEFI on. Turn Secure Boot off only if you have an NVIDIA card.
3. Start from the stick and choose to try or install. If the screen stays black, choose basic graphics.
4. Check Wi-Fi, sound and brightness, then open the installer and follow it.

In a virtual machine: UEFI, 4 GB of memory, an empty 40 GB disk and the ISO as the CD.

## Updates

New versions arrive by themselves and are installed while you work, without a restart. What the base of the system uses, like the kernel, goes in the next time you switch on. You can also run `sudo dnf upgrade`. You never need the ISO again. The previous kernel stays in the boot menu.

## Desktops

Settings > Desktops switches between the NextOS one, which comes installed, and two made with KDE Plasma that look like [Windows 11](images/windows-11.png) and [Windows 10](images/windows-10.png), downloaded separately. Their icons, pictures and sounds are original; nothing comes from Microsoft. If you have Windows on another disk, the Windows 11 one can copy its taskbar, colour, fonts, wallpapers and icons.

## Nexty

An optional robot dog for your desktop, from the store: feed it, play with it, decorate its house and take it for walks in 3D. It learns tricks, poses for photos and lies quietly by your side while you study. It only uses coins of the game, never real money. Its house grows, and you can walk through it in first person. On the walks there are people who greet you, shops you can walk into to buy food and, if you want, other people with their dogs, whose houses you can visit with a code: only written phrases and gestures, gifts of food and game coins, and block and report. That server is free and new; if it fails, you walk alone.

![A walk with Nexty](images/nexty-paseo.png)

## Known problems

- With Secure Boot on, NextOS begins with the spare kernel, that of Fedora. "Check my PC" can make your motherboard accept the one of NextOS. The NVIDIA driver needs Secure Boot off.
- Tested mostly in virtual machines and on very few computers: Wi-Fi, Bluetooth, suspend and some graphics cards may fail.
- The NVIDIA driver installs itself once there is internet, but has not been checked on a real card yet. Until it is there, the processor draws the desktop, which is slower.
- Installing next to Windows on the same disk is untested. The installer cannot encrypt the disk.
- The H.264 codec is installed afterwards, from the menu.

## In development

**Not available yet:** more places to walk with Nexty.

## Contributing

Open an [issue](../../issues) with what you did, what you expected and what happened, plus the version and the computer model. Reports from real computers help most. Issues are public: leave out passwords and personal data.

## Licence

The parts written for NextOS are MIT. Fedora packages keep their own licences; the kernel is GPL-2.0, [Serpantinum](https://github.com/ilyamiro/serpantinum) (modified) AGPL-3.0-or-later, [Niri](https://github.com/niri-wm/niri) (modified) GPL-3.0-or-later, [Quickshell](https://quickshell.org) (modified) LGPL-3.0, [xwayland-satellite](https://github.com/Supreeeme/xwayland-satellite) (modified) MPL-2.0 and [Matugen](https://github.com/InioX/matugen) GPL-2.0.

**Source code** of the kernel and of every package built for NextOS, the list of Fedora sources and all the licences are in [nextos-sources](https://github.com/crislegenxp-svg/nextos-sources/releases), under the same version number. If something is missing, open an issue and we will give it to you.

Made by Criscode, Cris01 (CrislegenX) and VirtualVentures. Not affiliated with or endorsed by Fedora, Red Hat, Ubuntu, Canonical or Microsoft. No warranty.
