---
layout: distribution
uid: 4mlinux
title: '4MLinux'
Category: Distribution
type : Linux
permalink: /distribution/4mlinux
logo: 4mlinux.png
preview: 4MLinux.jpg
home_page: https://4mlinux.com/
desktops: [JWM]
base : Independent
tagline: maintenance, multimedia, minserver & mystery
image: /assets/images/preview/4MLinux.jpg
description: "4MLinux is a small, independent 64-bit Linux distro for system rescue, multimedia, mini servers and games. Latest release 4MLinux 53.0, requirements and setup."

releases:
  4MLinux 53.0 STABLE: /4mlinux-53-0-stable-release/
  4MLinux 52.0 STABLE: /4mlinux-52-0-stable-release/
  4MLinux 51.0 STABLE: /4mlinux-51-0-release/
  4MLinux 49.0 STABLE: /4mlinux-49-0-stable-release/
  4MLinux 47.0 STABLE: /4m-linux-47-stable/
  4MLinux 46.0 STABLE: /4mlinux-46-release/
  4MLinux 44.0 STABLE: /4mlinux-44-release/
  4MLinux 43.0 STABLE: /4mlinux-43-release/
  4MLinux 41.0 STABLE: /4mlinux-41.0-release/
  4MLinux 38.0 STABLE: /4mlinux-38.0-release/
  4MLinux 37.0 STABLE: /4mlinux-37.0-release/
  4MLinux 35.0 STABLE: /4mlinux-35.0-release/
  4MLinux 32.0 STABLE: "https://4mlinux-releases.blogspot.com/2020/03/4mlinux-320-stable-released.html"
  4MLinux 31.0 STABLE: "https://4mlinux-releases.blogspot.com/2019/12/4mlinux-310-stable-released.html"
  4MLinux 30.0 STABLE: "https://4mlinux-releases.blogspot.com/2019/09/4mlinux-300-stable-released.html"
  4MLinux 29.0 STABLE: "https://4mlinux-releases.blogspot.com/2019/06/4mlinux-290-stable-released.html"
  4MLinux 28.0 STABLE: "https://4mlinux-releases.blogspot.com/2019/03/4mlinux-280-stable-released.html"
  4MLinux 27.0 STABLE: "/1-4mlinux-27.0-release/"
  4MLinux 26.0 STABLE : "/01-4MLinux-26.0-released-with-updated-packages-and-features/"
  4MLinux 25.0 STABLE : "https://open-source-feed.blogspot.com/2018/06/4mlinux-250-stable-release-is-available.html"
  4MLinux 22.1 STABLE : "https://open-source-feed.blogspot.com/2017/08/4mlinux-221-stable-released-with-better.html"
  4MLinux 22.0 STABLE : "https://open-source-feed.blogspot.com/2017/07/4mlinux-220-stable-released-with.html"
  4MLinux 17.0 STABLE : "https://open-source-feed.blogspot.com/2016/05/4mlinux-170-stable-released.html"
  4MLinux 16.0 BETA : "https://open-source-feed.blogspot.com/2016/01/4m-linux-160-beta-released.html"
  4MLinux 15.0 STABLE : "https://open-source-feed.blogspot.com/2016/01/4mlinux-150-stable-released.html"

screenshots:
  4MLinux 29.0 : "/1-4mlinux-29.0-stable-screenshots/"

faq:
  "What does the 4M in 4MLinux stand for?": "Maintenance, Multimedia, Miniserver and Mystery. They are the four jobs the distribution is built around: system rescue, media playback, small servers and simple Linux games."
  "Can 4MLinux run on a 32-bit computer?": "No. Current 4MLinux releases are built for x86_64 only and need a 64-bit processor. The 32-bit option the project mentions refers to 32-bit UEFI firmware, not 32-bit CPUs. For a 32-bit PC, look at antiX or Tiny Core Linux instead."
  "How much RAM does 4MLinux need?": "The project lists 300 MB of RAM for a system installed to a hard drive and 2000 MB of RAM to run it as a live CD or USB."
  "How do I install 4MLinux to a hard drive?": "Boot the live image and run the install2hd script. It formats the target partition as ext4 and makes it bootable, so pick the partition with care. Both BIOS and UEFI machines are supported."
  "Does 4MLinux have a package manager?": "Not a full one. Software comes as addons (addon_*.tar.xz archives) that you install with the small zk tool. The same tool updates the system to the latest stable release with zk update."
  "Is 4MLinux free and open source?": "Yes. 4MLinux is released under the GNU General Public License, version 3 or later, and is free to download from the official website. Individual addons keep their own licenses."
  "What is the latest version of 4MLinux?": "4MLinux 53.0 STABLE, released on November 30, 2026. The 52 series is now OLD STABLE and reaches end of life in March 2027, and the 51 series is no longer supported."

seo:
  type: SoftwareApplication
  name: 4MLinux
  operatingSystem: Linux
---

4MLinux is a small, independent Linux distribution that packs a rescue toolkit, a media player setup, a set of network servers and a handful of games into one 64-bit system. Zbigniew Konojacki has developed it since 2010, and it is not based on any other distribution. The name comes from its four focus areas: maintenance, multimedia, miniserver and mystery (games).

The current release is [4MLinux 53.0 STABLE](/4mlinux-53-0-stable-release/), released on November 30, 2026. It adds a stronger built-in firewall, better support for older Intel graphics, [LibreOffice](/software/libreoffice/) 26.8.3 and [Firefox](/software/firefox/) 160. The previous series, [4MLinux 52.0](/4mlinux-52-0-stable-release/), moved to the Linux 6.18 LTS kernel.

## The four Ms: what 4MLinux is for

1. **Maintenance.** 4MLinux works as a system rescue live CD or USB. It ships with backup, partitioning and data recovery tools such as Midnight Commander, TestDisk, PhotoRec and nwipe.
2. **Multimedia.** It plays a wide range of image, audio and video formats out of the box, with players such as [mpv](/software/mpv/), [VLC](/software/vlc/) and Audacious.
3. **Miniserver.** The inetd super-server manages FTP, HTTP, SSH (with SFTP) and Telnet, and the project lists more services such as NFS, NTP and TFTP. This makes it easy to turn an old PC into a small file or web server on a home network.
4. **Mystery.** A collection of classic Linux games, including some that run without a graphical session, such as 2048, Doom and Quake. Shareware game data downloads when you first need it.

## Desktop and included software

4MLinux starts a graphical session with `startx`, which opens **JWM** (Joe's Window Manager). JWM is a window manager rather than a full desktop environment, so the interface is simple: a panel, menus and windows, with very little running in the background.

The default application set covers everyday desktop use:

* **Office:** [LibreOffice](/software/libreoffice/), plus AbiWord, [GIMP](/software/gimp/) and Gnumeric
* **Web and email:** [Firefox](/software/firefox/) or Chrome, and [Thunderbird](/software/thunderbird/)
* **Media:** Audacious, [mpv](/software/mpv/) and [VLC](/software/vlc/), with Mesa for 3D graphics and games
* **Development:** PHP, Perl, Python and Ruby, plus MariaDB

Exact versions change with every release. Check the latest [release post](/4mlinux-53-0-stable-release/) or the official addons list for the current numbers.

## System requirements

4MLinux runs on modest hardware, but it is **64-bit only**. The official requirements are:

| Requirement | Minimum |
|---|---|
| Processor | 64-bit (x86_64) CPU |
| RAM, installed to a hard drive | 300 MB |
| RAM, running as live CD/USB | 2000 MB |
| Firmware | BIOS or UEFI (32-bit and 64-bit UEFI) |

The project does not publish a minimum disk size. The low RAM needs make 4MLinux a good fit for older 64-bit laptops and desktops. It will not boot on 32-bit-only processors. For those machines, [antiX](/distribution/antix), which still ships 32-bit images, or [Tiny Core Linux](/distribution/tinycore) are better options.

## How to install 4MLinux

1. Download the ISO from the [official download page](https://4mlinux.com/index.php?page=download).
2. Write it to a USB stick or CD and boot from it. You can use 4MLinux live without installing anything.
3. To install, run the `install2hd` script. It formats the chosen partition as ext4 and makes it bootable, so check the target partition first, since its data will be erased.

The install CD also includes a Legacy Installer for machines with as little as 128 MB of RAM.

## Software management with addons and zk

4MLinux does not use a package manager like APT or DNF. Extra software comes as **addons**, compressed archives named `addon_*.tar.xz`, which live in `/var/4MLinux`. The small `zk` tool handles them:

* `zk addon.tar.xz` installs an addon
* `zk update` updates the system to the latest stable release

Some programs and games are offered as downloadable extensions rather than shipped on the ISO. This keeps the ISO small, but the software library is much smaller than on Debian- or Arch-based distributions. If you need a large repository, a lightweight distro such as [antiX](/distribution/antix) gives you access to Debian's full package archive.

## Release cycle and support

4MLinux follows a fixed cycle, with a new major series every few months. Each series moves through these stages:

* **Core BETA:** a minimal boot system with the new kernel and core libraries
* **BETA:** the full system for testing
* **STABLE:** the recommended release
* **OLD STABLE:** still supported for a few months while users move to the new series
* **End of life:** no more updates

For the 53 series, the Core BETA arrived in August 2026, the BETA in September 2026 and the STABLE release in November 2026. The project lists end of life for July 2027. When a new series becomes stable, plan to upgrade before the previous one reaches end of life.

## Who should use 4MLinux?

4MLinux is a good choice if you:

* Want a rescue USB with recovery and partitioning tools that also works as a usable desktop
* Have an older 64-bit PC with little RAM
* Want to set up a small FTP, web or SSH server without a complex setup
* Enjoy small, independent distributions built by one developer

It is a poor fit if you need a large software repository, a full desktop environment such as [KDE Plasma](/desktop/plasma) or GNOME, or support for 32-bit processors.

## Related tools from the 4MLinux project

The developer also maintains several special-purpose systems built on 4MLinux:

* **TheSSS** (The Smallest Server Suite), a server-focused edition <!-- VERIFY: expansion of TheSSS name on 4mlinux.com fork3 page -->
* **Antivirus Live CD**, a rescue system with ClamAV for scanning infected computers
* **BakAndImgCD**, a live system built on the 4MLinux backup scripts

You can find all of them on the [official 4MLinux website](https://4mlinux.com/).
