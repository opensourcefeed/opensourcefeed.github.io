---
layout: distribution
uid: midnight
title: 'MidnightBSD'
Category: Distribution
redirect_from:
  - /distribution/midnight
permalink: /distribution/midnightbsd
type: BSD
logo: midnightbsd-logo.png
home_page: https://www.midnightbsd.org
desktops: [xfce, cinnamon, mate, gnome, plasma]
base : [freebsd]
preview: midnightbsd-preview.jpg
tagline: The BSD for everyone

description : MidnightBSD is a desktop-focused FreeBSD fork. Its installer lets you pick a desktop, including its own Workspace, Xfce, GNOME and KDE Plasma.

releases:
  MidnightBSD 4.1: /midnightbsd-4-1-released/
  MidnightBSD 1.0: "https://www.midnightbsd.org/pipermail/midnightbsd-users/Week-of-Mon-20181008/005590.html"
---

MidnightBSD is a desktop-focused operating system forked from [FreeBSD](/distribution/freebsd). It gives BSD fans a ready-to-use graphical system for everyday work like browsing, email and office tasks, without building a desktop from a bare FreeBSD install. The project is small and led by Lucas Holt, who handles release engineering.

## Key facts

- **Base:** FreeBSD. The 4.0 series sits on a FreeBSD 13 base.
- **Default desktop:** MidnightBSD Workspace, the project's own desktop (`x11-wm/midnight-wm`), as of 4.1.
- **Desktop choices:** first boot asks you to pick Workspace, Xfce, Cinnamon, MATE, GNOME, KDE Plasma, or GNUstep with Window Maker.
- **Package manager:** mport, MidnightBSD's own tool. DVD installs include mport packages.
- **Architectures:** amd64 and i386, plus virtual machine images. <!-- VERIFY: i386 still shipped in 4.1 -->

## Desktop choice at first boot

You don't need to choose a desktop at install time. First boot asks which desktop you want. Picking GNOME enables gdm instead of mlogind. To pick up the new sessions, copy `/usr/share/skel/dot.xinitrc` to `~/.xinitrc`.

## Other 4.1 installer changes

- bsdinstall now offers a DNS provider selection during network setup.
- xdm and console logins provide `XDG_RUNTIME_DIR` through the new `pam_xdg(8)` module. After upgrading, run etcupdate or mergemaster.

## Who should use MidnightBSD?

Pick it if you want a BSD desktop with sane defaults and don't mind a smaller package catalogue. If you need the newest hardware support or the latest upstream kernel and ZFS work, plain FreeBSD moves faster. Reviewers have noted MidnightBSD lags upstream, so read the [release notes](https://www.midnightbsd.org/notes/) before you put it on anything important.

## Download MidnightBSD

Get ISO and VM images from the [official download page](https://www.midnightbsd.org/download/). See our [4.1 release story](/midnightbsd-4-1-released/) for the full list of changes.

## FAQ

**Is MidnightBSD the same as FreeBSD?**
No. It is a fork with its own mport package system and desktop-first defaults.

**Which desktop does MidnightBSD use?**
MidnightBSD Workspace by default since 4.1. You can also choose Xfce, Cinnamon, MATE, GNOME, KDE Plasma or GNUstep with Window Maker at first boot.

**Where can I find more BSD systems?**
See the [BSD distributions](/distribution/bsd/) list.