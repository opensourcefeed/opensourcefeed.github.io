---
layout: post
title: "MX Linux 25.4 Released: Debian 13.8 and Liquorix 7.3 Kernel"
categories: [mx, debian, release]
tags: [mxlinux, mx-linux-25, debian-trixie, release, linux]
description: "MX Linux 25.4 'Infinity' is out with a Debian 13.8 base, Linux 6.12.122, a Liquorix 7.3.9 kernel on the Xfce AHS ISO, and a new direct download site."
image: /assets/images/post-images/mx/mx-linux-25-4-infinity-release.webp
---

The MX Linux team released MX Linux 25.4 "Infinity" on December 21, 2026. The new ISOs roll in every update through Debian 13.8 and move the standard kernel to Debian's 6.12.122. The Xfce AHS edition now ships a Liquorix 7.3.9 kernel for recent hardware.

![MX Linux 25.4 Infinity release with Debian 13.8 base, Linux 6.12.122 kernel and Liquorix 7.3.9 on the Xfce AHS edition](/assets/images/post-images/mx/mx-linux-25-4-infinity-release.webp)

This is a refresh, not a feature release. If you already run [MX Linux 25](/mx-linux-25-infinity-released/), you do not need to reinstall: the same changes reach you through the normal update channel. The new ISOs matter most for fresh installs, live USB use, and owners of new hardware who want the AHS build.

## What's new in MX Linux 25.4

### Base and kernels

- **Debian 13.8 base:** the ISOs include all updates through [Debian 13.8](https://www.debian.org/News/2026/20261121), plus later security fixes and all MX repository updates.
- **Linux 6.12.122:** the Xfce, KDE and Fluxbox ISOs use Debian's 6.12 LTS kernel, up from 6.12.107 in MX 25.3.
- **Liquorix 7.3.9 on Xfce AHS:** the Advanced Hardware Support ISO moves from Liquorix 7.2.6 to 7.3.9, for better support of new CPUs and GPUs.
- **Newer graphics stack on AHS:** AHS builds ship Mesa 26.1.4 and firmware backported from Debian Sid.

### Live system and installer

- **Better live boot:** updated BusyBox, an updated live GRUB boot loader, and better CPU microcode handling.
- **Earlier machine-id:** the live system now creates a unique machine-id earlier in boot, so systemd no longer drops into its "first boot" mode and some systemd features work as expected.
- **UEFI install fixes:** the installer handles UEFI systems better.
- **Ventoy cleanup:** if you install from a Ventoy USB stick, the installer now removes some udev rule files that Ventoy leaves on the new system.

### MX apps

- Many bug fixes in MX Tools, including security and feature updates.
- Updated translations.

## Download MX Linux 25.4

MX Linux 25.4 comes as Xfce, Xfce AHS, KDE Plasma and Fluxbox ISOs for 64-bit PCs, plus an arm64 respin for the Raspberry Pi. Get them from the [official download links page](https://mxlinux.org/download-links/) or as [torrents](https://mxlinux.org/torrent-files).

This release brings a new direct download site, **downloads.mxrepo.com**. The team says SourceForge's upload access is broken, so the ISOs are not on SourceForge yet, and mirrors will fill in over time. Each ISO has a SHA-256 checksum, a GPG signature and a signed checksum. Check them before you write the image to a USB stick, more so when you use a new download host.

The Fluxbox ISO has two known issues: the live boot menu shows the wrong release date (the ISO itself is current), and MX Welcome does not open on its own at first start. Report other problems on the [MX Linux forum](https://forum.mxlinux.org), and attach the output of Quick System Info.

For more on the distribution and its earlier releases, see our [MX Linux page](/distribution/mx) and the [MX Linux 25.2 release notes](/mx-linux-25-2-release/).

## References

- [MX-25.4 "Infinity" ISOs now available](https://mxlinux.org/blog/mx-25-4-infinity-isos-now-available/) (official announcement)
- [Updated Debian 13: 13.8 released](https://www.debian.org/News/2026/20261121)
- [MX Linux 25.4 "Infinity" is out with Linux kernel 7.3 (9to5Linux)](https://9to5linux.com/mx-linux-25-4-infinity-is-out-with-linux-kernel-7-3-based-on-debian-13-8)
- [MX Linux 25.3 released with Debian 13.7 updates (Linuxiac)](https://linuxiac.com/mx-linux-25-3-released-with-debian-13-7-updates/)
