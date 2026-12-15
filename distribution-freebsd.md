---
layout: distribution
uid: freebsd
title: 'FreeBSD'
Category: Distribution
type: BSD
permalink: /distribution/freebsd
logo: freebsd-logo.png
home_page: https://www.freebsd.org
base: Independent
tagline: BSD-licensed Unix-like OS for servers, storage and networking
description: "FreeBSD guide: OpenZFS, jails, bhyve, the current 15.2 release and support dates, supported hardware, installation and desktop options."
last_modified_at: 2026-12-15

releases:
  FreeBSD 15.2: /freebsd-15-2-released/
  FreeBSD 15.1: /freebsd-15-1-released/
  FreeBSD 14.5: /freebsd-14-5-released/
  FreeBSD 15.0: /freebsd-15-0-released/
  FreeBSD 14.4: /freebsd-14-4-released/
  FreeBSD 12.3: /freebsd-123-has-been-released/
  FreeBSD 11.2: "https://open-source-feed.blogspot.com/2018/06/freebsd-112-released-with-updated-gnome.html"
  FreeBSD 11.1: "https://open-source-feed.blogspot.com/2017/07/freebsd-111-released-with-support-for.html"
  FreeBSD 11.0: "https://open-source-feed.blogspot.com/2016/10/freebsd-110-release-is-available-now.html"
  FreeBSD 11.0-RC3: "https://open-source-feed.blogspot.com/2016/09/freebsd-110-rc3-released.html"
  FreeBSD 11.0-RC1: "https://open-source-feed.blogspot.com/2016/08/freebsd-110-rc1-released.html"
  FreeBSD 11.0 Alpha 4: "https://open-source-feed.blogspot.com/2016/06/freebsd-110-alpha-4-is-available-now.html"

faq:
  "Is FreeBSD a Linux distribution?": "No. FreeBSD is a separate Unix-like operating system descended from BSD Unix. It has its own kernel, C library and userland, all developed together by the FreeBSD Project. Much Linux software is available for FreeBSD as packages, and an optional compatibility layer can run many unmodified Linux binaries."
  "Is FreeBSD free to use commercially?": "Yes. FreeBSD is free to download and use, and the base system is released under the two-clause BSD license. It lets companies modify FreeBSD and ship it in their own products without publishing their changes."
  "Which FreeBSD version should I install?": "For a new install, use the current production release, FreeBSD 15.2 (released 15 December 2026). Choose the 14.x branch (currently 14.5) only if you need 32-bit x86 (i386) support or software that has not yet been tested on 15.x."
  "How long is a FreeBSD release supported?": "Each point release is supported until three months after the next point release on the same branch. FreeBSD 15.2 is supported until 30 September 2027. Starting with FreeBSD 15, each stable branch is supported for four years from its .0 release; the 15.x branch is expected to reach end of life on 31 December 2029."
  "Can FreeBSD run Linux applications?": "Often, yes. FreeBSD's optional Linux binary compatibility layer, known as the Linuxulator, runs many unmodified Linux programs. Dynamically linked programs also need a Linux userland installed under /compat/linux. Native FreeBSD packages are usually the better choice when one exists."
  "Is FreeBSD good for desktop use?": "It can be, but it takes more setup than most Linux distributions. The FreeBSD installer sets up a base system without a graphical desktop, so you add a display server and a desktop such as KDE Plasma, GNOME or Xfce from packages afterwards. GhostBSD and NomadBSD offer a ready-to-use FreeBSD-based desktop instead."
---

**FreeBSD** is a free, open-source, Unix-like operating system descended from BSD, the version of Unix developed at the University of California, Berkeley. It is best known as a server and storage platform: it ships OpenZFS, jails and the bhyve hypervisor in the base system, three firewalls, and a permissive two-clause BSD license that lets companies build products on it without releasing their changes.

The project began in 1993 as a set of patches for 386BSD, and FreeBSD 1.0 shipped in December 1993. Later releases were rebased on 4.4BSD-Lite. More than three decades on, FreeBSD is one of the most widely used BSD systems and the base for several other projects, including [GhostBSD](/distribution/ghostbsd) and [NomadBSD](/distribution/nomad).

## How FreeBSD differs from Linux

A Linux distribution combines the Linux kernel with a userland gathered from many independent projects. FreeBSD instead develops the **base system** (kernel, C library, core utilities, boot loader and system configuration) as one source tree, versioned and released together. Third-party software such as desktops, web servers and databases lives outside the base system, in the Ports Collection.

This split has practical consequences:

- **Predictable upgrades.** The base system is upgraded as a unit, separately from your applications, so updating Nginx or Python does not touch the kernel, and the reverse.
- **Consistent documentation.** The FreeBSD Handbook and the manual pages describe the same code that ships in the release.
- **A different license.** The Linux kernel is GPL-licensed. FreeBSD's base system uses the two-clause BSD license, which does not require derived works to publish their source code.
- **Different configuration.** Services are managed through `rc.conf` and `service` rather than systemd, and the default shell, file layout and tools follow BSD conventions.

FreeBSD is not a Linux distribution, but much of the same open-source software runs on both. For other BSD systems, see [NetBSD](/distribution/netbsd), [DragonFly BSD](/distribution/dragonfly) and the full [BSD operating systems list](/distribution/bsd/).

## Current FreeBSD releases and support

FreeBSD maintains two major branches at a time. As of December 2026, the supported releases are:

| Release | Released | Expected end of life |
|---|---|---|
| FreeBSD 15.2 (production) | 15 December 2026 | 30 September 2027 |
| FreeBSD 15.1 | 16 June 2026 | 31 March 2027 |
| FreeBSD 14.5 | 8 September 2026 | 30 June 2027 |
| FreeBSD 14.4 | 10 March 2026 | 31 December 2026 |

The FreeBSD Security Officer supports each point release until three months after the next point release on the same branch. From FreeBSD 15 onward, each stable branch is supported for four years from its .0 release: the 15.x branch is expected to reach end of life on 31 December 2029, and the 14.x branch on 30 November 2028. These are the earliest end-of-life dates, and the project may extend them.

New installs should use FreeBSD 15.2. Our [FreeBSD 15.2 release coverage](/freebsd-15-2-released/) covers its post-quantum SSH host keys, OpenZFS 2.4.4 and new network drivers, along with the upgrade steps from 14.5 and 15.1.

## Supported hardware and architectures

FreeBSD sorts architectures into support tiers. For the 15.x branch:

- **Tier 1 (fully supported):** amd64 (64-bit x86) and aarch64 (64-bit ARM).
- **Tier 2 (supported with fewer guarantees):** armv7, powerpc64, powerpc64le and riscv64.
- **No longer supported:** 32-bit x86 (i386), armv6 and 32-bit PowerPC are not supported on 15.x. i386 remains a Tier 2 platform on the 14.x branch.

Ready-made SD card images are available for single-board computers, including the Raspberry Pi 3 and 4, PINE64, ROCK64 and RockPro64. The FreeBSD/arm SD card images ship with default passwords for the `root` and `freebsd` users, so change both on first boot.

## Key technologies in the base system

### OpenZFS and boot environments

FreeBSD includes OpenZFS in the base system, and the installer can put the root file system on ZFS. That gives you checksummed data, snapshots, compression, send/receive replication and pooled storage from the first boot, which is why FreeBSD is common on file servers, backup targets and NAS appliances.

On a ZFS root, `bectl` manages **boot environments**: bootable snapshots of the system. Create one before an upgrade, and if the upgrade goes wrong, boot back into the old one. Since FreeBSD 15.2, the boot loader can also list and switch boot environments from its own prompt.

### Jails

Jails have been part of FreeBSD since the 4.x series, long before Linux containers became mainstream. A jail is an isolated environment with its own file system, users, processes and network addresses, running on the host's kernel. Jails are a lightweight way to separate services on one machine, and FreeBSD 15.0 added *service jails*, which confine a single system service with minimal setup.

### bhyve virtualization

bhyve, FreeBSD's BSD-licensed hypervisor, has been in the base system since FreeBSD 10.0. It runs FreeBSD, OpenBSD, many Linux distributions and Microsoft Windows as guests. On x86 it needs a CPU with Intel EPT or AMD RVI/NPT, and it also runs on 64-bit ARM.

### Firewalls and networking

The base system includes three firewalls, **PF**, **IPFW** and **IPFILTER**, along with the ALTQ and dummynet traffic shapers. That choice, together with FreeBSD's networking stack and broad network card support, makes it a common base for routers and firewall appliances.

### Linux binary compatibility

The optional Linux compatibility layer, called the **Linuxulator**, runs many unmodified Linux binaries. Statically linked programs work once the `linux` kernel module is loaded. Dynamically linked programs also need a Linux userland under `/compat/linux`. FreeBSD 15.2 added an `ntsync` driver compatible with the Linux interface used by Wine and Proton.

## Installing software: pkg, ports and pkgbase

FreeBSD offers more than 37,000 ported libraries and applications, installed in one of two ways:

- **Binary packages** with `pkg`, for example `pkg install nginx`. This is the fastest route and the right default for most users.
- **The Ports Collection**, which builds software from source and lets you change compile-time options, for example to enable or disable optional features.

The base system itself can also be managed with packages, an approach called **pkgbase**. Most 15.x installation media still install the traditional distribution sets, upgraded with `freebsd-update`, but with FreeBSD 15.2 the project recommends the packaged base system for new installs. On an existing system, `pkg which /usr/bin/uname` tells you which method it uses.

## How to install FreeBSD

FreeBSD offers several kinds of installation media on its [download page](https://www.freebsd.org/where/):

- **DVD ISO (`dvd1`) and full memstick image** for offline installs. The DVD image also includes a set of popular binary packages, such as a window manager and some applications.
- **`disc1` ISO**, a smaller offline installer without the extra packages.
- **`bootonly` ISO and `mini-memstick` image**, which download the system during install and need a network connection.
- **Virtual machine images** for amd64, aarch64 and riscv64, including minimal `BASIC-CI` images that support cloud-init style setup.
- **Cloud images** published directly by cloud providers, including Amazon EC2 and Google Compute Engine.

The text-based installer, `bsdinstall`, handles keyboard layout, disk partitioning (UFS or ZFS), optional components such as source code and debug symbols, network setup, users and services. It does not set up a graphical desktop.

## FreeBSD on the desktop

FreeBSD can run a full desktop, but you build it yourself after installation: install Xorg or a Wayland compositor and a desktop environment from packages, then configure the graphics driver. [KDE Plasma](/desktop/plasma), [GNOME](/desktop/gnome) and [Xfce](/desktop/xfce) are all available, along with lightweight window managers.

Laptop support is improving. FreeBSD 15.1 rebased the Intel `iwlwifi` Wi-Fi driver and other LinuxKPI-based wireless drivers on Linux 7.0, and 15.2 can save and restore backlight brightness across reboots. Even so, check your Wi-Fi card and GPU against the release's hardware notes before installing on a laptop.

If you want a FreeBSD desktop without the manual setup, look at a FreeBSD-based project instead:

- [GhostBSD](/distribution/ghostbsd): a desktop system that follows FreeBSD closely and installs a preconfigured desktop out of the box.
- [NomadBSD](/distribution/nomad): a live system designed to run from a USB drive.
- [MidnightBSD](/distribution/midnightbsd): a desktop-focused fork with its own `mport` package system.

Two more projects are historically tied to FreeBSD. [DragonFly BSD](/distribution/dragonfly) forked from FreeBSD 4.x in 2003 and is now developed independently. [TrueOS](/distribution/trueos), formerly PC-BSD, has been discontinued.

## Who should use FreeBSD

FreeBSD is a strong fit if you:

- run **storage servers or NAS systems** and want OpenZFS integrated into the base system;
- run **network appliances**, such as firewalls, routers or load balancers, and want PF or IPFW with a stable base;
- want to **host many services on one machine**, isolating each in a jail;
- ship a **commercial product** built on an operating system, where the BSD license matters;
- prefer a **documented, integrated system** with clearly separated upgrades for the OS and applications.

It is a weaker fit if you need a specific piece of proprietary Linux-only software, recent NVIDIA or Wi-Fi hardware that FreeBSD does not yet support, or a desktop that works out of the box. In those cases a Linux distribution or GhostBSD is usually the easier choice.

## Development and governance

FreeBSD is developed by a community of committers with commit access to the source tree. Committers elect the **Core Team**, which leads the project, every two years. Security advisories and errata are handled by the FreeBSD Security Officer team, and release engineering by a dedicated team.

The **FreeBSD Foundation**, a US 501(c)(3) non-profit organization, supports the project by funding development, infrastructure, security work and advocacy. Documentation includes the [FreeBSD Handbook](https://docs.freebsd.org/en/books/handbook/), the manual pages and the FreeBSD Forums, and the [release notes](https://www.freebsd.org/releases/) for each version list hardware support and changes in detail.
