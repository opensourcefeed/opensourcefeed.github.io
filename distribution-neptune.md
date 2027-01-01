---
layout: distribution
uid: neptune
title: 'Neptune'
Category: Distribution
type : Linux
permalink: /distribution/neptune
logo: neptune.png
preview: neptune-9.jpg
preview_caption: 'Neptune 9 live session with the KDE Plasma desktop. Image: Neptune project'
image: /assets/images/preview/neptune-9.jpg
home_page: https://neptuneos.com
forum: https://forum.neptuneos.com
last_modified_at: 2027-01-01
desktops: [plasma]
base : [debian, netrunner]

description : "Neptune is a Debian 13-based desktop distro with KDE Plasma, multimedia apps and Flathub. See what is in Neptune 9.2, system requirements and how to upgrade."

releases:
  Neptune 9.2: https://neptuneos.com/en/news-reader/neptune-9-2-is-here.html
  Neptune 9.1: https://neptuneos.com/en/news-reader/neptune-9-1-is-here.html
  Neptune 9.0 Maja: /neptuneos-9-0-maja-release/
  Neptune 8.0 Juna: /neptuneos-80/
  Neptune 7.5 Ada: /neptune-7.5-release/
  "Neptune 6.0": "/neptune-6.0-spike-release/"
  "Neptune 5.6": "/1-neptune-5.6-improved-gaming-experience/"
  "Neptune 5.4" : "/neptune-5.4-released-with-better-dark-theme-and-icon-theme/"
  "Neptune 5 'Refresh'" : "/neptune-os-5.0-refresh-released-with-updated-debian-base/"
  "Neptune 5" : "https://open-source-feed.blogspot.com/2017/05/neptune-plasma-5-edition-gets-another.html"
  "Neptune OS 4.5.4" : "https://open-source-feed.blogspot.com/2017/04/neptune-os-454-announced-with-linux.html"
  "Neptune OS 4.5.1" : "https://open-source-feed.blogspot.com/2016/05/neptune-os-451-is-available-now.html"

reviews:
  "Neptune 5 is a solid release with a few rough edges (DistroWatch)": "https://distrowatch.com/weekly.php?issue=20180416#neptune"
  "Taking a journey through Neptune 4.4" : "https://open-source-feed.blogspot.com/2015/09/taking-journey-through-neptune-44.html"

screenshots:
  "Neptune OS 4.5.1" : "https://distroscreens.blogspot.com/2016/05/neptune-os-451-screenshots.html"

faq:
  "Is Neptune based on Debian or Ubuntu?": "Neptune is based on Debian Stable, not Ubuntu. The Neptune 9 series uses Debian 13 Trixie, and Neptune 9.2 is built on Debian 13.8."
  "Which desktop does Neptune use?": "KDE Plasma. The Neptune 9.2 package list shows Plasma 6.3.6. There are no separate GNOME or Xfce editions on the download page."
  "How do I update Neptune 9.0 or 9.1 to 9.2?": "Install the regular system updates. The project says existing Neptune 9 users do not need to reinstall."
  "Can I upgrade from Neptune 8 to Neptune 9?": "Yes. The project provides an upgrade script for Neptune 8.x, and its announcement describes the move from 8.2. Back up your files first, because the script replaces the Debian 12 base with Debian 13."
  "Does Neptune run on 32-bit computers?": "No. The Neptune 9.2 download is a 64-bit ISO, and the project lists a 64-bit Intel or AMD processor as a requirement."
---

**Neptune** is a desktop Linux distribution based on [Debian](/distribution/debian) Stable. It pairs Debian's packages with a preconfigured [KDE Plasma](/desktop/plasma) desktop and a large set of multimedia software, so you can play, record and edit media without building the system up yourself. A two-person team runs the project.

## What is new in Neptune 9.2

Neptune 9.2 was announced on December 31, 2026. It is a maintenance release that moves the system to Debian 13.8 and brings in the latest security patches. It also fixes desktop crashes that could happen when a monitor was unplugged or changed.

| Component | Version in Neptune 9.2 |
| --- | --- |
| Debian base | 13.8 "Trixie" |
| Linux kernel | 6.12.123 |
| KDE Plasma | 6.3.6 |
| LibreOffice | 26.8.3 |
| Thunderbird | 153.9.0 ESR |
| Chromium | 156 |
| VLC | 3.0.24 |

The larger changes arrived with [Neptune 9.0 "Maja"](/neptuneos-9-0-maja-release/) in September 2025: the move to Debian 13, Plasma 6, a new icon theme and a refreshed installer.

## How Neptune differs from Debian with KDE

Debian can install Plasma too, so the real question is how much setup you want to do. Neptune adds:

- **Its own look**: custom Plasma themes, including dark and classic variants, plus matching boot and login artwork.
- **Ready-made app selection**: media, office and backup tools are installed from the start.
- **Flathub in Discover**: Flatpak support has been built into the software centre since Neptune 8.0, which helps when Debian's version of an app is too old for you.
- **USB tools**: Persistent Creator lets a live USB stick keep your changes between restarts.

The project aims to ship a newer kernel and a slightly newer Plasma than Debian. In 9.2, though, both the 6.12 kernel and Plasma 6.3 are from the same series as Debian 13, so don't choose it expecting much newer hardware support than Debian offers.

## Multimedia and everyday applications

The 9.2 image includes:

- **Audio**: Amarok for music, with Audacity and Ardour for recording and editing
- **Video**: VLC for playback, Kdenlive for editing and Neptune's own Encode tool for converting files
- **Graphics**: GIMP, Inkscape and Gwenview
- **Office and internet**: LibreOffice, Thunderbird and Chromium
- **Backup and encryption**: Timeshift, Back In Time and zuluCrypt

Firmware for common Wi-Fi and graphics hardware from Intel, AMD, NVIDIA, Realtek, Atheros and Broadcom is also included. Steam is not preinstalled, but the project says it is available from the repositories.

## System requirements and installation

The project lists these requirements:

- 64-bit Intel or AMD processor, 1 GHz
- 8 GB of RAM
- 8 GB of disk space

The ISO is about 3.3 GiB, so use a USB stick of at least 4 GB. It starts a live desktop where you can test your hardware, and the **Install Neptune** icon opens the Calamares graphical installer. The image also contains the signed boot files used for UEFI Secure Boot. The [download page](https://neptuneos.com/en/download.html) has direct links, a SHA-256 checksum and a signature file.

## Upgrading an existing Neptune system

- **From 9.0 or 9.1**: install the normal system updates to reach 9.2.
- **From 8.x**: use the upgrade script linked in the [Neptune 9.0 announcement](https://neptuneos.com/en/news-reader/neptuneos-9-0-maja-released.html). It needs at least 2.4 GB of free space and a working internet connection. Read the script and back up your files first, since it replaces the whole Debian base.

## Who should use Neptune

Neptune suits people who want a steady Debian system with Plasma and creative software already in place. It is less suitable if you have under 8 GB of RAM, need a desktop other than Plasma, or want new Plasma releases as soon as they come out. The small team is also worth weighing if you depend on quick support.

For similar systems, compare these:

- [MX Linux](/distribution/mx) is also based on Debian and offers several desktops.
- [Netrunner](/distribution/netrunner) is another Debian-based distribution with Plasma.
- [KDE neon](/distribution/kdeneon) is the better fit for the newest Plasma releases.
