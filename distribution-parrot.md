---
layout: distribution
uid: parrot
title: 'Parrot OS'
Category: Distribution
permalink: /distribution/parrot
redirect_from:
  - /distribution/parrot-os
  - /distribution/parrotsec
logo: parrot-logo.svg
preview: parrot-preview.jpg
image: /assets/images/preview/parrot-preview.jpg
type: Linux
home_page: https://parrotsec.org/
blog: https://parrotsec.org/blog/
desktops: [plasma, xfce, lxqt]
base: [debian]
tagline: Debian-based security, privacy and development distribution
last_modified_at: 2026-12-06

description: "Parrot OS is a Debian-based Linux distribution for penetration testing, privacy and development. Editions, desktops, install options and release news."

seo:
  type: OperatingSystem

releases:
  Parrot OS 7.5: /parrot-os-7-5-release/

related:
  Kali Linux: /distribution/kali
  BackBox Linux: /distribution/backbox

faq:
  "What is Parrot OS used for?": "Parrot OS is used for penetration testing, red team work, digital forensics, privacy-focused daily computing and software development. The Security edition ships the full toolset, while the Home edition is a general desktop without the pentesting tools."
  "Is Parrot OS based on Debian?": "Yes. Parrot is derived from Debian and its repositories periodically synchronize with Debian's stable branch. The Parrot team imports urgent tool and security updates itself."
  "What is the difference between Parrot Home and Parrot Security?": "Parrot Security includes the parrot-tools-full metapackage with hundreds of security tools. Parrot Home has the same base and desktop but leaves the tools out, so it suits everyday use. You can add tools to the Home edition later with APT."
  "Which desktop does Parrot OS use?": "KDE Plasma is the default desktop on the Home and Security editions in the Parrot 7 series. Xfce and LXQt are also available, and Parrot 7.5 added an official Hyprland spin."
  "How much RAM does Parrot OS need?": "The Security edition needs at least 4 GB of RAM, with 8 GB recommended. The Home edition needs 2 GB, with 4 GB recommended. Plan for about 40 GB of disk space."
  "Parrot OS or Kali Linux: which is better?": "Both are Debian-based and share most tools. Kali follows Debian testing with quarterly snapshots and focuses only on security work. Parrot follows Debian stable, offers a separate Home edition for daily use, and puts more weight on privacy tools such as AnonSurf."
  "Is Parrot OS free?": "Yes. Parrot OS is free and open source, and projects maintained by the Parrot team are released under the GPL."
---

**Parrot OS** (also called Parrot Security OS) is a free, [Debian](/distribution/debian)-based Linux distribution built for security work, privacy and software development. It is developed by Parrot Security, a European team that has worked on the project for more than a decade. Its best-known edition is a penetration testing platform with over 800 security tools, but Parrot also ships a Home edition meant as an everyday desktop.

<!-- VERIFY: founding year (commonly cited as 2013, originally by Lorenzo Faletra / Frozenbox) and the maintainer's legal entity and country; not confirmed on parrotsec.org -->

This page explains what Parrot offers, how its editions differ, how to install it, and how it compares with similar distributions. Release stories from OpenSourceFeed are listed below.

## Parrot OS editions

Parrot is not a single ISO. Pick the edition that matches what you plan to do:

- **Security edition:** the pentesting and red team build. It includes the `parrot-tools-full` metapackage with tools for network scanning, exploitation, web application testing, wireless attacks, password cracking, reverse engineering and forensics.
- **Home edition:** the same base and desktop without the security tools. It targets daily use, privacy and programming. You can install individual Parrot tools later from the repositories.
- **HTB edition:** a build tailored for Hack The Box players and CTF participants. Parrot also powers Pwnbox, the browser-based attack machine on Hack The Box.
- **Raspberry Pi and IoT images:** builds for single-board computers and other supported devices.
- **WSL edition:** runs Parrot inside Windows Subsystem for Linux on Windows 10 and 11 (x86_64).
- **Docker images:** Core and Security container images for scripted or cloud use.
- **Tuned build:** an optimized build for CPUs that support a newer instruction-set baseline.

There is also a conversion script that turns an existing Debian installation into Parrot, which replaces the old alternate installer.

## Desktop environments

KDE Plasma is the default desktop on the Home and Security editions in the current Parrot 7 "Echo" series. Parrot themes it with its own dark look and a top panel. [Xfce](/desktop/xfce) and [LXQt](/desktop/lxqt) are available for older or lighter hardware and use the Echo theme.

Parrot 7.5 added an official Hyprland spin, a tiling Wayland session with Waybar, the Kitty terminal and the Fuzzel launcher. It suits keyboard-driven users and can be added to an existing install with `sudo apt install parrot-desktop-hyprland`. See [KDE Plasma](/desktop/plasma) for more on the default desktop.

<!-- VERIFY: full list of supported desktop spins on parrotsec.org/docs/configuration/desktop-environments/ -->

## Security and privacy features

The Security edition is the main draw for pentesters. Typical tools include Nmap, Wireshark, Metasploit Framework, Burp Suite, sqlmap, Aircrack-ng, Hashcat, John the Ripper, Nuclei and OpenVAS/GVM. Each point release refreshes these packages, so the release stories below list current versions.

Privacy is a stronger theme in Parrot than in most security distributions:

- **AnonSurf** routes system traffic through Tor with one command or menu entry, which is useful for anonymous browsing and research.
- **AppArmor** profiles confine applications to limit damage from a compromised program.
- **Signed repositories:** the whole repository is signed with Parrot's GPG key, and each release publishes signed ISO hashes.

As with any pentesting distribution, use the tools only on systems you own or have written permission to test.

## How to install Parrot OS

Every ISO boots into a live session first. You can try the system, use it without installing, or set up a persistent partition on a USB drive to keep changes between boots. To install, Parrot uses the **Calamares** graphical installer, which offers guided partitioning, optional swap and full-disk encryption with a passphrase. The docs also cover dual-booting with Windows and manual partitioning.

Parrot ships ISO images for **AMD64** and **ARM64**, plus ready-made virtual machine images:

| Image | Use it for |
|---|---|
| OVA | VirtualBox |
| VMDK | VMware and other hypervisors |
| QCOW2 | QEMU/KVM |
| UTM | Apple Silicon Macs |
| Vagrant box | libvirt-based Vagrant setups |

Virtual machines are the safest way to start, especially with the Security edition. Always check the downloaded image against the published signed hashes before you write it to USB.

### System requirements

| | Security / HTB | Home |
|---|---|---|
| Memory | 4 GB (8 GB recommended) | 2 GB (4 GB recommended) |
| Processor | Quad-core | Quad-core |
| Storage | 40 GB | 40 GB |
| Display | 1024×768 | 1024×768 |

## Updates and release model

Parrot tracks Debian's stable branch and delivers updates continuously through its own repositories. Urgent security fixes and new tool versions are imported by the Parrot team without waiting for Debian. Point releases such as 7.4 and 7.5 bundle these updates into fresh ISOs.

Existing installs do not need to be reinstalled for a point release. Run this in a terminal:

```
sudo parrot-upgrade
```

Major version jumps, such as from Parrot 6 "Lorykeet" to Parrot 7 "Echo", have their own upgrade guide in the official documentation.

## Parrot OS vs Kali Linux

[Kali Linux](/distribution/kali) is the closest alternative. Both are Debian-based and carry largely the same tools. The main differences:

- **Base:** Kali follows Debian testing as a rolling release. Parrot follows Debian stable, which trades some freshness for steadier base packages.
- **Daily use:** Parrot offers a separate Home edition intended for everyday use. Kali is built only for security work.
- **Privacy:** Parrot ships AnonSurf and puts more weight on anonymity tools.
- **Default desktop:** Kali uses Xfce by default; Parrot 7 uses KDE Plasma.

[BackBox](/distribution/backbox) is a smaller Ubuntu-based option. If you are new to Linux, start on a general distribution such as [Debian](/distribution/debian) and try Parrot later in a virtual machine.

## Who should use Parrot OS

- **Penetration testers and red teams** who want a full toolset on a stable Debian base.
- **CTF players and Hack The Box users**, who can use the HTB edition or Pwnbox in a browser.
- **Privacy-minded users and developers** who like the Parrot desktop but do not need pentesting tools; the Home edition fits them.
- **Students** learning security, ideally in a virtual machine.

## Parrot OS release history

The table below links to OpenSourceFeed coverage of each Parrot release.
