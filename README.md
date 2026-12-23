# NextOS

A Linux desktop made to feel familiar if you come from Windows.
Una distribución Linux pensada para quien viene de Windows.

**[Download / Descargar](../../releases/latest)**

## Español

1. Descarga el archivo `.iso` de la última versión.
2. Comprueba que ha llegado entero. En Windows, en PowerShell:
   `Get-FileHash .\NextOS-*.iso` y compara el resultado con `SHA256SUMS`.
3. Grábalo en un USB de 4 GB o más con [Fedora Media Writer](https://fedoraproject.org/workstation/download),
   [Rufus](https://rufus.ie) (modo DD) o balenaEtcher. **Se borra todo lo que haya en el USB.**
4. Arranca el ordenador desde el USB. Puedes probarlo sin instalar nada.

Antes de instalar debes saber que:

- **Instalar borra el disco que elijas.** Haz antes una copia de lo que te importe.
- Hay que desactivar Secure Boot, y el ordenador tiene que arrancar en modo UEFI.
- Hasta ahora se ha probado en máquinas virtuales. El wifi, el sonido, la suspensión y las tarjetas
  gráficas de cada ordenador pueden fallar.
- No trae puestos el controlador de NVIDIA ni el códec H.264: se instalan después desde el menú. El de NVIDIA
  está en pruebas; todavía no se ha comprobado con una tarjeta real.

Una vez instalado, las versiones nuevas llegan solas: no hace falta volver a descargar la ISO.

## English

1. Download the `.iso` file of the latest release.
2. Check that it arrived whole: `sha256sum -c SHA256SUMS --ignore-missing` (PowerShell: `Get-FileHash`).
3. Write it to a USB stick of 4 GB or more with Fedora Media Writer, Rufus (DD mode) or balenaEtcher.
   **Everything on the stick is erased.**
4. Start the computer from it. You can try it without installing.

Before you install: **it erases the disk you choose**; Secure Boot must be off and the computer must start
in UEFI mode; it has only been tested in virtual machines so far, so Wi-Fi, sound, suspend and graphics
cards may not work on yours; the NVIDIA driver (experimental, not
yet tried on a real card) and the H.264 codec are installed afterwards from the menu.
New versions arrive by themselves once it is installed.

## Signature

`SHA256SUMS` is signed with the key in `RPM-GPG-KEY-nextos`:
`gpg --import RPM-GPG-KEY-nextos && gpg --verify SHA256SUMS.asc SHA256SUMS`

    41FE 2762 E228 39F8 12A6  1E3C 47D3 5C2B 52BF 5704

## What it is made of

- The packages of Fedora Linux, unmodified.
- The Linux kernel of Ubuntu 26.04 LTS, unmodified binaries in RPM packages (GPL-2.0).
- [Serpantinum](https://github.com/ilyamiro/serpantinum), modified (AGPL-3.0-or-later),
  [Quickshell](https://quickshell.org) (LGPL-3.0) and [Matugen](https://github.com/InioX/matugen) (GPL-2.0).
- The parts written for NextOS (MIT).

**Source code.** Each release carries the source of the kernel and of every package built for NextOS
(`*.src.rpm`, `linux_*`). `fedora-sources.txt` lists the exact source package of everything that comes from
Fedora, with the address where Fedora offers it. If one is missing or does not download, open an issue here and
we will give it to you. `sbom.spdx.json` and `licencias.md` list every package with its licence.

NextOS is made by Criscode and cris01 (CrislegenX). It is not affiliated with, or endorsed by, Fedora, Red Hat,
Ubuntu or Canonical. Those names belong to their owners. It comes with no warranty.
