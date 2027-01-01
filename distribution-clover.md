---
layout: distribution
uid: clover
title: 'Clover OS or CloverOS'
Category: Distribution
type: Linux
permalink: /distribution/clover
logo: clover-logo.png
preview: cloveros-preview.jpg
home_page: https://web.archive.org/web/20250418202126/http://cloveros.org/
tagline: Performance tuned Gentoo, no longer active
desktops: [FVWM]
base : [gentoo]
status: Inactive
image: /assets/images/preview/cloveros-preview.jpg
description : "CloverOS is a minimal, performance-tuned Gentoo distro with binary packages and FVWM. Its last known release is from 2020. See its status and alternatives."

faq:
  "Is CloverOS still maintained?": "It does not look like it. The last release listed by ArchiveOS is from March 13, 2020, and the project's source repository shows no activity since July 2022. We have not found an official statement that the project has ended."
  "Is CloverOS safe to use?": "We do not recommend it on a computer that goes online. A system without regular updates keeps known security holes in its browser, kernel and libraries."
  "What can I use instead of CloverOS?": "Gentoo itself is the closest match, because it now offers official binary packages. antiX and Devuan are options if you mainly want a system without systemd, and CachyOS if you mainly want packages tuned for speed."
  "What is the difference between CloverOS and Gentoo?": "CloverOS is a Gentoo install with a ready-made setup: an FVWM desktop, a set of scripts and a repository of prebuilt packages. Gentoo leaves those choices to you."
---

**CloverOS** (also written Clover OS) is a minimal Linux distribution built on [Gentoo](/distribution/gentoo). It gave users a working Gentoo desktop without the long first compile: a prebuilt image, a small FVWM setup and a repository of ready-made packages tuned for performance.

## Is CloverOS still active?

CloverOS looks inactive, and we don't suggest it for new installs.

- **Last release:** [ArchiveOS](https://archiveos.org/cloveros/) lists the March 13, 2020 image as the last version and marks the project's old website as inactive.
- **Source code:** the [CloverOS repository](https://gitgud.io/cloveros/cloveros) was created in July 2017 and shows no activity since July 2022.
- **Website:** the home page link on this page goes to a copy that the Internet Archive saved in April 2025.

We found no official notice that the project has ended. Still, a system that gets no updates is a security risk on any machine that goes online. Treat CloverOS as something to study in a virtual machine.

## How CloverOS works

CloverOS keeps the Gentoo base intact instead of turning it into a different system. Two parts make it its own distribution:

- **Scripts** that build the image, install it to a drive and create the package repository.
- **A binary package host (binhost)** that Gentoo's package manager, Portage, can download from. You get compiled packages instead of building each one.

Because Portage is still there, you could mix both approaches: install most software as binaries, and compile a package yourself when you wanted different options.

## Desktop and default setup

The desktop is **FVWM**, a light window manager with a long history. The default system runs only a few parts: OpenRC, udev, agetty, dhcpcd and wpa_supplicant.

CloverOS leaves out systemd, PulseAudio, D-Bus, Avahi and native language support (NLS). That keeps memory use and background activity low. It also means that some desktop software, which expects D-Bus or PulseAudio, needs extra work.

Some users compare it with CrunchBang, another distribution that paired a bare window manager with sensible defaults.

## Who CloverOS was for

CloverOS suited people who already knew their way around a terminal, liked Gentoo's control and wanted to skip the compile time. It was never a beginner's system: you were expected to edit text files and read Gentoo's documentation.

## Alternatives to CloverOS

- **[Gentoo](/distribution/gentoo):** the closest match. Since December 2023 the project has offered [official binary packages](https://www.gentoo.org/news/2023/12/29/Gentoo-binary.html), which covers the main reason CloverOS existed.
- **[antiX](/distribution/antix) and [Devuan](/distribution/devuan):** Debian-based systems without systemd, for people who came for the init system. antiX is the lighter of the two.
- **[CachyOS](/distribution/cachyos):** an Arch-based system with packages compiled for newer processors, for people who came for speed.
