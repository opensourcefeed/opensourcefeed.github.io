---
layout: distribution
uid: slitaz
title: 'SliTaz'
tagline: 'Tiny independent Linux that runs from RAM'
Category: Distribution
type: Linux
permalink: /distribution/slitaz
logo: slitaz-logo.png
image: /assets/images/preview/slitaz-preview.webp
preview: slitaz-preview.webp
preview_caption: SliTaz cooking desktop with the Cocon quick settings panel open
home_page: https://www.slitaz.org/en
desktops: [lxde]
base: [independent]
description: "SliTaz guide: an independent Linux distro built from source that boots from 20 MB ISOs and runs in RAM. ISO flavors, RAM needs, spk packages, Cocon desktop and FAQ."
releases:
  SliTaz 5.1: /slitaz-5-1-release/
  SliTaz 5.1-RC1: /slitaz-5-1-rc1-release/
last_modified_at: 2026-12-22
seo:
  type: SoftwareApplication
  lastUpdate: 2026-12-22
faq:
  "How much RAM does SliTaz need?": "It depends on the ISO. The text-mode base ISO boots with 128 MB (32-bit) or 192 MB (64-bit). The core ISO with the Cocon desktop needs at least 384 MB on 32-bit and 512 MB on 64-bit, and the firefox ISO needs 1 GB. The project suggests roughly double those figures for comfortable use."
  "Is SliTaz based on Debian or another distribution?": "No. SliTaz is an independent distribution. Every package is compiled from source using the project's own build recipes, and it uses its own package manager, installer and boot scripts."
  "Does SliTaz still support 32-bit PCs?": "Yes. Every ISO is offered for i486 as well as x86_64, and a core-retro ISO with the older Linux 3.16 kernel targets very old 32-bit hardware that newer kernels no longer handle well."
  "What are the default SliTaz live login details?": "The live system has a user tux with password tux and a root account with password root. Change both before connecting a live system to an untrusted network."
  "Can I install SliTaz to a hard drive or USB stick?": "Yes. The tazinst installer has graphical and text modes and can do a full install or a frugal install. It can use a whole disk, partitions you prepared or a USB stick. You can also keep a live USB with a persistent home folder."
  "What is the difference between tazpkg and spk?": "spk is the newer SliTaz package manager and adds upgrade rollback and a graphical front end. tazpkg is the classic tool. Both share the same package database, so commands and scripts written for tazpkg keep working."
---

**SliTaz** is a very small, independent Linux distribution designed for old computers, low-memory machines and portable rescue systems. The whole system boots from a CD or USB stick and runs entirely in RAM, so it stays fast even on hardware that struggles with mainstream distributions. ISO images start at about 20 MB for a text-mode system and stay under 100 MB for a full graphical desktop.

Christophe Lincoln (known as Pankso) started SliTaz in early 2006 in French-speaking Switzerland. The first public build was 15 MB and, like every release since, was compiled from source rather than derived from another distribution. SliTaz is free software released under the GNU General Public License.

## Key Features of SliTaz

- **Runs from RAM**: The live system loads into memory at boot, so applications start quickly and the boot media can be removed. Half of the RAM is set up as compressed zram swap, which stretches small amounts of memory further.
- **Tiny ISO images**: Images are compressed with zstd. The core desktop ISO is 62 MB for 32-bit PCs and 89 MB for 64-bit PCs.
- **Built from source**: Each package is compiled from a recipe (a "receipt") in the SliTaz build tree, called the wok, using the project's Cookutils tools. ISOs are generated with Metier, which replaced the older TazLito tool.
- **Simple system internals**: Boot scripts are plain shell scripts, and BusyBox provides many core utilities, which keeps the base system small and easy to read.
- **Fast desktop start**: The project reports that the desktop is ready in under five seconds on a recent NVMe laptop.
- **Both 32-bit and 64-bit**: All main ISOs are offered for i486 and x86_64. The 64-bit images boot on BIOS and UEFI machines, while the 32-bit images boot on BIOS or UEFI in CSM mode. A Raspberry Pi edition is also listed for ARM.

## SliTaz ISO Flavors and Hardware Requirements

SliTaz ships several ISO flavors so you can match the system to your hardware. Sizes below are for the 5.1 stable images.

| ISO | What it contains | 32-bit size / minimum RAM | 64-bit size / minimum RAM |
|---|---|---|---|
| base | Text-mode system | 20.3 MB / 128 MB | 31.5 MB / 192 MB |
| core | Cocon desktop, installer, Toile browser | 62.3 MB / 384 MB | 88.7 MB / 512 MB |
| firefox | core plus Firefox ESR | 150.3 MB / 1 GB | 180.3 MB / 1 GB |
| core-retro | core with the Linux 3.16 kernel for very old PCs | 47.3 MB / 384 MB | not offered |
| core-3in1 | Core desktop, minimal graphical system and text console on one image | 48.4 MB / 128 MB | 89.7 MB / 192 MB |

The core-3in1 boot menu picks the largest system your RAM can hold, which makes it a good choice for a USB stick you carry between machines. There are also 64-bit images set up for Korean (firefox-ko) and Simplified Chinese (core-zh_CN and firefox-zh_CN). Firefox on 32-bit PCs needs a processor with SSE2.

For comfortable everyday use the project suggests about 256 MB for base, 768 MB for the 32-bit core and core-retro images, 1 GB for the 64-bit core image and 2 GB for the firefox image. The current kernel is Linux 6.12 LTS.

## Cocon Desktop and Default Applications

The default SliTaz desktop is **Cocon**, a set of small GTK3 tools written for SliTaz that run on the Openbox window manager. It began as LXTaz, a collection of tools layered on [LXDE](/desktop/lxde), and now has its own panel, session, quick settings menu and dock. Cocon includes a media player, text editor, image viewer, screen locker, preferences tool and a remote SSH client. An LXDE session with LXPanel and PCManFM is still available for users who prefer it.

The default web browser is **Toile**, a lightweight GTK3 browser built on Soie, a web engine written in C by the SliTaz project. If you need full compatibility with modern websites, the firefox ISO adds Firefox ESR. System settings are handled by **Trame**, which has graphical, text-interface and command-line front ends and replaces the older TazPanel on the ISO images.

## Package Management with spk and tazpkg

SliTaz uses its own package tools rather than APT, DNF or pacman:

- **spk** (SliTaz Packages Toolkit) is the main package manager. It can roll back an upgrade with `spk rollback`, which is useful on machines you maintain rarely, and it has a GTK3 front end called spk-gui.
- **tazpkg** is the classic package manager. It shares its database with spk, so older guides and scripts still work.

The repositories hold around 6,000 packages for i486 and 5,700 for x86_64, and you can browse them at [pkgs.slitaz.org](https://pkgs.slitaz.org/). The selection is far smaller than in [Debian](/distribution/debian), so check that the software you rely on is available before committing to SliTaz on a main machine.

## Installing SliTaz

Write the ISO to a USB stick or CD and boot it to try SliTaz live. The default live accounts are `tux` / `tux` and `root` / `root`. From the live session you have three options:

1. **Live only**: Keep using the USB stick, optionally with persistent storage on the stick or on a mounted partition.
2. **Frugal install**: Copy the compressed system to disk and keep running it from RAM, which preserves the speed of the live system.
3. **Full install**: Install to a disk or partition with the **tazinst** installer, which offers GTK3 and text modes and sets up GRUB for BIOS and UEFI. It can take over a whole disk or use partitions you prepared, so back up anything on the target disk first.

Check each download against its MD5 file with `md5sum -c` before writing it.

## SliTaz Release History and Release Model

SliTaz 1.0 shipped in March 2008, followed by 2.0, 3.0 in March 2010 and 4.0 in April 2012. From 2018 the project followed a rolling model with no numbered releases, so 4.0 remained the last stable version until December 2026. Stanislas Leduc (Shann) looked after the project infrastructure from December 2022, and Pankso returned to the project in 2026.

In 2026 the project rebuilt its packages and brought back a **Stable plus Cooking** model: a polished stable branch for users and an active cooking branch for development. [SliTaz 5.1-RC1](/slitaz-5-1-rc1-release/), published on 4 December 2026, was the release candidate, and [SliTaz 5.1](/slitaz-5-1-release/) followed as the stable release on 22 December 2026.

The 5.1 repository only receives bug fixes and security updates. Systems installed from RC1 or a cooking ISO can move to it without a reinstall by running `spk-mirror --release=5.1`, while the project recommends a fresh install that keeps `/home` for anyone still on 4.0. A later 6.0 release is planned on a new toolchain.

## Who Is SliTaz For?

- **Owners of old PCs**: The 32-bit and core-retro ISOs can bring useful life back to machines with a few hundred megabytes of RAM.
- **Rescue and portable use**: A small ISO on a USB stick boots quickly into a RAM-based system for repairing or recovering another computer.
- **Tinkerers and learners**: Shell-script boot scripts, a build-from-source toolchain and a small codebase make SliTaz a good system for learning how a Linux distribution fits together.
- **Not ideal for**: Users who need a large software catalog, proprietary drivers or OpenGL hardware acceleration, which is not available with the Xorg server in 5.1.

## How SliTaz Compares to Other Lightweight Distributions

[Tiny Core Linux](/distribution/tinycore) is even smaller at its minimum and also runs from RAM, but it expects you to assemble the system from extensions, while SliTaz gives you a ready-made desktop and installer in its core ISO. [Puppy Linux](/distribution/puppy) is similar in spirit, running from RAM with a frugal install option, but its official releases are built from the packages of larger distributions. [antiX](/distribution/antix) is based on Debian, which gives it access to a much larger package archive in exchange for bigger ISOs. SliTaz stands out for being fully independent and for supporting i486 PCs alongside 64-bit machines.

## SliTaz Community and Resources

- [Official website and downloads](https://www.slitaz.org/en/get/)
- [Documentation](https://doc.slitaz.org/) and [wiki](https://wiki.slitaz.org/)
- [Forum](https://maille.slitaz.org/) and [bug tracker](https://filature.slitaz.org/bugs)
- [Package browser](https://pkgs.slitaz.org/) and [source repositories](https://hg.slitaz.org/)
