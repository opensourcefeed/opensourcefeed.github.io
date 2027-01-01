---
layout: distribution
uid: rosa
title: 'ROSA Linux'
Category: Distribution
permalink: /distribution/rosa
logo: rosa-logo.jpeg
preview: rosa fresh r8.1.jpg
home_page: https://rosa.ru/
desktops: [plasma, gnome, lxqt]
type: Linux
base : Independent
tagline: Universal Operating System from Russia
image: /assets/images/preview/rosa fresh r8.1.jpg

description : "ROSA Linux is an independent Russian distro with Mandriva roots. See what ROSA Fresh 13.3 offers, which KDE, GNOME or LXQt image to pick and who it suits."

screenshots:
  ROSA Desktop Fresh Plasma 12: /rosa-fresh-plasma-12/

releases:
  ROSA Fresh 13.3: "https://wiki.rosa.ru/index.php/%D0%A0%D0%9E%D0%A1%D0%90_%D0%A4%D1%80%D0%B5%D1%88_13.3"
  ROSA Fresh 13.1: "https://distrowatch.com/12644"
  ROSA Fresh 12: /rosa-fresh-plasma-12/
  ROSA Desktop Fresh R10 : "https://web.archive.org/web/20240226110649/http://wiki.rosalab.ru/en/index.php/ROSA_Desktop_Fresh_R10"
  ROSA Fresh R9 LXQt: "https://open-source-feed.blogspot.com/2017/06/rosa-fresh-r9-lxqt-released-it-can.html"
  ROSA Fresh R9 : "https://open-source-feed.blogspot.com/2017/04/rosa-fresh-r9-released-it-will-be.html"
  ROSA Fresh R8.1 : "https://open-source-feed.blogspot.com/2017/03/rosa-fresh-r81-released-latest.html"
  
reviews:
  ROSA Fresh R9 is appealing for new users : "https://open-source-feed.blogspot.com/2017/05/rosa-fresh-r9-is-good-operating-system.html"

faq:
  "What is the latest version of ROSA Linux?": "ROSA Fresh 13.3, released in early October 2026, is the newest version we have found. It is built on the rosa13 platform and ships Linux 6.18."
  "Is ROSA Linux free?": "ROSA Fresh, the community desktop edition, is free to download. The company also sells certified editions to business and government customers."
  "Which ROSA Fresh image should I download?": "The project suggests the KDE 6 UEFI image if you are not sure. It starts on both UEFI and older BIOS computers. Use the image without uefi in its name only if the first one does not boot."
  "Is ROSA Linux based on Mandriva?": "It began as a Mandriva derivative. It has since been developed on its own, so it counts as an independent distribution today."
  "Is ROSA Linux available in English?": "Most of the project's news, wiki and forum pages are in Russian. Expect to use a translation tool when you look for help."
---

**ROSA Linux** is an independent Linux distribution from Russia, developed by NTC IT ROSA. It started out from Mandriva Linux and now has its own packages and release platform. The edition most home users want is **ROSA Fresh**, a free desktop system that comes with KDE Plasma, GNOME or LXQt.

## What's new in ROSA Fresh 13.3

ROSA Fresh 13.3 came out in early October 2026. The main changes are:

- **Linux 6.18:** a kernel with long-term support replaces 6.12. The project says 13.3 works with more new laptops, graphics cards, and Wi-Fi and Bluetooth adapters.
- **Trusted programs only:** every program and library in the release carries a digital signature. An optional mode blocks anything unsigned. It is useful on office or shared computers, and you turn it on with `sudo imactl enable`.
- **Updates at boot:** the update tool, Svetofor, downloads updates while you work and installs them at the next start.
- **Restore points:** systems installed on Btrfs get a graphical snapshot tool, so you can go back after a bad update.
- **Newer software:** KDE Plasma 6.6 and LibreOffice 26.2.4.

## Which ROSA Fresh image should you choose?

| Image | Suits |
|---|---|
| KDE Plasma 6 | Most people. This is the project's main image |
| KDE Plasma 5 | People who prefer the older Plasma desktop |
| GNOME | People who like GNOME. It starts in Wayland by default |
| LXQt | Older or slower computers |
| Server | Home and office servers |
| Server mini VM | Small virtual machines. It has no graphical installer |

Plasma still starts in an X11 session by default, and you can choose Wayland at login. Earlier ROSA releases also came with other desktops, such as MATE, but the 13.3 release page doesn't list a MATE or Xfce image.

Images for 13.3 are for 64-bit Intel and AMD computers. Each one comes in two forms. The `.uefi.iso` file starts on both UEFI and older BIOS computers, so try it first. Use the plain `.iso` file if the first one won't start.

## How to install ROSA Fresh

1. Download an image from the [official ROSA mirror](https://mirror.rosa.ru/rosa/rosa13/iso/ROSA.FRESH.13/).
2. Write it to a USB stick and start your computer from it.
3. Test your Wi-Fi, sound and graphics before you install.
4. Back up your files, then run the installer. Choose Btrfs if you want restore points.

If you have an NVIDIA card, install its driver from Svetofor or run `sudo kroko-cli autoinstall`. For other software, ROSA uses RPM packages and the `dnf` command, so the basics will feel familiar if you have used [Fedora](/distribution/fedora).

## ROSA Fresh and the commercial editions

ROSA Fresh is the free edition. NTC IT ROSA also sells certified editions to companies and government bodies in Russia, where public agencies are expected to buy domestic software. Our [guide to government Linux distributions](/government-linux-distributions/) explains how ROSA fits in next to Astra Linux and ALT Linux.

## Who is ROSA Linux for?

- **A good fit:** people who read Russian, and anyone who wants a desktop with RPM packages that isn't tied to Fedora or openSUSE.
- **Worth a look:** former Mandriva users. [OpenMandriva](/distribution/openmandriva) is a related project with more material in English.
- **Not ideal:** beginners who need help in English, since most guides and forum threads are in Russian.
