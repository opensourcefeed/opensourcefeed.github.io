---
layout: distribution
uid: salix
title: 'Salix'
Category: Distribution
type : Linux
permalink: /distribution/salix
logo: salix.png
preview: salix.png
home_page: https://salixos.org/
forum: https://forum.salixos.org/
last_modified_at: 2026-12-25
seo:
  type: OperatingSystem
desktops: [xfce]
base : [slackware]
tagline: Slackware simplified
image: /assets/images/preview/salix.png
description: "Salix is a Slackware-based Linux distro with an Xfce desktop and dependency-aware package tools. Learn what it offers, what it needs and who it suits."

releases:
  Salix 2026.12: /salix-2026-12-release/
  Salix Live Xfce 15.0: /salixlive-xfce-15/
  Salix 15.0: /salix-15.0-release/

screenshots:
  Salix 15.0: /salix-15.0-release/

faq:
  Is Salix compatible with Slackware?: Yes. The project describes Salix as fully backwards compatible with Slackware. What it adds on top includes its own repositories, dependency handling and configuration tools.
  Does Salix resolve package dependencies?: Yes, for packages from repositories that carry dependency information, using slapt-get or Gslapt. Plain Slackware does not do this. Building from SlackBuilds.org with slapt-src has only limited dependency handling.
  Is there a 32-bit version of Salix?: Salix 15.0 has 32-bit ISO images. Salix 2026.12 is 64-bit only.
  Does Salix have a live edition?: SalixLive Xfce 15.0 images are available in 32-bit and 64-bit builds. The download page lists no live image for 2026.12.
  Is Salix still maintained?: Yes. Salix 2026.12 came out in December 2026. The project has said that long gaps between stable ISOs follow Slackware's own release cycle.
---

**Salix** is a Linux distribution built on [Slackware](/distribution/slackware-based/) and designed for desktop use. It keeps Slackware's simple design and stays compatible with it, then adds the parts many people miss: package tools that handle dependencies, graphical and text-mode settings tools, and a ready-made [Xfce](/desktop/xfce) desktop. The project calls it "Linux for the lazy Slacker".

Former Zenwalk developers, including George Vlahavas, Pierrick Le Brun and Thorsten Mühlfelder, started Salix in 2009. A community of volunteers develops it.

## What Salix adds to Slackware

Slackware leaves dependency tracking and much of the system setup to you. Salix takes on some of that work without replacing Slackware's foundations.

- **One application per task:** the install image picks a single program for each job, so the menus stay short.
- **Its own repositories:** Salix offers extra packages with dependency information, on top of the Slackware base.
- **Settings tools:** small utilities cover language, keyboard layout, clock, users, system services, repository mirrors and UEFI boot entries. Most also work in a terminal.
- **Translations:** the Salix tools are localized, and a language tool changes the system locale after install.
- **Flatpak:** you can install apps from Flathub alongside native packages.

## Package management in Salix

| Tool | What you use it for |
| --- | --- |
| Gslapt | Browsing, installing and upgrading packages in a graphical window |
| slapt-get | The same jobs from the command line |
| slapt-src | Building software from SlackBuilds.org scripts |
| spkg | Installing or removing a single local package file, with no dependency checks |
| flatpak | Installing apps from Flathub |

Prefer a package from the Salix repositories when one exists. slapt-src is useful for the rest, but SlackBuilds.org does not list every dependency, so you may need to install some yourself. An update notifier in the system tray tells you when new packages are ready.

## Installation and system requirements

Salix uses a text-based installer with dialog menus. You partition the disk with cfdisk or cgdisk, choose the target partitions and create a user account. That first user gets sudo rights, and the root account is disabled by default. Salix 2026.12 always installs the full system. Salix 15.0 also offers smaller Basic and Core modes.

The project's [startup guide](https://docs.salixos.org/guide/starting-up-salix/) lists this minimum recommended hardware:

- 1 GB of RAM
- 12 GB of disk space
- Any 64-bit processor for the 64-bit build, or a Pentium III at 1 GHz for 32-bit

The guide still describes the LILO boot loader, while Salix 2026.12 uses GRUB.

## Editions and releases

Xfce is the only desktop Salix ships today. Older releases also came in MATE, KDE, LXDE, Fluxbox, Openbox and Ratpoison editions.

The latest release is [Salix 2026.12](/salix-2026-12-release/), a 64-bit ISO; the release post covers what changed and how to upgrade from 15.0. For 32-bit hardware or a live image, look at the 15.0 downloads on the [official download page](https://salixos.org/download/).

## Who should use Salix?

Salix suits you if you want Slackware's plain, predictable system without setting up every part by hand. It is also worth a look for older computers, since its hardware needs are modest.

It is a weaker fit if you want frequent new ISOs, a choice of desktops at install time, or a graphical installer on the current release. Among Slackware relatives, [Slackel](/distribution/slackel) follows Slackware's development branch and borrows Salix tools, while [PorteuX](/distribution/porteux) is built to run as a portable, modular system.

For help, use the [Salix forum](https://forum.salixos.org/) or the [official documentation](https://docs.salixos.org/).
