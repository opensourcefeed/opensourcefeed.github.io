---
layout: post
title: "PorteuX 3.0 Released: Linux 7.4, Xfce on Wayland, GRUB"
categories: [porteux, slackware, release]
tags: [porteux, porteux-3, slackware, xfce, wayland, release]
description: "PorteuX 3.0 is out with Linux 7.4, a Wayland-based Xfce session, a new graphical installer, GRUB in place of syslinux, and updated desktops like GNOME 51."
image: /assets/images/post-images/porteux/porteux-3-0-release.webp
---

The PorteuX project released PorteuX 3.0 on December 21, 2026. The new version of this Slackware-based, modular Linux distribution moves to Linux 7.4, makes Xfce start in a Wayland session by default, and adds a graphical installer. It also replaces syslinux with GRUB.

![PorteuX 3.0 release with Linux 7.4 kernel, Xfce Wayland session and new graphical installer](/assets/images/post-images/porteux/porteux-3-0-release.webp)

This is a major release with changes to boot and install. If you run an earlier version, read the upgrade notes below before you replace your USB stick or edit boot options. The release notes give no upgrade procedure from 2.x, so a fresh copy is the safe route. New users get the most from the installer and the Wayland desktops.

## What's new in PorteuX 3.0

### Desktop

- **Xfce on Wayland by default:** PorteuX ships `xfwm-wayland`, a Wayland compositor for Xfce written by the project. Xfce now starts in a Wayland session by default. See other [Slackware-based distributions](/distribution/slackware-based/) for comparison.
- **Newer desktops:** Cinnamon 6.8.7, COSMIC 1.12.0, GNOME 51.2, KDE Plasma 6.8.4, LXQt 2.5.1 and MATE 1.28.3.
- **Wayland login for KDE:** the SDDM greeter on the KDE Plasma spin now runs on Wayland.
- **Wayland fixes:** the notes list many fixes across the Wayland sessions.
- **NVIDIA 620.85.02:** the proprietary driver is updated.

### Installer and boot

- **Graphical installer:** it can download the latest ISO or use one you already have, then write it to a drive. The project first released it as a separate download, and it runs on Linux only for now.
- **GRUB replaces syslinux:** this adds 32-bit UEFI support and better behavior in virtual machines and with Ventoy. `/boot` can also sit on exFAT.
- **New boot folder:** files move from `/boot/syslinux` to `/boot/porteux`.
- **Cheatcode change:** `norootmount` replaces `rootmount`, and rootcopy is now mounted by default instead of copied.

### Kernel and performance

- **Linux 7.4:** built with Clang, with full LTO and AutoFDO enabled.
- **New hardware support:** `ntsync` is on, along with drivers for NPUs and AI accelerators from AMD, Intel, Habana and Qualcomm.
- **New defaults:** `bbr` for TCP congestion control and `fq_codel` for queueing. PSI is available but off by default; boot with `psi=1` to enable it.
- **Faster builds of core tools:** Python, 7zip and zstd use profile-guided optimization. The notes also report faster file type detection in glib2 and faster folder opening in Thunar.
- **Out-of-memory handling:** the system now ends the largest process instead of freezing when RAM runs out.

### Packages and fixes

- **VirtualBox shared folders** now work without extra setup.
- **`getpkg`** picks the fastest Slackware mirror.
- **Added:** `xorriso`, `wl-clipboard`, `xdg-desktop-portal-wlr`, `flex` and `libxslt`.
- **Removed:** `syslinux`, Python `tkinter`, Samba domain controller files (file sharing stays), and many legacy libraries.

## A note on the benchmarks

The developer reports that a 31-test Phoronix Test Suite run put PorteuX 16% ahead of CachyOS and 10% ahead of Ubuntu on average. These numbers come from the project itself, so treat them as a starting point and test on your own hardware. The full results are on the project's wiki.

## Download PorteuX 3.0

Get the ISO from the [official GitHub releases page](https://github.com/porteux/porteux/releases/latest). The project also points to a mirror at [slackware.uk](https://slackware.uk/porteux/). The release notes do not list checksums, so check the release assets for any hash files before you write the image. You can learn more about the project on our [PorteuX page](/distribution/porteux).

If you build kernel drivers, the notes now recommend `CC=clang LD=ld.lld`. PorteuX runs on older machines as long as the CPU supports SSE4.2.

## References

- [PorteuX 3.0 release notes (GitHub)](https://github.com/porteux/porteux/releases/tag/v3.0)
- [PorteuX project repository](https://github.com/porteux/porteux)
- [PorteuX benchmarks (wiki)](https://github.com/porteux/porteux/wiki/Benchmarks)
- [xfwm-wayland compositor](https://github.com/fulalas/xfwm-wayland)
